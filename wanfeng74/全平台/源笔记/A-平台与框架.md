# 源笔记 A：平台与框架（POSC / Falcon MiniApp）

> 范围：`posc-docs/` 全部章节 + `参考文档/` 官方与准官方文档。路径相对 `D:\PROJECT2`。
> 标注：**文档**＝官方明确写的；**实测**＝带真机验证记录的；**推测**＝逆向/字节码推断、无文档确认。

## 0. 一句话结论

POSC MiniApp = **QuickJS（20200705）+ Vue 2.6.12 的一个子集 + 自绘 UI（Skia/OpenGL）+ 系统 JSAPI**。它不是浏览器：无 DOM API、无 `display:flex` 声明、无 `em/rem/pt`。构建链 `aiot-vue-cli`（命令 `aiot-cli`）打 `.amr`（本质 zip：`*.js.bin` + `manifest.json`）。**绝大多数「莫名黑屏」不是逻辑 bug，而是越过了子集边界**：静态 import 原生模块、`v-bind:style` 对象语法、`render(h)`、div 层级过深。

依据：`posc-docs/aboutfile.md`、`参考文档/6a68678ed058702606960911_POSC-MiniApp-开发文档.md:84-97`

## 1. 开发环境与工具链

| 项 | 结论 | 依据 |
| --- | --- | --- |
| Node | 建议 **v16 稳定**（v18 亦可）；**Node 24 撞 aiot-cli 的 http_parser** → shim `node <dictpen>/apps/aiot.js -q -p` | `quick/env.md`、`pstore/GUIDE.md:119-123`（实测） |
| 包管理/脚手架 | `npm i -g cnpm --registry=https://registry.npmmirror.com`；`cnpm i aiot-vue-cli -g`；`aiot-cli -V` 验证；锁版本 `@1.0.23`；报 `Cannot find module 'request'` → `cnpm install -g request semver prompts pump`；**真机更新需 aiot-cli ≥1.0.6**（`aiot-cli check`） | `quick/env.md:28-83`、`faq/env.md`、`system_env_compile/update.md:16-20` |
| VSCode 插件 | 建工程/编译 debug+release/模拟器实时预览/推设备；Workspace Path 不配默认 `~/haasui-works`；**工程目录名必须连续英文字符** | `quick/vscode.md` |
| 模拟器 | Win 可用（`.\appx.exe`）；Mac 需在安全性与隐私放行 `appx`、`libSDL2-2.0.0.dylib`；Ubuntu 版文档自述「无法启动」（需 `libsdl2-dev`）；插件 Simulator Path 必须指到 **.exe 上一级** | `quick/env.md:86-99`、`app/simulator/attention.md`、`faq/env.md:15-21` |

| 场景 | 命令 | 说明 |
| --- | --- | --- |
| 建工程 | `aiot-cli create <name>` → `cd` → `cnpm install` | — |
| Debug 包 / 只编译 | `cnpm run build` = `aiot-cli -p` / `cnpm run build:dev` = `aiot-cli` | 前者不压缩、有完整堆栈、可推设备，产物 `.falcon_/{appId}.amr`；后者不生成 bin、不打包（看堆栈最快） |
| Release | `cnpm run build:prod` = `aiot-cli -c -q -p` | 压缩混淆+bin+打包；性能最好内存最低 |
| 模拟器 / 浏览器 | `cnpm run build:simulator` = `aiot-cli simulator ./` / `aiot-cli preview` | 热预览，Ctrl+C 停 |

**`-c` 压缩 → JS 变一行且符号混淆，无法定位堆栈；`-q` 用 qjsc 预编译成 bin；`-p` 打包成 amr。** 依据：`quick/commandline.md`、`debug/chrome/app.md:12-31`

## 2. 工程结构与构建产物

