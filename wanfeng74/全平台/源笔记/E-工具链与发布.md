# 源笔记 E：本机工具链、模拟器与发布运维

> 范围：`_公共开发环境\{_sim,_tools,_load}`、根 `scripts\`、根 `*.py`、各项目 `scripts\`、`_临时与备份\_temp\` 发布脚本。路径相对 `D:\PROJECT2`。
> 标注：**实测**＝本工作区脚本/文档带运行结果或失败现象；**文档**＝随包文档或注释写死；**推测**＝由脚本逻辑反推、未直接验证。
> ⚠️ 本笔记**不含**任何 token / 密码 / 私钥内容，只写"在哪个路径、干什么用"（相关脚本里确有明文凭据，见 §8 与 TOP10）。

## 0. 一句话结论

这套交付链是**在无外网、`node` 不在 PATH** 的 Windows 上徒手搭的：私带 **Node 16** 直调 `aiot-vue-cli` 出 `.amr`（三平台变体 rk/cvis/rka）→ **QEMU 词典笔模拟器**（`dpctl.py` + a6pro 固件包 + adb `127.0.0.1:15037`）做真机级安装/启动/截图/点击验收 → 两条独立通道送出：**公网商店 PStore**（`store.posc.net`，`POST /api/pstore/dev/packages`）与**自建内网直链**（`lb_server.py`，`http://<更新服务>:16513/pkg/<包名>.amr`）。每一环都遵循"离线可跑、判据先行、失败能自解释"。

## 1. 本机环境约束（Node/pnpm/离线/编码）

### 1.1 Node 版本被钉死

| 项 | 结论 | 依据 | 置信度 |
| --- | --- | --- | --- |
| 唯一路径 | `D:\PROJECT2\_公共开发环境\_tools\node-v16.20.2-win-x64\node.exe`（同目录留 `node-v16.20.2-win-x64.zip` 26.9MB 原件） | `笔上砖头\scripts\build.ps1:21`、`笔上植物大战僵尸1\scripts\build-amr.mjs:28` | 实测 |
| 为什么必须 16 | **17+ 调 aiot-vue-cli 直接 `No such module: http_parser`**（新 V8 移除旧 http_parser 绑定） | `build-amr.mjs:5-8`、`笔上砖头\README.md:43` | 文档+实测 |
| `node` 不在 PATH | 所有构建脚本都写绝对路径，从不裸 `node xxx` | `dev-env.cmd:26` | 文档 |
| 另一个 Node 只跑纯 JS | Node 24：`C:\Users\HUAWEI\.dsh\dsh-runtimes\dsh-next-primary-runtime\dependencies\node\bin\node.exe`，用于 `build-amr.mjs`/`pstore-*.mjs` 这类编排脚本 | `dev-env.cmd:27-28`（不存在则回落 `node`） | 实测 |
| 兜底 | Node 24 撞 http_parser 时可 `node <dictpen>/apps/aiot.js -q -p` | `A-平台与框架.md:16` | 文档 |

```powershell
# 唯一正确形态（cwd 必须是 client/）
& 'D:\PROJECT2\_公共开发环境\_tools\node-v16.20.2-win-x64\node.exe' `
    'client\node_modules\aiot-vue-cli\src\cli.js' -c -q -p
