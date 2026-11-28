# 词典笔能力探测方法论：在不熟悉的新机型上，怎么快速摸清能用什么

> - 适用设备：有道词典笔系列（本文示例为 RK3562 / Y02，内核 5.10.160；方法通用于其它机型）
> - 文档版本：v1.0（2026-11-28）
> - 用途：拿到一台**没资料、没 SDK、没 root 文档**的词典笔，用最少的时间摸清「它到底能做什么」，避免在不可行的方案上浪费几天。
> - 口径：只写实测过的方法和输出。机型特异性结论会标注。

---

## 0. 为什么需要一套方法

词典笔这类设备的特点是：

- **没有官方开发文档**，SDK 要么拿不到要么需要企业账号
- **设备上没有编译工具**（无 gcc / readelf / 头文件）
- **系统分区只读**（erofs），改不了 `/etc`
- **机型差异大**（RK3562 / RV1106、不同 Android/Buildroot 版本、不同库组合）
- **社区资料零散**，同一个坑不同机型表现不同

在这种环境下，**盲目试错成本极高**。我踩过的典型浪费：

| 浪费 | 原因 | 本可避免的方式 |
|---|---|---|
| 写了一整个 ftrace 版内核模块 | 假设「内核应该有 ftrace」 | 先查 `register_ftrace_function` 在不在 kallsyms |
| 试 `LD_PRELOAD` 全局注入 | 假设 `/etc/ld.so.preload` 可用 | 先看 `/etc` 是不是只读 |
| 折腾 fanotify | 假设「现代内核都有」 | 一行命令测 `fanotify_init` |
| 判断「设备 panic 崩溃循环」 | adb 掉线就当崩溃 | 查 `uptime` 是否归零 |

这篇文档就是把「先探测再动手」这件事流程化。**核心原则：任何方案动手前，先用一条命令验证它的前提。**

---

## 1. 探测的四个层次

按「从便宜到贵」的顺序，每层都做完再进下一层。

```
L1 设备身份      这是什么设备？什么 SoC？什么系统？
L2 系统约束      哪些分区只读？有没有编译工具？能不能 root？
L3 能力清单      各项机制（拦截/网络/存储/图形）实际可不可用？
L4 交叉验证      用官方源码/defconfig 印证 L3 的结论
```

**不要跳层**。L1 搞错会导致后面全错——比如把 A6P 认成 A7P，后续所有库依赖判断都偏。

---

## 2. L1：设备身份

### 2.1 最可靠的四个指纹

按可靠性从高到低，**不要只看主机名**（厂商经常复用旧主机名，把我坑过）。

```bash
# ① 设备树 compatible —— 最权威
adb shell "cat /proc/device-tree/compatible; echo"
# rockchip,rk3562-y02-v10rockchip,rk3562

# ② 内核版本与编译器
adb shell "cat /proc/version"
# Linux version 5.10.160 (root@jenkins-2)
#   (aarch64-none-linux-gnu-gcc 10.3.1 ...) #18 SMP Tue Jul 28 18:14:54 CST 2026

# ③ 发行版
adb shell "cat /etc/issue /etc/hostname"
# Welcome to Buildroot
# Buildroot 2021.11

# ④ 屏幕分辨率（区分同 SoC 不同机型）
adb shell "dmesg | grep -i 'update mode'"
# [    2.1] rockchip-drm display-subsystem: Update mode to 172x560p60
```

### 2.2 硬件基座

```bash
# SoC / 核心数 / 架构
adb shell "cat /proc/cpuinfo | grep -E 'Processor|Hardware|model name' | head -4"
adb shell "nproc"

# 内存（注意 MemTotal 是内核可见量，小于标称）
adb shell "grep -E 'MemTotal|MemAvailable|SwapTotal' /proc/meminfo"

# 存储
adb shell "df -h / /userdisk /userdata 2>/dev/null"
adb shell "ls -l /dev/block/by-name/ 2>/dev/null | head -20"

# 外设节点
adb shell "ls /dev/input/by-path/ 2>/dev/null"     # 触摸
adb shell "ls /dev/video* 2>/dev/null"             # 摄像头
adb shell "ls /dev/rknpu /dev/rga 2>/dev/null"     # NPU / 2D 加速
```

