# RK3562 / Y02 应用层开发笔记（Falcon 小程序实战）

> - 适用设备：有道词典笔 **Y02**（Rockchip **RK3562**，`rockchip,rk3562-y02-v10`）
> - 文档版本：v1.0（2026-11-28）　基线：Falcon 4.9.9 / 内核 5.10.160 / glibc 2.36（Buildroot）
> - 场景：在词典笔上从零移植一个中等规模小程序（OneBot 11 客户端，约 1.1 MB 单包 JS），全程 AI 辅助分析、写码、真机验证。
> - 口径：只写**真机验证过**或**有命令可复核**的结论，纯推断标「推断」。不含私有网关地址、账号、设备序列号。
> - 分工：设备指纹与能力探测见 [`device-capability-probing.md`](../device-capability-probing.md)，内核模块见 [`rk3562-kernel/`](../rk3562-kernel/)。**本文只讲跑在 Falcon 上的应用层**。

---

## 0. 结论速览（先看这页）

1. **这台机器不是 A6P 那一档**：RK3562 是 Cortex-A53 / aarch64 / **glibc 2.36**，不是 RV1106 的 ARMv7 + uClibc。A6P 的交叉编译产物拿来必然跑不起来。
2. **KV（`storage`）有 ~1 MB 隐形硬上限**：`preferences.json` 超了就**整个引擎软重启**，且**没有任何 JS 报错**。这是本项目最贵的一次误判——排查很久才确认是存储写爆，不是代码 bug。
3. **`fs.readFile` 遇 `\0` 截断**。二进制、或塞进字符串的 base64，读回来都是半截。必须走宿主 b64 通道。
4. **构建绝不能加 `-c`**：terser 会破坏 Vue 运行时绑定，产物真机白屏，但本地 preview 完全正常。
5. **`scroller` 子树有一整套反直觉限制**（第 4 节）。踩中任意一条，现象都是「点了没反应」——而本地 preview 看不出来。
6. **真机调试靠抓帧不靠日志**：日志是稀疏文件、会轮转清空；`capture` 必须每次给**新路径**否则返回旧帧。
7. **AI 最容易骗自己的地方是「测试全绿」**。本项目有过 21 套 Node 测试全绿、真机白屏的经历；也发生过真机好了、测试报红。根因多在 harness 而非产品（第 7 节）。

---

## 1. 环境基线

| 项 | 取值 | 备注 |
|---|---|---|
| 框架 | **Falcon 4.9.9** | 逻辑画布 936×280，`direction 270`（靠旋转实现横屏） |
| JS 引擎 | **QuickJS 2020-07-05** | `/usr/lib/libquickjs.so`（952 KB）+ `libJQuickBase.so` |
| 构建 CLI | `aiot-vue-cli@1.0.32` | `npx -y node@18 node_modules/aiot-vue-cli/src/cli.js` |
| 宿主 | `/usr/bin/miniapp` | `miniapp_cli` 是它的命令行包装 |
| libc | glibc **2.36** | `ld.so (Buildroot) stable release version 2.36` |
| 屏幕/触摸 | 936×280 / `sitronix_ts_spi` | `/etc/miniapp/resources/cfg.json` |
| 内存 | `MemTotal 1015568 kB ≈ 992 MiB` | `/proc/meminfo` |
| 全局库 | `/usr/lib/*.so*` 共 **615** 条 | 有 `libssl.so.1.1` / `libcrypto.so.1.1` / `libasound` / ffmpeg 系 |
| 分区 | `/` erofs **ro**（p9）；`/userdata` 256 MB rw（p11）；`/userdisk` ~52 GB rw（p12） | `/data` 与 `/userdata` 是**同一分区** |

**框架资源位置**：`/etc/miniapp/resources/framework/`

```
js-framework.min.bin
jsfm-nvue.js.bin
jsfm-service.js.bin
js_modules/{events,util,qjs-dbus}.js.bin
```

**包结构**（`.amr` 实为 zip）

