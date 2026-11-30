# 词典笔权限拦截架构：在"全 root + 单进程"的设备上做强制管控

> - 适用设备：有道词典笔 **RK3562 / Y02**（`rockchip,rk3562-y02-v10`），内核 Linux 5.10.160 aarch64 SMP，glibc 2.36（Buildroot），Falcon 4.9.9
> - 文档版本：v1.0（2026-11-30）
> - 用途：在一台**所有进程都是 root**、**所有小程序共用一个宿主进程**、**系统分区只读**的设备上，建立一套真正有强制力的权限层。
> - 口径：结论全部来自真机实测。设计取舍会说明「为什么不选另一条路」。已知限制列在文末，不美化。
> - 配套：内核 hook 的技术细节见 [`rk3562-kernel/kernel-module-inline-hook.md`](../rk3562-kernel/kernel-module-inline-hook.md)；双层权限模型见 `permission-model-delegation.md`；模块化构建见 `modular-build.md`。

---

## 0. 结论速览（先看这页）

1. **Android 那套权限模型在这台设备上完全不适用**。不是 Android（无 `getprop`、无 Binder、无 `init.rc`），**所有进程 uid=0**，`ps -ef` 里 USER 列全是 root。没有 uid 隔离，就没有进程级权限边界。

2. **所有小程序共用一个 `/usr/bin/miniapp` 进程**（单进程、55 个线程、无子进程）。这意味着 app 的 native `.so` 和宿主同进程，无法靠进程隔离区分 app。

3. **强制力只能放在内核层**。用户态的 `pm-guard` 只是"策略提交者"，真正判定必须在 `.ko` 里——因为 PM 应用本身也不可信（它可能被集成进别的小程序）。

4. **架构是三层**：内核 hook 层（强制判定）+ 用户态代理层（协议拦截 + app 身份追踪）+ 策略层（procfs 热更新）。三层职责不能混。

5. **app 身份靠 socket 追踪**：所有 app 共用一个进程，但有独立的 appid。`/start` 请求里带 `appID`，在 socket 代理层截获并推送内核。这是整个方案的关键技巧。

6. **8 个 hook 覆盖文件、执行、网络三个面**：6 个文件操作 hook + `execve` + `connect`。全部真机验证。

7. **诚实的能力边界**：内核无法区分「PM 应用的 root」和「攻击者的 root」。这套系统防的是**普通小程序越权**，不是**已 root 的攻击者主动对抗**。

---

## 1. 为什么不能用常规方案

先把"想当然"的方案排除掉，能省很多时间。

### 1.1 设备基线（实测）

```bash
adb shell "id"
# uid=0(root) gid=0(root) groups=0(root)

adb shell "ps -ef | awk '{print \$1}' | sort -u"
# root          ← 所有进程只有 root 一个用户

adb shell "ps -ef | grep '[/]usr/bin/miniapp'"
# root  231  1  ... /usr/bin/miniapp     ← 单进程，所有 app 共用

adb shell "cat /proc/231/status | grep -E 'Threads|CapEff'"
# Threads: 55
# CapEff: 0000003fffffffff              ← 全部 capability
```

| 事实 | 直接后果 |
|---|---|
| 不是 Android | 无 `getprop` / Binder / `init.rc` / SELinux 策略框架 |
| 所有进程 uid=0 | 无法用 uid 区分"系统进程"和"应用进程" |
| 小程序单进程 | 无法用进程隔离区分不同 app |
| 无 seccomp（`CONFIG_SECCOMP` not set） | native 代码可任意 syscall |
| `/etc` 是 erofs 只读 | 改不了 `/etc/ld.so.preload`，全局 `LD_PRELOAD` 死路 |
| 无 overlayfs | 不能用 overlay 做"假可写" |

### 1.2 逐一排除的候选方案

