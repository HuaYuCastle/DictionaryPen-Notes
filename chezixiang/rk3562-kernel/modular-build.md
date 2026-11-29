# 内核模块模块化构建：每个 hook 独立开关，实测省 43% 体积

> - 适用设备：有道词典笔 **RK3562 / Y02**，内核 Linux 5.10.160 aarch64 SMP
> - 文档版本：v1.0（2026-11-30）
> - 用途：把一个 1000+ 行的单文件内核模块，拆成**每个功能独立开关**的模块化结构，让不同部署场景只编需要的部分。
> - 口径：全部组合都**真机编译验证**（含体积实测），并列出重构过程中踩的 7 个坑。
> - 配套：hook 实现细节见 [`../rk3562-kernel/kernel-module-inline-hook.md`](../rk3562-kernel/kernel-module-inline-hook.md)。

---

## 0. 结论速览（先看这页）

1. **拆成了 5 个源文件**：`core`（恒定）+ `file` + `exec` + `net` + `appid`。每个用 `CONFIG_FSGUARD_*` 宏控制。

2. **实测省 43%**：core-only 21,016 字节，全开 36,480 字节。每个模块的增量从 1KB（appid）到 6.4KB（file）不等。

3. **用户态 pm-guard 同样可裁**：三个开关 `PM_ENABLE_INTERCEPT/APPID/AMR`，纯代理 778,920 → 全开 787,792 字节。

4. **拆分过程中暴露了 3 个真实 bug**——都藏在原单文件版本里，是拆分后被放大的：堆破坏（`strsep` 后 `kfree` 内部指针）、白名单解析漏等号、procfs 写入缺分支。

5. **最容易踩的两个编译坑**：① 头文件的 `static inline` 兜底实现和 `.c` 的 `#else` 分支**重复定义**；② 跨宏拼接 `if/else if` 链，宏关闭时变成**孤立 `else`**。

6. **`MODULES` 必须用空格分隔**，不能用逗号——Makefile 的逗号处理有坑。

7. **改 `MODULES` 后必须 `touch` 源文件**（或 `make clean`）。Make 不会感知"编译宏变了"，会复用旧 `.o`。

---

## 1. 为什么要模块化

原始版本是单文件 `fs-audit.c`，1019 行，所有 hook 都在里面。问题：

| 问题 | 具体表现 |
|---|---|
| **无法裁剪** | 只想做文件审计，却必须连 exec/网络 hook 一起编进去 |
| **体积固定** | 36KB 全量，占用内核内存（虽然不大，但没必要） |
| **风险不可控** | 任何一个 hook 有 bug，整个模块都加载不了 |
| **难以测试** | 改了 exec 逻辑，要重测所有 hook |
| **代码难读** | 1019 行单文件，找 `hook_connect` 要翻半天 |

**目标**：不同部署场景只编需要的部分。

| 场景 | 需要什么 |
|---|---|
| 只做文件审计 | `file` + `appid` |
| 只防 shell 逃跑 | `exec` |
| 只做网络管控 | `net` |
| 完整权限系统 | 全开 |
| 调试 / 定位问题 | 只 `core`（零 hook，只有 procfs） |

---

## 2. 模块划分

### 2.1 五个模块

```
fs-guard/src/
├── fsguard.h              公共接口（所有模块共享）
├── fsguard_core.c         符号解析 + hook 框架 + 策略引擎 + procfs   [恒定]
├── fsguard_file.c         6 个文件 hook                            [可选]
├── fsguard_exec.c         execve hook                              [可选]
├── fsguard_net.c          connect hook                             [可选]
├── fsguard_appid.c        跨 app 隔离判定                           [可选]
├── Kconfig                模块说明
└── Makefile               模块选择构建
```

### 2.2 各模块职责