```

### 1.2 离线装包：靠 junction 复用，不跑 npm/pnpm install

- **本机禁止联网装包**：新工程不跑 `npm i`，`client\node_modules` 做成 **junction** 指向已有工程 `许愿池-WishPool\wish-pool`（`笔上砖头\README.md:30`、`build.ps1:9`，实测）。
- 预检第一道就是查它：`build-amr.mjs:71` 报 *"client/node_modules junction 是否就绪？"*；junction 断了典型报错是 `Cannot find module '…'`。
- `_公共开发环境\_tools\pnpm-store\`＝离线 pnpm 包库（脚本层未直接引用，仅存放）。

### 1.3 其他工具链（只记用途/版本）

| 路径 | 用途 | 置信度 |
| --- | --- | --- |
| `_tools\node-v16.20.2-win-x64\` | Node 16 便携运行时（构建唯一入口） | 实测 |
| `_tools\.pstore-token` | **45 字节单行 PStore 开发者 token**（内容不入库） | 实测 |
| `_tools\dfitems\`、`_audit\`、`_cand*\`、`_fresh\`… | 一次性素材/图标/审计中间产物（近百个 `_xxx.mjs` 半成品） | 实测 |
| `_load\zigcache\` | Zig 编译缓存（`_load` 下只有这一项） | 实测 |
| `_tc\aarch64--glibc--stable-2018.11-1\` | **Buildroot aarch64 glibc 交叉工具链 2018.11**（含 `relocate-sdk.sh`、`buildroot.config`、`summary.csv`） | 实测 |
| `_tools\aarch64-toolchain\aarch64--glibc--stable-2018.11-1\` | 同一套工具链副本（原生模块交叉编译） | 实测 |
| `D:\platform-tools\adb.exe` / `D:\wenjian\YoudaoPenToolBox_V1\adb.exe` | 两套 adb 并存，不同脚本各写一套（§5.1） | 实测 |

`D:\PROJECT2\_sim` 是 **junction** → `_公共开发环境\_sim`；脚本里两种路径都出现过（`sim-shot.py:20-24` 列了三处候选）。

### 1.4 编码与中文路径（真实故障源）

| 现象 | 原因 | 处置 | 依据 | 置信度 |
| --- | --- | --- | --- | --- |
| 目录名乱码 `绗斾笂妞嶇墿澶ф垬鍍靛案1` | 创建时 **UTF-8 字节被按 GBK/CP936 解码**；`GetEncoding(936).GetBytes(name)` 再 `UTF8.GetString` 可逆还原为 `笔上植物大战僵尸1`。另两处：`绗斾笂娴忚鍣╘cvis-port`→`笔上浏览器\cvis-port`、`绗斾笂娴忚鍣╘_dl`→`笔上浏览器\_dl` | 新目录一律 ASCII 或正确 UTF-8 | 实测复算 | 实测 |
| **QEMU 起不来、无 `serial.log`** | 模拟器目录是**中文路径**，QEMU 写不出日志 | 建 ASCII junction `D:\sim_ws`，脚本按 `_sim\vmsrc`→`D:\sim_ws`→原目录 三级回落 | `sim-verify.ps1:7-8,32-35` | 实测 |
| `.cmd` 中文变乱码/被拆成假命令 | `cmd.exe` 按 **OEM 代码页**读 `.cmd` | **`.cmd` 只写 ASCII**（`ssh-vm.cmd:5-6` 的 rem 就写着这条） | 文档 |
| `.ps1` 中文破坏引号 | **PS 5.1 把无 BOM 的 UTF-8 当 ANSI** | 触控类脚本（`tap.ps1`/`probe-touch.ps1`/`key.ps1`）**刻意全 ASCII 注释** | `tap.ps1:1-2` 等 | 文档 |
| 中文版 `tasklist` 输出 GBK 把 stdout 变 `None` | 严格 UTF-8 解码在 reader 线程抛异常 | `subprocess.run(..., errors="replace")` | `dpctl.py:119-123` | 文档 |
| Python 中文输出在管道里炸 | Windows 控制台编码 | `sys.stdout = io.TextIOWrapper(..., encoding="utf-8", errors="replace")` | `_release.py:25`、`_deploy_lb.py:7` | 实测 |

### 1.5 Python 侧

- `dpctl`/`bootstrap`/`package` **只用标准库**，需 Python 3.11+；`.cmd` 入口统一 `where python || set "PY=py -3"`。
- 默认显示前端 `vmgui` 需 **Python 3.11–3.13 + PySide6**（3.13 最稳，PySide6 要求 <3.15），装不上回落 QEMU GTK；可用 `DICTPEN_VMGUI_PYTHON` 指定解释器（`使用手册.md:318-320`）。
- 运维脚本用 `paramiko`，取证脚本用 `Pillow/numpy/scipy`。

## 2. 模拟器（dpctl / a6pro / adb 端口 / 能力边界）

### 2.1 位置与模型

| 项 | 值 | 依据 |
| --- | --- | --- |
| 主体 | `_公共开发环境\_sim\vmsrc`（ASCII junction `D:\sim_ws`），社区 `penosext/dictpen-vm` 系 | `全系列模拟器进展.md:4` |
| 设计 | **虚拟机是框架、固件是可拆卸包**：框架无任何机型信息，镜像/面板/补丁全在 `packs/<名>/` | `README.md:29-31` |
| 包结构 | `pack.toml` + `images/` + `patches/` + `README.md` | `README.md:521-527` |
| 已有 pack | `a6pro a7pro s6pro s7pro x5pro x6pro x7 almond` | 目录实测 |
| runtime | `rv1106-linux-erofs`（a6pro/x7 可用）、`cv18xx-linux-ext4/erofs`、`rockchip-linux-ext4` | `全系列模拟器进展.md:6` |
| a6pro 面板 | `xres=560 yres=170 rotation=0 bpp=32`；`soc=rv1106`、`runtime=rv1106-linux-erofs`、`profile=pear-a6pro`；`[checks]` 写死 rootfs/boot 的 MD5 | `packs\a6pro\pack.toml:11-47` |

### 2.2 `dpctl.py` 命令面

| 命令 | 作用 | 备注 |
| --- | --- | --- |
| `dpctl packs [NAME]` | 列包（runtime/面板/镜像就位）+ MD5 核对 | 启动前先跑 |
| `dpctl up --pack a6pro` | 启动。`--fresh` 清状态盘、`--display vmgui\|gtk\|none`、`--headless`、`--rescue`（救援 root shell）、`--dev`（保留 miniapp launcher）、`--no-license`、`--no-pointer`、`--sn/--uuid/--model/--sku` | `dpctl.py:1315-1348` |
| `dpctl wait --adb [--timeout 300]` | 等 guest shell（可选等 adb） | 开机约 **2 分钟**（纯 TCG） |
| `dpctl sh -c "…"` | guest 内跑命令，**回传真实退出码**；SSH 未起时自动回落串口 | `使用手册.md:180,190-192` |
| `dpctl put/get` | 传文件（优先 adb push，其次 SSH） | — |
| `dpctl adb <子命令>` | **自动在 guest 内拉起 adbd 并 connect**，再透传 | 建议总是走它，别裸 adb |
| `dpctl screenshot` | QEMU 监视器落盘 PNG，按包面板尺寸裁剪 | **R/B 通道互换**（§6.1） |
| `dpctl tap X Y` | 经 QMP 注入触摸 | **与 vmgui 抢 QMP** |
| `dpctl status/down/view/pointer/nopointer/license/sysinfo/pack export\|import` | 见 `dpctl.py:2-44` 模块 docstring（自带完整用法） | `down` 连 vmgui/指针/蓝牙模拟一并收掉 |

### 2.3 端口表（关键：adb 不是 5555）

| 用途 | 宿主机 | guest | 依据 |
| --- | --- | --- | --- |
| SSH（dropbear） | `127.0.0.1:2222` | 22 | `dpctl.py:74` |
| **ADB（adbd）** | **`127.0.0.1:15037`** | 5555 | `dpctl.py:78-79` |
| 串口控制台 | `127.0.0.1:4444` | — | `dpctl.py:75` |
| QEMU 监视器（截图） | `127.0.0.1:4445` | — | `dpctl.py:76` |
| QMP（vmgui / tap） | `127.0.0.1:4446` | — | `dpctl.py:77` |
| 蓝牙 HCI（hci_uart） | `127.0.0.1:4447` | `/dev/ttyAMA1` | `dpctl.py:80` |

```powershell
adb connect 127.0.0.1:15037
adb -s 127.0.0.1:15037 shell miniapp_cli install /data/tmp.amr
```

- **15037 是刻意选的**：避开 adb 模拟器探测区间 5554–5585，否则 `adb devices` 冒出重复 `emulator-XXXX`（`README.md:101`）。
- 真机 adbd 默认只走 USB（`usb_ffs`+`S98usbdevice`），QEMU 无 USB gadget，故由 `dpctl adb` 在 guest 内以 **TCP 5555** 拉起 adbd，并预建 `/data/misc/adb/adb_keys` 与 `/tmp/.adb_auth_verified`（`README.md:113-116`）。

### 2.4 能验 / 不能验

| 能验（实测充分） | 不能验 / 只作参考 |
| --- | --- |
| Falcon **真实运行时**：`miniapp_cli install` 到 `"ret":0`、`start`、`capture`、进程存活 | **像素级构图**：模拟器 560×170 vs 真机 936×280，比例不同 → 只验功能/构图/元素不缺 |
| 点击/滑动/长按注入后的**跳转与文案变化** | 触控手感、多指手势、笔尖压感 |
| 窄/宽屏布局**退化表现**（560×170、960×280） | 性能/帧率/内存真值（TCG 纯软件模拟） |
| `--pack` 换机型验"不依赖具体面板" | 背光/电池曲线/无线上行/DRM scanout 真值 |
| 崩溃与日志：`/userdata/applog/YD_PEN_APP.log`、`/data/applog/DictPen_*.log` | 商店审核、签名、真机 OTA |

**能力边界老实说**：`全系列模拟器进展.md:16-22` 记录过"miniapp 起得来、license 已绕过，但 `/dev/fb0` 全 0、miniapp 走 `/dev/dri/card0`（DRM）没走 fbdev、三种显示方式截图均黑"；后续 `README.md:135-137` 已改成 **`bochs-display`（线性显存，写完即上屏）** 并验证上屏。旁证：`vmsrc\vm\` 下 `s7-*.png` 118–257KB（正常），而 `a7-home.png`/`a7-select.png` 只有 2153 字节（疑似黑帧）→ **逐包出图能力不齐，验收前先拍一张确认再往下走**（实测+推测）。

### 2.5 启动故障与修复（模拟器作者记录）

1. 厂商 splash BMP 导致 miniapp `SIGSEGV` → pack hook 删 `/etc/miniapp/resources/youdao_startup_logo.bmp`。
2. 开发凭证校验失败 → 补丁 `libydhal_devices.so` 让 `yd_hal_verify_license` 恒真（s7pro 偏移 `0x13854`、a6pro `0x7f10`，`03 00 a0 e1`→`01 00 a0 e3`）。
3. 自写 initramfs hook 里的 `exit 0` 被 `source` 后杀掉 init → Kernel panic；已移除。

依据 `全系列模拟器进展.md:10-14`（实测）。注：`_sim\*.so`（`a6-libydhal_devices.so`、`s7-libydhal_devices.so`）是从固件抠出的派生物，版权归有道，勿外传（`README.md:562`）。

## 3. 构建流水线（模板→amr→校验）

### 3.1 一条命令的形态

```
<node16> client/node_modules/aiot-vue-cli/src/cli.js -c -q -p   # release
<node16> client/node_modules/aiot-vue-cli/src/cli.js -p         # debug
```

**cwd 必须是 `client/`**（`build-amr.mjs:8`）。`-c` 压缩混淆（堆栈不可读）、`-q` qjsc 预编译成 `app.js.bin`、`-p` 打包成 `.amr`（`A-平台与框架.md:32`）。产物先落 `client/<appid>.<版本下划线>.amr` 再移到 `dist/`。

| 模式 | 参数 | 特点 | 依据 |
| --- | --- | --- | --- |
| release/prod | `-c -q -p` | 体积最小、性能最好；**堆栈不可读** | `笔上砖头\scripts\build.ps1:43-44` |
| debug/dev | `-p` | 不压缩不预编译，保留完整堆栈 | `build.ps1:40-41` |

### 3.2 一键脚本的三种成熟度

| 工程 | 入口 | 特点 |
| --- | --- | --- |
| `笔上砖头`（最小） | `scripts\build.ps1 [-Mode dev]` → `verify-package.ps1` | 61 行；从 `client\package.json` 读 `appid/version`；`Get-ChildItem client -Filter *.amr` 找产物改名搬 `dist\<appid>.<ver>.amr`；查 `$LASTEXITCODE`（`build.ps1:27-57`） |
| `笔上植物大战僵尸1`（完整） | `scripts\dev-env.cmd {check\|build\|build-all\|verify\|sim\|test\|lint\|all}` | `check` 逐项自检（Node16/junction/icon.png/package.json/app.js/app.json/base-page.js/index.vue/adb/dpctl/`D:\sim_ws`），任一 FAIL `exit /b 1`；`build-all`=`rk,cvis,rka`；`all`=build→verify→sim（`dev-env.cmd:47-117`） |
| 模拟器验收 | `dev-env.cmd sim` → `sim-verify.ps1` | 起模拟器→等 adb→push+install（**12 次重试等 `ret:0`**）→start（8 次）→截图→写 JSON 报告（`sim-verify.ps1:57-140`） |

### 3.3 多平台变体：targets 与原生库

```powershell
node scripts\build-amr.mjs                     # 默认 rk 单包（最快自测）
node scripts\build-amr.mjs --targets rk,cvis,rka
```

| target | 架构/libc | 原生库来源 `wish-pool\native\libs\<dir>` | 必带 `.so` | 机型 |
| --- | --- | --- | --- | --- |
| `rk` | aarch64 / glibc | `arm64-y02-1` | `Eric` + `panet` + `updater` | X3s / X6plus / P5 / X7 |
| `cvis` | arm32 / glibc | `arm-coco` | `bridge` + `twofinger` + `updater` | S 系列 / X5 系列 |
| `rka` | arm32 / uClibc | `arm-y09` | 同上三个 | A 系列（RV1106） |

依据 `build-amr.mjs:162-176`（实测代码）。三条硬规则：

1. **换 target 前先清 `client\libs\*.so`**，否则 arm32 包里混进 rk 的 aarch64 `Eric/panet` → 装机后原生模块加载失败（`build-amr.mjs:200-203`）。
2. **rk 不能瘦身**：在线下载/OTA 依赖 `Eric.Shell`，剔除直接让升级失效（`build-amr.mjs:192-193`）。
3. 脚本用 `snapshotClientLibs()/restoreClientLibs()` 做暂存—还原，只有 `--stage-libs` 才动库（`:215-236`）。

### 3.4 体积门禁

`.amr` 平台实际上限 **40MB**，脚本取 **30MB** 留余量（`MAX_AMR_BYTES`）；素材硬门禁 `MAX_ASSETS_MB = 24`；构建日志 `dist\build.log`、结构化结果 `dist\build-report.json`；退出码 0 成功 / 2 预检失败 / 3·4 分阶段失败（`build-amr.mjs:32-33,77,85,417,463`）。

### 3.5 产物校验（发布前最后一道闸）

```powershell
powershell -ExecutionPolicy Bypass -File scripts\verify-package.ps1 [amr路径]
```

思路可抄：**不依赖 unzip**（`Expand-Archive` 只认 `.zip`，先复制改名），纯 PowerShell 读 ZIP 中央目录逐条比对。

| 校验项 | 判据 | 依据 |
| --- | --- | --- |
| 包大小 | `< 1KB` 判"打包不完整" | `笔上砖头\verify-package.ps1:20` |
| 必需条目 | `manifest.json`/`app.js.bin`/`icon.png` 存在 | `:30-34` |
| manifest 字段 | `appName/version/appid/icon` 齐全；完整版还比对 `client\package.json` 的 `appid`/`version` **必须一致** | `:37-39`、`笔上植物大战僵尸1\scripts\verify-package.ps1:96-98` |
| **cert 逐条 size+md5** | `manifest.cert` 每项 `size` 与真实长度一致、`md5`（`Get-FileHash -Algorithm MD5` 小写）一致 | `:41-55`、完整版 `:100-119` |
| 业务资源入包 | 除 `icon.png` 外至少一张 png/jpg（防贴图没打进去） | `:57-60` |
| 原生库断言 | `rk` 必含 `Eric`+`updater`；`cvis/rka` 必含 `bridge+twofinger+updater` **且不得混入** aarch64 `Eric/panet` | `笔上植物大战僵尸1\scripts\verify-package.ps1:186-196` |
| 素材指纹门禁 | 目录树/frames index/manifest 的 sha 与 `docs\verify\asset-freeze.json` 一致 | `:208-230` |

> cert 校验是"包内自洽"最便宜的手段：`manifest.cert` 由构建器自己写，事后有人改包内文件（补丁、换贴图）立刻对不上，比装上设备黑屏再回查快一个数量级（实测+推测）。

## 4. 发布与分发（PStore / 16513 / 三平台变体）

两条通道别混：

| 通道 | 面向 | 服务 | 谁去拉 |
| --- | --- | --- | --- |
| **PStore** | 所有用户在「应用商店」看到/安装 | `https://store.posc.net` | 官方商店客户端，人工审核后上架 |
| **16513 直链**（自建） | 自己人/测试设备 + 应用**内置自动更新** | `lb_server.py`（自写 Python HTTP 服务） | 你的 app 自己 `curl` 下载 → `miniapp_cli install` |