- `package.json`：`appid`（**80 开头 12 位**，插件自动生成）、`version`、`icon`、`quickjs{version:"20200705",bigNum:false}`、**`single-js-bundle` 必须 `false`（true 黑屏）**、`scripts`、`dependencies.falcon-ui`；付费应用加 `pstore.isPaid/licenseProfiles`。
- `app.json`：`pages{name:path}`（**必须有 `index`**；key 即 navTo 的页面名；可指 `.js`（继承 `$falcon.Page`）或 `.vue`）、`options.alias`、`options.style{lessPaths,themeCustom,themes}`、`props.Preload`（开机预启动，**仅系统级应用**）。**页面未在 app.json 注册 → 不打包且构建直接失败。**
- 目录：官方脚手架 `src/{pages,components,styles,app.js,app.json,base-page.js}` + `resources/cfg.json` + `api-mock/` + `libs/`（脚手架默认不建）；原生扩展项目 `native/src/<Module>/` + `ui/` + `tools/build.sh` + `.github/workflows/build.yml`（`practice/dev-standards.md:19-40`）。
- **`.amr` = zip**：`manifest.json`（`appName/version/appid/icon/quickjs/cert{文件:{size,md5}}`）+ `app.js.bin` 或每页一个 `*.js.bin` + `images/` + `libs/<arch>[-<sku>]/*.so`。PStore 付费会**追加** `signature/pages` 到 manifest（不整体覆盖，否则丢 appName/icon）。验证 `unzip -l` / `file` / `cat .falcon_/manifest.json`。
- **`miniapp_cli`**（需 `cfg.json` 开 `debugger.enable`）：`install <绝对路径>` / `uninstall <appid>` / `start <appId> [page]` / `debugApp <appid>` / `capture <path>/a.png` / `memoryUsage|memoryUsageGC|dumpMemory`（→`/tmp/httpdump.snapshot`）/ `beginMonkey|stopMonkey` / `startService <appId> <svc>`（需 API≥5，第三方被拒见 §9）。

依据：`…开发文档.md:211-266,1826-1869`、`faq/alias.md`、`falcon/am.md:16-27`、`quick/cli.md`、`youdao_dictpen_app_dev_guide.md:70-125`

## 3. 运行时与生命周期

| 层级 | 入口 | 生命周期 | 关键点 |
| --- | --- | --- | --- |
| App | `app.js` 导出 `class App extends $falcon.App` | `onLaunch/onShow/onHide/onDestroy` | 构造只一次；`onLaunch` 里 `setViewPort()` |
| Page | `pages/x/x.js` 继承 `$falcon.Page`，或 app.json 直接指 `.vue`（框架自建 Page） | `onLoad→onShow→onHide→onUnload`，重入 `onNewOptions` | `onLoad` 里必须 `setRootComponent(Vue组件)` |
| 组件 | Vue 组件 | Vue 2 标准 | `this.$app / this.$page / this.$falcon` |

- **`$falcon`**（每应用一实例）：`App/Page`、`env`、`$app`、`jsapi`、`on/off/trigger`、`navTo/closeApp/closePageByName/closePageById`、`getPage()`、`useDefaultBasePageClass()`。**`$app`**：`$meta/launchOptions/finish()`。**`$page`**：`$root/$pageName/$pageId/loadOptions/newOptions`（只留最后一次）`/setRootComponent()/finish()/$animation/$dom/$npage`。
- **全局**：`$workspace`（amr 安装目录，拼 `assets` 用它）、`$dataDir`、`$appid`。**`$falcon.env`**：`platform`(Darwin/Linux/Windows)、`version`、`apiVersion`(int)、`deviceModel`、`deviceWidth/Height`。**没有 DOM，量尺寸只能靠它或父组件传。**
- 路由：`navTo("pageName",{...})` / `"falcon://HOME/index"`（Category）/ `"falcon://<appid>/index"`（应用间，不推荐），目标页 `onLoad(options)` 收参；**`closeApp/closePageByName/closePageById` 文档明确「系统级应用才可有权限执行」**，普通应用退出用 `$app.finish()`。应用栈 `am`：`getTopApp/moveToBack/hide/closeApp/hasWindowFocus/isAttachedToWindow` + `on('topApp'|'windowAttachState')`，动其他应用需系统权限。Category 全集 `HOME`(桌面)/`GUIDE`(首启向导)/`TOP_PANEL`(下拉菜单)/`SCANTRANS`(扫描查词)——**下拉菜单本身就是普通 miniapp，靠 `TOP_PANEL` 登记被实例化**（`12-system-behavior-suppression.md:43-63` 实测）。
- 事件三套别混：① 组件/DOM `@click/@longpress`（+touchstart/move/end）；② 全局 `$falcon.on(name,cb)/off(name[,cb])`，`trigger` 只作用本应用，**off 不传 cb 会注销该 name 下本应用全部监听**；③ 模块 `$falcon.jsapi.<mod>.on('evt',cb)` 返回 **token**、`mod.off(token)`。左滑：`$page.$npage.setSupportBack(false)` + `$npage.on('backpressed',cb)`。页面模块：`$page.$dom.getComponentRect(ref)`、`scrollToElement(ref,{smooth,offset})`。

