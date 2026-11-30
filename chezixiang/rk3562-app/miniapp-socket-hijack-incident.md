# Y02 / Falcon debug socket 抢占事故：桌面、设置、下拉菜单全部打不开

> - 适用设备：有道词典笔 **Y02**（Rockchip **RK3562**，`rockchip,rk3562-y02-v10`）
> - 文档版本：v1.0（2026-11-30）　基线：Falcon 4.9.9 / 内核 5.10.160 / glibc 2.36（Buildroot）
> - 现象关键词：**桌面打不开 / 设置打不开 / 下拉菜单没反应 / 但 `miniapp_cli start` 还能拉起 app**
> - 验证级别：**真机复现 + 真机恢复 + 二进制反汇编取证**（三项都做过）
> - 口径：不含私有网关、账号、设备序列号。反汇编地址基于 Falcon 4.9.9 的 `libfalcon.so`，换固件请重新核对。
> - **本文推翻了 [`permission-interception-architecture.md`](../rk3562-permission/permission-interception-architecture.md) §3.3 的「rename 偷梁换柱」方案**，原因见 §3、§5。

---

## 0. 结论速览（先看这页）

1. **`/var/run/miniapp-dbg.socket` 不是"框架随手建的临时文件"，它是 UI 的命脉。** 桌面、设置、下拉菜单**都不是独立进程**，而是 miniapp 进程里的 JS 页面，全部通过这条 Unix socket 与宿主通信。这条 socket 一断，UI 立刻全挂。
2. **框架对这条路径的处理是 `stat → 存在则 remove → bind → listen`，`remove` 无条件。** 路径写死在 `libfalcon.so` 里（`0x910928`），**没有任何环境变量或配置项能改**。所以任何"先把路径占住、再转发"的拦截方案都会被框架清掉。
3. **比"被清掉"更糟的是"反手把对方的 socket 搬走"。** 框架启动时会删掉占位的 socket 并自己 bind；如果拦截方此时再做"接管"，很可能把 **miniapp 正在用的那个活 socket** 改名搬走——miniapp 因此失去文件系统上的名字，**谁都连不上**，UI 全挂。
4. **典型误判：`miniapp_cli start` 还能用，就以为系统没坏。** 它走的是另一条路径，不经过这条 socket。所以"能 launch app"完全不能证明这条 socket 是好的。
5. **恢复不需要重启整机**：停掉占位方 → 删残留 → 重启 miniapp（约 10 秒它会重建 socket）。见 §6。**这修正了"删掉 socket 只能重启设备"的旧结论。**
6. **设计层面的教训**：诊断/代理类组件**必须有兜底降级**。一个私有组件不该有能力让系统 UI 用不了。

---

## 1. 现象

| 观察 | 说明 |
|---|---|
| 桌面图标点了没反应 | 桌面是 miniapp 内的 JS 页面，不是独立进程 |
| 设置打不开 | 同上 |
| 下拉菜单（通知/快捷面板）打不开 | 同上 |
| **`miniapp_cli start <appid> index` 仍能拉起 app** | **误导性极强**——它不走这条 socket |
| `pidof miniapp` 有值，进程活着 | miniapp 没崩 |
| `adbd` 存活、`uptime` 很长 | 系统层面从未重启 |
| app 日志正常（有 "boot animation end"） | 框架自认为启动成功 |

**关键矛盾**：进程活着、日志正常、CLI 能用，但 UI 全部打不开。
这个组合指向的不是"崩溃"，而是**"框架的内部 RPC 通道断了"**。

---

## 2. 定位过程

### 2.1 先确认谁在这个路径上

```bash
# 文件系统上这个 socket 文件的 inode
stat -c '%i %n' /var/run/miniapp-dbg.socket

# 系统里所有绑定这个名字的 socket（注意：可能有多条，同名不同 inode）
grep miniapp-dbg /proc/net/unix

# 逐个 inode 找持有进程
for ino in $(grep miniapp-dbg /proc/net/unix | awk '{print $7}'); do
    for p in $(ls /proc | grep -E '^[0-9]+$'); do
        ls -l /proc/$p/fd 2>/dev/null | grep -q "socket:\[$ino\]" && \
            echo "inode $ino -> pid=$p $(cat /proc/$p/comm)"
    done
done
```

**踩坑提醒**：`/proc/net/unix` 里可能出现**两条同名记录、不同 inode**。
`tail -1` 取到的未必是文件系统上那个文件真实指向的。**必须用 `stat` 对 inode**，不能靠"最后一条"。

本次事故现场就是这样：

```
文件系统 /var/run/miniapp-dbg.socket  → inode 29
/proc/net/unix 里两条：
  inode 10278 → 持有者 pm-guard      ← 某个想拦截的进程
  inode 10468 → 持有者 miniapp       ← 真正在用的
```