### 2.3 用户空间库清单（决定能跑什么程序）

```bash
# 关键库是否存在 —— 一行命令看全
adb shell "for l in libc.so.6 libmbedtls.so libssl.so libcurl.so \
  libsqlite3.so libz.so libstdc++.so.6 libasound.so libtinyalsa.so \
  libbluetooth.so libffmpeg.so libopencv_core.so libxml2.so; do
  p=\$(find /usr/lib /lib -maxdepth 2 -name \"\$l*\" 2>/dev/null | head -1)
  printf '%-24s %s\n' \"\$l\" \"\${p:-MISSING}\"
done"
```

**注意陷阱**：库文件存在 ≠ 能用。

- `libbluetooth.so.3.19.5` 存在，但内核没 HCI 子系统 → **死库**
- 有 `libssl.so` 但版本不匹配头文件 → 编译期报错
- 有库但缺 `NSS` 模块（`/usr/lib/libnss_*.so`）→ `getaddrinfo` 失败

**判断库能否用，要看三个东西**：文件存在 + 内核支持 + 版本匹配头文件。

### 2.4 libc 类型（决定能不能用现成二进制）

```bash
adb shell "ls -l /lib/libc.so* /lib/ld-*.so* 2>/dev/null"
# glibc:        libc.so.6 + ld-linux-aarch64.so.1
# uClibc/musl:  libc.so.0 / libc.musl-*.so + ld-uClibc.so.0
```

**这条极其重要**：如果是 uClibc/musl，**Debian/Ubuntu 的 ARM 预编译包全部不能用**，必须自己交叉编译。

---

## 3. L2：系统约束

### 3.1 分区只读性（决定能不能改系统）

```bash
adb shell "mount | grep -E 'ro,| / |/etc|/system|/oem'"
adb shell "cat /proc/mounts | awk '{print \$2, \$3, \$4}' | grep -E 'erofs|squashfs|ext4'"
```

典型结果：

```
/dev/root on / type erofs (ro,relatime)          ← 根只读
/dev/mmcblk0p8 on /oem type ext4 (rw)            ← 可写
/dev/mmcblk0p10 on /userdata type ext4 (rw)      ← 可写
```

**只读分区的三个后果**：

1. 改不了 `/etc/ld.so.preload` → **全局 LD_PRELOAD 注入这条路死了**
2. 改不了 `/etc/init.d/` → 不能加自启脚本（要看 `/oem` 或 `/userdata`）
3. bind mount 到只读分区的**不存在的文件**会失败（`rc=32`），必须目标已存在

```bash
# 验证 bind mount 可行性
adb shell "mount --bind /userdisk/hook.so /etc/ld.so.preload; echo rc=\$?"
# rc=32  ← 目标不存在，失败
```

### 3.2 编译工具

```bash
adb shell "for c in gcc g++ cc make ld readelf objdump modinfo python; do
  printf '%-10s ' \$c; command -v \$c || echo NO
done"
adb shell "ls /usr/include 2>/dev/null | head -3 || echo NO_INCLUDE"
adb shell "ls /lib/modules/\$(uname -r)/build 2>/dev/null || echo NO_KBUILD"
```

实测：**全部 NO**。所有编译必须在 PC 侧完成，设备只能当运行目标。

### 3.3 root 与权限模型

```bash
adb shell "id"
# uid=0(root) gid=0(root)   ← 已经是 root

adb shell "cat /proc/sys/kernel/modules_disabled"   # 0 = 允许加载模块
adb shell "ls /sbin/insmod /sbin/rmmod"             # 存在
```

**关键认知：所有进程 uid 都是 0**。

这打破了很多常规设计假设：

- 不能用 uid 区分「系统进程」和「应用进程」
- 用户态无法做真正的权限隔离
- `chmod` / 文件属主**都不是有效边界**