依据：`app/life.md`、`app/global.md`、`jsapi/env/global.md`、`app/event/*.md`、`app/modelUse/use.md`

## 4. UI 组件与 CSS 能力边界（踩坑高发区）

| 组件 | 硬约束 |
| --- | --- |
| `<div>` / `<text>` | div：**默认不可滚动**、**层级建议 ≤14 层**、不要直接放文本；text：不支持子组件、首尾空白被吞（需数据绑定）、`marquee` 需配 `lines:1` |
| `<image>` / `<image-frame>` | image：**width/height/src 缺一不渲染**，`resize: cover|contain|stretch`(默认)，支持 `file://`；image-frame：**只能本地序列帧**，不支持网络 |
| `<scroller>` | **必须显式宽高**（或 `position:absolute`）；`scroll-direction` 与 `flex-direction` 必须同向；`scrollstart/scrollend` **H5 不支持** |
| `<input>` / `<textarea>` | input：**不支持 `click` 事件**（监听 `input`/`change`）、只支持 password/文本、**不能 `this.$el.value=''` 改写**；textarea：**`softInputEnable` 默认 false，不设不弹软键盘**、`showCursor` 默认 false |
| `<canvas>` / `<richtext>` / `<lottie>` | canvas 默认 300×150、`createCanvasContext(ref)` 与 `getContext('2d')` 两入口都要兜；richtext 子节点只允许 `<span>/<br>/<image>` 且**自身不能嵌套**、子节点样式仅有限继承；lottie **json 只能本地**、**不支持 image/text/mask** |
| `<modal>` / `<qrcode>` / `<slider>` / `<seekbar>` | modal：**应用在后台也能弹**、`floating=false` 时后页走 onHide 且不可见、`focusable`(alert true/toast false)/`cancelable`/`touch-through`；qrcode：`value` 必填、`level L/M/Q/H`；slider：`vertical` 初始化后不可改、`scale-factor (0,1]`；seekbar：`step` 须 >0 且整除 `(max-min)` |

**CSS 只支持一个子集**

| 类别 | 支持 | **不支持 / 坑** |
| --- | --- | --- |
| 单位 | `px rpx % vw vh` | **`em/rem/pt`**；**`px` 不可省略**（省了 H5 不渲染） |
| 布局 | Flexbox 是**默认且唯一**模型 | **`display:flex` 不需要也不支持**；`order/flex-flow` 不支持；`flex` **只吃数字**（`flex:1 0 auto` 无效）；无 `flex-shrink/basis` |
| 定位 | `relative`(默认)/`absolute`/`fixed`/`sticky` | `practice/tutorial.md:17` 说**没有 sticky** → 与 flex.md 冲突，**待验证** |
| 盒模型 | `box-sizing` 默认 **border-box**；`overflow` 默认 **hidden**；四边 padding/margin/border(solid/dashed/dotted)/radius | 邻接边 radius 与 width 不一致时曲线不平滑 |
| 背景 | `linear-gradient` **只两色**、方向只 6 种 | **`radial-gradient` 不支持**；**`background` 简写不支持**；`background-image` 覆盖 `background-color` |
| 过渡/变换 | `transition-property` 白名单 9 项；`cubic-bezier`；translate/scale/rotate(X/Y/Z)、`transform-origin`(仅 2D) | **transition 不允许多属性连写**（`width 2s linear, height 1s` 打包报错）要拆多 class；**无 `perspective`**；**native 端复原不能删 transform，必须设反变换** |
| 文本/字体 | color/font-size/-style/-weight/text-align/line-height/lines/text-overflow/word-wrap/font-family；系统级 `fonts.xml`，`font-family: PuHuiTi` 可用、`falcon-icons` 图标字库 | `font-weight` Android 只认 400/700，`lighter/bolder` 不支持；`text-decoration`/`text-overflow` **只对 `<text>`**；**`line-height==font-size` 会截断**；**App 不能自定义字体** |
| Less | `<style lang="less">` | `@import` 不能用 `@` 开头缩写路径 |

依据：`app/ui/*.md`（15/15）、`app/css/css-base|text|font|less|css-animation|theme.md` + `common/*.md`、`…开发文档.md:84-97`