| 方案 | 为什么不行 | 实测证据 |
|---|---|---|
| **uid 隔离** | 所有进程都是 root，改不了 | `ps -ef` 全 root |
| **SELinux/AppArmor** | 内核没编 LSM | `security_file_permission` 不在 kallsyms |
| **seccomp** | `CONFIG_SECCOMP` not set | 官方 defconfig 确认 |
| **独立进程沙箱** | 小程序运行时是单一 ELF，改不了加载器 | 无源码 |
| **全局 LD_PRELOAD** | `/etc` 只读，`ld.so.preload` 不存在 | bind mount 到不存在目标 `rc=32` |
| **fanotify** | 内核未编译 | `fanotify_init` 三档 flag 全 `ENOSYS` |
| **ftrace / kprobe / LSM** | 内核未编译 | 符号全缺 |
| **修改 `sys_call_table`** | 符号不在 kallsyms | — |
| **JS API 网关** | 只能拦 JS 层，native `.so` 直接 syscall 绕过 | 见 §1.3 |

### 1.3 为什么 JS 层拦截不够（重要判断）

理论上可以在 `registerJSApi` 这个统一注册入口做权限网关（模拟器 `appx.exe` 里能看到 `ariver::iot::JSApiExtension::registerJSApi`）。这条路**看起来很优雅**，但有个致命缺陷：

**小程序可以带 native `.so`，直接调 syscall，完全绕过 JS 层。**

设备上 `CapEff` 全开、无 seccomp，意味着 native 代码：

```c
// 完全合法的 syscall，JS 网关根本看不到
int fd = open("/userdisk/other-app/data.db", O_RDWR);
```

所以 JS 网关只能防"不懂技术的开发者误用 API"，防不住"有意的越权"。**要做真权限，必须下到内核。**

### 1.4 结论：只能 inline hook

设备内核缺 ftrace/LSM/kprobe/seccomp，但 `aarch64_insn_patch_text` + `vmalloc` + `set_memory_x` 可用。这条路的技术细节见配套的内核文档，本文只讲**架构层面怎么用**。

---

## 2. 总体架构

### 2.1 三层结构

```
┌──────────────────────────────────────────────────────────────┐
│  策略层（配置）                                                │
│  /proc/fs_guard/policy    ← 策略文本（热更新，不重载模块）      │
│  /proc/fs_guard/appctx    ← 当前 app 上下文（appid / pid / 开关）│
└──────────────────────┬───────────────────────────────────────┘
                       │ 读
┌──────────────────────▼───────────────────────────────────────┐
│  内核强制层  fs-audit.ko                                        │
│  8 个 inline hook：6 文件 + execve + connect                   │
│  判定逻辑：最长前缀匹配 + 跨 app 硬兜底 + PID 判定              │
│  职责：**唯一有强制力的地方**                                   │
└──────────────────────▲───────────────────────────────────────┘
                       │ 推 appid / pid
┌──────────────────────┴───────────────────────────────────────┐
│  用户态代理层  pm-guard（静态 ELF）                              │
│  拦截 /install /uninstall /start /startService                 │
│  追踪 appid（关键！），推送内核                                  │
│  职责：协议解析、身份追踪、决策收集                              │
│  **不负责强制判定** —— 它可能被绕过                             │
└──────────────────────▲───────────────────────────────────────┘
                       │ AF_UNIX
              /var/run/miniapp-dbg.socket
                       │
                  miniapp_cli / 小程序宿主
```

### 2.2 为什么这样分层

**关键设计原则：强制判定必须在不可绕过的层。**

- `pm-guard` 是 ELF，root 可以直接 kill 掉它 → **它不能是唯一的防线**
- `fs-audit.ko` 在内核态，用户态无法绕过（除非 patch 内核）→ **判定放这里**
- 但内核不知道"当前是哪个 app"（单进程）→ **需要 pm-guard 提供身份**

所以两层是**互补**关系，不是主备关系：

| 层 | 能做什么 | 不能做什么 |
|---|---|---|
| pm-guard | 解析 HTTP 协议、追踪 appid、收集用户决策、拦截 install/uninstall | 阻止 native 代码的 syscall |
| fs-audit.ko | 阻止任何 syscall 层面的越权 | 知道当前是哪个 app（需要 pm-guard 喂） |

**这个分工的脆弱点**：如果 pm-guard 被杀，`appid` 就不再更新，内核会按"最后一个已知 appid"或者空 appid 处理。这是设计上的已知限制（见 §7）。

---

## 3. app 身份追踪：单进程下最难的题

### 3.1 问题

