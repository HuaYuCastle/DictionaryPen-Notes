# 在有道词典笔上跑自编内核模块：从 ABI 取证到 inline hook

> - 适用设备：有道词典笔 **RK3562 / Y02**（测试机，内核 Linux **5.10.160 aarch64 SMP**）
> - 文档版本：v1.0（2026-11-28）
> - 用途：在**没有官方 SDK、设备上没有任何编译工具**的前提下，从零打通「自编 .ko 能 insmod」→「inline hook 能拦截 vfs 操作」→「模块能自保护不被 rmmod」的完整链路。
> - 口径：本文只写**真机实测**过的结论。推断内容标「推断」，未验证的标「未知」。所有命令都贴了实际输出。
> - 面向：想让词典笔做超出官方能力的事（文件审计、权限管控、行为拦截）的开发者。

---

## 0. 结论速览（先看这一页）

1. **能自编模块加载，而且门槛比想象的低**。决定性原因是设备内核 **`CONFIG_MODVERSIONS` 未启用**（readelf 看不到 `__versions` section）——只要 `vermagic` 字符串一致就能 insmod，**不需要 `Module.symvers`、不需要和设备完全同版本的工具链**。实测用 GCC 15.2.0 编的模块在 GCC 10.3.1 编的内核上加载成功。

2. **拦截手段只剩 inline hook 一条路**。fanotify / LSM / kprobe / ftrace / sys_call_table / LD_PRELOAD 全局注入 **全部实测不可用**（下表）。但 `aarch64_insn_patch_text` + `vmalloc` + `set_memory_x` 可用，这是 ARM64 官方指令补丁 API，构成完整的技术栈。

3. **9 个坑里最致命的是 2 个**：① `kallsyms_lookup_name` 未导出 → 必须用模块参数传地址（KASLR 关闭才能这么做）；② `kzalloc` 的内存不可执行 → trampoline 跳过去立刻 panic，必须用 `vmalloc` + `set_memory_x`。

4. **panic 不变砖**。设备 `CONFIG_PANIC_ON_OOPS=y` + `PANIC_TIMEOUT=5`，任何 oops 都在 5 秒后自动重启，且 `pstore`（`/sys/fs/pstore/console-ramoops-0`）保留完整现场。**这是调试内核模块最重要的工具**，本文所有 panic 都是靠它定位的。

5. **模块自保护必须拆成独立模块**。把保护逻辑放进被保护模块自己，卸载时 hook 代码在已释放内存上执行 → 必然崩溃。

6. **诚实的能力边界**：内核无法区分「你的 root」和「攻击者的 root」。任何"应用能解锁"的机制，root 都能复现。我们能做的是**提高绕过成本**，不是绝对防护。

---

## 1. 先摸清设备：能编模块吗

### 1.1 设备侧的能力清单（实测）

```bash
adb shell "cat /proc/version"
# Linux version 5.10.160 (root@jenkins-2) (aarch64-none-linux-gnu-gcc 10.3.1 ...) #18 SMP Tue Jul 28 18:14:54 CST 2026

adb shell "cat /proc/sys/kernel/modules_disabled"     # 0 → 允许加载
adb shell "ls /sbin/insmod /sbin/rmmod /sbin/lsmod"  # 都在
adb shell "cat /proc/sys/kernel/randomize_va_space"  # 看用户态；内核 KASLR 另看 pstore
```

**设备上没有的东西**（别浪费时间找）：`gcc` / `g++` / `readelf` / `modinfo` / `/usr/include` / `/lib/modules/$(uname -r)/build`。所有编译必须在 PC 侧完成。

**内核 KASLR 状态**（决定能不能用「传地址」方案）：

```bash
adb shell "cat /sys/fs/pstore/console-ramoops-0 | grep -i 'Kernel Offset'"
# Kernel Offset: disabled
```

或者看内核配置。KASLR 关闭意味着 `kallsyms_lookup_name` 的地址**每次重启都不变**，可以直接硬编码/传参。

### 1.2 关键取证：MODVERSIONS 是否开启

这一步决定了整个构建策略，**不要跳过**。

```bash
# 从设备拉一个系统模块下来分析（用哪个都行）
adb pull /system/lib/modules/bluetooth.ko .
readelf -S bluetooth.ko | grep -E 'versions|ksymtab|modinfo'
```

实测输出（`bluetooth.ko`，490KB，ELF64 AArch64 ET_REL）：

| section | 存在 | 含义 |
|---|---|---|
| `.text` / `.data` / `.rodata` | ✅ | 正常代码/数据 |
| `.symtab` / `.strtab` | ✅ | 符号表完整 |
| `__ksymtab` / `__ksymtab_gpl` | ✅ | 有导出符号表 |
| `.modinfo` | ✅ | 模块元信息 |
| **`__versions`** | ❌ **不存在** | **`CONFIG_MODVERSIONS` 未启用** |
| `.text.ftrace_filter` | ✅ | gcc `-mfentry` 插桩，**不代表 ftrace 子系统可用**（见 2.1 的坑） |

**结论**：`MODVERSIONS` 未开 → 不需要 `Module.symvers`，只要 vermagic 匹配即可加载。这大幅降低了构建环境匹配门槛——**编译器版本差 5 个大版本都能加载**（实测 GCC 15.2.0 编的模块跑在 GCC 10.3.1 编的内核上）。