| 模块 | 开关 | 内容 | 依赖 |
|---|---|---|---|
| **core** | （恒定） | 符号解析、hook 框架、策略引擎、procfs 接口 | — |
| **file** | `CONFIG_FSGUARD_FILE` | `vfs_write` / `vfs_open` / `vfs_unlink` / `vfs_rename` / `vfs_truncate` / `do_sys_ftruncate` | core |
| **exec** | `CONFIG_FSGUARD_EXEC` | `__arm64_sys_execve` + 白名单 | core |
| **net** | `CONFIG_FSGUARD_NET` | `__arm64_sys_connect` + CIDR 白名单 | core |
| **appid** | `CONFIG_FSGUARD_APPID` | 跨 app 数据隔离判定 | core |

**依赖关系**：`file` / `exec` / `net` / `appid` **完全独立**，可任意组合。`core` 必须存在。

**注意**：`appid` 模块本身不安装 hook，它提供的是 `fsguard_is_other_app_path()` 判定函数，供 `file` 模块的 `policy_check` 调用。所以：

- 开 `file` 不开 `appid` → 文件 hook 工作，但没有跨 app 隔离
- 开 `appid` 不开 `file` → `appid` 模块编译进去但无人调用（浪费）

**建议组合**：`file appid` 要一起开。

---

## 3. 关键设计：头文件兜底

### 3.1 问题

`core` 里的策略引擎需要调用各模块的函数：

```c
/* fsguard_core.c */
int fsguard_policy_check(const char *path)
{
    /* 如果没编 file 模块，这个调用怎么办？ */
    if (fsguard_file_check(path) != 0) return -EPERM;
    if (fsguard_appid_is_other(path)) return -EPERM;
    return 0;
}
```

如果 `file` 模块没编，`fsguard_file_check` 不存在 → 链接错误。

### 3.2 解法：头文件提供 `static inline` 空实现

```c
/* fsguard.h */
#ifdef CONFIG_FSGUARD_FILE
int fsguard_file_hooks_init(void);
void fsguard_file_hooks_exit(void);
int fsguard_file_check(const char *path);
#else
/* 模块关闭时，提供空实现，让 core 可以无条件调用 */
static inline int fsguard_file_hooks_init(void) { return 0; }
static inline void fsguard_file_hooks_exit(void) {}
static inline int fsguard_file_check(const char *path) { return 0; }
#endif
```

这样 `core` 不需要写 `#ifdef`，代码干净。

### 3.3 ⚠️ 这里有个大坑

**`.c` 文件的 `#else` 分支不能再定义同名函数！**

```c
/* fsguard_file.c —— 错误写法 */
#ifdef CONFIG_FSGUARD_FILE
int fsguard_file_check(const char *path) { ... }
#else
int fsguard_file_check(const char *path) { return 0; }   /* ← 重复定义！ */
#endif
```

编译报错：

```
error: redefinition of 'fsguard_file_check'
note: previous definition is here (fsguard.h)
```

**原因**：头文件的 `static inline` 已经提供了定义，`.c` 又定义一次，即使 `#else` 只在模块关闭时生效，编译器也会看到两个定义。

**正确写法**：`.c` 的 `#else` 分支留空（或只放 dummy 变量）。

```c
/* fsguard_file.c —— 正确写法 */
#ifdef CONFIG_FSGUARD_FILE

int fsguard_file_check(const char *path) { ... }
/* ... 其他实现 ... */

#else  /* !CONFIG_FSGUARD_FILE */
/* 空实现由 fsguard.h 的 static inline 提供，此处不能重复定义 */
#endif
```

### 3.4 空翻译单元的警告

模块全关时，`.c` 文件内容为空 → 编译器可能报 "empty translation unit"。

如果加了 dummy 变量，会触发内核的 `-Werror=unused-variable`：

```c
/* 错误 */
static int __fsguard_file_unused;    /* error: unused variable */

/* 正确 */
static int __fsguard_file_unused __maybe_unused;
```

**这是本次重构踩的第 3 个编译坑。**

---

## 4. Makefile 怎么写

### 4.1 第一版（失败）：`$(shell)` 多行脚本

```makefile
# 错误写法
FSGUARD_DEFS := $(shell \
    for m in $(MODULES); do \
        case $$m in \
            file) echo "-DCONFIG_FSGUARD_FILE" ;; \
            ...
        esac \
    done)
```