### 4.1 PStore API（从站点 JS 逆出）

唯一封装层 `_公共开发环境\_tools\pstore.mjs`（76 行，被所有发布脚本 import）：

| 接口 | 方法 | 说明 |
| --- | --- | --- |
| `/api/collections/users/auth-with-password` | POST | 登录 `{identity,password}` → `{token}`（`pstore.mjs:36-41`） |
| `/api/pstore/dev/me` | GET | 当前账号（`:48-51`） |
| `/api/pstore/dev/apps` | GET | 我的应用/包列表（**发布后就用它复查**，`:43-46`） |
| `/api/pstore/dev/device-models` | GET | 机型 + `abis` 清单（发布页算格子用，`:53-56`） |
| `/api/pstore/dev/packages/inspect` | POST multipart | **预检**：返回 `abi_candidates`/`model_candidates`/包内 `appid`·`app_name`·`version`（`:58-64`） |
| `/api/pstore/dev/packages` | POST multipart | **上传待审包**（`:66-76`） |

**上传字段（逐个对着站点 `publish-grid.js` 的 `fd.append` 抄的）**：

| 字段 | 样例 | 说明 |
| --- | --- | --- |
| `file` | `.amr` 二进制 | multipart |
| `appid` | `8001865309001003` | 16 位、`800` 开头 |
| `app_name` / `category` | `笔上砖头` / `娱乐` | — |
| `version` | `1.0.0` | **必须与包内 manifest.version 一致**，否则服务端必拒 |
| `description` | 多行 | **本版本更新日志**（支持轻量 Markdown：`##`/`-`/`1.`） |
| `software_description` | 多行 | **整款应用详情**，不写版本更新 |
| `is_paid`/`price_cents`/`has_iap` | `false`/`0`/`false` | 字符串提交 |
| `requested_abis` | `["glibc-x"]`（**JSON 字符串**） | 见下表 |
| `requested_models` | `[]`（JSON 字符串） | 机型级细发才填 |
| `abi_override` | 可选 | 拖进"不符格子"时带它，服务端放行并记账 |

依据 `pstore.mjs:10-13`、`_临时与备份\_temp\pstore-publish-grid.js:1-16,113-118`（实测）。

**三平台变体 ↔ ABI 固定映射**（多脚本一致）：

| target | 包名后缀 | `requested_abis` | 命中机型 | 依据 |
| --- | --- | --- | --- | --- |
| `rk` | `-rk.amr` | `["glibc-x"]` | X3s/X6plus/P5/X7（aarch64） | `_pstore_upload.mjs:36-38` |
| `cvis` | `-cvis.amr` | `["glibc-s","glibc-x5"]` | S 系列/X5 系列（arm32 glibc） | 同上 |
| `rka` | `-rka.amr` | `["uclibc-a"]` | A 系列/RV1106（arm32 uClibc） | `pstore_publish_variants.mjs:38-41` |

- **同 appid 同版本可有多条记录**，条件是**机型集不相交**（服务端明确放行，`_pstore_upload.mjs:10-11`、`publish-grid.js:13`）——这是"补发 missed 运行体"的合法姿势。
- **icon 由服务端自动抽取**：上传后 `GET /api/pstore/dev/apps` 里 `icon` 非空、`icon_extracted: true`（从包内 `icon.png` 抽，不用单独传；`pstore.mjs:13` 的 `icon?` 是可选字段）。依据 `笔上砖头\README.md:98`（实测）。
- **审核状态**：记录里 `review_status`、`display.label`（如"待审核"）、`visibility`（`public`）。上架前均待审核（`_pstore_verify.mjs:18`）。实测记录 id：rk=`8rwz1gdzg7k68mr`、cvis=`bnrn51kzrh959gc`、rka=`y5io2dqqvmoxy5b`（`README.md:94-96`）。