**能用的区分手段只有 PID**（及其父子关系）。这一点直接决定了后面权限系统的设计——见 [permission-infrastructure 那篇] 的思路。

### 3.4 SELinux / seccomp

```bash
adb shell "cat /sys/fs/selinux/enforce 2>/dev/null || echo NO_SELINUX"
adb shell "grep -i seccomp /proc/self/status"
```

Buildroot 系统通常无 SELinux。seccomp 要看内核 defconfig（见 L4）。

---

## 4. L3：能力清单（最有价值的一节）

这一节是「一张表决定方案可行性」。**动手前必须做完。**

### 4.1 内核拦截能力

```bash
# 符号在不在 kallsyms —— 这是最直接的判据
adb shell "for s in kallsyms_lookup_name register_kprobe register_ftrace_function \
  security_file_permission aarch64_insn_patch_text set_memory_x vmalloc \
  do_sys_ftruncate __arm64_sys_execve __arm64_sys_connect __arm64_sys_delete_module \
  sys_call_table; do
  r=\$(grep -E \" [Tt] \$s\$\" /proc/kallsyms | head -1)
  printf '%-32s %s\n' \"\$s\" \"\${r:-NOT_FOUND}\"
done"
```

实测结果（RK3562 / 5.10.160）：

| 符号 | 结果 | 含义 |
|---|---|---|
| `kallsyms_lookup_name` | ✅ T | 可查任意符号（但未导出，需传地址） |
| `register_kprobe` | ❌ | 无 kprobe |
| `register_ftrace_function` | ❌ | 无 ftrace |
| `security_file_permission` | ❌ | 无 LSM |
| `aarch64_insn_patch_text` | ✅ T | **inline hook 可行** |
| `set_memory_x` | ✅ T | 可设内存可执行 |
| `vmalloc` | ✅ T | 可分配可执行内存 |
| `sys_call_table` | ❌ | 不能改系统调用表 |
| `do_sys_ftruncate` | ✅ | 可 hook |
| `__arm64_sys_execve` | ✅ | 可 hook |
| `__arm64_sys_connect` | ✅ | 可 hook |
| `__arm64_sys_delete_module` | ✅ | 可 hook（模块自保护） |

### 4.2 用户态拦截能力

| 机制 | 测试命令 | 实测 |
|---|---|---|
| fanotify | `python -c "import ctypes; print(ctypes.CDLL('libc.so.6').fanotify_init(0,0))"` | ❌ `ENOSYS` |
| inotify | `ls /proc/sys/fs/inotify/` | ✅ 可用（但只能通知，不能拦） |
| LD_PRELOAD 单进程 | `LD_PRELOAD=./hook.so ./prog` | ✅ 有效（仅该进程） |
| LD_PRELOAD 全局 | 见 3.1 | ❌ `/etc` 只读 |
| OverlayFS | `grep overlay /proc/filesystems` | ❌ 无 |
| ptrace | `strace -p <pid>` | 看是否有 `strace` |

### 4.3 网络能力

```bash
adb shell "ls /usr/lib/libcurl* /usr/lib/libssl* /usr/lib/libmbedtls* 2>/dev/null"
adb shell "cat /proc/net/tcp | head -5"
adb shell "ip addr 2>/dev/null | grep inet"
adb shell "cat /sys/class/net/wlan0/address"      # MAC，可作设备 ID
```

**设备 ID 的坑**：`ro.serialno` 通常为空（没有 Android property 系统），SN 要从别处拿：

```bash
adb shell "cat /sys/class/android_usb/android0/iSerial 2>/dev/null"
adb shell "tr ' ' '\n' < /proc/cmdline | grep -i 'sn=\|serial'"
adb shell "cat /sys/class/net/wlan0/address"        # 最可靠的备选
```

### 4.4 内核配置（如果能拿到 config）

```bash
# 设备上通常没有 /proc/config.gz
adb shell "ls /proc/config.gz 2>/dev/null || ls /boot/config-* 2>/dev/null || echo NO_CONFIG"
```