**问题**：`$(shell)` 里的多行反斜杠续行会被 Make 展开时破坏，导致 `for` 循环语法错误。

### 4.2 第二版（可用）：`findstring` 判断

```makefile
obj-m += fs-audit.o
fs-audit-objs := fsguard_core.o fsguard_file.o fsguard_exec.o \
                 fsguard_net.o fsguard_appid.o

KDIR ?= /path/to/kernel
CROSS_COMPILE ?= aarch64-linux-gnu-
MODULES ?= file exec net appid

FSGUARD_DEFS :=
ifneq ($(findstring file,$(MODULES)),)
FSGUARD_DEFS += -DCONFIG_FSGUARD_FILE
endif
ifneq ($(findstring exec,$(MODULES)),)
FSGUARD_DEFS += -DCONFIG_FSGUARD_EXEC
endif
ifneq ($(findstring net,$(MODULES)),)
FSGUARD_DEFS += -DCONFIG_FSGUARD_NET
endif
ifneq ($(findstring appid,$(MODULES)),)
FSGUARD_DEFS += -DCONFIG_FSGUARD_APPID
endif

ccflags-y := $(FSGUARD_DEFS) -DCONFIG_FSGUARD_VERSION=\"2.1\"

all:
	@echo "[fsguard] MODULES='$(MODULES)'"
	@echo "[fsguard] DEFS=$(FSGUARD_DEFS)"
	$(MAKE) -C $(KDIR) M=$(PWD) ARCH=arm64 \
		CROSS_COMPILE=$(CROSS_COMPILE) CC=aarch64-linux-gnu-gcc modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) ARCH=arm64 \
		CROSS_COMPILE=$(CROSS_COMPILE) CC=aarch64-linux-gnu-gcc clean
```

**`findstring` 的隐患**：它是子串匹配，如果模块名互相包含会误判。

```makefile
# 假设有模块 "net" 和 "netfilter"
MODULES="netfilter"
$(findstring net,$(MODULES))   # → "net"（命中！）
# 结果：net 模块被意外启用
```

当前模块名 `file` / `exec` / `net` / `appid` 互不包含，所以安全。**加新模块时要注意这一点**，或者改用更严格的匹配：

```makefile
# 更严格：按空格分词后精确匹配
ifneq ($(filter file,$(MODULES)),)
FSGUARD_DEFS += -DCONFIG_FSGUARD_FILE
endif
```

`$(filter)` 比 `$(findstring)` 安全，推荐用这个。

### 4.3 用法

```bash
# 全开
make

# 只要文件和网络
make MODULES="file net"

# 只 core（零 hook）
make MODULES=""

# 指定内核树
make KDIR=~/work/rk-kernel
```

### 4.4 ⚠️ 改 MODULES 后必须强制重编

**这是最容易踩的坑**：Make 只看文件时间戳，**不感知编译宏变化**。

```bash
make MODULES="file"           # 编出 file 版
make MODULES="file net"       # ← 不会重编！因为 .c 没变
# 结果：还是 file 版，net 没生效
```

**解法**：

```bash
# 方式 1：touch 所有源文件（快）
touch src/*.c src/*.h && make MODULES="file net"

# 方式 2：make clean（慢，会清内核树的部分产物）
make clean && make MODULES="file net"
```

**为什么 `make clean` 慢**：它会调用 `make -C $(KDIR) M=$(PWD) clean`，触发内核构建系统的清理流程，有时会重建部分内核头文件依赖。实测从 1 分钟变成 2-3 分钟。

---

## 5. 用户态 pm-guard 的模块化

### 5.1 三个开关

```c
/* pmguard_config.h */
#ifndef PM_ENABLE_INTERCEPT
#define PM_ENABLE_INTERCEPT 1     /* 默认开 */
#endif
#ifndef PM_ENABLE_APPID
#define PM_ENABLE_APPID 1
#endif
#ifndef PM_ENABLE_AMR
#define PM_ENABLE_AMR 1
#endif

/* 编译期依赖检查 */
#if PM_ENABLE_APPID && !PM_ENABLE_INTERCEPT
#error "PM_ENABLE_APPID requires PM_ENABLE_INTERCEPT"
#endif
#if PM_ENABLE_AMR && !PM_ENABLE_INTERCEPT
#error "PM_ENABLE_AMR requires PM_ENABLE_INTERCEPT"
#endif
```