```
manifest.json          # appid / 版本 / 权限
app.js.bin             # 入口
index.js.bin           # 主 bundle
store-<hash>.js.bin    # 分包，文件名带内容哈希，每次构建都变
extensions.js.bin
libs/arm64/*.so        # 原生库，安装时释放
app_icon.png
```

> 产物名带内容哈希 → **不要用固定文件名做判断**（`ls store.js.bin` 会一直找不到）。

---

## 2. 存储：三个会静默失败的坑

### 2.1 KV 超 ~1 MB 会导致引擎静默重启

用 `storage.setStorage` 往 `preferences.json` 堆数据，超限时：

- 引擎**整个软重启**（看起来像应用自己退出又回来）；
- **没有 JS 异常**，`try/catch` 抓不到，`console.error` 也没有；
- 日志里只有引擎自己的启动行。

**结论：KV 只放配置与索引，大数据落文件。**

```
<dataDir>/hist/<key>.json     # 一会话一文件
KV: hist2_index + 配置         # 只留指针
```

### 2.2 KV 值是双重编码

写入的字符串会被再 `JSON.stringify` 一次。读回来要**两次 `JSON.parse`**——第一次得到的是字符串，不是对象。忘了这层就会遇到「对象读出来是 string」。

### 2.3 `fs.readFile` 遇 `\0` 截断

QuickJS 侧读成字符串时遇第一个 NUL 就停。因此：

- 二进制（图片 / so / 语音）**绝不能走 `fs.readFile`**；
- 即使是 JSON，只要内容里有 `\0`（存过 base64、或用户输入了怪字符），也会被截断成半截再 parse 失败。

**做法**：二进制走宿主的 `writeFileB64` / `readFileB64`（单次上限 12 MB）；读 JSON 时先判长度，parse 失败再降级用 b64 通道重读一次。

### 2.4 `/userdata` 只有 256 MB

每个 `.amr` 约 1 MB，反复 push 测试包极易堆到 100%。满了之后 `miniapp_cli install` 报：

```
{"reason":"blocked by PM Guard: app denied","ret":-1}
```

**这个报错不告诉你真实原因**。排查顺序：

```bash
adb shell df -h /userdata            # 先看空间
adb shell 'ls -la /userdata/*.amr'   # 清理历次测试遗留
```

> 「PM Guard」不是需要绕过的机制：清出空间、隔几分钟重装即可。短时间内对同一 appid 连续安装也会被拒。

---

## 3. 构建与原生库

### 3.1 构建命令

```bash
npm run build:device     # = verify-libs + patch-cli + cli.js -q -p
```

| 参数 | 作用 | 坑 |
|---|---|---|
| `-p` | 产出二进制 `.bin` | 必需 |
| `-q` | 静默 | — |
| `-c` | 压缩 | **禁用**：terser 破坏 Vue 运行时绑定 → 真机白屏，preview 正常 |

### 3.2 交叉编译原生库（Windows 无 toolchain 方案）

设备上没有编译器，原生库只能 PC 侧编。Windows 上最省事的是 zig（自带 libc、单文件）：

```bash
zig cc -target aarch64-linux-gnu -shared -fPIC -O2 -D_GNU_SOURCE \
  -I<openssl_include> -I<quickjs_include> \
  native/ws/penws.c -o libs/arm64/libjsapi_penws.so \
  <path>/libssl.so.1.1 <path>/libcrypto.so.1.1 -lpthread
```

**产物必须逐项对比，不能只看「编过了」**：

```bash
readelf -d new.so | grep NEEDED                          # 依赖动态库清单
readelf --dyn-syms -W new.so | grep -c FUNC               # 导出符号数量
readelf -V new.so | grep -o 'GLIBC_[0-9.]*' | sort -u     # 需要的 glibc 版本
```

本项目换库时的基线：`NEEDED` 四项（`libssl.so.1.1` / `libcrypto.so.1.1` / `libc.so.6` / `libpthread.so.0`）、导出符号 **77** 个、GLIBC 需求 **2.17**（设备 2.36，有余量）。符号差异必须为空——**多一个或少一个都要到运行时才炸**。

> quickjs 头文件项目里通常没有，从 `bellard.org/quickjs/quickjs-2020-07-05.tar.xz` 取即可（只需 `quickjs.h`）。