**多分辨率（三选一）**：①**推荐** `onLaunch` 里 `this.setViewPort(800)`，之后全按 800px 布局，框架等比缩放；② `750rpx = 100% device width`；③ `vw/vh`。前提是宽高比不能差太多。**文档示例 800×480 / 960×266，真机 YDP-978 是 936×280**（RK3562/aarch64/Buildroot 2021.11/Linux 5.10）——长条屏按实际比例设计。`setViewPort` 时可存 `this.screenInfo{renderWidth,renderHeight,designWidth}` 供页面 `this.$app.screenInfo` 读（`app/css/css-screen.md`、`…开发文档.md:303-322`、`youdao_dictpen_app_dev_guide.md:12`）。

**主题**：编译期 `app.json options.style.themes[]` + `themeCustom`；目录 `src/styles/<theme-custom>/`（`globals/theme.variables.less` 覆盖 `@primary/@background-color/@radius-*`、`component/*.overrides.less`、`theme.config.js`）；运行期 `$falcon.env.custom.$set('theme','theme-custom2')`（`app/css/theme.md`）。

## 5. JSAPI 能力与限制

| 模块 | 导入 | 异步 | 关键限制 |
| --- | --- | --- | --- |
| `fs` | `import fs from 'fs'` | 全 Promise | **只能操作本应用 data 目录**；`readFile` **只读文本**；`mkdir/rm` 递归返回 bool；`stat` 有 `size/atimeMs/mtimeMs/birthtimeMs` |
| `storage` | `import storage from 'storage'` | 全 Promise | 应用级 KV（≠system_kv）；`set` 返回 **0**，失败**抛异常**；`getStorageKeys()` |
| `sqlite3` | `import sqlite3 from 'sqlite3'` | Promise | `new Database()`→`open(path)`；`exec`；`prepare`→`Statement.{bind,step,run,all,reset,clearBindings,finalize}`；**`finalize()` 必须 await（否则内存不释放）**，之后该 Statement 全失效 |
| `zip` | `import zip from 'zip'` | await | **只支持解压** `new zip.ZipFile(p).extractall(out)`，返回 0 |
| `crypto` | `import crypto from 'crypto'` | await | **只有 md5**：`new crypto.Hash('md5').hashFile(path)` |
| `nav` / `am` | `$falcon.*` / `import am from '$am'` | 同步(+事件) | 见 §3；`closeApp/closePage*` 需系统应用权限 |
| `pm` | `import pm from 'pm'` | 回调+事件 | `installPackage(path,cb)`、`removePackage(appId,cb)`、`getPackageInfo`、`getInstalledPackages`；事件 `pm.on('package',r=>r.type)` 返回 token |
| `updater` | `import updater from 'updater'` | 回调+事件 | 状态机 `ST_UP_TO_DATE/CHECK_PENDING/HAS_NEW_VERSION/DOWNLOADING/DOWNLOAD_DONE/INSTALLING/DOWNLOAD_PAUSED`；**就绪前调 `getUpdateInfo` 直接失败** → 先 `on('ready')` 或 `isReady()`；`DL_ERROR` 已 Deprecated 等同 `DL_ABORTED` |

- **`pm` 错误码同篇文档自相矛盾**：callback 常量 `SUCCESS=0/INS_ERROR_FILE_NOT_EXIST=2/INS_ERROR_FAILED_INVALID_AMR=3`，文末表又写 `1 包不存在/2 解析失败/3 解压失败` → **以常量名判断，别硬编码数字（待验证）**（`pm.md:27-36` vs `:178-184`）。
- **mock**：`api-mock/` 放 `export default {getBus(name){…}}`，JS 侧 `import dbus from 'qjs-dbus'` 与真机同写法；`simulator` 默认混入，或 `aiot-cli build --mock` 强制混入（`mock_jsapi.md`）。
- **私有库/多 arch**：产物必须以 **`libjsapi_`** 开头（miniapp `dlopen`）；放工程根 `libs/`，安装/升级时解压到 amr 路径；**依赖库不要用 `libjsapi_` 前缀**，共有依赖放系统 `/usr/lib`；`/etc/miniapp/jsapis` 为全局共有、**amr 私有优先级更高**；不同 app 的 so **可重名**（应用级隔离）；arch 目录 `libs/{arm,arm64,x86,x86_64}`，细分 SKU 用 `libs/arm64-coco`（编译加 `-DJQUICK_TARGET_SKU="coco"`，**只取一个目录**，没有才回退 `libs/arm64`）；需 patchelf 0.12 实现 `patchelfSetRpath`（`jsapi/jsapi_use_mode.md`、`jsapi/arch.md`）。