| 开关 | 内容 | 依赖 |
|---|---|---|
| `PM_ENABLE_INTERCEPT` | socket 代理 + install/uninstall 拦截 | — |
| `PM_ENABLE_APPID` | 追踪 appid，推送内核 | intercept |
| `PM_ENABLE_AMR` | amr SHA256 白名单校验 | intercept |

### 5.2 为什么 appid / amr 依赖 intercept

- `appid` 追踪的代码在 `/start` 请求处理里，而 `/start` 处理是 intercept 模块的一部分
- `amr` 校验的代码在 `/install` 请求处理里，同理

**没有 intercept，就没有 socket 代理，也就收不到这些请求。**

### 5.3 ⚠️ 跨宏拼接 `if/else` 的坑

**这是本次最隐蔽的编译错误。**

```c
/* 错误写法 */
if (strncmp(req, "POST /uninstall ", 16) == 0) {
    handle_intercept(...);
}
#if PM_ENABLE_APPID
else if (strncmp(req, "POST /start ", 12) == 0) {
    track_appid(...);
}
#endif
else {
    relay_to_real(...);
}
```

当 `PM_ENABLE_APPID=0` 时，预处理后变成：

```c
if (strncmp(req, "POST /uninstall ", 16) == 0) {
    handle_intercept(...);
}
else {                          /* ← 这里没问题 */
    relay_to_real(...);
}
```

看起来没问题。但如果**两个宏都关闭**：

```c
#if PM_ENABLE_INTERCEPT
if (...) { handle_intercept(...); }
#endif
#if PM_ENABLE_APPID
else if (...) { track_appid(...); }
#endif
else { relay_to_real(...); }    /* ← 孤立 else，语法错误 */
```

预处理后：

```c
else { relay_to_real(...); }    /* error: expected statement before 'else' */
```

**正确写法：每块独立闭合，用 `continue` 提前返回。**

```c
while (1) {
    /* 读请求 */
    ...

#if PM_ENABLE_INTERCEPT
    if (strncmp(req, "POST /uninstall ", 16) == 0) {
        char appid[128] = {0};
        json_get_string(js, "appID", appid, sizeof(appid));
        handle_intercept(client, req, len, "uninstall", appid);
        close(client);
        continue;                    /* ← 独立返回，不依赖后续分支 */
    }
    if (strncmp(req, "POST /install ", 14) == 0) {
        char path[512] = {0};
        json_get_string(js, "path", path, sizeof(path));
        handle_intercept(client, req, len, "install", path);
        close(client);
        continue;
    }
#endif

#if PM_ENABLE_APPID
    if (strncmp(req, "POST /start ", 12) == 0 ||
        strncmp(req, "POST /startService ", 19) == 0) {
        char appid[128] = {0};
        json_get_string(js, "appID", appid, sizeof(appid));
        if (*appid) push_appid_to_kernel(appid);
        relay_to_real(client, req, len);
        close(client);
        continue;
    }
#endif

    /* 兜底：透明转发 */
    relay_to_real(client, req, len);
    close(client);
}
```

**核心思想**：每个宏块内部**完整闭合**（含 `continue`），不跨宏拼接 `else`。

### 5.4 pm-guard 体积实测

| 配置 | 体积（字节） | 相对纯代理 |
|---|---|---|
| 全关（纯转发代理） | 778,920 | — |
| intercept + appid | 783,984 | +5,064 |
| intercept + amr | 786,752 | +7,832 |
| 全开（intercept+appid+amr） | 787,792 | +8,872 |

**注意**：pm-guard 是静态链接的 ELF，784KB 起步。模块化只能省 1.1%，主要原因是 glibc 静态链接的体积远大于业务代码。

**所以 pm-guard 的模块化价值不在体积，在于**：