> ⚠️ `.text.ftrace_filter` 这个 section 极具迷惑性。它的存在只说明编译时加了 `-mfentry`（每个函数入口有 `__fentry__` 调用占位），**不等于内核开了 `CONFIG_FTRACE`**。判断 ftrace 是否可用必须查 `register_ftrace_function` 是否在 kallsyms 里，见 2.1。

### 1.3 vermagic 必须精确匹配

```bash
adb shell "cat /system/lib/modules/*.ko 2>/dev/null | strings | grep -m1 vermagic"
# 或直接对单个模块：
strings bluetooth.ko | grep vermagic
# vermagic=5.10.160 SMP mod_unload aarch64
```

这个字符串必须一字不差。`5.10.160` 里的 `160` 来自内核源码顶层 `Makefile` 的 `SUBLEVEL`。

**坑**：rockchip 官方 `develop-5.10` 分支当前是 `5.10.252`，编出来的 vermagic 是 `5.10.252 ...`，和设备不匹配，insmod 会报 `Invalid module format`。解法：

```bash
sed -i 's/^SUBLEVEL = 252/SUBLEVEL = 160/' Makefile
```

---

## 2. 先确认哪些拦截手段可用（别急着写代码）

这是本文最重要的一节。**先花 10 分钟做这张表，能省掉几天的白工。**

### 2.1 拦截机制实测结果

| 机制 | 是否可用 | 实测证据 |
|---|---|---|
| `fanotify_init` | ❌ | 三档 flag 全部返回 `ENOSYS` |
| LSM (`security_file_permission`) | ❌ | 不在 `/proc/kallsyms` |
| kprobe | ❌ | 只有 `__kprobes_text_start/end`，无 `register_kprobe` |
| ftrace | ❌ | `register_ftrace_function` / `ftrace_set_filter_ip` 不在 kallsyms；`/sys/kernel/debug/tracing` 目录不存在 |
| `sys_call_table` | ❌ | 不在 kallsyms |
| `/etc/ld.so.preload` | ❌ | 文件不存在；`/etc` 是 erofs 只读，bind mount 到不存在目标失败 `rc=32` |
| OverlayFS | ❌ | `/proc/filesystems` 无 `overlay` |
| LD_PRELOAD（单进程 constructor） | ✅ | 只对单个进程有效，无法全局 |
| **内核模块 .ko** | ✅ | 见第 3 节 |
| `aarch64_insn_patch_text` | ✅ | kallsyms 里有，`T` 类型 |
| `vmalloc` / `set_memory_x` | ✅ | kallsyms 里有，`T` 类型 |
| `stop_machine` | ✅ | kallsyms 里有，`T` 类型 |

### 2.2 用官方 defconfig 交叉验证（关键技巧）

`rockchip-linux/kernel` 的 `develop-5.10` 分支里**有词典笔专用配置**：

```
arch/arm64/configs/rk3562_linux_dictpen_defconfig
```

下载后用 grep 验证你的推断：

```bash
grep -E 'CONFIG_(FTRACE|SECCOMP|MODVERSIONS|PANIC_ON_OOPS|PANIC_TIMEOUT|STRICT_DEVMEM|DEBUG_FS|MODULE_UNLOAD)\b' \
    arch/arm64/configs/rk3562_linux_dictpen_defconfig
```

实测吻合情况：

| 配置 | 值 | 与真机实测对照 |
|---|---|---|
| `CONFIG_FTRACE` | **not set** | ✅ 印证 ftrace 符号全缺 |
| `CONFIG_SECCOMP` | **not set** | ✅ 无 seccomp |
| MODVERSIONS | 未出现 | ✅ 印证 readelf 无 `__versions` |
| `CONFIG_PANIC_ON_OOPS` | y | 任何 oops 立即 panic |
| `CONFIG_PANIC_TIMEOUT` | 5 | panic 后 5 秒重启 |
| `CONFIG_STRICT_DEVMEM` | **not set** | `/dev/mem` 未限制（这既是攻击面也是调试手段） |
| `CONFIG_MODULE_UNLOAD` | y | rmmod 可用 |
| `CONFIG_DEBUG_FS` | y | debugfs 可用 |

**这个方法的通用价值**：当你拿不到设备的确切内核配置时，先找厂商/芯片原厂的 defconfig 做交叉验证。版本号可能不完全一致（这里是 5.10.252 vs 设备的 5.10.160），但**关键特性开关通常一致**。比盲目试错高效得多。

### 2.3 三条结论层次（建议全程遵守）

写任何结论时区分：

- **已确认**：设备命令 / readelf / dmesg 直接验证
- **强推断**：基于版本元数据 / 官方 defconfig
- **未知**：需源码/配置/构建产物才能确认

这不是形式主义。我一开始就是凭「函数名看着像有」的直觉写了 ftrace 版模块，花了大半天才发现设备内核根本没编 ftrace，整个方案作废。

---

## 3. 打通编译链：从 tarball 到 insmod

### 3.1 拿内核源码（用 tarball，别 git clone）