路径指向的是拦截进程的 socket，而 miniapp 的 socket（10468）**已经没有任何路径可达**。
这就是 UI 全挂的直接形态。

> `pm-guard` 是本文引用的项目里那个用户态组件的名字，换成任何"想劫持这条 socket 的进程"结论相同。

### 2.2 再确认这条 socket 到底谁建的

```bash
# 哪些二进制里出现这个路径
for f in /usr/bin/miniapp /usr/bin/miniapp_cli /usr/lib/libfalcon.so; do
    echo "$f : $(strings $f 2>/dev/null | grep -c 'miniapp-dbg')"
done
```

结果：`libfalcon.so` 命中 1 次，`miniapp_cli` 命中 1 次，`miniapp` 本体 0 次。
→ **建 socket 的是 `libfalcon.so`**（miniapp 加载的框架库），`miniapp_cli` 只是客户端。

---

## 3. 反汇编取证：框架到底怎么处理这个路径

设备上没有 `objdump`/`readelf`，把 SO 拉到 PC 上分析：

```bash
adb pull /usr/lib/libfalcon.so .
aarch64-linux-gnu-nm -C libfalcon.so | grep -i 'SimpleHttpServer'
```

关键函数是 `SimpleHttpServer::startServer(const char *)`。取字符串与引用点：

```python
# 找路径字符串的文件偏移
data = open('libfalcon.so','rb').read()
print(hex(data.find(b'/var/run/miniapp-dbg.socket')))   # -> 0x910928
```

只有**一处**。再找引用它的代码（`adrp` + `add` 组合），落到 `0x81a8xx` 一带：

```bash
aarch64-linux-gnu-objdump -d --start-address=0x81a830 --stop-address=0x81a890 libfalcon.so
```

```
81a830:  bl  stat64@plt          ; ① 检查路径是否存在
81a834:  cbz w0, 81a8c0          ;    不存在 → 跳到 bind
81a8c0:  ...  YLog_print("socket exists %d, %s")
81a8d8:  bl  remove@plt          ; ② 存在 → 无条件删除
81a850:  add x21, x21, #0x928    ;    指向 "/var/run/miniapp-dbg.socket"
81a870:  bl  bind@plt            ; ③ bind
81a874:  cbnz w0, 81a908         ;    失败 → 打日志后返回，不重试
81a884:  bl  listen@plt          ; ④ listen(backlog=1000000)
```

**四个决定性事实**：

| # | 事实 | 含义 |
|---|---|---|
| 1 | 路径是硬编码常量 `0x910928` | 全 SO 仅一处，搜 `getenv` / 框架自己的 `JQuickFalconEnv` 均无相关 key，**不可配置** |
| 2 | `remove` 是无条件的 | 只判 `stat` 是否成功，不检查"是不是别人在用" |
| 3 | `bind` 失败不重试 | 直接 `YLog_print("bind failed %d")` 返回 |
| 4 | 失败即整体不可用 | 所以"让框架 bind 失败"不是可行方案 |

**由此得出：用"占住这条路径"来做拦截，在这个框架上从根上不可行。**
不是"偶尔会被抢"，而是**每次 miniapp 启动都会无条件清掉**。

---

## 4. 事故完整链条

```
① 某个想拦截的进程先启动，把 miniapp 的 socket 改名成 .real，
   自己在原路径 bind 占位

② miniapp 启动 → SimpleHttpServer::startServer()
     stat(路径) 存在 → remove(路径) → bind(路径)
   → 占位被清掉，miniapp 拿到路径（此时代理已失效，但 UI 看起来完全正常）

③ 拦截进程发现路径不在自己手上，做"自愈"：把路径上的文件改名成 .real
   → 但路径上此刻是 miniapp 的活 socket
   → 改名 = miniapp 失去文件系统上的名字

④ miniapp 的 socket 变成孤儿（inode 还在，但没有路径指向它）
   → 所有通过路径连接的 UI 请求全部失败
   → 桌面 / 设置 / 下拉菜单全挂
```

**第 ③ 步是最致命的一步**：它把"我自己失效"升级成了"把系统搞坏"。

---

## 5. 为什么会走到这一步（设计层面的三个错误）

| # | 错误 | 后果 |
|---|---|---|
| 1 | 假设"改名占位"能稳定拦截 | 框架无条件 `remove`，拦截必然失效 |
| 2 | 接管时搬走了对方正在用的 socket | 对方失去路径，系统 UI 全挂 |
| 3 | 转发失败直接返回错误，没有兜底 | 私有组件故障拖死系统功能 |

**第 3 点最不该发生**：那条 socket 是 UI 的唯一通道，一个代理/诊断组件不该有能力把它变成单点故障。
拦截失败的正确表现是"这次没拦住"，而不是"系统用不了"。