## 6. 原生扩展（JSAPI v2）

| 模式 | C++ 原型 | 注册 | 线程 | 出参 |
| --- | --- | --- | --- | --- |
| 同步 | `void f(JQFunctionInfo&)` | `tpl->SetProtoMethod("joinPath", …)` | **JS 线程 → 禁止磁盘/网络/阻塞** | `info.GetReturnValue().Set(x)` |
| 异步 | `void f(JQAsyncInfo&)` | `tpl->SetProtoMethodPromise("readFile", …)` | 非 JS 线程，可阻塞 | `info.post(bson)` / `info.postError("…%d",code)` |
| 消息 | 继承 `JQPublishObject` | 末尾**必须** `JSFooWifi::InitTpl(tpl)` 才有 on/off | 任意线程 | `publish("topic",bson)`；JS `on(topic,cb)`→token、`off(token)` |

入参：`JQFunctionInfo` 用 `JQString/JQNumber/JQBool`，或 `info.toParamsHolder()` 一次转 Bson；`JQAsyncInfo` 入参**已是 Bson**。导出：单例 `setModuleExport("foo", tpl->CallConstructor())` 或原型 `tpl->GetFunction()`。
编译：`jsapi/CMakeLists.txt` 设 `CROSS_TOOLCHAIN_PREFIX` → `cd jsapi/build && cmake .. && make` → `libjsapi_hello.so` → 拷 `/etc/miniapp/jsapis/` 或 amr `libs/`。
新增模块：`native/src/<mod>/{JSxxx.hpp,JSxxx.cpp,Xxx.cpp,Xxx.hpp}` → `native/src/JSAPI.cpp` 加 include/模块名/`setModuleExport` → `ui/src/@types/native.d.ts` → 页面三件套 → `app.json` 注册 → i18n 两侧同键 → 文档。**CMake 用 `GLOB_RECURSE` 才能免改构建脚本**（显式列文件则新增 `.cpp` 必须同步加）。
依据：`jsapi/ext/{hello,params,compile}.md`、`practice/feature-checklist.md`

## 7. 调试、性能与内存

| 能力 | 开关/命令 | 要点 |
| --- | --- | --- |
| Chrome DevTools | 编译 `ENABLE_DBG`；`cfg.json debugger{enable,port_devtool:9307,port_httpd:5556}`；`devtools://devtools/bundled/inspector.html?ws=<ip>:9307` | **只能 Chrome，Edge 不行**；模拟器 localhost，真机需同局域网；跳页后按 **F5** 才刷新 DOM 树 |
| 内存分析 | Memory 两次 heap snapshot + Retainers | 只看 `#Delta`（`#New/#Delete` 要手动抵消）；**ID 越小越可能是泄漏点**（技巧：进泄漏页先 dump 一次丢弃，让泄漏对象先拿小 ID）；断「对象→GCRoot」路径上 `Distance` 最小的关键引用节点 |
| JS 内存 / 过度绘制 / 圆角 | `miniapp_cli memoryUsage\|memoryUsageGC\|dumpMemory`；`debugger.overdraw:true`；`device/{target}/{target}.mk` → `-DENABLE_BORDER_ANTIALIAS` | 判泄漏口径：**第一次进出涨是 js 模块加载（正常），第二次还涨才是泄漏**；过度绘制真机叠混合色；背景色/背景图/文字/img 圆角**自带**抗锯齿，只有「圆角卡片内部内容」走宏开销大 → 关宏 + 扁平化 |
| monkey / 日志 | `-DENABLE_MONKEY` + `ENABLE_DBG` → `beginMonkey/stopMonkey`；`debugApp <appid>` + `tail -f /userdata/applog/YD_PEN_APP.log` | **不开 debugApp 第三方 console 不落盘；开了也只有 `console.warn` 写日志**（实测重坑） |