```bash
# 230MB tarball，比 git clone 稳（clone 会触发 promisor 拉取，容易被网络 reset）
curl -L -o kernel.tar.gz \
  https://codeload.github.com/rockchip-linux/kernel/tar.gz/refs/heads/develop-5.10
tar -xzf kernel.tar.gz
mv kernel-develop-5.10 rk-kernel
```

**环境坑**：源码必须放在 **WSL 的 ext4 文件系统**（如 `~/work/`），**不要放 NTFS 挂载的 Windows 盘**。原因是内核源码里有 `aux.h` 这类 **Windows 保留文件名**，在 NTFS 上 checkout/解压会失败。

### 3.2 准备构建环境

```bash
# 改 SUBLEVEL 匹配设备 vermagic（见 1.3）
cd rk-kernel
sed -i 's/^SUBLEVEL = 252/SUBLEVEL = 160/' Makefile

# 用官方词典笔 defconfig
# 注意：必须显式 CC=aarch64-linux-gnu-gcc 绕过 rockchip 的 gcc-wrapper.py
#       这个 wrapper 会误判新版 gcc 的汇编器，报一堆假错误
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     CC=aarch64-linux-gnu-gcc HOSTCC=gcc \
     rk3562_linux_dictpen_defconfig

make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     CC=aarch64-linux-gnu-gcc HOSTCC=gcc \
     modules_prepare -j$(nproc)
```

**`gcc-wrapper.py` 坑**：rockchip 源码树里有个 `scripts/gcc-wrapper.py` 会给 gcc 加包装，它对新版 gcc 的判断逻辑过时，会把正常编译判成错误。**显式传 `CC=aarch64-linux-gnu-gcc` 就能绕过**（wrapper 只在自己被当作 CC 时生效）。

**WSL 其他小坑**：
- 某些工具链脚本硬编码 `python`（Python 2 时代），但系统只有 `python3`：`ln -sf /usr/bin/python3 ~/bin/python`
- 非交互 shell 里 `sudo` 会卡住等密码，脚本里避免用

### 3.3 编一个最小模块验证链路

先别写 hook，先确认「能加载」这件事。

```c
// hello.c
#include <linux/module.h>
#include <linux/kernel.h>

static int __init hello_init(void)
{
    pr_info("[pmtest] hello loaded, kernel %s\n", UTS_RELEASE);
    return 0;
}
static void __exit hello_exit(void)
{
    pr_info("[pmtest] hello unloaded\n");
}
module_init(hello_init);
module_exit(hello_exit);
MODULE_LICENSE("GPL");
```

```makefile
# Makefile
obj-m += hello.o
KDIR ?= ~/work/rk-kernel
all:
	$(MAKE) -C $(KDIR) M=$(PWD) ARCH=arm64 \
		CROSS_COMPILE=aarch64-linux-gnu- CC=aarch64-linux-gnu-gcc modules
```

```bash
make
strings hello.ko | grep vermagic
# 必须输出: vermagic=5.10.160 SMP mod_unload aarch64
```

真机验证：

```bash
adb push hello.ko /userdisk/
adb shell "insmod /userdisk/hello.ko; echo rc=\$?"
# rc=0
adb shell "lsmod | grep hello"
# hello 16384 0
adb shell "dmesg | tail -2"
# [pmtest] hello loaded, kernel 5.10.160
adb shell "rmmod hello; echo rc=\$?"
# rc=0
```

`tainted` 会从 0 变成 4096（out-of-tree 标记），**这是正常的，无害**。

**到这里链路就通了。** 后面的复杂度全部来自 hook 本身。

---

## 4. Inline hook：9 个必踩的坑

设备没有 ftrace/LSM/kprobe，要拦截 `vfs_write` 这类函数只能**直接改内核代码段**（inline hook）。ARM64 上这件事有一堆细节。

### 4.1 hook 的基本结构

ARM64 没有 x86 那样的 `jmp rel32`，用两条指令 + 一个 64 位地址：

```
# 覆盖目标函数开头 16 字节（4 条指令）
[0] ldr x16, #8      ; 从 PC+8 处加载 64 位地址到 x16
[1] br  x16          ; 跳过去
[2] .quad hook_fn    ; 低 32 位
[3] .quad hook_fn    ; 高 32 位（实际是 [2][3] 拼成 u64）
```

原函数被覆盖的 4 条指令要搬到 **trampoline**（跳板）里，执行完再跳回原函数 +16：

```
# trampoline
[0..3] 原函数的 4 条指令（逐字节复制）
[4]    ldr x16, #8
[5]    br  x16
[6..7] .quad (原函数 + 16)   ; 跳回
```

这样 hook 函数里调用 trampoline，就等价于调用原函数。

### 4.2 九个坑（按遇到顺序）

#### 坑 1：`kallsyms_lookup_name` 未导出

```
insmod: Unknown symbol kallsyms_lookup_name (err -2)
```

`kallsyms_lookup_name` 从 5.7 起就不再 `EXPORT_SYMBOL` 了。同理未导出的还有 `module_alloc` / `module_memfree`。

**解法**：把它的地址作为模块参数传进去。

```c
static unsigned long kln_addr;
module_param(kln_addr, ulong, 0);

typedef unsigned long (*kallsyms_lookup_name_t)(const char *name);
static kallsyms_lookup_name_t p_kln;

// 在 init 里
p_kln = (kallsyms_lookup_name_t)kln_addr;
p_vfs_write = (void *)p_kln("vfs_write");
```