所有小程序共用 PID 231 这个进程。内核看到的所有 syscall 都来自 PID 231，无法从 `current->pid` 区分是哪个 app 在操作。

### 3.2 解法：在 socket 协议里找身份

`miniapp_cli` 通过 `AF_UNIX` socket 和宿主通信。抓包看到启动协议：

```
POST /start HTTP/1.1
Host:127.0.0.1
Content-Type:application/json

{"appID":"8000000000000001"}
```

```
POST /startService HTTP/1.1
...
{"appID":"8000000000000001","service":"..."}
```

**`appID` 就在协议里！** 所以在 socket 代理层截获这个字段，写入 procfs：

```c
/* pm-guard.c 简化逻辑 */
if (strncmp(req, "POST /start ", 12) == 0 ||
    strncmp(req, "POST /startService ", 19) == 0) {
    char appid[128] = {0};
    json_get_string(js, "appID", appid, sizeof(appid));
    if (*appid) {
        /* 落盘一份，便于排查 */
        FILE *f = fopen("/userdisk/pm/state/current-app", "w");
        fprintf(f, "%s\n", appid);
        fclose(f);

        /* 推给内核 —— 这是关键 */
        f = fopen("/proc/fs_guard/appctx", "w");
        fprintf(f, "appid=%s\n", appid);
        fclose(f);
    }
    relay_to_real(client, req, len);   /* 转发给真正的 socket */
}
```

内核侧：

```c
/* fsguard_core.c */
if (!strncmp(buf, "appid=", 6)) {
    write_lock(&fsguard_appctx_lock);
    strncpy(fsguard_current_appid, buf + 6, APPID_MAX - 1);
    /* 去尾部换行 */
    size_t l = strlen(fsguard_current_appid);
    while (l && (fsguard_current_appid[l-1] == '\n' ||
                 fsguard_current_appid[l-1] == '\r'))
        fsguard_current_appid[--l] = 0;
    write_unlock(&fsguard_appctx_lock);
}
```

### 3.3 socket 代理怎么做的

> ⚠️ **本节描述的方案已被证伪，不要照做。**
> 2026-11-30 反汇编 `libfalcon.so` 后确认，框架会**无条件删除并抢回**这条路径，
> 「rename 偷梁换柱」不可能稳定成立，强行接管还会导致整机 UI 失效。
> 完整证据与恢复步骤见
> [`../rk3562-app/miniapp-socket-hijack-incident.md`](../rk3562-app/miniapp-socket-hijack-incident.md)。

原来的设想是：不改 `miniapp` 二进制，用 `rename` 偷梁换柱：

```
1. 启动时把 /var/run/miniapp-dbg.socket → 改名为 .real
2. 在原路径建自己的 listening socket
3. 收到连接 → 读请求 → 判断是否需要拦截
4. 退出时把 .real 改回原名
```

**为什么行不通**：`SimpleHttpServer::startServer` 的流程是

```
stat(路径) → 存在 → remove(路径) → bind(路径) → listen
```

`remove` 是无条件的，路径硬编码在 `libfalcon.so`（`0x910928`）、无配置项，
`bind` 失败也不重试。所以：

- 我们占住路径 → miniapp 启动时删掉它并重新 bind → 代理静默失效
- 我们"自愈"再去接管 → 搬走的是 **miniapp 正在用的活 socket** → UI 全挂

**结论：这条路径归框架所有，不能用来做拦截。**
要拿 appid 应从内核侧观察，而不是劫持 UI 通道。

### 3.4 为什么不用 `/proc/<pid>/cmdline` 之类

试过但不可行：

- 小程序不重新 fork 进程，`cmdline` 永远是 `/usr/bin/miniapp`
- 环境变量在 `start` 之后不再变化，且 `/proc/<pid>/environ` 需要权限（虽然 root 可读，但内容不更新）
- 没有 cgroup 可以按 app 分组

**socket 协议是唯一可靠的身份来源。** 这也是"单进程架构"下唯一能拿到 app 身份的地方。

---

## 4. 四个面的拦截设计

### 4.1 文件操作（6 个 hook）

文件修改远不止 `write()`。只 hook write 会漏掉大半。