拿不到就走 L4 交叉验证。

---

## 5. L4：用官方源码交叉验证

这是**最有价值但最容易被忽略**的一步。

### 5.1 找厂商 defconfig

以 rockchip 为例：

```bash
# 下载内核源码（tarball 比 clone 稳）
curl -L -o kernel.tar.gz \
  https://codeload.github.com/rockchip-linux/kernel/tar.gz/refs/heads/develop-5.10
tar -xzf kernel.tar.gz

# 找词典笔相关配置
find . -name '*dictpen*' -o -name '*dict_pen*' | head
# ./arch/arm64/configs/rk3562_linux_dictpen_defconfig   ← 找到了
```

### 5.2 用 defconfig 印证你的推断

```bash
grep -E 'CONFIG_(FTRACE|SECCOMP|MODVERSIONS|MODULES|MODULE_UNLOAD|PANIC_ON_OOPS|PANIC_TIMEOUT|STRICT_DEVMEM|DEBUG_FS|OVERLAY_FS|FANOTIFY)\b' \
    arch/arm64/configs/rk3562_linux_dictpen_defconfig
```

实测吻合情况：

| 配置 | defconfig 值 | 设备实测 | 是否一致 |
|---|---|---|---|
| `CONFIG_FTRACE` | not set | 符号全缺 | ✅ |
| `CONFIG_SECCOMP` | not set | — | ✅ |
| MODVERSIONS | 未出现 | readelf 无 `__versions` | ✅ |
| `CONFIG_MODULE_UNLOAD` | y | rmmod 可用 | ✅ |
| `CONFIG_PANIC_ON_OOPS` | y | oops 立即重启 | ✅ |
| `CONFIG_PANIC_TIMEOUT` | 5 | 5 秒重启 | ✅ |
| `CONFIG_STRICT_DEVMEM` | not set | `/dev/mem` 未限制 | ✅ |
| `CONFIG_DEBUG_FS` | y | debugfs 可用 | ✅ |

**结论：官方 defconfig 可作为构建基线**，即使版本号不完全一致（defconfig 是 5.10.252，设备是 5.10.160），**关键特性开关一致**。

### 5.3 这个方法为什么有效

版本号差异只影响**代码细节**（函数签名微调、新特性加入），不影响**编译期开关**。厂商在自己的内核分支上做词典笔适配时，defconfig 是最后固化的产物，跨小版本通常稳定。

**但要注意**：如果机型差异大（比如 RK3562 vs RV1106），defconfig 完全不同，不能互套。

### 5.4 区分三层 defconfig（容易搞混）

同一个产品会有多个层级的配置文件，含义完全不同：

| 层级 | 文件 | 作用 |
|---|---|---|
| Buildroot 层 | `rockchip_rk3562_y02_defconfig` | 决定用户空间包组合 |
| Kernel 层 | `rk3562_linux_dictpen_defconfig` | 决定内核特性开关 |
| 产品 lunch 层 | `rockchip_rk3562_dictpen_test3_v20_defconfig` | 决定整机镜像组成 |

**判断标准**：你要验证内核能力，只看 **Kernel 层**。拿 Buildroot 层的配置去推断内核特性是错的。

---

## 6. 一个完整的探测脚本

把上面的检查串成脚本，跑一次就有一份完整报告。