```bash
# 从设备读出地址
adb shell "grep ' kallsyms_lookup_name$' /proc/kallsyms"
# ffffffc008192280 T kallsyms_lookup_name

adb shell "insmod /userdisk/fs-audit.ko kln_addr=0xffffffc008192280"
```

> **注意**：这个地址是 KASLR 关闭时的固定值，**不要照抄**。换设备必须重新查 `/proc/kallsyms`，不同固件/内核的地址完全不同。

**前提**：KASLR 必须关闭（见 1.1），否则每次重启地址都变。本设备满足。

#### 坑 2：`filp_open` / `kernel_read` 属于 symbol namespace

```
module uses symbol filp_open from namespace
VFS_internal_I_am_really_a_filesystem_and_am_NOT_a_driver,
but does not import it
```

Linux 5.x 引入了 symbol namespace，部分 VFS 内部符号被划进特殊 namespace，普通模块不能直接用。

**解法**：

```c
MODULE_IMPORT_NS(VFS_internal_I_am_really_a_filesystem_and_am_NOT_a_driver);
```

这个名字确实很长的，但它就是官方定义的字面量。

**附带发现**：`/proc/kallsyms` 里查 `kernel_read` 会报 `kernel read not supported`（软中断/特殊上下文访问被拒）。所以「在模块内解析 kallsyms 文本」这条路不通，必须走参数传地址。

#### 坑 3：`__vmalloc` 在 5.10 只有 2 个参数

```c
// 错误（3 参数是老版本/其它架构的写法）
__vmalloc(size, GFP_KERNEL, PAGE_KERNEL_EXEC);
// 5.10 aarch64 正确写法
vmalloc(size);
```

`module_alloc` 未导出，所以只能用 `vmalloc` + 手动设可执行。

#### 坑 4：`aarch64_insn_patch_text` 是数组签名

```c
// 实际签名（arch/arm64/kernel/insn.c）
int aarch64_insn_patch_text(void *addrs[], u32 insns[], int cnt);
int aarch64_insn_patch_text_nosync(void *addr, u32 insn);
```

我一开始按 `(addr, buf, len)` 调用，返回 `-22 (EINVAL)`，查了半天。

**正确用法**：

```c
void *addrs[4] = {
    (void *)(target + 0), (void *)(target + 4),
    (void *)(target + 8), (void *)(target + 12)
};
u32 insns[4] = { patch[0], patch[1], patch[2], patch[3] };
ret = p_patch_text(addrs, insns, 4);
```

**重要**：这个 API **内部用 fixmap 处理页映射，不需要手动 `set_memory_rw`**。实测对 kernel text 调 `set_memory_rw` 返回 `-22`，别白费力气。

#### 坑 5：`kzalloc` 的内存不可执行（最致命）

用 `kzalloc`/`kmalloc` 拿到的内存是 **NX（不可执行）**。trampoline 放在里面，一跳过去立刻 panic：

```
Unable to handle kernel paging request at virtual address ...
pc : 0xffffffc0080a7000
```

**解法**：

```c
void *tramp = vmalloc(TRAMP_SIZE);
if (!tramp) return -ENOMEM;
memset(tramp, 0, TRAMP_SIZE);
set_memory_x((unsigned long)tramp, 1);   // 关键：设为可执行
```

`set_memory_x` 在 kallsyms 里可用（`T` 类型）。写完指令后记得 `flush_icache_range()`：

```c
flush_icache_range((unsigned long)tramp, (unsigned long)tramp + TRAMP_SIZE);
```

#### 坑 6：`vfs_open` 里 `file->f_path` 还没绑定

在 hook 里想拿路径，很自然会写 `d_path(&file->f_path, ...)`。但 `vfs_open` 执行时 `file->f_path` **尚未赋值**，解引用 `NULL + 0x60` 直接 panic：

```
pstore: pc : d_path+0x20
        lr : log_file+0x50 [fs_audit]
```

**解法**：用 `vfs_open` 的第一个参数 `struct path *path`，不要读 `file`。并且**所有路径函数都加 dentry/mnt 双重判空**：

```c
if (!path || !path->dentry || !path->mnt) return 0;
```

这是我在这个项目里唯一一次因为「想当然」导致真机 panic 的地方。内核 hook 里**每个指针都不可信**，尤其是函数早期阶段。

#### 坑 7：`struct open_flags` 是 fs 私有结构

`open` 的 flag 在 `struct open_flags` 里，但这个结构体定义在 `fs/namei.c`（私有），模块里拿不到。

**解法**：hook `vfs_open` 后看 `file->f_mode & FMODE_WRITE` 判断写意图。这比解析 flag 更准确，因为 `f_mode` 是最终生效的模式。

#### 坑 8：`proc_create` 在 5.10 要 `struct proc_ops`

```c
// 5.10 正确写法（不是 file_operations）
static const struct proc_ops policy_fops = {
    .proc_open    = policy_open,
    .proc_read    = seq_read,
    .proc_write   = policy_write,
    .proc_lseek   = seq_lseek,
    .proc_release = single_release,
};
proc_create("fs_guard/policy", 0666, NULL, &policy_fops);
```