- 减少攻击面（不用的代码不进去）
- 便于定位问题（只编需要的部分，日志更干净）
- 依赖清晰（`#error` 强制检查）

---

## 6. 内核模块体积实测

### 6.1 各组合

| 配置 | 体积（字节） | 相对 core |
|---|---|---|
| **core only**（零 hook） | 21,016 | — |
| core + appid | 22,096 | +1,080 |
| core + exec | 24,568 | +3,552 |
| core + net | 25,392 | +4,376 |
| core + file | 27,472 | +6,456 |
| core + file + net | 31,472* | +10,456 |
| **全开**（file exec net appid） | 36,480 | +15,464 |

*注：`file + net` 是早期测量值，代码后续有小改动，仅供参考。

### 6.2 增量分析

| 模块 | 增量 | 占比 | 说明 |
|---|---|---|---|
| appid | +1,080 | 7% | 只有判定逻辑，无 hook |
| exec | +3,552 | 23% | 1 个 hook + 白名单 + 路径拷贝 |
| net | +4,376 | 28% | 1 个 hook + CIDR 解析 + 地址匹配 |
| file | +6,456 | 42% | 6 个 hook + 路径提取 |

**file 最大是合理的**：6 个 hook，每个都要提取路径、查策略、记日志。

### 6.3 省 43% 的意义

`21,016 / 36,480 = 57.6%`，即 **core-only 比全开省 42.4%**。

对于内核模块，36KB 不算大。这个优化的实际价值不在省内存，而在：

- **风险隔离**：只编需要的 hook，未编的 hook 不会有 bug
- **启动速度**：hook 安装需要 patch 代码段，少装几个快一点
- **可测试性**：能单独验证每个模块

---

## 7. 真机验证

### 7.1 加载日志会打印实际启用的模块

```bash
# core only
adb shell "insmod /userdisk/fs-audit-core.ko kln_addr=0xffffffc008192280"
adb shell "dmesg | grep loaded"
# [fs-audit] loaded: file=0 exec=0 net=0 appid=0

# 全开
adb shell "insmod /userdisk/fs-audit-all.ko kln_addr=0xffffffc008192280"
adb shell "dmesg | grep -E 'loaded|hooked'"
# [fs-audit] hooked vfs_write @0xffffffc0081e00a0 tramp=ffffffc0080a7000
# [fs-audit] hooked vfs_unlink @0xffffffc0081ecb3c tramp=ffffffc0080a9000
# ...
# [fs-audit] loaded: file=1 exec=1 net=1 appid=1
```

**这行日志是验证裁剪是否生效的最快方式**，建议保留。

### 7.2 procfs 只显示已编译的字段

```
# core only
$ cat /proc/fs_guard/appctx
appid=
pid=0
                    ← 没有 deny_exec / deny_net 字段

# 全开
$ cat /proc/fs_guard/appctx
appid=
pid=231
deny_cross_app=0
deny_exec=0
deny_net=0 net_rules=0
```

这是 `#ifdef` 在 `appctx_show` 里生效的结果。

### 7.3 功能验证（全开版）

```bash
# exec 白名单
/bin/busybox echo OK              # → OK
/usr/bin/head -1 /etc/hostname    # → Operation not permitted

# net 白名单
curl http://220.197.31.37         # → http=403（白名单内）
curl http://103.103.182.198       # → http=000（被拒）
```

---

## 8. 重构踩的 7 个坑（完整清单）

### 8.1 重复定义（编译错误）

**现象**：

```
error: redefinition of 'fsguard_file_check'
```

**原因**：`fsguard.h` 的 `#else` 提供 `static inline` 空实现，`.c` 的 `#else` 又定义一次。

**解法**：`.c` 的 `#else` 分支留空。

**教训**：头文件提供兜底时，`.c` 文件不能再提供同名实现。这是"单一定义原则"。

### 8.2 孤立 `else`（语法错误）

**现象**：

```
error: expected statement before 'else'
```

**原因**：跨宏拼接 `if` / `else if` / `else` 链，宏关闭时中间的 `if` 消失。

**解法**：每块独立闭合 + `continue`，不跨宏拼接。