**根本原因**：在"以为框架会配合"的前提下设计，而没有先读框架的真实行为。
正确顺序应该是：**先反汇编确认框架怎么做，再设计拦截方式**。

---

## 6. 恢复步骤（真机验证，不需要重启整机）

```bash
# 1) 先禁用自启，否则杀掉后又被拉起（路径按实际自启脚本调整）
sed -i 's|^\( *\)nohup /userdisk/pm/bin/pm-guard|#DISABLED: nohup /userdisk/pm/bin/pm-guard|' \
    /userdata/rockchip-test/auto_reboot.sh

# 2) 杀掉占位进程
pkill -9 -f 'pm/bin/pm-guard'

# 3) 删掉抢占残留（两个都要删）
rm -f /var/run/miniapp-dbg.socket /var/run/miniapp-dbg.socket.real

# 4) 重启 miniapp，它会重建 socket（约 10 秒）
kill -9 $(pidof miniapp)

# 5) 验证
ls -la /var/run/miniapp-dbg.socket
miniapp_cli memoryUsage        # 有输出即恢复
```

**三个要点**：

- **必须删残留再重启**。残留同名文件会让"谁持有路径"难以判断。
- **不需要重启整机**。`uptime` 不会归零，用户数据不受影响。
- 恢复后记得把自启脚本里的 `#DISABLED:` 去掉。

实测：

```
=== BEFORE ===
ino=46 mtime=2026-11-30 14:17:44
cli: OK
=== 重启 miniapp 后 ===
socket 重建，cli 恢复 OK
```

---

## 7. 如何避免重犯

### 7.1 如果你要做"经过这条 socket"的事

**不要**创建/改名/删除 `/var/run/miniapp-dbg.socket`。它是框架的，框架会无条件拿回去。

想观察就只读：

```bash
# 只读观察，不改任何东西
stat -c '%i %o' /var/run/miniapp-dbg.socket
grep miniapp-dbg /proc/net/unix
```

要拿 appid 之类的信息，应该从**别的途径**取（内核侧观察、框架对外接口），而不是劫持这条 UI 通道。

### 7.2 通用原则

| 原则 | 说明 |
|---|---|
| **先读二进制，再设计** | 框架行为不猜。`strings` + `objdump` 半小时能省一天 |
| **抢占式方案先问"对方会不会覆盖我"** | 会，就别做 |
| **私有组件失败必须降级** | 不能连带系统功能。写代理/拦截器时，兜底是必须项 |
| **验证要能证明"没拦"和"拦"两种状态** | 只测"能拦"会漏掉"其实没在拦" |
| **别信"CLI 能用"** | 它可能走的是另一条路径，和你要验证的东西无关 |

### 7.3 这类故障的通用识别信号

> 进程活着 + 日志正常 + 某个 CLI 能用，但 **UI 全部打不开** → 优先怀疑 socket / IPC 通道，而不是崩溃。

排查入口：

```bash
ls -la /var/run/*.sock*                         # 有哪些 socket，时间戳是否陈旧
grep -E 'sock|socket' /proc/net/unix | head -30
ls -l /proc/$(pidof miniapp)/fd | grep socket   # miniapp 自己持有哪些
```

**时间戳是关键线索**：如果 socket 文件时间戳早于当前进程启动时间，基本可以确定是陈旧残留或抢占错位。

---

## 8. 附：本次用到的取证命令汇总

```bash
# --- 定位 socket 归属 ---
stat -c '%i %n' /var/run/miniapp-dbg.socket
grep miniapp-dbg /proc/net/unix
for ino in $(grep miniapp-dbg /proc/net/unix | awk '{print $7}'); do
    for p in $(ls /proc | grep -E '^[0-9]+$'); do
        ls -l /proc/$p/fd 2>/dev/null | grep -q "socket:\[$ino\]" && \
            echo "inode $ino -> $p $(cat /proc/$p/comm)"
    done
done

# --- 确认谁创建（设备无 objdump，拉到 PC） ---
adb pull /usr/lib/libfalcon.so .
strings libfalcon.so | grep -B2 -A2 miniapp-dbg
aarch64-linux-gnu-nm -C libfalcon.so | grep SimpleHttpServer
aarch64-linux-gnu-objdump -d --start-address=0x81a830 --stop-address=0x81a890 libfalcon.so

# --- 找字符串文件偏移 ---
python3 -c "d=open('libfalcon.so','rb').read(); print(hex(d.find(b'/var/run/miniapp-dbg.socket')))"

# --- 验证 UI 通道是否正常 ---
miniapp_cli memoryUsage
```

> 反汇编地址（`0x81a830`、`0x910928`）对应 Falcon 4.9.9 的 `libfalcon.so`。
> 换固件后地址会变，但**"stat → remove → bind → listen" 这个流程本身**可以作为核对依据。