**附带坑**：`proc_create("fs_guard/policy", ...)` **不会自动创建父目录** `fs_guard`。必须先：

```c
proc_mkdir("fs_guard", NULL);
```

#### 坑 9：`do_truncate` 签名跨版本不一致

`do_truncate` 在 5.10.160 和 5.10.252 之间参数个数可能不同（`user_namespace` 参数的增删）。直接 hook 它会导致 ABI 不匹配。

**解法**：不 hook `do_truncate`，改 hook **签名稳定的 `do_sys_ftruncate`**（ftruncate 系统调用入口）：

```c
long do_sys_ftruncate(unsigned int fd, loff_t length, int small);
```

**通用原则**：优先 hook syscall 入口（`__arm64_sys_*`）或签名多年不变的 VFS 函数，避开频繁变动的内部函数。

### 4.3 性能保护：必须做限流

hook 住 `vfs_write` 后，`syslogd` 这类进程会疯狂触发，几秒钟刷爆 dmesg（环形缓冲区被冲掉，真正有用的日志丢失）。

**每个 hook 独立限流**：

```c
struct rate_limit {
    unsigned long win;   // 窗口起点 jiffies
    int count;
};

static int rate_ok(struct rate_limit *rl)
{
    if (time_after(jiffies, rl->win + HZ)) {
        rl->win = jiffies;
        rl->count = 0;
    }
    if (rl->count >= 40) return 0;   // 每秒最多 40 条
    rl->count++;
    return 1;
}
```

---

## 5. 真机验证：从审计到强制拦截

### 5.1 v1.0 覆盖范围（6 个 hook，全部真机确认）

| hook | 覆盖操作 | 验证方式 |
|---|---|---|
| `vfs_write` | write/writev/pwrite 等所有最终写入 | 捕获 syslogd/adbd/grep 的写 |
| `vfs_open` | 带 `FMODE_WRITE` 的打开 | 捕获 `truncate`、`/dev/null` 写打开 |
| `vfs_unlink` | 删除文件 | 捕获 `rm b.txt` |
| `vfs_rename` | 重命名（源+目标） | 捕获 `mv a.txt → b.txt` |
| `vfs_truncate` | 按路径截断 | 已装 |
| `do_sys_ftruncate` | ftruncate 系统调用 | 捕获 `truncate -s 10 ft.txt` |

第 7、8 个（execve / connect）见第 6 节。

**审计日志实测**：

```
[fs-audit] WRITE pid=2822 comm=grep    uid=0 path=/dev/pts/0
[fs-audit] WRITE pid=771  comm=syslogd uid=0 path=/userdata/syslog/messages
[fs-audit] WRITE pid=2309 comm=adbd    uid=0 path=socket:[17049]
[fs-audit] WRITE pid=2313 comm=adbd    uid=0 path=/dev/usb-ffs/adb/ep2
```

所有进程的写入都被捕获，含 pid/comm/uid/路径。

### 5.2 策略语义：最长前缀优先

这是踩过坑才定下来的语义。最初想「allow 无条件优先」，结果 `allow /userdisk` + `deny /userdisk/protected` 时保护区完全失效。

**正确语义：最长前缀优先，同长度 deny 优先。**

```
allow /userdisk
deny  /userdisk/protected
```

→ `/userdisk/protected/*` 被拒，`/userdisk/其他` 放行。符合直觉。

**强制拦截实测**：

```bash
adb shell "printf 'mode = enforce\nallow /userdisk\ndeny /userdisk/protected\n' > /proc/fs_guard/policy"

adb shell "echo x > /userdisk/protected/x.txt"
# /bin/sh: can't create /userdisk/protected/x.txt: Operation not permitted

adb shell "echo y > /userdisk/y.txt"
# ok

adb shell "dmesg | tail -1"
# [fs-audit] DENY OPEN_W pid=3529 comm=sh uid=0 path=/userdisk/protected/x.txt
```

拒绝发生在**内核层**，用户态完全无法绕过（除非 patch 内核）。

### 5.3 热更新策略（不重载模块）

```bash
# 全量重载
adb shell "printf 'mode = enforce\nallow /userdisk\ndeny /userdisk/protected\n' > /proc/fs_guard/policy"

# 清空
adb shell "echo reset > /proc/fs_guard/policy"

# 单独改一项（append 语义）
adb shell "echo 'deny /userdisk/secret' > /proc/fs_guard/policy"
```

---

## 6. 扩展：execve 和 connect 的 hook

### 6.1 execve 拦截

```c
// 签名
long __arm64_sys_execve(const struct pt_regs *regs);
// regs->regs[0] = const char __user *filename
```

路径要从用户态拷：

```c
char path[256];
long n = strncpy_from_user(path, (const char __user *)regs->regs[0], sizeof(path) - 1);
if (n >= 0) {
    path[n] = 0;
    if (!exec_allowed(path)) return -EPERM;
}
```

**关键设计：按 PID 判定，不要按全局 appid**。

设备上所有进程都是 `uid=0`，无法用 uid 区分。如果按「当前 appid」全局判定，会连 `adb shell` 一起拦掉，设备直接失去可操作性（**我踩过，只能重启恢复**）。

正确做法：只拦「目标 app 的主进程及其直接子进程」：