### 4.2 登录：图形验证码 + PoW

1. `GET /api/pstore/dev/captcha` → `{id, image(data-url svg/png/jpg), pow{salt,bits}, expires_in}`；
2. 本地**解 PoW**：找最小 `n` 使 `sha256(salt+n)` 高 `bits` 位为 0；
3. `POST …/auth-with-password`，加头 `X-Captcha-Id: <id>.<nonce>`、`X-Captcha-Code: <图上字符>` → `{token}`。

依据 `_临时与备份\_temp\pstore_login2.py:46-130`（实测，含完整实现）。验证码是图片，脚本落盘（`pstore_captcha*.png` 的 5x/6x 放大图是给人眼读的），`cap_*.py` 是读码辅助。

**更省事的正路：API 令牌（免验证码）**——站点「开发者门户 → API 令牌」，明文只显示一次，有效期 30/90/180 天；头 `Authorization: Bearer <token>`；CI/MCP 填环境变量 `PSTORE_TOKEN`。权限最小化：只能看自己应用、**上传新版本（照样进人工审核）**、看审核状态、看评价与工单；不能改密码/转让应用/绑设备/拿签名材料/管令牌；**改密码或停用 → 全部自动吊销**（`pstore-tokens.js:1-8,55`，文档）。

**token 存放位置（只写位置）**：

| 路径 | 形态 | 用途 |
| --- | --- | --- |
| `_公共开发环境\_tools\.pstore-token` | 45 字节单行 | 工具目录侧凭据 |
| `_临时与备份\_temp\pstore_token.txt` | 224 字节单行 | 发布脚本实际读的那个（`pstore_publish_brick.mjs:42`） |
| `_临时与备份\_temp\pstore_token_pvz.txt` | 44 字节单行 | PvZ 专用（`pstore-publish-0.3.27.mjs:12`） |

### 4.3 发布脚本的"安全默认"

```powershell
node _临时与备份\_temp\pstore_publish_brick.mjs           # 只预检
node _临时与备份\_temp\pstore_publish_brick.mjs --apply    # 才真上传
```

骨架固定：`setToken` → `me()` → `myApps()`（看同 appid 现有记录）→ `inspect()`（看包内版本/ABI）→ 组 fields → `uploadPackage()` → 再 `myApps()` 复查（`publish_brick.mjs:42-103`）。**必须复查**：`HTTP 200` 不代表记录符合预期（曾出现"补发运行体 requested_abis 不对"），故 `_pstore_verify.mjs` 单独比对"公告/介绍是否与参照记录逐字一致"。

⚠️ 所有脚本都开了 `process.env.NODE_TLS_REJECT_UNAUTHORIZED = '0'`（跳过证书校验）——能用，属整改项。

### 4.4 内网直链服务 16513（给自动更新用）

服务端 `delta-mojin-simulator\server-py\lb_server.py`（标准库 `http.server`），systemd 单元 **`delta-lb`**，工作目录 `/opt/lb`。

| 路由 | 方法 | 说明 | 依据 |
| --- | --- | --- | --- |
| `/pkg/<name>.amr` | GET/HEAD | **安装包直链**，从 `PKG_DIR`（默认 `/opt/lb/pkg`）读 | `_pkgdir.py:8-9` |
| `/api/admin/pkg/list?base=` | GET | 面板包清单，**返回 name/size/md5/url** | `_release.py:65-70` |
| `/api/admin/pkg/upload?name=<file>` | POST 原始 body | 面板上传安装包 | `_upload_code.py:22-40` |
| `/api/admin/pkg/delete?name=` | GET | 删包；**被 active 发布记录引用则拒删** | `_pkgdel.py:18-30` |
| `/api/admin/release/save` | GET | 写发布记录（version/platform/force/size/md5/url/notes） | `_release.py:84-92` |
| `/api/admin/release/list` | GET | 列发布记录 | `_release_1148.py:87-89` |
| `/app-update?version=&platform=` | GET | **客户端查更新** → `{hasUpdate, latest{version,url,size}, force}` | `_release.py:102` |
| `/healthz` | GET | 存活自检 | `_deploy_lb.py:69` |

- **鉴权**：管理接口用头 **`X-Admin-Key`**，密钥存服务器 `/opt/lb/admin.key`（`_upload_pkgs.py:37-39` 会读回本地）。**属凭据，笔记不记内容。**
- **上传硬约束**：文件名白名单 `^[A-Za-z0-9._-]+\.amr$` 且拒 `..`；上限 `PKG_MAX_UPLOAD`（默认 **64MB**）；**先写 `.part` 再原子 `rename`**，断线不留半个包（`_upload_code.py:22-40`）。
- **平台名历史包袱**：早期把 A 系列（RV1106）错叫 `cvia`，正式名是 `rka`。服务端加 `PLATFORM_ALIAS={"cvia":"rka"}` + `norm_platform()` **双向归一化**；停用同平台旧记录时**必须把历史名一起停**，否则 `cvia`/`rka` 两条同时 `active`，客户端拿到哪条看运气（`_srv_rka.py:1-34`，实测）。

**端口规划**（踩过"两个 app 互相推错包"）：

| 端口 | 实例 | 库/包目录 | 用途 |
| --- | --- | --- | --- |
| `16513` | 三角洲摸金（主） | `/opt/lb` | 直链 + 自动更新 |
| `16523` | 植物大战僵尸1（独立实例） | `server\{db,pkg,logs}` | **必须分库分实例**，否则记录互覆盖 |
| `10195` | 旧端口（已下线，`netinfo.sh` 用来确认"应已不再监听"） | — | 迁移遗留 |
| `10194` | SSH（sshd） | — | 运维入口 |

依据 `笔上植物大战僵尸1\server\README-内置更新器.md:10-11,86-89`、`change_port.sh:3-11,26`、`netinfo.sh`（实测）。

**发布标准流程**：

```powershell
# 0) 前置：包已在服务器 /opt/lb/pkg/，文件名 <appid>.<ver 下划线>-<platform>.amr
# 1) 从 /api/admin/pkg/list 取 url/size/md5 —— 不要在本地拼 url
$env:SRV_HOST='<更新服务>'; $env:ADMIN_KEY='<从 /opt/lb/admin.key 取>'
$env:REL_VERSION='1.1.48'
python _公共开发环境\_tools\_release.py
# 2) 客户端视角复核：/app-update?version=1.1.47&platform=rk 应 hasUpdate=True
```

> `_release.py:3-8` 头部那条注释是本工作区最有价值的一条教训：上一版脚本自己拼 `<base>/<文件名>`，**漏了 `/pkg/` 前缀**，把 404 地址推给所有用户。修法是"服务端既然能算 size/md5/url，就直接用它的返回值，不在本地拼"，与面板「版本推送」页签选文件的效果完全一致。

**实测直链样例**（笔上砖头三平台，纯 JS 包无 `.so`，三份内容相同）：

```
http://<更新服务>:16513/pkg/8001865309001003.1_0_0-rk.amr
http://<更新服务>:16513/pkg/8001865309001003.1_0_0-cvis.amr
http://<更新服务>:16513/pkg/8001865309001003.1_0_0-rka.amr
```

三份均 `246,221 B`、MD5 `0E260C46599C2946CD30CA476F249A05`（`笔上砖头\README.md:69-78`，实测）。

### 4.5 客户端侧自动更新

`client/src/services/game/version.js`：`APP_VERSION` / `APPID` / `PLATFORM` / `UPDATE_BASE='http://<更新服务>:16523'`（可运行时用 `$falcon.__pvzUpdateBase` 覆盖）。

- 链路：标题页 1.5s 后自动查 → `hasUpdate` → 弹窗（`force=1` 无「稍后」）→ `updater.download(url,path)` → `updater.install(path)` → `updater.start(appid)`。
- 落地：`/userdisk/PvZUpdate/update-<version>.amr`（**纯 ASCII 路径**，`updater.download` 会逐级建目录）。
- 依赖：`download` 要 **`/usr/bin/curl`**；`install/start` 要 **`/usr/bin/miniapp_cli`**；原生模块来自包内 `libs/libjsapi_updater.so`。
- 版本比较是**数字比较**（`0.2.10 > 0.2.9`）；失败静默不阻塞，只提示「下载失败（code=x）」，**不自动重试**。