| hook | 覆盖的操作 | 为什么必须 |
|---|---|---|
| `vfs_write` | write / writev / pwrite 等所有最终写入 | 主体 |
| `vfs_open` | 带 `FMODE_WRITE` 的打开 | 拦住"以写模式打开但不写"（如 `truncate`、`/dev/null`） |
| `vfs_unlink` | 删除文件 | 删数据也是破坏 |
| `vfs_rename` | 重命名（源 + 目标） | 可以绕过"写"改文件 |
| `vfs_truncate` | 按路径截断 | `truncate -s 0` 清空文件 |
| `do_sys_ftruncate` | ftruncate 系统调用 | 同上，走 fd 的路径 |

**没覆盖的（已知缺口）**：

- `mmap` 可写映射（写内存后由内核回写，不经过 `vfs_write`）
- `ioctl` 引发的设备侧修改
- `mkdir` / `rmdir` / `link` / `symlink`

推断：`mmap` 是真实的绕过路径。没做的原因是复杂度（要 hook `mmap` 且在缺页异常时判定），不是不可能。

### 4.2 策略语义：最长前缀优先

这是**踩过坑才定下来的**。最初设计是"allow 优先"，结果：

```
allow /userdisk
deny  /userdisk/protected
```

按"allow 优先"，`/userdisk/protected/x.txt` 会被 `allow /userdisk` 命中而放行——保护区完全失效。

**正确语义**：

```
匹配所有规则的 prefix，取最长的那条
同长度时，deny 优先于 allow
```

```c
static int policy_check(const char *path, const char *appid)
{
    int best_len = 0;
    int best_kind = RULE_ALLOW;   /* 默认放行 */

    for (i = 0; i < rule_count; i++) {
        size_t l = strlen(rules[i].prefix);
        if (strncmp(path, rules[i].prefix, l) != 0) continue;
        /* 带 @appid 的规则只对该 app 生效 */
        if (rules[i].appid[0] && strcmp(rules[i].appid, appid) != 0) continue;

        if ((int)l > best_len ||
            ((int)l == best_len && rules[i].kind == RULE_DENY)) {
            best_len = (int)l;
            best_kind = rules[i].kind;
        }
    }
    return best_kind == RULE_DENY ? -EPERM : 0;
}
```

**为什么是这个语义**：符合直觉。用户写 `allow /userdisk` + `deny /userdisk/secret` 时，期望的是"除了 secret 都能用"，而不是"secret 也能用"。

### 4.3 跨 app 数据隔离（硬兜底）

小程序的数据目录是 `/userdisk/appdata/<appid>/`。如果不隔离，A 可以读 B 的数据库、配置、缓存。

**实现思路**：不走策略规则（策略可以被 allow 覆盖），而是**独立的硬性检查，优先级最高**：

```c
/* 在 policy_check 之前调用，不可被 allow 绕过 */
static int check_cross_app(const char *path)
{
    if (!deny_cross_app) return 0;
    if (!*fsguard_current_appid) return 0;      /* 不知道当前 app，放行 */

    /* 路径形如 /userdisk/appdata/<appid>/... */
    const char *p = strstr(path, "/appdata/");
    if (!p) return 0;
    p += strlen("/appdata/");

    const char *slash = strchr(p, '/');
    size_t len = slash ? (size_t)(slash - p) : strlen(p);
    if (len == 0 || len >= APPID_MAX) return 0;

    if (strncmp(p, fsguard_current_appid, len) != 0)
        return -EPERM;                           /* 不是自己的目录 */

    return 0;
}
```

**关键设计**：`deny_cross_app` 是独立开关，**不能被 `allow /userdisk/appdata` 这类规则覆盖**。因为一旦可以被覆盖，隔离就形同虚设。

### 4.4 执行（execve hook）

**需求**：阻止小程序通过 `Shell.exec` 之类的能力调用系统命令（`rm -rf`、`insmod`、`reboot`……）。

**难点**：所有进程都是 root，如果按"所有进程"拦，会把 `adb shell` 也拦掉——**设备当场失去可操作性**（我踩过，只能重启）。

**解法：按 PID 及其父子关系判定，不按 uid/appid**。