```c
static int should_intercept(void)
{
    int pid = current->pid;
    if (pid == target_pid) return 1;                    // 主进程
    if (current->real_parent && current->real_parent->pid == target_pid)
        return 1;                                        // 直接子进程
    return 0;
}
```

### 6.2 connect 拦截（网络访问控制）

```c
// 签名
long __arm64_sys_connect(const struct pt_regs *regs);
// regs->regs[0] = int fd
// regs->regs[1] = struct sockaddr __user *uservaddr
// regs->regs[2] = int addrlen
```

从用户态拷 `sockaddr`：

```c
struct sockaddr sa;
if (copy_from_user(&sa, (void __user *)regs->regs[1], sizeof(sa)))
    return orig_connect(regs);

if (sa.sa_family == AF_INET) {
    struct sockaddr_in sin;
    if (copy_from_user(&sin, (void __user *)regs->regs[1], sizeof(sin)))
        return orig_connect(regs);
    __be32 ip = sin.sin_addr.s_addr;
    int port = ntohs(sin.sin_port);
    if (!net_allowed(ip, port)) return -EPERM;
}
```

**重要限制：拿不到域名**。`connect()` 收到的已经是解析好的 IP，DNS 在用户态 libc 的 `getaddrinfo` 里完成，每个进程独立，无法统一 hook。

所以网络策略只能是 **IP/CIDR + 端口白名单**。要做域名白名单得在应用层代理里做，不在内核层能力范围内。

**实测**：

```bash
# 策略：deny_net=1 + allow_net=220.197.31.37/32
curl http://220.197.31.37      # → http=403（连上了，是服务器返回的）
curl http://103.103.182.198    # → http=000（连接被拒）

dmesg: [fs-audit] DENY NET pid=2643 comm=curl ip=103.103.182.198 port=80
```

**必须放行本地回环**（`127.0.0.0/8`），否则进程内部通信（socket 代理等）会被自己拦掉。

---

## 7. 模块自保护：阻止未授权 rmmod

### 7.1 为什么必须是独立模块

如果保护逻辑写在 `fs_audit` 自己里，卸载流程是：

1. `rmmod fs_audit` → 内核调用 `delete_module`
2. 我们的 hook 拦住了，检查授权，放行
3. `orig_delete_module()` 返回 → **模块内存已被释放**
4. 但 hook 代码还在执行（它是模块的一部分）→ **在已释放内存上跑代码 → 崩溃**

所以保护逻辑必须在**另一个模块**里，它的内存不受 `fs_audit` 卸载影响。

同理，**自保护模块自己必须永久拒绝卸载**，否则同样的问题。

### 7.2 授权协议：时效令牌

```
1. 模块加载时生成随机 nonce，暴露在 /proc/mod_guard/challenge（8 位 hex）
2. 应用侧读 nonce，计算 resp = nonce XOR KEY
3. 写 "resp=<hex>" 到 /proc/mod_guard/auth
4. 60 秒内可 rmmod 一次（一次性，用过即废，防重放）
```

**密钥不能明文放在模块里**（`strings` 一把就抓走）。用分段异或合成：

```c
static const u32 kseg0 = 0x5A3C;
static const u32 kseg1 = 0x91E7;
static const u32 kseg2 = 0x2D64;
static const u32 kseg3 = 0xB85F;
static const u32 kmix  = 0x7F1A9C33;

static u32 derive_key(void)
{
    u32 k = (kseg0 << 16 | kseg1) ^ (kseg2 << 16 | kseg3);
    k ^= kmix;
    k = (k << 7) | (k >> 25);      // 循环移位扰动
    k *= 0x9E3779B1;               // 乘法扩散
    k ^= (k >> 13);
    return k;
}
```

实测 `strings mod-guard.ko` 里找不到明文 KEY。

### 7.3 真机验证

| 场景 | 结果 |
|---|---|
| 未授权 `rmmod fs_audit` | ✅ `Operation not permitted`，日志 `BLOCKED rmmod fs_audit (no auth)` |
| 提交正确 resp | ✅ `valid=1 expire_in_ms=59997` |
| 授权后 `rmmod fs_audit` | ✅ 成功卸载，日志 `ALLOWED rmmod fs_audit (authorized)` |
| 令牌重放（再次 rmmod） | ✅ 被拒，令牌已消耗 |
| `rmmod mod_guard`（自身） | ✅ 永久拒绝，`BLOCKED rmmod self (requires reboot)` |

### 7.4 诚实的能力边界

**内核无法区分「你的 root」和「攻击者的 root」**——都是 `uid=0` + `CAP_SYS_MODULE`。任何「应用能解锁」的机制，root 都能复现（读同一个 proc 文件、算同一个响应）。

本机制的实际强度：**把绕过成本提高到需要逆向模块**。root 仍然可以：

1. 反汇编 `mod-guard.ko`，还原 `derive_key()` 逻辑得到 KEY
2. patch 模块内存里的 `auth_valid` 变量
3. 写 `/dev/mem` 直接改内核数据（`CONFIG_STRICT_DEVMEM` 未开）

真正不可绕过需要 TEE / 安全启动，本设备不具备。

**可选加强**：`echo 1 > /proc/sys/kernel/modules_disabled` 是内核级硬锁（root 需 patch 内核内存才能解），但**会禁止所有新模块加载且不可逆**（重启才恢复）。我在调研阶段误执行过这条命令，设备当场锁定只能重启——**不要把它当"查询"操作**。