```bash
#!/bin/sh
# probe-pen.sh —— 词典笔能力探测（只读操作，无副作用）
# 用法：adb shell sh /data/local/tmp/probe-pen.sh

echo "===== L1 设备身份 ====="
echo "-- compatible --";    cat /proc/device-tree/compatible 2>/dev/null; echo
echo "-- kernel --";        cat /proc/version
echo "-- distro --";        cat /etc/issue 2>/dev/null; cat /etc/hostname 2>/dev/null
echo "-- cpu --";           grep -E 'Processor|Hardware' /proc/cpuinfo | head -2
echo "-- nproc --";         nproc
echo "-- mem --";           grep -E 'MemTotal|MemAvailable' /proc/meminfo
echo "-- display --";       dmesg 2>/dev/null | grep -i 'update mode' | tail -1
echo "-- libc --";          ls -l /lib/libc.so* /lib/ld-*.so* 2>/dev/null | head -2

echo "===== L2 系统约束 ====="
echo "-- mounts --";        cat /proc/mounts | awk '{print $2, $3, $4}' | grep -E 'erofs|ext4' | head -6
echo "-- tools --"
for c in gcc g++ make ld readelf objdump modinfo python python3; do
  printf '  %-10s ' $c; command -v $c || echo NO
done
echo "-- root --";          id
echo "-- modules --";       cat /proc/sys/kernel/modules_disabled 2>/dev/null
echo "-- selinux --";       cat /sys/fs/selinux/enforce 2>/dev/null || echo NO_SELINUX

echo "===== L3 内核符号 ====="
for s in kallsyms_lookup_name register_kprobe register_ftrace_function \
         security_file_permission aarch64_insn_patch_text set_memory_x \
         vmalloc sys_call_table do_sys_ftruncate __arm64_sys_execve \
         __arm64_sys_connect __arm64_sys_delete_module; do
  r=$(grep -E " [Tt] $s$" /proc/kallsyms | head -1 | awk '{print $1}')
  printf '  %-32s %s\n' "$s" "${r:-NOT_FOUND}"
done

echo "===== L3 文件系统能力 ====="
echo "-- filesystems --";   grep -E 'overlay|fuse|exfat|vfat' /proc/filesystems
echo "-- inotify --";       ls /proc/sys/fs/inotify/ 2>/dev/null || echo NO

echo "===== L3 网络 ====="
echo "-- libs --";          ls /usr/lib/libcurl* /usr/lib/libssl* /usr/lib/libmbedtls* 2>/dev/null
echo "-- mac --";           cat /sys/class/net/wlan0/address 2>/dev/null
echo "-- ip --";            ip addr 2>/dev/null | grep 'inet '

echo "===== L3 外设 ====="
ls /dev/input/by-path/ 2>/dev/null
ls /dev/video* 2>/dev/null
ls /dev/rknpu /dev/rga 2>/dev/null

echo "===== 完成 ====="
echo "把输出贴到 issue / 文档里，就是一份完整的机型档案"
```

**脚本设计原则**：全部只读，不写任何文件、不改任何配置。这样在任何设备上跑都安全，不会像我那样误执行 `echo 1 > modules_disabled` 把设备锁死。

---

## 7. 常见误判（我踩过的）

### 7.1 「adb 掉线 = 设备崩溃」

**错误推理**：设备连不上 → 肯定是我刚才的操作导致 panic 了。

**真相**：可能只是 USB 断连、adb server 挂了、或者文件压根没传上去。

**三条硬证据才判定 panic**：

```bash
adb shell "uptime"          # ① 是否归零（重启了）
adb shell "ls -la /sys/fs/pstore/"   # ② 是否有新时间戳记录
adb shell "dmesg | grep -iE 'oops|panic'"  # ③
```

我犯过这个错：花时间分析了半天「panic 现场」，结果 `uptime` 显示连续运行 11 小时，pstore 里最新记录是几小时前的。**设备根本没崩，是我的判断错了。**

### 7.2 「有 .so 文件 = 库可用」

**错误推理**：`libbluetooth.so.3.19.5` 存在，所以能用蓝牙。

**真相**：内核没有 HCI 子系统，这个库是死的。调用会失败或直接崩。

**正确判断**：文件存在 + 内核支持 + 版本匹配，三者齐备。查内核支持：

```bash
adb shell "ls /sys/class/bluetooth/ 2>/dev/null || echo NO_BT_SUBSYSTEM"
adb shell "ls /dev/hci* /sys/class/rfkill/ 2>/dev/null"
```

### 7.3 「.text.ftrace_filter 存在 = 有 ftrace」

**错误推理**：readelf 看到 `.text.ftrace_filter` section，说明内核支持 ftrace。