三大泄漏场景（`debug/memory/leak_screen.md`）：① 事件未 `off`（created on / destroyed off）；② 定时器未 `clearTimeout`（onHide 清）；③ **多组件共享同一 data 对象** → Vue 反复建响应式且不释放，改用 `computed`。
依据：`debug/**`（8/8）、`pstore/GUIDE.md:325-345`

## 8. 系统环境 / 编译 / 预置包 / 更新 / 授权 SDK

- **`cfg.json`**（`/etc/miniapp/resources/`）：`screen{width,height,xoffset,yoffset,dbuffer,tp_xoffset,tp_yoffset,direction(0/90/180/270),fps_max(60)}`、`device{fb,tp,mouse,draw_cursor}`、`debugger{enable,port_devtool:9307,port_httpd:5556}`、`crash_report`、`linksdk`、`filemanager{max_cache_size:4MB,big_file_size:512KB}`、`imageloader{image_cache_size:4MB}`。
- **适配/依赖**：C++11 + POSIX（pthread/mutex/cond、fopen、math/string、timer/clock、malloc），socket 仅调试；**adb 非必须但强烈建议**。Linux 按需集成 curl、wpa_supplicant、framebuffer（推荐 vsync）、tinyalsa/alsa-lib、v4l2；**视频暂无 JSAPI**（自带 ffmpeg/GStreamer）。
- **预置包 `local_packages.json`**：`version` **改了包必须 +1**（包管理靠它判断重装）；每项 `{id,Name,Category,Path,Zip}`；`Category` 取 `HOME`(桌面)/`GUIDE`(首启向导，恢复出厂后再触发)/`TOP_PANEL`；`Path` 是 `.amr` 则解压，是已解压目录则配 `"Zip": false`。
- **应用更新三路**（先开 `debugger.enable`）：① VSCode 插件上传（同网段 + **5556 端口可达**，IP 默认 127.0.0.1、页面默认 index）；② `adb push x.amr /tmp/` + `miniapp_cli install /tmp/x.amr` + `start <appid>`；③ 无网无 adb：SD 卡 + 串口 `miniapp_cli install /mnt/sdcard/x.amr`。**amr 必须绝对路径。**
- **PStore**：免费/付费共用同一颗 `libjsapi_pstore_license.so`；免费只调 `checkUpdate`，付费额外 `isPaid:true` + `inject` + **出包后** `sign`；**两者都必须把 `.so` 打进包**（页面顶部静态 `require`，包里没 `libs/` 白屏）。硬顺序：`.so` 在出包前、签名在出包后（颠倒 → `manifest-failed:hash-mismatch`）。manifest 钥随 zip 分发（只防误改/无钥篡改），**token 钥只在服务器**（7 天离线 token，`.so` 内嵌公钥验签并严格比对 appid + `dev_sn`）。运行时四关：appid 白名单 → 环境检测（TracerPid/LD_PRELOAD → `compromised-environment`，**抓包必被拒是设计如此**）→ 设备身份（`no-device-key`/`sn-mismatch`）→ manifest 验签 + 逐 `.js.bin` SHA-256。多 ABI 目录必须 `libs/<arch>-<sku>/`（Y02-1 = `libs/arm64-y02_1/`），**`libs/arm64` 纯回退未实测**；armv7 glibc 与 uclibc **不能共用** `libs/arm/`。
- **组合包**：`tools/build.sh --merge` → 每代号编 `libjsapi_bridge.so` 到 `ui/libs/<arch>-<codename>/` → `build:prod` → `dist/miniapp-merged.amr`。代号 `orange`(X7,arm64/glibc)、`y02-1`(X7p,arm64/glibc)、`coco`(X5,armv7/glibc)、`plum`(S6,armv7/glibc)；**`-DTARGET_SKU` 未被 C++ 引用**，差异实际只由 `ISCVI`(arch) 与 `LOLIAPP_CLIB` 决定。

依据：`system_env_compile/{sys_conf,ui_fit,linux,preset,update}.md`、`pstore/{README,GUIDE,SPEC,keys/README}.md`、`参考文档/组合包打包规范.md`

## 9. 文档与现实差异、待验证项