```c
static int should_intercept(void)
{
    int pid = current->pid;

    /* 目标主进程 */
    if (pid == fsguard_miniapp_pid) return 1;

    /* 直接子进程（Shell.exec 通常 fork+exec，父进程就是 miniapp） */
    if (current->real_parent && current->real_parent->pid == fsguard_miniapp_pid)
        return 1;

    return 0;
}
```

**已知缺口**：只能覆盖"直接子进程"。如果小程序 `fork → fork → exec`（孙进程），就拦不到。要覆盖需要按进程树遍历，代价是每次 exec 都要走一遍祖先链，性能不可接受。**这是有意的取舍。**

### 4.5 网络（connect hook）

**需求**：阻止小程序访问未授权的 IP（数据外传、下载未审核包）。

```c
long hook_connect(const struct pt_regs *regs)
{
    int fd = (int)regs->regs[0];
    struct sockaddr __user *uservaddr = (void __user *)regs->regs[1];

    if (!should_intercept()) return orig_connect(regs);

    struct sockaddr sa;
    if (copy_from_user(&sa, uservaddr, sizeof(sa)))
        return orig_connect(regs);

    if (sa.sa_family == AF_INET) {
        struct sockaddr_in sin;
        if (copy_from_user(&sin, uservaddr, sizeof(sin)))
            return orig_connect(regs);

        __be32 ip = sin.sin_addr.s_addr;
        int port = ntohs(sin.sin_port);

        /* 本地回环必须放行，否则 socket 代理自己会被拦 */
        if ((ntohl(ip) >> 24) == 127) return orig_connect(regs);

        if (!net_allowed(ip, port)) {
            pr_info("[fs-audit] DENY NET pid=%d comm=%s ip=%pI4 port=%d\n",
                    current->pid, current->comm, &ip, port);
            return -EPERM;
        }
    }
    return orig_connect(regs);
}
```

**关键限制：拿不到域名。**

`connect()` 收到的已经是 DNS 解析后的 IP。`getaddrinfo` 在用户态 libc 里，每个进程独立，内核层无法统一 hook。

所以网络策略只能是 **IP/CIDR + 端口白名单**。要做域名白名单，必须在应用层代理（HTTP proxy）里做，不在内核能力范围内。

**为什么必须放行回环**：socket 代理本身走 `AF_UNIX`（不受影响），但如果有任何组件走 `127.0.0.1` TCP，就会被自己的策略拦掉，形成死锁。

---

## 5. 踩过的坑（架构层面）

### 5.1 不要动 `/var/run/miniapp-dbg.socket`（补充修正）

**这条路径属于框架，不属于我们。**

> **修正**：本节早先写"删掉之后唯一的恢复方式是重启设备"，这是**错的**。
> 实测重启 miniapp 进程（`kill -9 $(pidof miniapp)`）约 10 秒就会重建 socket，
> 不需要重启整机。详见
> [`../rk3562-app/miniapp-socket-hijack-incident.md`](../rk3562-app/miniapp-socket-hijack-incident.md) §6。

删掉这条 socket 的后果确实是 UI 全挂：

- `miniapp_cli` 所有命令失效（connect 拒绝）
- 桌面、设置、下拉菜单全部打不开（它们都是 miniapp 内的 JS 页面，走这条 socket）
- miniapp 进程本身还在，日志也正常 —— **所以很容易误判成"没坏"**

**但正确的做法不是"退出时恢复"，而是"从一开始就不要碰"。**

早先这里给过一段 `atexit` 里 `unlink(SOCK_PATH)` + `rename(.real → SOCK_PATH)` 的代码，
那段代码本身就是事故根源之一：

```c
/* 不要再这么写 */
static void restore_socket(void)
{
    unlink(SOCK_PATH);              /* 此刻它可能是 miniapp 的活 socket！ */
    rename(SOCK_REAL, SOCK_PATH);   /* 把可能已失效的旧文件换上去 */
}
```

问题在于：`unlink` 的对象未必是"我们自己的代理"。
如果中途 miniapp 重启过（框架 `remove` 后重新 `bind`），路径上就是它的活 socket，
这一 `unlink` 直接把它从文件系统上摘掉。

**正确做法是压根不创建、不改名、不删除这条路径**。要观察就只读：