### 3.3 安装与启动

```bash
export MSYS_NO_PATHCONV=1      # Git Bash 下必须：/ 开头参数会被路径转换
adb push x.amr /userdata/tmp.amr
adb shell "miniapp_cli install /userdata/tmp.amr"
adb shell "miniapp_cli start <appid> index"
```

| 现象 | 原因 |
|---|---|
| 装完行为没变 | 只 `install` 没 `start` |
| `install` 报用法错误 | 漏了包路径参数 |
| 想回前台用已有实例 | `start` 对**已隐藏**应用 = 销毁重建，做不到 |

`miniapp_cli stop` **不是有效子命令**；停宿主只能 `kill -9`，且有守护进程会立刻重启（PID 一直变）。

---

## 4. Falcon / Vue 模板硬坑（现象都是「点了没反应」）

全部真机验证，**本地 preview 看不出来**。

| # | 坑 | 现象 | 正确做法 |
|---|---|---|---|
| 1 | `scroller` 子树里写 `<template>` | 不渲染 / 错位 | 改 `<div>` |
| 2 | `<text @click>` 直接绑 | 点了没反应 | 外层包 `<div class="tap">` 并给**显式宽高** |
| 3 | 无显式宽度的 `div` | 命中区为 0 | 命中容器必须有确定尺寸 |
| 4 | `flex:1` 的兄弟盖住前面的按钮 | 前面按钮点不到 | 调 DOM 顺序 / 给固定区 |
| 5 | `@click.stop` 失效 | 冒泡触发外层，一次点击跑两段逻辑 | 不依赖 `.stop`，用状态位判重 |
| 6 | 无处理器区域点击**穿透** | 弹窗点背景关不掉 / 误触下层 | 弹窗根加空 `@click` 吸收 |
| 7 | `:style` 传数组 | 样式整段失效 | 只传对象 |
| 8 | `<text>` 里嵌 `<text>` | 渲染异常 | 拆成兄弟 |
| 9 | 以为 `lines` 是模板属性 | 多行截断不生效 | 它是**样式属性**，写 `<style>` 里 |
| 10 | 模板里直接用 `import` 的函数 | 运行时「函数不存在」 | 包成组件 `methods` |
| 11 | 纯文件消息卡片 `text=''` | 卡片塌缩成 0 高 | 给 `files` / `forwardId` 类卡片设最小宽（260 / 170） |
| 12 | 列表 `key` 依赖会变的值 | 列表项错位 / 复用错内容 | `key` 只由内容决定（如 `'m' + id`） |

**通用判据**：控件「点了没反应」时，先假设**它没被点到**，而不是事件没绑上。

> 土办法：给容器加个背景色。**色出现但点不动 = 绑定问题；色都不出现 = 布局问题。**

---

## 5. 真机调试方法论

### 5.1 抓帧是唯一的「眼睛」

```bash
adb shell "miniapp_cli capture /tmp/s1.png"    # 必须每次换新路径
adb pull /tmp/s1.png .temp/s1.png
```

- **同名路径会返回旧帧**（缓存），看起来像「界面卡住没变」。
- 休眠时 `capture` 得到**雪花帧**（约 88 KB 噪声图），不是黑屏——说明屏在睡，不是应用崩了。
- 需要同一画面反复问视觉模型时（会按内容哈希返回 unchanged），给 PNG 追加一个 `tEXt` chunk 即可破缓存。

### 5.2 唤醒休眠屏（设备无 `input` 命令）

只能直接写 `/dev/input/event0`，`input_event` 结构 24 字节（16 字节 timeval + 2 type + 2 code + 4 value）：

```
type=1(EV_KEY) code=116(KEY_POWER) value=1
SYN_REPORT
type=1 code=116 value=0
SYN_REPORT
```

PC 侧构造 4 条（96 字节）push 后：

```bash
adb shell "dd if=/tmp/wake.bin of=/dev/input/event0 bs=24 count=4"
```

### 5.3 触摸注入要换算坐标