| # | 文档说法 | 现实/另一说 | 依据 | 结论 |
| --- | --- | --- | --- | --- |
| 1 | 导入写 `import globalModule from 'global'`、`import {http} from 'http'` | **静态导入原生模块黑屏**，必须 `require` + try-catch 或 `$falcon.jsapi.http` | `app/keyboard.md:31-34` vs `…开发文档.md:95,1879,2451` | 用 require；构建期 `未找到以下模块`/`preferring built-in module` 警告必修 |
| 2 | `$falcon.on('ocrStopChanged',fn)` 监听 OCR | 真机推翻：事件是 **`global` 实例上的 EventEmitter**（`g.ocrCompleteChanged.on(cb)`），payload 直接是纯文本 | `06-ocr-and-services.md:60-62` | 以真机为准；`$falcon.on` 只用于框架全局事件 |
| 3 | `storage` 有完整 Promise API | 探针记录：方法在但 Promise **挂起不 resolve**；`$falcon.jsapi.http` 也只确认 `typeof=function` | `06-…:127-135` | 生产前先小用例实测 |
| 4 | `miniapp_cli startService` 可用 | 第三方**被拒**：CLI 返回 `{"ret":0}` 但引擎日志 `not authorized`（`JSAms::checkPermission`）。**作为客户端** `require('$service_proxy')` 可用，但 `sendCommand` 必须在 `onConnected` 里发 | `quick/cli.md:68-75` vs `06-…:75-106` | 自建服务不通，客户端路径可行 |
| 5 | 片段出现 `littleP.requestData(...)` | `require('littleP')` 真机**找不到模块直接黑屏**；framework js_modules 只有 `events/qjs-dbus/util` | `12-system-behavior-suppression.md:100-113` vs `06-…:70-71` | **别 require littleP** |
| 6 | `<input>` 组件默认弹输入法 | 设备上没有浏览器 `<input>`；可靠方案 `global.startTextEdit(JSON字符串)` + `textEditFinished` + UUID 校验；`<textarea>` 还需 `softInputEnable:true` | `app/ui/base.md:14` vs `app/keyboard.md`、`…开发文档.md:1953` | 生产用 global 输入法 |
| 7 | CSS 支持 `position: sticky` | `practice/tutorial.md`：「CSS 子集，没有 `position: sticky`」 | `common/flex.md:82-86` vs `practice/tutorial.md:17` | **待验证** |
| 8 | 示例按 800×480 / 960×266 | 真机 YDP-978 是 **936×280** | `sys_conf.md:22-27` vs `youdao_dictpen_app_dev_guide.md:12` | 长条屏按实际分辨率设计 |
| 9 | `miniapp_cli start {appId} {page}` | 参考文档实测写法 `start <appId> --<page>` | `quick/cli.md:41-46` vs `youdao_dictpen_app_dev_guide.md:194` | **待验证**（两种都试） |
| 10 | 全局函数 `getSystemInfo/readFile/write/fetch/wifiScan/playAudio` 等 | 从 `libjsapi_bridge.so` 提取的 **bridge 私有 API**，官方文档体系里没有 | `youdao_dictpen_app_dev_guide.md:467-573` vs `jsapi/**` | 第三方优先官方 JSAPI，bridge 随固件变动 |
| 11 | SKU/codename 命名 | 三套名并存且不对应：商务 SKU（`X7P`）≠ 运行期 client（`popcorn`/`orange`）≠ pstore profiles（`y02_1`/`s61`/`a6p`）；SPEC 明确**不要用后台 SKU 反推** | `client_mapping.md`、`pstore/SPEC.md:141` | 以真机 `get_sku` 为准 |
| 12 | `pm` 安装错误码 | 同篇文档 callback 常量（1/2/3）与文末表格含义不一致 | `jsapi/system/falcon/pm.md` | 用 `pm.SUCCESS` 等常量判断 |

## 附：关键坑 TOP10

1. **静态 `import` 原生模块 → 启动黑屏**；一律 `require` + try-catch 或 `$falcon.jsapi.*`。
2. **`v-bind:style="{...}"` → 黑屏**，只能 `v-bind:class`；`render(h)` 同理不可用。
3. **`display:flex` 写了没用**（Flexbox 唯一布局模型）；`em/rem/pt` 不支持；**`px` 不能省**。
4. **`<div>` 不能滚动**，滚动必须 `<scroller>` 且 `scroll-direction` 与 `flex-direction` 同向；层级 ≤14。
5. **`<image>` 少 width/height/src 任一就不显示**；`<lottie>` json 只能本地；`<image-frame>` 只能本地序列帧。
6. **`<textarea>` 的 `softInputEnable` 默认 false**，不设不弹键盘；`<input>` 没有 `click` 事件。
7. **`transition` 不能多属性连写**（打包报错）；`transform` 复原不能删属性，要设反变换。
8. **全局事件不 `off` 必泄漏**；共享 data 对象让 Vue 重复建响应式 → 用 `computed`。
9. **`sqlite3` 的 `finalize()` 必须 `await`**，之后不能再用。
10. **`amr` 里 `libs/<arch>-<sku>` 目录名错了就黑/白屏且不报错**；PStore 付费 `.so` 在出包前、签名在出包后。