```bash
stat -c '%i %o' /var/run/miniapp-dbg.socket
grep miniapp-dbg /proc/net/unix
```

### 5.2 stale socket 检测（仅在"你已经在用代理"的前提下的补救）

> 前提已不成立：不应该有 `.real`，因为不应该有代理（见 §3.3、§5.1）。
> 保留本节只因为**排障时可能遇到历史残留**，判断方法本身是通用的。

如果机器上还留着历史的 `.real` 文件（之前跑过代理版本），它可能是**上次遗留的**
（进程已死，socket 文件还在）。直接拿它当目标会得到一个连不上的 socket。判断方法：

```c
if (access(SOCK_REAL, F_OK) == 0) {
    int t = socket(AF_UNIX, SOCK_STREAM, 0);
    struct sockaddr_un a = { .sun_family = AF_UNIX };
    strcpy(a.sun_path, SOCK_REAL);
    if (connect(t, (void *)&a, sizeof(a)) < 0 && errno == ECONNREFUSED) {
        /* stale，删掉它，等 miniapp 建新的 */
        unlink(SOCK_REAL);
        logmsg("removed stale .real socket");
    }
    close(t);
}
```

**还要等**：如果 `SOCK_PATH` 还不存在，说明 miniapp 还没起来，要循环等待（带超时）。

### 5.3 决策超时必须默认拒绝

应用层决策机制（PM app 弹窗让用户选 allow/deny）有个安全陷阱：如果 PM app 挂了或者用户不响应，不能无限等。

```c
#define DECISION_TIMEOUT 30   /* 秒 */

/* 超时 → 默认拒绝 */
if (wait_for_decision(id, DECISION_TIMEOUT) != 0) {
    logmsg("decision timeout, default DENY");
    return deny("timeout");
}
```

**为什么默认拒绝而不是放行**：这是安全组件的通用原则（fail-closed）。放行会让"杀掉 PM app"变成一种绕过手段。

### 5.4 白名单为空时走兼容模式

install 时的 amr SHA256 白名单，如果**为空**（首次部署、还没配置），不能拒绝所有安装——那会把设备变成砖。

```c
/* 返回：1=允许, 0=拒绝, -1=白名单为空 */
static int check_trusted_amr(const char *amr_path)
{
    if (whitelist_count == 0) return -1;   /* 兼容模式 */
    ...
}

/* 调用处 */
int t = check_trusted_amr(path);
if (t == 0) {
    deny("untrusted amr");
} else if (t == 1) {
    allow();
} else {
    /* -1：白名单空，走普通 mode 判定 */
    need_decide = 1;
}
```

**这是安全性和可用性的权衡**：空白名单时严格拒绝会让新设备完全不可用；放行则留下"删掉白名单文件"的绕过路径。选后者，因为部署时白名单一定会配上。

### 5.5 `killall pm-guard` 会让代理失效但 socket 还在

如果 pm-guard 被 `kill -9`（不给清理机会），`.real` 还在、`SOCK_PATH` 是死 socket。下次启动 pm-guard 时会检测到并修复（见 5.2），但**期间所有 miniapp 命令都会失败**。

**缓解**：用 `SIGTERM` 而不是 `SIGKILL`，并在 signal handler 里恢复 socket。

---

## 6. 真机验证结果

### 6.1 文件拦截

```bash
# 策略：mode=enforce, allow /userdisk, deny /userdisk/protected
adb shell "echo x > /userdisk/protected/x.txt"
# /bin/sh: can't create /userdisk/protected/x.txt: Operation not permitted

adb shell "echo y > /userdisk/y.txt"
# ok

adb shell "dmesg | tail -1"
# [fs-audit] DENY OPEN_W pid=3529 comm=sh uid=0 path=/userdisk/protected/x.txt
```

### 6.2 跨 app 隔离

```bash
# 当前 appid=8000000000000001，尝试访问另一个 app 的目录
adb shell "echo x > /userdisk/appdata/8000000000000002/db"
# Operation not permitted
# dmesg: [fs-audit] DENY CROSS_APP pid=... app=8000000000000001 path=...
```

### 6.3 exec 拦截