依据 `笔上植物大战僵尸1\server\README-内置更新器.md:45-89`（实测）。

## 5. adb 稳定性与设备连接工程

### 5.1 三套设备入口

| 场景 | 入口 | adb 路径 | 依据 |
| --- | --- | --- | --- |
| 模拟器 | `python scripts\dpctl.py adb …`（自动 connect 15037） | `vmsrc\tools\platform-tools\adb.exe` → PATH | `dpctl.py:41-43` |
| 真机 USB | 裸 `adb` | `D:\platform-tools\adb.exe` / `D:\wenjian\YoudaoPenToolBox_V1\adb.exe` | `tap.ps1:23`、`adb-keepalive.ps1:18` |
| 真机网络 | `ssh -i <key> -p 2222 root@<IP>`（**不过 adb**） | — | `verify-1148.ps1:27-32` |

真机 SSH：key `D:\PROJECT2\_dev\ssh\pen_id`、`-o BatchMode=yes`、曾用 `<笔的局域网IP>:2222`；日志 `/userdisk/wanfeng/<app>.log`（`verify-1148.ps1:18,27-30`）。

### 5.2 `adb-keepalive.ps1`：掉线自愈

背景（脚本自述）：**这台笔的 USB 会莫名断掉**（拔插/息屏/供电波动），每次都要手工重连，打断验证流程（`adb-keepalive.ps1:3-5`）。每 5s 轮一次：

```
adb devices 找 ^(\S+)\s+device$
  ├─ 有 → 记录 ro.product.model + wlan0 IPv4（排查用）
  └─ 无 → 1) adb reconnect offline
          2) 还不行 → adb kill-server; adb start-server，10×2s 轮询等回来
```

日志 `D:\PROJECT2\_dev\adb-keepalive.log`；停止＝删 `_dev\adb-keepalive.stop`；后台跑 `Start-Job { & 'D:\PROJECT2\_tools\adb-keepalive.ps1' }`（`:13-75`，实测）。

### 5.3 adb 会"卡住" → 所有封装都加超时

`verify.ps1` 用 **`Start-Job` + `Wait-Job -Timeout`** 包住每次 adb 调用，超时 `Stop-Job` 返回空（`verify.ps1:49-58`）。**必须这么做**：设备忙时 `adb pull` 偶发长时间无响应，会把整个批处理拖死（`sim-shot.py:5-7` 记录了同一现象，故截图改走 QEMU HMP）。

### 5.4 多设备与唤醒

- 多设备必须 `-s`：`real-tap.ps1 -Serial <SN>` 全程 `& $adb -s $Serial …`（`:12,58-63`）；`adb-keepalive.ps1` 只保证"有一个在线"。
- 真机 SN 历史值：`<SN>`、`Y18-<SN>`（根 `device-capability-Y18-<SN>.md`）。
- **唤醒**：`adb shell cat /tmp/.screen_state`（`screen_on=0` 灭屏）→ `& _tools\key.ps1 -Key KEY_POWER -Times 1 -Dev 0`；另一路 `cat /tmp/wake.bin > /dev/input/event0`（`verify-1148.ps1:59`）。脚本在**安装前**和**启动后**各查一次，灭屏就唤醒再重发 `miniapp_cli start`（`verify.ps1:97-102,123-129`）。

### 5.5 "无线 adb / MTP↔ADB 切换"——负结论

全量检索 `_tools`、各项目 `scripts`、本汇总目录的 `adb tcpip` / `adb connect` / `wireless`：**除模拟器自身的 `adb connect 127.0.0.1:15037` 外零命中**。故真实结论：

> **真机只用 USB adb（+ SSH 2222 走网络），从未落地无线 adb，也没有 MTP↔ADB 模式切换脚本。** 远程调试真机走"SSH + `miniapp_cli`"这条更省事的路（`verify-1148.ps1` 全文示范）。置信度：**实测（检索全库无命中）**。负结论比编一个不存在的流程有用。

## 6. 验证与取证工程（截图/注入/mock 对照）

### 6.1 截图：首选 `miniapp_cli capture`，`dpctl screenshot` 只作回退

| 手段 | 原理 | 坑 | 结论 |
| --- | --- | --- | --- |
| `adb shell miniapp_cli capture /tmp/x.png` + `adb pull` | 应用侧自绘帧导出 | 设备忙时偶发 hang | **首选**，颜色正确 |
| `dpctl screenshot` | QEMU 监视器 `screendump` | **R/B 通道互换** | 回退用，必须交换 R/B |
| 判黑屏 | — | — | **PNG < 8000 字节基本就是黑屏**（正常 >15KB） |

```python
# sim-shot.py：调 dpctl screenshot 后交换 R/B，得到与 miniapp_cli capture 一致的颜色
rr, gg, bb = im.split(); im = Image.merge('RGB', (bb, gg, rr))
```

依据 `笔上植物大战僵尸1\scripts\sim-shot.py:1-13,57-60`、`verify.ps1:145-151`、`笔上砖头\README.md:62`（实测）。

### 6.2 点/滑注入：三条路

**(a) 模拟器 → QMP**（`dpctl tap` 只有 tap，没有 swipe，故有 `scripts\sim-swipe.py`）：

```powershell
python scripts\sim-swipe.py 500 80 100 80 --duration 0.45 --steps 8
```

事件序列照 `dpctl.cmd_tap`：`BTN_TOUCH down` → 起点 `ABS_X/ABS_Y` → **前两个 SYN 只累计 `pkt_count`** → 逐步 `ABS` 产生 dx/dy → 抬起 `btn_up + BTN_TOUCH up`；**整个触摸 >200ms**，否则被 mousedev 启发成 tap-to-click 变二次点击；坐标按 `round(x*32767/w)` 归一化（`sim-swipe.py:8-11,56-91`）。⚠️ `tap` 与 vmgui **抢同一个 QMP(4446)**：先关窗口或 `--display none`（`使用手册.md:156-157`）。

**(b) 真机 → 直接写 `/dev/input/event4` 的 `input_event`（24 字节 = 16B timeval 全 0 + u16 type + u16 code + s32 value）**

| 事实 | 值 | 依据 |
| --- | --- | --- |
| 触摸设备 | `/dev/input/event4` = `sitronix_ts_spi`，协议 B（`EV_ABS`/`EV_KEY`） | `tap.ps1:4-7` |
| 面板范围 | `ABS_MT_POSITION_X 0..279`、`ABS_MT_POSITION_Y 0..935` | `tap.ps1:7` |
| 屏/面板关系 | 屏 936×280，**相对面板旋转 90°**：`panel_x = screen_y`、`panel_y = 935 - screen_x` | `tap.ps1:8-9,38-39` |
| 按下 | `SLOT=0, TRACKING_ID=1, X, Y, PRESSURE=255, BTN_TOUCH=1, SYN` | `tap.ps1:46-54` |
| 抬起 | `SLOT=0, TRACKING_ID=-1, BTN_TOUCH=0, SYN` | `tap.ps1:56-59` |
| 注入方式 | `cat down.bin > /dev/input/event4; sleep <hold>; cat up.bin > /dev/input/event4` | `tap.ps1:76-78` |
| 其它输入设备 | `event0`=rk805 pwrkey（真电源键）、`event3`=gpio-keys（KEY_HOME）、`event4`=触摸 | `key.ps1:10` |

**三个典型坑**：

1. **PowerShell 二维数组被拍平**：`@(@(3,47,0),@(3,57,1),…)` 被 PS 拍平成一维，**静默产生畸形事件** → 表现为"坐标丢失"。正解：**平行扁平数组** `$dt/$dc/$dv` 按下标拼（`tap.ps1:13-15,47-49`）。
2. **`send_event` 工具不能用来 tap**：只发压力与 `BTN_TOUCH`，**从不发坐标**（`tap.ps1:10-11`）。
3. 排错姿势：先跑 **`probe-touch.ps1`** 探针——把一批独特 code 写进 `event4`，同时 `evtest` 抓驱动真正吐出的事件，逐 code 判 `PASSED/DROPPED`（`:44-67`）。"先验证通道再写业务脚本"值得推广。