## 附：可复用命令与代码片段

```bash
cnpm i aiot-vue-cli -g && aiot-cli -V
cnpm install -g request semver prompts pump       # Cannot find module 'request'
aiot-cli create my-app && cd my-app && cnpm install
cnpm run build:dev      # aiot-cli          不压缩/不打包，看堆栈
cnpm run build          # aiot-cli -p       有堆栈的 amr，可推设备
cnpm run build:prod     # aiot-cli -c -q -p 压缩混淆+bin+打包
ls -lh .falcon_/ && unzip -l .falcon_/*.amr

adb push .falcon_/8001234567890123.1_0_0.amr /tmp/app.amr
adb shell miniapp_cli install /tmp/app.amr && adb shell miniapp_cli start 8001234567890123
adb shell miniapp_cli debugApp 8001234567890123
adb shell "tail -f /userdata/applog/YD_PEN_APP.log"
adb shell miniapp_cli capture /tmp/a.png && adb pull /tmp/a.png
```

```js
// app.js 三件必备：base-page 基类、setViewPort、补齐 QuickJS 缺的 window/process
import { BasePage } from './base-page.js'
class App extends $falcon.App {
  onLaunch(options) {
    super.onLaunch(options)
    $falcon.useDefaultBasePageClass(BasePage)
    this.setViewPort(800)                 // 之后全部按 800px 宽布局
    this.screenInfo = { renderWidth: 800, renderHeight: 480, designWidth: 800 }
  }
}
export default App
try { globalThis['window'] = { requestAnimationFrame, cancelAnimationFrame } } catch (e) {}
try { globalThis['process'] = { env: { NODE_ENV: 'production' } } } catch (e) {}
```

```js
// 系统输入法（唯一可靠的文本输入）：require 而非 import；回调里先解析后关闭
const mod = require('global'), G = mod && (mod.Global || mod.default)
const g = typeof G === 'function' ? new G() : mod
this.editFinished = (uuid, json) => {
  if (uuid !== this.uuid) return
  const r = JSON.parse(json)
  if (r.editConfirmed) { this.text = r.text.replace(/\n/g, ''); g.closeTextEdit(this.uuid); this.uuid = '' }
}
g.textEditFinished.on(this.editFinished)
this.uuid = g.startTextEdit(JSON.stringify({ text, placeholder: '请输入', inputType: 'ZhCNPreferred', maxlength: 100, enterButtonText: '确认' }))
// beforeDestroy: g.closeTextEdit(uuid) + textEditFinished.off(handler)
```

## 附：覆盖清单

共读 **102 个文件、约 9,600 行**：`posc-docs` 除 `quick/addts.md`、`practice/components/*`(3)、`practice/ui/*`(2)、`practice/jsapi/{filesystem,database,wifi}.md`、`opensource/*`、`demo/show/support.md`、`downloads/*`、`examples/**` 之外**全读**（ui 15/15、css 15/15、jsapi 21/21、debug 8/8、system_env_compile 5/5、pstore 5/5、README 索引、intro、aboutfile、quick 5/6、app 核心 5、event 5/5、simulator 2/2、practice 8、faq 2/2）。参考文档 9 篇：`6a68…POSC-MiniApp-开发文档.md`（2535 行，读 §1.4/§3/§12.3-12.5/§14/§15.5 约 560 行）、`youdao_dictpen_app_dev_guide.md`(742)、`modules.md`(427)、`KEYBOARD_INPUT.md`(300)、`transparent.md`(70)、`client_mapping.md`(96)、`12-system-behavior-suppression.md`(134)、`06-ocr-and-services.md`(153)、`组合包打包规范.md`(88)。`all-in-one*.md`、`_clean.md` 未通读，只 grep 定位。

**未读项均偏案例实现（组件源码、原生扩展 cpp 示例、开源案例），与本篇平台框架结论不冲突，Lead 若需可再派读。**