**教训**：宏裁剪的代码块必须是**语法完整**的，不能是"半截 if"。

### 8.3 `__maybe_unused`（编译错误）

**现象**：

```
error: '__fsguard_file_unused' defined but not used [-Werror=unused-variable]
```

**原因**：空模块的 dummy 变量被内核的 `-Werror=unused-variable` 判为错误。

**解法**：

```c
static int __fsguard_file_unused __maybe_unused;
```

**教训**：内核用 `-Werror`，任何"看起来没用"的东西都要显式标注。

### 8.4 `$(shell)` 多行脚本被破坏（Makefile 错误）

**现象**：Make 报 `for` 循环语法错误，或者 `DEFS=` 为空。

**原因**：`$(shell ...)` 里的反斜杠续行在展开时被破坏。

**解法**：改用 `ifneq ($(filter xxx,$(MODULES)),)` 这种纯 Make 语法。

**教训**：Makefile 里尽量别用复杂的 shell，跨平台（尤其是 Windows MSYS）行为不一致。

### 8.5 `MODULES` 变化不触发重编（逻辑错误）

**现象**：改了 `MODULES`，编出来的 `.ko` 大小没变，功能没生效。

**原因**：Make 只看文件时间戳，不感知编译宏变化。

**解法**：`touch src/*.c src/*.h` 或 `make clean`。

**教训**：编译宏是"隐式依赖"，Make 不知道。

### 8.6 `strsep` 后 `kfree` 内部指针（堆破坏，最严重）

**这不是模块化引入的，是拆分时审查代码发现的。**

```c
/* 错误 */
char *buf = kmalloc(n + 1, GFP_KERNEL);
char *line = strsep(&buf, "\n");     /* buf 被推进 */
while (line) { ...; line = strsep(&buf, "\n"); }
kfree(buf);                           /* 释放内部指针！ */
```

**现象**：

- 不会立刻崩
- 之后某次内存分配时随机崩溃
- 崩溃点看起来和模块无关
- `policy_load_from_file()` 在 `insmod` 时执行 → **每次加载都在破坏堆**

**解法**：

```c
char *raw = kmalloc(n + 1, GFP_KERNEL);
char *buf = raw;                      /* 保留原始指针 */
...
kfree(raw);
```

**教训**：任何修改指针的遍历函数（`strsep` / `strtok_r` / `p++`），都要保留原始指针。

**这个 bug 导致我在调试时误判过一次"设备 panic"**——实际上是 adb 断连，但堆破坏确实会造成随机崩溃，两者容易混淆。

### 8.7 白名单解析漏等号（静默失败）

**现象**：配了 `allow_exec=/bin/busybox`，但 `/bin/busybox` 仍被拒绝。

**原因**：

```c
/* "allow_exec" 长度 10，line + 10 指向 '=' */
const char *p = line + 10;
/* p 指向 "=/bin/busybox"，白名单条目变成 "=/bin/busybox" */
```

**解法**：

```c
const char *p = line + 10;
while (*p == ' ' || *p == '\t') p++;
if (*p == '=') p++;              /* 跳过等号 */
while (*p == ' ' || *p == '\t') p++;
```

**教训**：解析 `key=value` 时，别假设 `key` 后面直接是 `value`。要处理空格和等号。

### 8.8 补充：procfs 写入缺分支（静默失败）

**现象**：写 `allow_exec=/bin/sh` 到 `/proc/fs_guard/appctx`，返回成功（写了 N 字节），但白名单没变。

**原因**：`appctx_write` 里只有 `deny_exec=` 分支，没有 `allow_exec=` 分支。写入落到所有 `else if` 之外，静默返回 `len`。

**解法**：补分支 + 加确认日志。

```c
} else if (!strncmp(buf, "allow_exec=", 11)) {
    char *p = buf + 11;
    /* 去换行 */
    size_t l = strlen(p);
    while (l && (p[l-1] == '\n' || p[l-1] == '\r')) p[--l] = 0;
    if (*p && exec_allow_count < 32) {
        strncpy(exec_allow[exec_allow_count], p, 127);
        exec_allow[exec_allow_count][127] = 0;
        exec_allow_count++;
        pr_info("[fs-audit] allow_exec += %s (total %d)\n", p, exec_allow_count);
    }
}
```