**(c) 按键注入**：`key.ps1 -Key KEY_W|KEY_UP|KEY_POWER|KEY_HOME -Dev 0|3|4`，press/release 各 `EV_KEY+SYN`（`key.ps1:41-46`）。目的：`sitronix_ts_spi` 也上报 `KEY_*`，试试能否走到"非触摸形状"的代码路径（`:3-5`）。

### 6.3 浏览器 1:1 mock 对照（最便宜的构图验收）

先在浏览器按目标 CSS 尺寸做 1:1 mock 逐尺寸截图，再上设备：`960×266`/`960×287`（主流真机逻辑尺寸）、`936×280`（部分机型物理尺寸）、`560×170`（模拟器 a6pro，比例不同只验不崩）。依据 `笔上砖头\README.md:9,123`（`docs/verify/mock-*.png` 即产物）。

### 6.4 验证报告的固定写法（可直接抄）

| 要素 | 约定 |
| --- | --- |
| **判据先行** | 脚本开头就写"**唯一判据是日志里的哪一行**"。例：`[native] 平台=rk \| Eric.Shell=function \| updater: download=function …`；`keys` 出现五个名字＝修复成功，`keys=[空]`＝还有别的原因（`verify-1148.ps1:1-15,65-79`） |
| 分步编号 | `[1] 设备 → [2] 构建 → [3] 安装 → [4] 启动 → [5] 点击 → [6] 截图 → [7] 日志`（`verify.ps1:67-164`） |
| 机器可读结论 | **最后一行 `PASS`/`FAIL`，退出码 0/1**，便于串接（`verify.ps1:169-181`） |
| 产物 | `_dev\verify-<tag>.png` + `.log`；模拟器侧 `docs\verify\sim-<name>.png` + `sim-verify.json` |
| 断言样例 | 截图 `<8000` 判黑屏；日志搜 `TypeError/ReferenceError/is not a function/undefined is not/EX /crash`（`verify.ps1:151,158-161`） |
| 重试而非假设 | `install` 重试 12 次等 `"ret":0`、`start` 8 次；**冷启动 miniapp 守护进程比 adb 晚就绪，首次必 Error connect**（`sim-verify.ps1:9-10,78-98`） |

### 6.5 无设备也能测：stub `$falcon`

`wifi-login\test\run-cvi.mjs` 是范式：把 `globalThis.$falcon` 整个 stub（`env.custom.wifiSsid` + `jsapi.http.request` 换 handler），用 `node:assert` 断业务逻辑（`:1-32`）。同理 `pstore-check-*.mjs`/`static-check.mjs`/`test-engine.mjs` 都在"把设备从循环里摘出去"。**能离线断言的就别上设备。**

## 7. 批处理脚本约定与命名

### 7.1 命名约定