---

## 8. 调试方法论（比技术本身更重要）

### 8.1 pstore 是救命稻草

`CONFIG_PANIC_ON_OOPS=y` 意味着**任何错误都立即 panic**，看不到 dmesg。但 pstore 保留完整现场：

```bash
adb shell "cat /sys/fs/pstore/console-ramoops-0 | grep -E 'Unable to handle|pc :|lr :|Call trace'"
```

实际用这个定位过一次 panic：

```
Unable to handle kernel paging request at virtual address 0000000000000060
pc : d_path+0x20
lr : log_file+0x50 [fs_audit]
```

`pc: d_path+0x20` + `lr: log_file` 立刻指向「`log_file` 里调 `d_path` 崩了」，配合「0x60 偏移」推断出 `file->f_path` 是 NULL —— 就是坑 6。

**没有 pstore 的话，这个 bug 只能靠猜。**

### 8.2 panic 不变砖（已实测）

设备配置 `PANIC_TIMEOUT=5`，panic 后 5 秒自动重启，重启后一切正常。这给调试留了很大空间——**可以激进试错**。

但要注意：
- 重启会丢失未落盘数据
- 频繁 panic 对 eMMC 寿命有影响（推断，未实测）
- **不是所有 panic 都能恢复**：如果是启动早期（内核初始化阶段）panic，可能陷入重启循环

### 8.3 判断「是不是真的 panic 了」

我犯过一次错：看到 adb 掉线 + 设备 5 分钟不回来，就判定「panic 导致崩溃循环」，还写了一堆分析。实际复查发现：

```bash
adb shell "uptime"
# 11:17  ← 连续增长，根本没重启
adb shell "ls -la /sys/fs/pstore/"
# console-ramoops-0  时间戳是几小时前，不是刚才
```

**真相是 adb/USB 断连**，模块文件当时压根没推到设备。

**判断 panic 的三条硬证据**（缺一不可）：
1. `uptime` 归零（说明重启了）
2. pstore 有新时间戳的记录
3. dmesg 里有 Oops/panic 关键字

只看「adb 掉线」会误判。

### 8.4 分层验证，别一步到位

我的验证顺序：

```
1. hello.ko（只打印）           → 验证能加载
2. 单 hook vfs_write（只记录）   → 验证 hook 机制
3. 单 hook + 策略（只审计）      → 验证策略解析
4. 单 hook + 强制拦截           → 验证拒绝路径
5. 扩展到 6 个 hook             → 验证组合
6. 加 exec/connect              → 验证分类判定
7. 加自保护模块                 → 验证跨模块
```

每步都真机验证通过才进下一步。这样出问题时**故障范围永远只有一层**。

---

## 9. 内存安全：一个真实的堆破坏 bug

这是模块化重构时才暴露的 bug，值得单独讲，因为**它的表现极其隐蔽**。

### 9.1 错误写法

```c
char *buf = kmalloc(n + 1, GFP_KERNEL);
if (!buf) return -ENOMEM;
copy_from_user(buf, ubuf, n);
buf[n] = 0;

char *line = strsep(&buf, "\n");    // ← buf 被推进到字符串中间！
while (line) {
    parse_line(line);
    line = strsep(&buf, "\n");
}
kfree(buf);                          // ← 释放的是内部指针，不是原始指针！
```

`strsep` 的第一个参数是 `char **`，它会把指针**推进到下一个分隔符之后**。循环结束后 `buf` 指向字符串末尾，`kfree(buf)` 释放的是一个**从未被 kmalloc 返回过的地址**。

后果：内核堆元数据损坏。**不会立刻崩**，而是在之后某次内存分配时随机崩溃，或者更糟——静默破坏别人的数据。

### 9.2 为什么特别隐蔽

我的 `policy_load_from_file()` 在 **`insmod` 时立即执行**，也就是**每次加载模块都在破坏堆**。但表现是：

- 有时候加载完全正常，跑几小时没事
- 有时候加载后几分钟才崩
- 崩溃点看起来和模块毫无关系（可能是别的子系统分配内存时踩雷）

我一开始完全没往这里想，还怀疑是 hook 框架的指针管理问题，查了很久。

### 9.3 正确写法

```c
char *raw = kmalloc(n + 1, GFP_KERNEL);   // 保留原始指针
if (!raw) return -ENOMEM;
copy_from_user(raw, ubuf, n);
raw[n] = 0;

char *buf = raw;                            // 工作指针
char *line = strsep(&buf, "\n");
while (line) {
    parse_line(line);
    line = strsep(&buf, "\n");
}
kfree(raw);                                 // 释放原始指针
```

**通用规则**：任何会修改指针的遍历函数（`strsep` / `strtok_r` / 手写 `p++`），都要额外保留一份原始指针用于释放。

### 9.4 类似的静默失败

同一批修复里还有两个「配置看起来成功了，实际没生效」的 bug：

**① 解析漏掉等号**

```c
// "allow_exec" 长度 10，line + 10 指向 '='
const char *p = line + 10;    // ← p 指向 "=/bin/busybox"
// 白名单条目变成 "=/bin/busybox"，永远匹配不上真实路径
```