屏幕坐标 `(x, y)`，x ∈ [0,936)，y ∈ [0,280)。触摸屏原始坐标：

```
raw_x = y
raw_y = 936 - x
```

写入 `/dev/input/event4`。未换算的表现是「点哪儿都不对」，极易误判成布局 bug。

> **人在真机上操作时立刻停掉自动注入**，否则现象无法复现。

### 5.4 日志是稀疏文件、会轮转清空

- 直接 `cat` / `cp` 只拿到尾部少量内容（前面是 NUL 预分配）；
- 可靠做法：`cp` 到 `/tmp` → `pull` → `tr -d '\000'` 再 grep；
- 日志会**被清空/轮转**，关键现场当场拉走。

### 5.5 三条「做不到」

| 想做的事 | 实际情况 |
|---|---|
| 模拟返回键退后台 | `injectKey` 对应用无效（4/3/158 都发不出 backpressed），只能人工按 |
| 判断应用是否前台 | `am getTopApp` / `dumpsys` 都不返回内容，只能抓帧 |
| `pgrep` 找宿主 | 会匹配到自己，用 `ps -ef \| grep /usr/bin/miniapp` |

### 5.6 内存验收口径

```bash
adb shell "miniapp_cli memoryUsage"    # 看 "memory allocated" 段的 SIZE 列
```

- **只看 `memory allocated` 的 SIZE**。`memory used` 的 SIZE 不可信（`malloc_usable_size unavailable` 时会算出负 overhead，同一时刻 10.4 MB vs 60 MB）。
- 进程 RSS（`/proc/<pid>/status`）含图形缓冲，**不能当应用内存**（本项目实测 755 MB，绝大部分不是 JS 堆）。
- 退后台主动置空大数组，只留必要字符串：组件树整条消失后堆可从 ~50 MB 降到 ~9 MB。

---

## 6. 一个具体案例：后台断连

**现象**：退到后台回来就断线；点开 QQ 空间报「连接发生错误」。

**根因**：原生 WS 的 Pong 超时用 `CLOCK_MONOTONIC` 判期限，而**进程被系统挂起时该时钟照走**。退后台/休眠/长停顿醒来第一件事就是发现期限已过，把还活着的连接判死。

**修法**（三层，缺一层都会复发）：

1. **原生层**：心跳记录上次检查时刻，两次间隔 > 3 秒（正常 50 ms）就判定「被挂起过」，清掉 pong 期限并**立刻用一次真实 ping 验证**，而不是拿挂起前的时间戳判死。连接真死了照样 10 秒超时。
2. **应用层**：记录退后台时刻；回来时停留 ≥12 秒直接重建连接，短暂切走才做一次 3 秒超时的健康探测。
3. **请求层**：断链瞬间被拒的**只读**请求挂起重放（TTL 30 秒）；`send_*` 与「调用超时」**绝不重放**——前者无法确认网关是否已执行，后者重放会掩盖真故障。

> 教训：**「失败可见」本身就是修复的一部分**。如果只加重试不显示原因，另外两层根因根本定位不到。

---

## 7. AI 辅助开发最容易踩的坑

用 AI 做这类逆向 + 移植 + 真机调试，失效模式比代码 bug 更贵。

### 7.1 「测试全绿」≠「真机能跑」

本项目有过 **21 套 Node 测试全绿、真机白屏**；也发生过**真机正常、测试报红**。根因通常在 harness：

| harness 差异 | 后果 |
|---|---|
| 异步链只 flush 15 次 microtask | 真实链路跨十几层 await，没跑完就被判「永远失败」→ 修法：显式 `for (let i=0;i<400;i++) await Promise.resolve()` |
| 事件替身 `events[name] = fn`（**后者覆盖前者**） | 真实实现是数组；组件注册两次同名事件，测试里只有一个生效 |
| 模块跑在独立 `vm` 上下文 | 其 Promise 不参与宿主 microtask 队列，`await` 链不推进 |

**判据**：某断言「逻辑上不可能失败却失败」时，先怀疑 harness 的调度预算与替身语义，再怀疑产品代码。但**不要停在「是测试的问题」**——要把它改成能真实复现的测试，否则同样的 bug 下次照漏。