**真相**：这个 section 只表示编译时加了 `-mfentry`（每个函数入口有 `__fentry__` 调用占位）。**是否启用 ftrace 要看 `CONFIG_FTRACE` 和 `register_ftrace_function` 符号**。

这个误判让我写了一整个作废的 ftrace 方案。

### 7.4 「主机名能区分机型」

**错误推理**：`/etc/hostname` 是 `Pear-1106`，所以是 RV1106 机型。

**真相**：厂商经常复用旧主机名。必须用 `compatible` + 屏幕分辨率 + 触摸芯片组合判断。

### 7.5 「uid=0 就有特权差异」

**错误推理**：系统进程是 root，应用进程是普通用户，可以靠 uid 隔离。

**真相**：词典笔上**所有进程都是 root**（`uid=0`）。文件权限、`chmod`、属主全部不是有效边界。**只能用 PID 及其父子关系区分**。

---

## 8. 探测之后：方案选择决策树

做完探测，用这棵树选方案：

```
需要拦截文件操作？
├─ 有 ftrace / LSM / kprobe（任一）
│   └─ 用内核标准接口（干净、安全）★首选
├─ 都没有，但有 aarch64_insn_patch_text + vmalloc
│   └─ inline hook（可行，但有 panic 风险）★本文路线
├─ 连 inline hook 都不行
│   └─ 只能做「审计」不能「拦截」（inotify 或轮询）
└─ 只要监控单个进程
    └─ LD_PRELOAD（仅该进程）
```

```
需要控制网络访问？
├─ 内核有 netfilter / iptables
│   └─ 用标准防火墙
├─ 能 hook __arm64_sys_connect
│   └─ 内核层 IP/CIDR 白名单（拿不到域名）
└─ 都不行
    └─ 应用层代理（改 hosts 或设 proxy）
```

```
需要防止模块被卸载？
├─ 内核支持 module signature enforcement
│   └─ 用签名（最干净）
├─ 能 hook __arm64_sys_delete_module
│   └─ 独立自保护模块 + 令牌（提高成本，非绝对）
└─ 都不行
    └─ 无法防护，只能接受
```

**决策树的价值**：在看到「需要拦截文件操作」时，先别想怎么实现，先跑一遍 L3 的符号检查，让**设备自己告诉你哪条路能走**。

---

## 9. 给后来者的建议

1. **先探测再动手**。10 分钟的探测能省几天的白工。本文第 6 节的脚本可以直接用。
2. **判断能力看符号，不看配置文件**。`/proc/kallsyms` 是最权威的「能不能用」判据。
3. **官方 defconfig 是最好的交叉验证**。版本号不一致不要紧，关键特性开关通常一致。
4. **区分三层 defconfig**。Buildroot 层 / Kernel 层 / lunch 层，含义完全不同。
5. **库存在 ≠ 可用**。要看内核支持 + 版本匹配。
6. **所有进程都是 root**。别设计基于 uid 的隔离。
7. **判断 panic 要三条硬证据**。`adb` 掉线不等于崩溃。
8. **探测脚本必须只读**。别把「检查」写成「修改」——我因此锁死过一次设备。
9. **记录机型差异**。同一个坑在不同机型表现可能完全不同，把探测结果沉淀下来对社区价值极大。

---

## 附录：本文结论的适用范围

| 结论 | 适用 | 不适用 |
|---|---|---|
| 无 ftrace/LSM/kprobe | RK3562 词典笔（5.10.160 dictpen defconfig） | 通用 Linux；其它厂商可能开启 |
| inline hook 可行 | 同上（`aarch64_insn_patch_text` 可用） | x86 设备（机制不同） |
| 所有进程 uid=0 | 当前观察到的词典笔固件 | 未来固件可能改 |
| `/etc` erofs 只读 | 同上 | 部分机型 `/oem` 可写 |
| 无 uClibc 判断 | 本文示例是 glibc 2.36 | A6P 是 uClibc，二进制不通用 |

**跨机型使用前，务必先跑一遍本文第 6 节的探测脚本。**