```bash
# 设 miniapp_pid 为目标 shell 的 PID，deny_exec=1，白名单只有 /bin/busybox
/bin/busybox echo OK        # → OK（白名单放行）
/usr/bin/head -1 /etc/hostname
# Operation not permitted
# dmesg: [fs-audit] DENY EXEC pid=2580 comm=t3.sh path=/usr/bin/head

# adb shell 自己的进程不受影响
adb shell "ls /userdisk"     # → 正常输出
```

### 6.4 网络拦截

```bash
# deny_net=1, allow_net=220.197.31.37/32
curl http://220.197.31.37      # → http=403（连上了）
curl http://103.103.182.198    # → http=000（被拒）
# dmesg: [fs-audit] DENY NET pid=2643 comm=curl ip=103.103.182.198 port=80
```

### 6.5 install/uninstall 拦截

```bash
# protected 列表里的 app
adb shell "miniapp_cli uninstall 8000000000000009"
# {"reason":"blocked by PM Guard: protected","ret":-1}

# 非拦截命令透明转发
adb shell "miniapp_cli memoryUsage"
# 正常返回
```

---

## 7. 已知限制（诚实清单）

| # | 限制 | 影响 | 能否解决 |
|---|---|---|---|
| 1 | **app 身份靠 socket 追踪** | app 不通过 `/start` 启动（如系统预置自启）时，appid 不会更新 | 需在更多入口埋点，未知是否可行 |
| 2 | **exec 只看直接子进程** | `fork→fork→exec` 的孙进程拦不到 | 可做祖先链遍历，性能代价大 |
| 3 | **`mmap` 写未覆盖** | 通过 mmap 修改文件可绕过 `vfs_write` | 技术可行，复杂度高 |
| 4 | **拿不到域名** | 网络策略只能按 IP/CIDR | 需应用层代理 |
| 5 | **root 无法被内核区分** | 已 root 的攻击者可 patch 内核/模块 | 需 TEE/安全启动，设备不具备 |
| 6 | **pm-guard 可被 kill** | 身份追踪中断，内核按最后已知 appid 处理 | 可用 watchDog 重启，但仍可被反复 kill |
| 7 | **单进程架构的固有限制** | 无法真正隔离 app 的内存空间 | 需要改运行时，不可行 |

**这不是"完美的权限系统"，是"在设备约束下能做到的最强方案"。**

---

## 8. 设计原则总结

如果要在别的机型上复刻这套东西，这几条原则可以直接用：

1. **先摸清 uid 模型**。如果所有进程都是 root，别浪费时间设计基于 uid 的隔离。
2. **找 app 身份的唯一来源**。单进程架构下，协议里的字段（如 `appID`）往往比进程信息更可靠。
3. **强制力必须在不可绕过的层**。用户态进程可以被 kill，内核模块不行（相对而言）。
4. **策略语义要符合直觉**。最长前缀优先 > allow 无条件优先。
5. **硬性规则要和可配置规则分开**。跨 app 隔离不能被 `allow` 覆盖，否则等于没有。
6. **按 PID 判定，不按 uid**。全 root 环境下这是唯一可行的区分维度。
7. **默认拒绝（fail-closed）**。超时、异常、白名单缺失时，安全侧的默认值应该是拒绝。
8. **白名单为空要留后门**。否则新设备会变砖，可用性和安全性要平衡。
9. **不可逆操作要有清单**。删 socket、`modules_disabled`、kill 宿主进程——这些是"碰了就重启"的操作。
10. **诚实标注能力边界**。root 无法被防住，说清楚比吹嘘重要。

---

## 9. 和另外几篇的关系

| 文档 | 讲什么 |
|---|---|
| 本文 | **架构层**：为什么这么设计、三层怎么分工、四个面怎么拦 |
| [`rk3562-kernel/kernel-module-inline-hook.md`](../rk3562-kernel/kernel-module-inline-hook.md) | **实现层**：hook 怎么写、9 个坑、panic 调试 |
| `permission-model-delegation.md` | **策略层**：云控和用户配置怎么分工、委托边界怎么算 |
| `modular-build.md` | **工程层**：每个 hook 独立开关、怎么裁剪编译 |

**建议阅读顺序**：先看本文理解架构，再看内核文档学实现，最后看委托模型设计策略。