| 对象 | 约定 | 实例 |
| --- | --- | --- |
| 交付包（PStore/直链） | **`<appid>.<版本点换下划线>-<target>.amr`** | `8001865309001007.1_1_48-rk.amr`（`_release.py:10`） |
| 构建中间产物 | `dist/<appid>.<版本带点>-<target>.amr`（口径不同，注意） | `8001865309001004.0.3.27-rk.amr`（`build-amr.mjs:370`） |
| 构建器原始产物 | `client/<appid>.<版本下划线>.amr` | `8001865309001003.1_0_0.amr`（`build.ps1:56`） |
| 直链 | `/pkg/<上述交付包名>` | `/pkg/…-cvis.amr` |
| 验证产物 | `_dev\verify-<tag>.{png,log}`、`docs\verify\`、`docs\verify\sim-verify.json` | — |
| 临时/一次性 | `_temp\`、`_tools\_xxx.mjs`（前缀 `_`＝草稿，别当正式入口） | — |

> ⚠️ **点/下划线不一致是真实混乱源**：`pstore-publish-0.3.27.mjs:48-49` 里本地文件用点（`…0.3.27-rk.amr`），传给 `uploadPackage` 的**上传文件名**却写成 `…0_3_14-rk.amr`——版本与文件名不符，属 bug 苗头。发布前一定用同一变量生成两处（实测）。

### 7.2 语言分工（按"跑在哪"选）

| 扩展名 | 用在哪 | 例子 |
| --- | --- | --- |
| `.ps1` | Windows 本机：构建、adb 注入、验收、包校验 | `build.ps1`、`tap.ps1`、`verify.ps1`、`verify-package.ps1` |
| `.cmd` | 只做入口分发，且**必须 ASCII** | `dev-env.cmd`、`run-vm.cmd`、`ssh-vm.cmd` |
| `.mjs` | HTTP/JSON 编排 | `pstore.mjs`、`build-amr.mjs`、`pstore-publish-*.mjs` |
| `.py` | 服务端运维（paramiko）、模拟器控制、取证图像分析 | `dpctl.py`、`_deploy_lb.py`、`sim-shot.py`、`sim-swipe.py` |
| `.sh` | **远端 Linux** 上跑（`set -e`/`systemctl`/`ss -lntp`） | `deploy_panel.sh`、`change_port.sh`、`netinfo.sh` |

### 7.3 五条硬约定

1. **默认 dry-run**：上传/发布必须显式 `--apply`；`_release_1148.py` 缺 `PKG_BASE_URL` 时**只体检不写入**（"避免在不知道下载地址的情况下把错地址推给所有用户"，`:12-13`）。
2. **地址/密钥走环境变量**：`SRV_HOST/SRV_PORT/ADMIN_KEY/PKG_BASE_URL/REL_VERSION/REL_FORCE`；注释明写"服务器迁移后 IP/端口可能会变，不要写死"（`_deploy_lb.py:8-14`）。
3. **部署四步不能省**：备份 → 上传 `.new` → 远端语法检查 → 替换重启 → `/healthz`；语法不过**不动线上文件**（`_deploy_lb.py:38-58`）。
4. **原子写**：上传先 `.part` 再 `rename`；代码先 `.new` 再 `mv`。
5. **幂等**：`bootstrap.py` 每步"已有就跳过、可反复跑"；`deploy_panel.sh:14-17` 用 `grep -q … || sed -i` 保证重复执行不重复加行。

### 7.4 根目录 `*.py`（55 个一次性脚本，按首 3 行 import + 硬编码路径归类，不逐个读）

| 类别 | 代表 | 干什么 |
| --- | --- | --- |
| A. 截图取色/字形测量 | `textcolor`、`colruns`、`components`、`bg_sample`、`grid`、`crop*`、`measure_*`、`fonttest`、`font_date` | PIL/numpy(+scipy `ndimage`) 读 PNG，统计颜色游程、切连通块、量字宽字高 → **可复用的取证手法** |
| B. 存档 JSON 校验/改写 | `set_danger5`、`set_all_d5_clear`、`set_real_history`、`verify_d5`、`dist_stats`、`inspect_stats`、`recheck`、`map_*`、`hash_test` | 读写 `Brotato` 存档并重算校验字段 |
| C. 修图合成 | `edit2`、`edit_month`、`edit_steam` | PIL 重绘文字回贴截图 |
| D. 二进制串搜索 | `find_flag`、`pck_chars`、`search_hist*` | 在 `.pck`/二进制里正则搜串 |

结论：**只有 A 类是本事，B/C/D 与词典笔无关**，别当工具链（实测）。

## 8. 症状→原因→处置（流水线故障）

| 症状 | 原因 | 处置 | 依据 | 置信度 |
| --- | --- | --- | --- | --- |
| `No such module: http_parser` | 用 Node 17+ 跑 aiot-vue-cli | 换回 `_tools\node-v16.20.2-win-x64\node.exe` 绝对路径 | `build-amr.mjs:5-8` | 实测 |
| `找不到 aiot-vue-cli` / `Cannot find module` | `client\node_modules` junction 断了 | 重建 junction 指向 `许愿池-WishPool\wish-pool`；先跑 `dev-env.cmd check` | `build.ps1:25`、`dev-env.cmd:51` | 实测 |
| `aiot-cli 退出码 N` | 构建器内部失败（子集越界/页面未注册/语法） | **改用 `-Mode dev`（`-p`，不压缩）** 重跑拿完整堆栈 | `build.ps1:46-47` | 实测 |
| `打包未产出 .amr` | 产物落别处 / 构建静默失败 | 看 `dist\build.log`；确认 cwd 是 `client\` | `build.ps1:53-54` | 实测 |
| 包 <1KB 或装机黑屏 | 打包不完整 | `verify-package.ps1` 直接判失败 | `:20` | 实测 |
| cert size/md5 不符 | 事后动过包内文件 | **重新构建**，别手改包；校验脚本就是拦这个 | `:41-55` | 实测 |
| cvis/rka 装机后原生模块加载失败 | `client\libs` 混进 rk 的 aarch64 `Eric/panet` | 每 target 构建前清 `libs\*.so`；校验脚本有断言 | `build-amr.mjs:200-203` | 实测 |
| rk 包在线更新失效 | 为瘦身删了 `Eric.Shell` | rk **恒为 Eric+panet+updater**，不瘦身 | `:192-193` | 实测 |
| **QEMU 起不来、无 `serial.log`** | 模拟器目录是中文路径 | 用 ASCII junction `D:\sim_ws`（或让其自动建） | `sim-verify.ps1:7-8` | 实测 |
| 模拟器黑屏/花屏 | 显示后端不对（早期 virtio-gpu 不 flush、`/dev/fb0` 全 0） | 用 `bochs-display`；`dpctl sh -c "ls /dev/fb0"`；`DICTPEN_TRACE=virtio_gpu*` 看 `res_flush` 是否增长 | `README.md:103-108,135-137` | 文档+实测 |
| 开机约 1 分钟自动关机（提示低电量） | 电量伪造没生效 | `dpctl sh -c "cat /sys/class/power_supply/battery/capacity"` 应为 **80**；否则查包 `[adapt].battery` 与 initramfs 版本 | `使用手册.md:302-304` | 文档 |
| 点击没反应 | 状态盘被 `corefile` 堆满 | `dpctl sh -c "ls /userdisk/corefile \| wc -l"` ≤500；`down`→`up --rescue`→清 `/userdisk/corefile/*` | `使用手册.md:306-309` | 文档 |
| `dpctl tap` 连接失败 | vmgui 在前台抢 QMP 4446 | 关窗口或 `--display none` | `使用手册.md:156-157` | 文档 |
| `dpctl up` 报"该平台 runtime 未实现" | 包的 runtime 框架还没写（CV18xx/RK 系） | 换支持的包（a6pro/x7 走 `rv1106-linux-erofs`）；要支持得照《固件包开发教程》写 runtime | `使用手册.md:123-126,333-335` | 文档 |
| `adb shell` 报 auth 失败 | adb 认证标记没建 | **统一走 `dpctl adb …`**（自动建 `adb_keys`+`/tmp/.adb_auth_verified`+connect） | `sim-verify.ps1:11`、`README.md:113-116` | 实测 |
| `install` 首次 `Error connect` | 冷启动时 miniapp 守护进程比 adb 晚就绪 | 重试到 `"ret":0`（脚本 12 次×5s） | `sim-verify.ps1:9-10,80-86` | 实测 |
| adb 长时间不返回 | adb 偶发 hang | `Start-Job`+`Wait-Job -Timeout`，超时 `Stop-Job` | `verify.ps1:49-58` | 实测 |
| 设备莫名离线 | USB 供电/息屏/拔插 | `adb-keepalive.ps1` 后台常驻：`reconnect offline`→`kill-server/start-server` | `:34-54` | 实测 |
| 截图红蓝反了 | `dpctl screenshot` 走 HMP 的 R/B 互换 | 交换 R/B（`sim-shot.py`）或改用 `miniapp_cli capture` | `sim-shot.py:57-60` | 实测 |
| 截图"黑"但没黑 | 设备息屏 / 拍早了 | 先查 `/tmp/.screen_state`；`<8000` 字节才是真黑 | `verify.ps1:123-129,151` | 实测 |
| SSH `Connection refused` | VM 没起 / 还在开机 | `run-vm.cmd` 后 `dpctl wait`（开机约 2 分钟） | `ssh-vm.cmd:37-38` | 文档 |
| SSH `Permission denied` / `UNPROTECTED PRIVATE KEY FILE` | 用错 key / 私钥权限太宽 | 只用 `tools\ssh\id_devvm`；重跑 `bootstrap.py --only ssh-key`（内部 `icacls` 收紧） | `ssh-vm.cmd:13,39`、`使用手册.md:326-328` | 文档 |
| SSH `PTY allocation error` | guest 没挂 `devpts`，dropbear 拒绝要终端的登录 | `build-initramfs.py` 后 `down`+`up`；**远程单条命令不需要 pty**（所以 `dpctl sh` 好使、交互 shell 不行） | `ssh-vm.cmd:41-46` | 文档 |
| **`HOST IDENTIFICATION HAS CHANGED`** | 多机型共用 `127.0.0.1:2222` 而每包一把 dropbear 密钥；且 `UserKnownHostsFile=NUL` 在 Git-Bash/MSYS 的 ssh 下会被建成**真文件** `NUL`，长期残留旧密钥 | `dpctl up` 每次启动**清空** `vm\known_hosts_devvm`；known_hosts 必须给**真实文件**，不能写 `NUL` | `dpctl.py:92-97` | 文档（血泪注释） |
| 直链 404 | 地址少了 `/pkg/` 前缀 | url 一律取 `/api/admin/pkg/list` 返回值，不本地拼 | `_release.py:3-8` | 实测 |
| 面板删包 `in_use` | 该包正被 active 发布记录引用 | 先下架那条记录再删 | `_pkgdel.py:18-30` | 文档 |
| 客户端更新拿错包 | `cvia`/`rka` 双 active；或两 app 共用 16513 同库 | 停用旧记录时**连历史别名一起停**；一个 app 一个端口/库 | `_srv_rka.py:26-34`、`README-内置更新器.md:10-11` | 实测 |
| PStore 上传 401/403 | token 过期（30/90/180 天）或被**改密码自动吊销** | 重新建令牌，写 `_temp\pstore_token.txt`（内容不入库/不入笔记） | `pstore-tokens.js:1-8` | 文档 |
| PStore 上传被拒 | 表单 `version`/`appid` 与**包内 manifest** 不一致 | 服务端必拒；发布页会提前拦"包内版本是 X，和上面填的 Y 不一致" | `publish-grid.js:113-118` | 文档 |

## 附：关键坑 TOP10

1. **Node 必须 16**。17+ 直接 `No such module: http_parser`；本机 `node` 还不在 PATH，一律写绝对路径。（`build-amr.mjs:5-8`）
2. **不联网装包，靠 junction**：`client\node_modules`→`许愿池-WishPool\wish-pool`，预检第一条就查它。（`build.ps1:9,25`）
3. **QEMU 不能碰中文路径**：写不出 `serial.log` 就起不来 → 一律走 ASCII junction `D:\sim_ws`。（`sim-verify.ps1:7-8`）
4. **adb 端口是 15037，不是 5555**：刻意避开 5554–5585 探测段。（`dpctl.py:78`）
5. **`dpctl screenshot` 的 R/B 是反的**：要准色用 `miniapp_cli capture`；`<8000` 字节＝黑屏。（`sim-shot.py:57-60`）
6. **多平台出包必须先清 `libs\*.so`**，否则 arm32 包混进 aarch64 `Eric/panet`，原生模块就废。（`build-amr.mjs:200-203`）
7. **发布 url 不要本地拼**：漏 `/pkg/` 就把 404 推给所有用户，取 `/api/admin/pkg/list` 的 `url`。（`_release.py:3-8`）
8. **`cvia` 是 `rka` 的历史错名**：服务端要双向归一化，停用旧记录时把别名一起停。（`_srv_rka.py:1-34`）
9. **PowerShell 二维数组会被拍平**，`input_event` 就被静默写坏：坐标注入必须平行扁平数组 + 先跑 `probe-touch.ps1` 探针。（`tap.ps1:13-15`）
10. **凭据明文躺在仓库里**：`_tools\_remote.psm1`、`_ssh_run.ps1`、`_probe_server.ps1`、`_deploy_lb.py`、`_upload_pkgs.py`、`_srv_check.py`、`_panelinfo.py`、`pstore_login2.py` 都有 SSL/SFTP/门户密码与 IP 硬编码；`deploy_panel.sh` 还把 `admin.key` 打到终端；所有 PStore 脚本都关了 TLS 校验。**这是本工作区最该整改的一条**——本笔记因此只记路径与用途。（实测）

## 附：可复用命令清单

```powershell
# ---------- 环境自检 ----------
powershell -ExecutionPolicy Bypass -File scripts\dev-env.cmd check
& 'D:\PROJECT2\_公共开发环境\_tools\node-v16.20.2-win-x64\node.exe' -v

# ---------- 构建 ----------
node scripts\build-amr.mjs                                  # rk 单包
node scripts\build-amr.mjs --targets rk,cvis,rka            # 三平台
powershell -ExecutionPolicy Bypass -File scripts\build.ps1 -Mode dev      # debug（有堆栈）
powershell -ExecutionPolicy Bypass -File scripts\verify-package.ps1      # 结构+cert 校验

# ---------- 模拟器 ----------
cd D:\PROJECT2\_公共开发环境\_sim\vmsrc
python scripts\dpctl.py packs
python scripts\dpctl.py up --pack a6pro
python scripts\dpctl.py wait --adb
python scripts\dpctl.py status
python scripts\dpctl.py screenshot --out vm\screen.png --zoom 2
python scripts\dpctl.py tap 280 85
python scripts\dpctl.py sh -c "uname -a"
python scripts\dpctl.py down
python scripts\sim-swipe.py 500 80 100 80 --duration 0.45 --steps 8   # 在 vmsrc 内跑
python scripts\sim-shot.py docs\verify\shot.png --zoom 2              # 自动纠正 R/B

# ---------- 装到设备（模拟器/真机同一套）----------
adb connect 127.0.0.1:15037
adb push dist\<appid>.<ver>-rk.amr /data/tmp.amr
adb shell miniapp_cli install /data/tmp.amr
adb shell miniapp_cli start <appid>
adb shell miniapp_cli capture /tmp/screen.png && adb pull /tmp/screen.png shot.png
adb shell miniapp_cli uninstall <appid>

# ---------- adb 保活 / 唤醒 ----------
Start-Job { & 'D:\PROJECT2\_tools\adb-keepalive.ps1' }
Get-Content D:\PROJECT2\_dev\adb-keepalive.log -Tail 20
& 'D:\PROJECT2\_tools\key.ps1' -Key KEY_POWER -Times 1 -Dev 0
powershell -ExecutionPolicy Bypass -File scripts\real-tap.ps1 -ScreenX 468 -ScreenY 140 -Serial <SN>

# ---------- 一键验收 ----------
& 'D:\PROJECT2\_tools\verify.ps1' -Build -Tag fix1
& 'D:\PROJECT2\_tools\verify.ps1' -Tap 340,190
pwsh -File 'D:\PROJECT2\_tools\verify-1148.ps1' -Install

# ---------- PStore 发布（先预检，再 --apply）----------
node _临时与备份\_temp\pstore_publish_brick.mjs
node _临时与备份\_temp\pstore_publish_brick.mjs --apply
node _临时与备份\_temp\pstore_publish_variants.mjs --apply
node _公共开发环境\_tools\_pstore_inspect.mjs <邮箱> <密码>    # 只看 inspect
node _公共开发环境\_tools\_pstore_verify.mjs  <邮箱> <密码>    # 复查记录/审核状态

# ---------- 16513 发布 / 复核 ----------
$env:SRV_HOST='<更新服务>'; $env:ADMIN_KEY='<从 /opt/lb/admin.key 取>'; $env:REL_VERSION='1.1.48'
python _公共开发环境\_tools\_release.py
curl.exe -I "http://<更新服务>:16513/pkg/<appid>.<ver>-rk.amr"
curl.exe "http://<更新服务>:16513/app-update?version=1.1.47&platform=rk"
curl.exe "http://<更新服务>:16513/healthz"

# ---------- 本机起独立更新实例（联调）----------
powershell -ExecutionPolicy Bypass -File server\start-update-server.ps1 -Port 16523
powershell -ExecutionPolicy Bypass -File server\publish-update.ps1 `
    -Server http://127.0.0.1:16523 -Amr dist\8001865309001004.0.2.0-rk.amr -Version 0.2.1 -Platform rk -Notes test
Invoke-RestMethod 'http://127.0.0.1:16523/app-update?version=0.2.0&platform=rk'

# ---------- 服务端运维（远端 Linux）----------
ssh -p 10194 root@<host> 'systemctl is-active delta-lb; ss -lntp | grep 16513; tail -20 /opt/lb/server.log'
bash deploy_panel.sh   # 语法检查 → 补 systemd 环境变量 → 重启
bash change_port.sh    # 改 PORT=16513 并重启 + 自检
bash netinfo.sh        # sshd/监听/路由/出口IP/防火墙 一次看全
```

## 附：覆盖清单

| # | 范围 | 读了什么 | 状态 |
| --- | --- | --- | --- |
| 1 | `_sim` | `全系列模拟器进展.md`(全文)；`vmsrc\README.md`(597 行，读能力表/dpctl/端口/adb/持久化/GUI/换机型/固件包/分发/已知问题)；`docs\使用手册.md`(340 行全文)；`console/run-vm/stop-vm/ssh-vm.cmd`(全文)；`dpctl.py`(docstring+常量+argparse 全表)；`packs\a6pro\pack.toml`；`packs\{a6pro,a7pro,almond}` 文件清单；`vm\` 截图体积对比 | ✅ |
| 2 | `_tools` | `.pstore-token`(仅长度/用途)；`adb-keepalive.ps1`；`pstore.mjs`；`_pstore_{upload,inspect,verify,record,login}.mjs`；`_release.py`、`_release_1148.py`、`_upload_pkgs.py`、`_upload_code.py`、`_deploy_lb.py`、`_srv_rka.py`、`_pkgdir.py`、`_pkgdel.py`、`_srv_check.py`、`_panelinfo.py`；`tap.ps1`、`mk_swipe.ps1`、`probe-touch.ps1`、`key.ps1`；`verify.ps1`、`verify-1148.ps1`；`_remote.psm1`、`_ssh_run.ps1`、`_probe_server.ps1`；`change_port.sh`、`netinfo.sh`、`deploy_panel.sh`；`node-v16.20.2-win-x64\`、`pnpm-store\`、`dfitems\`；`_` 前缀一次性脚本按名归类 | ✅ |
| 3 | `_load`/`_tc`/根 `_tools` | `_load\zigcache`；`_tc\aarch64--glibc--stable-2018.11-1`(bin/README/summary.csv/relocate-sdk.sh)；`_tools\aarch64-toolchain\…` | ✅ |
| 4 | 根 `scripts` | `sim-swipe.py`(全文) | ✅ |
| 5 | 根 `*.py` | 55 个按 import + 硬编码路径归类（A/B/C/D），不逐个读 | ✅ |
| 6 | `_临时与备份\_temp` | `pstore_publish_brick.mjs`、`pstore_publish_variants.mjs`、`pstore_verify_brick.mjs`、`pstore_login2.py`、`pstore-tokens.js`、`pstore-publish-grid.js`(字段/ABI/校验规则段)、`pstore-core.js`(grep)；**只读未改动** | ✅ |
| 6b | `_temp\`(并行临时目录) | **只看目录名**：`caps / docs_* / h3c-research / posc / pvz / pvz-mini / realcap / turboscribe_*` + `check_before.png / pen-now*.png / verify_device*.sh`；**未读内容、未改动** | ✅ |
| 7 | 各项目 `scripts\` 横向样本 | `笔上砖头`: `build.ps1`、`verify-package.ps1`、`real-tap.ps1`；`笔上植物大战僵尸1`: `dev-env.cmd`、`build-amr.mjs`(head+libs+target 段)、`verify-package.ps1`(grep 判据)、`sim-verify.ps1`、`sim-shot.py`、`pstore-publish-0.3.27.mjs`、`pstore-check-pvz.mjs` + `server\`(`publish-update.ps1`、`start-update-server.ps1`、`README-内置更新器.md`)；`wifi-login\test\run-cvi.mjs`(head) | ✅ |
| 8 | 相邻笔记对齐 | `源笔记\A-平台与框架.md`(前 60 行，仅对齐格式与术语) | ✅ |
| 9 | 未做（约束） | 未跑构建、未连 adb、未启模拟器、未执行任何 `.ps1/.mjs`、未修改原有文件、未记录任何凭据内容 | ✅ |