### 7.2 AI 会顺着「看起来合理」的假设一路走到底

NapCat 卡在「未登录」那次，第一反应是「识别失败 → 加重试」，改完测试过、真机仍卡。真实根因三层叠加：

1. 登录握手写成 `on('open')` 里的**一次性内联流程**，失败后没有第二次机会；
2. 失败原因只 `toast`，界面永远显示「未登录」，**看不出卡在哪一环**；
3. 设置页改完地址**不重连**，用户以为保存了，连接其实还在旧地址。

### 7.3 有效的做法

| 做法 | 为什么有效 |
|---|---|
| **先写能复现的测试，再改代码** | AI 容易「改一处跑一遍看着对就收工」，先钉现象才知道有没有真修好 |
| **要求输出证据命令，而不是结论** | 「库版本是 X」不如「`readelf -d` 这 4 行」——后者你能自己复核 |
| **每轮标注「真机验证 / 离线验证 / 推断」** | 不标的话，下一轮 AI（或人）会把推断当事实继续推 |
| **改动前后做「符号/依赖/大小」三项对比** | 只看「编译成功」会漏掉符号缺失，运行时才炸 |
| **一次只改一层，改完立刻真机抓帧** | 同时改构建参数 + 布局 + 原生库，出问题无法归因 |
| **改 `preferences.json` 做实验前先 `cp` 备份** | 这是最高效的验证手段，但必须能回写基线 |

### 7.4 反面做法（都踩过）

- 只信日志里的「成功」字样——日志被截断/轮转时会看到半截行，误判成「跑过了」。
- 用固定文件名抓帧——拿到旧帧，得出「界面没变」的错误结论。
- 拿设备时钟当真——设备与服务器差十几分钟，用时间戳去重必然出错，只能用消息 ID。
- 以为 KV 无限大——见 2.1，本项目最贵的一次误判。
- 接受「已修复」直接收工——必须要求真机证据（抓帧 + 日志行），而不只是单测结果。

---

## 8. 已知风险与不确定项

| # | 项 | 影响 |
|---|---|---|
| 1 | rootfs 是 erofs **只读** | 改 `/etc/miniapp/*` 必须重挂或 overlay，重启即失效 |
| 2 | 设备无编译器/解释器 | 原生代码只能 PC 侧交叉编译，现场无法调试 |
| 3 | 日志会轮转清空 | 关键现场必须当场拉走 |
| 4 | `miniapp_cli stop` 无效 | 停宿主只能 `kill -9`，且有守护进程立即重启 |
| 5 | 触摸坐标需换算 | 未换算时现象与「布局错误」完全一样 |
| 6 | `injectKey` 对应用无效 | 后台/返回键场景无法自动验证 |
| 7 | `direction 270` | 布局数值必须按 936×280 实际方向验证，不能照抄竖屏设计稿 |
| 8 | 本文不含音频/摄像头/NPU | 本项目未使用，不写没验证过的结论 |

---

## 9. 证据索引

| 主题 | 复核方式 |
|---|---|
| libc / 系统库 | `/usr/lib/ld-linux-aarch64.so.1 --version`、`ls /usr/lib/*.so* \| wc -l` |
| 屏幕 / 触摸配置 | `/etc/miniapp/resources/cfg.json`、`ls /dev/input/by-path/` |
| 分区与挂载 | `/proc/partitions`、`mount` |
| 框架资源 | `ls -R /etc/miniapp/resources/framework` |
| 包结构 | `unzip -l <appid>.<ver>.amr` |
| 原生库校验 | `readelf -d` / `readelf --dyn-syms` / `readelf -V` |
| 内存 | `miniapp_cli memoryUsage`（`memory allocated` 的 SIZE 列） |
| 界面现场 | `miniapp_cli capture <新路径>` + `adb pull` |

---

*实战记录，不是规格文档。命令均在 `Y02-3562`（RK3562 / Falcon 4.9.9）上跑过；换机型或固件请按 [`device-capability-probing.md`](../device-capability-probing.md) 重新核对指纹。*