**② procfs 写入缺分支**

```c
if (!strncmp(buf, "appid=", 6)) { ... }
else if (!strncmp(buf, "pid=", 4)) { ... }
else if (!strncmp(buf, "deny_exec=", 10)) { ... }
// 没有 allow_exec= 分支！
// 用户写 "allow_exec=/bin/sh" → 落到所有分支之外 → 静默返回 len（假装成功）
```

**教训**：procfs 的 `write` 返回 `len` 只表示「写进去了」，不表示「被处理了」。**每个配置项都要有确认日志**：

```c
pr_info("[fs-audit] allow_exec += %s (total %d)\n", p, count);
```

---

## 10. 完整技术栈速查

| 环节 | 方案 | 备注 |
|---|---|---|
| 符号解析 | 参数传 `kallsyms_lookup_name` 地址 | 前提 KASLR 关闭 |
| 可执行内存 | `vmalloc` + `set_memory_x` | 不能用 `kzalloc`（NX） |
| 代码打补丁 | `aarch64_insn_patch_text(addrs[], insns[], cnt)` | 数组签名，内部走 fixmap |
| 原指令跳板 | trampoline（vmalloc 内存） | 执行完跳回 `原函数+16` |
| namespace | `MODULE_IMPORT_NS(VFS_...)` | 少数 VFS 符号需要 |
| procfs | `proc_ops` + 先 `proc_mkdir` | 5.10 写法 |
| 限流 | 每 hook 独立，40 条/秒 | 防刷爆 dmesg |
| 策略 | 最长前缀优先，同长 deny 优先 | 符合直觉 |
| 自保护 | 独立模块 + 一次性令牌 | 不能放同一模块 |
| 调试 | pstore `console-ramoops-0` | panic 现场唯一来源 |

**构建命令速查**：

```bash
# 源码（tarball 比 clone 稳）
curl -L -o kernel.tar.gz https://codeload.github.com/rockchip-linux/kernel/tar.gz/refs/heads/develop-5.10

# 匹配 vermagic
sed -i 's/^SUBLEVEL = 252/SUBLEVEL = 160/' Makefile

# 配置 + 准备（绕过 gcc-wrapper.py）
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- CC=aarch64-linux-gnu-gcc \
     HOSTCC=gcc rk3562_linux_dictpen_defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- CC=aarch64-linux-gnu-gcc \
     HOSTCC=gcc modules_prepare -j$(nproc)

# 编模块
make -C ~/work/rk-kernel M=$PWD ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     CC=aarch64-linux-gnu-gcc modules

# 校验
strings fs-audit.ko | grep vermagic   # 必须 5.10.160 SMP mod_unload aarch64
```

---

## 11. 未验证 / 未知

保持诚实，以下内容本文**没有**验证：

1. **eMMC 寿命影响**：频繁 panic + 重启对闪存的影响（推断有影响，未实测）
2. **并发安全**：多个 CPU 同时进入 hook 时的策略读写竞争（用了 `rwlock`，但没做压力测试）
3. **`mmap` 可写映射**：文件通过 mmap 修改是否被现有 hook 覆盖（理论上绕过 `vfs_write`，未测）
4. **`ioctl` 引发的写入**：同上，未覆盖
5. **内核启动早期 panic 的可恢复性**：只在模块正常加载后 panic 过，没见过启动阶段崩溃
6. **其它机型**：本文全部基于 RK3562 / Y02。RK3562 的 X8 机型、RV1106 的 A6P 机型内核配置可能不同，**不要直接套用**

---

## 12. 给后来者的建议

1. **先做第 2 节那张表**。花 10 分钟确认真实能力边界，比花两天写废代码划算。
2. **先加载 hello.ko**。确认「能加载」这个前提，再谈 hook。
3. **每步都真机验证**。不要写完 6 个 hook 一起测，出问题无法定位。
4. **pstore 一定要会看**。这是内核模块开发唯一的调试信息来源。
5. **判断 panic 要有三条硬证据**。`adb` 掉线不等于 panic。
6. **内核 hook 里每个指针都不可信**。尤其函数早期阶段的 `file->f_path` 这类。
7. **`strsep` 之后不要 `kfree(buf)`**。堆破坏的坑，查起来极痛苦。
8. **配置项要有确认日志**。procfs 返回 `len` 不代表处理成功。
9. **诚实标注能力边界**。root 无法被内核区分，提高成本 ≠ 绝对防护。
10. **自保护逻辑必须独立模块**。否则卸载时必然崩溃。

---

## 附录：本文对应的完整实现

本文经验来自一个实际项目（词典笔权限管控基础设施），完整源码和更详细的文档：

- 仓库：`POSC-PMC/pen-PermissionManagement`（private）
- 核心文件：
  - `fs-guard/src/fsguard_core.c`：符号解析 + hook 框架 + 策略引擎
  - `fs-guard/src/fsguard_file.c`：6 个文件 hook
  - `fs-guard/src/fsguard_exec.c` / `fsguard_net.c`：execve / connect hook
  - `fs-guard/mod-guard.c`：模块自保护
  - `docs/kernel-module-research.md`：更详细的内核研究记录
  - `docs/modular-build.md`：模块化构建与 7 个重构坑

如需访问请找项目维护者。