**教训**：procfs 的 `write` 返回 `len` 只表示"写进去了"，**不表示"被处理了"**。每个配置项都要有确认日志。

---

## 9. 构建脚本集成

### 9.1 build.sh 的参数

```bash
# 全开（默认）
bash build.sh

# 只要文件和网络
bash build.sh --modules "file net"

# 只 core（零 hook）
bash build.sh --modules ""

# pm-guard 只要 amr
bash build.sh --pm-modules "amr"

# 组合
bash build.sh --modules "net" --pm-modules "none"
```

### 9.2 一个容易忽略的 shell 坑

```bash
# 错误写法
FS_MODULES="${FS_MODULES:-file exec net appid}"
```

这行有两个问题：

1. 如果环境变量 `FS_MODULES` 已设置，会覆盖默认值——这可能是期望的
2. **但 `--modules ""` 传入空串时，`${VAR:-默认}` 会把空串当成"未设置"，替换成默认值**——用户想编 core-only，结果编了全开

**正确写法**：用独立的标志位区分"未指定"和"显式空串"。

```bash
FS_MODULES_SET=0
[ -n "${FS_MODULES+x}" ] && FS_MODULES_SET=1

while [ $# -gt 0 ]; do
    case "$1" in
        --modules)      FS_MODULES="$2"; FS_MODULES_SET=1; shift ;;
        --modules=*)    FS_MODULES="${1#*=}"; FS_MODULES_SET=1 ;;
    esac
    shift
done

# 只有未显式指定时才用默认值
[ "$FS_MODULES_SET" -eq 0 ] && FS_MODULES="file exec net appid"
```

**这是我在实现 `--modules ""` 时踩的坑**，测试时发现"想编 core-only 却编了全开"。

### 9.3 校验 vermagic

```bash
for ko in dist/*.ko; do
    v=$(strings "$ko" | grep -m1 'vermagic=')
    case "$v" in
        *"5.10.160 SMP mod_unload aarch64"*) ;;
        *) echo "[!] vermagic mismatch: $ko" >&2; exit 1 ;;
    esac
done
```

**必须做**。vermagic 不匹配的模块 insmod 会报 `Invalid module format`，而且错误信息不明显（只说 format 不对，不说是哪个字段）。

---

## 10. 设计原则总结

1. **core 恒定，其他可选**。有些东西不能裁（hook 框架、策略引擎），别硬拆。
2. **头文件提供 `static inline` 兜底**，让 core 可以无条件调用。
3. **`.c` 的 `#else` 分支留空**，不能重复定义。
4. **每块宏代码必须语法完整**，用 `continue` 而不是跨宏拼 `else`。
5. **dummy 变量要 `__maybe_unused`**。
6. **Makefile 用 `$(filter)` 不用 `$(findstring)`**（避免子串误判）。
7. **`MODULES` 用空格分隔**，不用逗号。
8. **改 MODULES 必须 `touch` 或 `clean`**。
9. **加载日志要打印实际启用的模块**（`loaded: file=1 exec=1 ...`），这是最快的验证方式。
10. **体积优化的价值在风险隔离，不在省内存**。别为了省几 KB 把架构搞复杂。
11. **拆分会暴露老 bug**。原文里藏着的问题，拆开后才看得清（本次发现 3 个）。

---

## 11. 和另外几篇的关系

| 文档 | 讲什么 |
|---|---|
| 本文 | **工程层**：怎么拆分、怎么编译、踩了哪些坑 |
| [`../rk3562-kernel/kernel-module-inline-hook.md`](../rk3562-kernel/kernel-module-inline-hook.md) | **实现层**：hook 本身怎么写 |
| [`../permission-interception-architecture.md`](../permission-interception-architecture.md) | **架构层**：三层怎么分工 |
| `permission-model-delegation.md` | **策略层**：云控和用户配置 |
