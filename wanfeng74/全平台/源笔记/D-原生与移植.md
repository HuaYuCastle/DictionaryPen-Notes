# 源笔记 D：原生扩展与重型移植

> 范围：`LoliAPP-键盘源码/`、`LoliAPP-文件管理源码/`、`LoliAPP/`(仅 .git)、`笔上浏览器/`(cvis-port + _analysis)、`wifi-login/`、`_公共开发环境/_ref*`、`参考文档/组合包打包规范.md`、`posc-docs/jsapi|practice|pstore`。路径相对 `D:\PROJECT2`。
> 置信标注：**实测**＝有真机/VM 日志或工具输出佐证；**文档**＝源码注释、README、上游文档写明；**推测**＝多份间接证据推断，未复现。

## 0. 一句话结论

词典笔的原生扩展**不是「写个 .so」而是「维护一个 ABI 闭包」**：整个应用只有一个 `libjsapi_bridge.so`（QuickJS C++ 扩展），它靠 `custom_init_jsapis()` + `registerCModuleLoader()` 把 N 个 C++ 类注册成 JS 模块；三个平台（rk/aarch64、cvis/armv7、rka/armv7-uclibc）**不走 `#ifdef`，全部靠 CMake 变量与源码目录覆盖分叉**。真正让人卡住的从来不是业务代码，而是四件事：**libc/libstdc++ 符号版本**（`GLIBCXX_3.4.x not found`）、**32 位 LFS**（overlayfs 上 `stat` 报 `EOVERFLOW`）、**`.amr` 的 `cert` 一错就 `install failed: 2`**、**跨应用没有通道只能靠本机 HTTP/文件协议**。重型移植（WPE/WebKit 上 32 位 + 无 DRM 的 CVI 笔）则是另一维度：**引擎要重编 aarch64→armv7，显示要自己造假 libdrm 把 DRM 调用 memcpy 到 `/dev/fb0`**。

---

## 1. 三类平台与 ABI 矩阵

平台代号即 `.amr` 内 `libs/<arch>-<codename>/` 的目录名，运行时按设备 ABI 选目录（`参考文档/组合包打包规范.md:13-28`、`posc-docs/jsapi/arch.md:23-40`）。

| 平台/代号 | 代表机型 | 架构 | C 库 | 组合包 libs 子目录 | CMake 构建分支 |
|---|---|---|---|---|---|
| `orange` | X7 | aarch64 | glibc | `libs/arm64-orange` | `DETECTED_PROCESSOR==aarch64` → `src/` |
| `y02-1` | X7p | aarch64 | glibc | `libs/arm64-y02-1` | 同上 |
| `coco` | X5 | armv7 | glibc | `libs/arm-coco` | arm 默认分支 `src/`+`src_s6/` |
| `plum` | S6 | armv7 | glibc | `libs/arm-plum` | 同上 |
| rka（RV1106） | A6/A7 系 | armv7 | **uClibc** | —（独立构建） | `-DPLATFORM=rka` → `src/`+`src_rka/`，保留 Spell |
| cvis（S7pro） | YDPS7-2 / Y08_CV1813 | armhf（32 位用户态） | glibc | 随包 `libs/` flat 名 | 需自建 armv7 交叉（无官方 profile） |

依据：`参考文档/组合包打包规范.md:15-21`、`LoliAPP-键盘源码/native/jsapi/CMakeLists.txt:107-131,186-217`。

pstore/SDK 侧的**正式 profile 名**是 `<arch>-<clib>-<codename>`（`posc-docs/pstore/GUIDE.md:370-376`）：

| profile | 交叉工具链前缀 | 有 prebuilt 产物 |
|---|---|---|
| `aarch64-glibc-y02_1`（另有 `-y01`/`-y02`/`-p61`） | `aarch64-buildroot-linux-gnu-` | y02_1 有；y01/y02/p61 仅登记 |
| `arm-glibc-s61` | `arm-buildroot-linux-gnueabihf-` | 有 |
| `arm-glibc-x51` | —（仅登记，`arm-glibc-x51` 标 `planned`） | 无 |
| `arm-uclibc-a6p` | `arm-rockchip1050-linux-uclibcgnueabihf-`（**厂商工具链**） | 有（CI 产物，真机需 A6P 验） |

> ⚠️ 简报里的 "glibc-x / glibc-s / glibc-x5 / uclibc-a" 在工作区**没有字面出现**；字面量是上表这些全名。`ISCVI` 实际只由架构推导（aarch64→false，armv7→true），`-DTARGET_SKU` 已被 C++ 侧弃用、仅用于分目录（`组合包打包规范.md:52-56,79-81`）。

**CVI 平台有两套互相矛盾的说法，合并终稿前必须二选一或并列**：

| 说法 | 出处 | 关键事实 |
|---|---|---|
| CVI = **ARM CV1826**（Cortex-A53 / armhf / glibc 2.23 / Linux 4.19.164 / erofs / 512MB） | `笔上浏览器/_analysis/docs-digest.md:254-268,287-302`（读 PIT/S7 pack 得出） | 32 位用户态跑在 arm64 内核 COMPAT 层；无 DRM/GPU，只有 fbdev 1020×240 |
| CVI = **RISC-V C906** | `wifi-login/README.md:127,137-145`、`.github/workflows/build.yml` 注释 | 该固件**没有 `require`**、没有 `httpbridge`，网络只能 `$falcon.jsapi.http` |

置信：ARM 一说有真机 `/proc`、`file`、内核镜像取证（实测级），RISC-V 一说只有项目自述（文档级）。**推测**：两者是不同产品线/固件分支，同名「CVI」被混用；写终稿时应写成「CVI 机型至少两支，能力探测而非机型判断」。

本机可用工具链（实测 `_公共开发环境/_ref/tc/`）：`aarch64-glibc`、`armv7-glibc`、`armv7-uclibc`、`armv7-eabihf--uclibc--bleeding-edge-2018.11-1`；另有 `参考文档/aarch64--glibc--stable-2018.11-1.tar.bz2`(69MB)、`armv7-eabihf--glibc--stable-2018.11-1.tar.bz2`(70MB)、`armv7-eabihf--uclibc--bleeding-edge-2018.11-1.tar.bz2`(61MB)。Buildroot 2018.11 的 armv7-glibc 是 **GCC 7.3 / glibc 2.28**（`笔上浏览器/cvis-port/README-CVIS.md:85-86`，实测用它编出过可加载的 armv7 .so）。

---

## 2. JSAPI 原生扩展：注册 / 编译 / 打包

### 2.1 一个桥 + N 个模块（注册表模式）

`LoliAPP-键盘源码/native/jsapi/src/bridge.cpp`（全文 99 行）就是全部机制，照抄这 60 行即可注册自己的模块：

```cpp
// bridge.cpp:9-31  头文件 + 导出白名单
#include "Shell/Shell.h"  ...  #include "McFast/McFast.h"
static std::vector<std::string> exportList = {
    "Shell","Video","Files","Fetch","Spell","Dbase","Chaty","HttpServer","Camera","McFast" };

// bridge.cpp:76-93  module_init
static int module_init(JSContext *ctx, JSModuleDef *m) {
    ensureBridgeLifecycle(ctx);
    auto env = JQUTIL_NS::JQModuleEnv::CreateModule(ctx, m, "bridge");
    env->setModuleExport("Spell", SpellBridge::CreateClass(env.get()));   // 每模块一行
    env->setModuleExportDone(JS_UNDEFINED, exportList);
    return 0;
}
DEF_MODULE_LOAD_FUNC_EXPORT(bridge, module_init, exportList);            // :95 生成 bridge_module_load
extern "C" JQUICK_EXPORT void custom_init_jsapis() {                     // :97-99 唯一 C 入口
    registerCModuleLoader("bridge", &bridge_module_load);
}
```

要点（全部有源码依据）：

| 结论 | 依据 |
|---|---|
| 导出名 = 白名单里的字符串，`exportList` 同时喂 `setModuleExportDone` 与 `DEF_MODULE_LOAD_FUNC_EXPORT`，**漏一个名字 JS 侧就 `undefined`** | `bridge.cpp:20-31,91,95` |
| 类必须继承 `JQBaseObject`，`CreateClass` 内部 `JQFunctionTemplate::New` + `setObjectCreator` + 逐条 `SetProtoMethod*` + `tpl->CallConstructor()` | `Spell/Spell.h:9-39`、`analysis/02-原生层-Spell与Rime.md:24-31` |
| `custom_init_jsapis` 是**进程级唯一注入点**，模块名（"bridge"/"panet"）即 JS 的 `require` 名 | `bridge.cpp:97-99`、`wifi-login/native/panet/panet.cpp:678` 尾部 |
| 生命周期：`JQuick::registerAppLifecycle` + `LC_STATE_DESTROYED` → `cleanupBridgeResources()` 逐个 `ForceReleaseAll()`（Files 不在列表里，它无跨实例资源） | `bridge.cpp:33-74`、`文件管理 analysis/02:47-52` |
| **进程级单例**：`Spell` 的引擎是 `static` 单例，JS 侧 `new` 多少次都落同一个 `mutex_`/`sessions_`；`SpellBridge` 本身无成员 | `analysis/02:49-51` |

### 2.2 单模块最小骨架（panet 是最好抄的模板）

`wifi-login/native/panet/panet.cpp`（678 行，零第三方依赖，只 POSIX socket）——把「一个 .so 一个模块」的套路缩到 20 行：

```cpp
static JSValue createPanet(JQModuleEnv *env) {
    JQFunctionTemplateRef tpl = JQFunctionTemplate::New(env, "Panet");
    tpl->InstanceTemplate()->setObjectCreator([](){ return new Panet(); });
    tpl->SetProtoMethodPromise("request", &Panet::request);   // 6 个 Promise 方法
    return tpl->CallConstructor();
}
static std::vector<std::string> exportList = {"Panet"};
static int module_init(JSContext *ctx, JSModuleDef *m) {
    auto env = JQModuleEnv::CreateModule(ctx, m, "panet");
    env->setModuleExport("Panet", createPanet(env.get()));
    env->setModuleExportDone(JS_UNDEFINED, exportList);
    return 0;
}
DEF_MODULE_LOAD_FUNC_EXPORT(panet, module_init, exportList)
extern "C" JQUICK_EXPORT void custom_init_jsapis() { registerCModuleLoader("panet", &panet_module_load); }
```

对照 `wifi-login/native/panet/CMakeLists.txt`（25 行）：SDK 源编成 `iot_sdk_lib`(**PIC**, `-w`) 静态库，`add_library(jsapi_panet SHARED panet.cpp)` 只链这一条——**模块 .so 不需要 link 宿主**，符号在运行时由 miniapp 解析。

### 2.3 三种调用模式（决定线程，别搞反）

| 模式 | 注册 | 执行线程 | 出参 | 依据 |
|---|---|---|---|---|
| 同步 | `SetProtoMethod` | **JS 线程**（禁止磁盘/网络 IO） | `info.GetReturnValue().Set(v)` | `posc-docs/jsapi/ext/hello.md:14-63` |
| 异步 | `SetProtoMethodPromise` | 非 JS 线程 | `info.post(bson)` / `info.postError("fmt", code)` | `hello.md:64-115` |
| 推送 | `JQPublishObject` + `InitTpl(tpl)` | 任意线程 | `publish(topic, bson)` → JS `on/off(token)` | `hello.md:116-186` |

入参解析两条路（`posc-docs/jsapi/ext/params.md:33-153`）：同步用 `JQString(ctx,info[i]).getString()` / `JQObject(ctx,info[1]).getInt32("k")`，或 `info.toParamsHolder()` 转 Bson；异步直接 `info[i].string_value()` / `.object_items()`。字典参数（`{arg0,arg1}`）是官方推荐形态，比位置参数好扩展。

### 2.4 编译：CMakeLists 里那几条「铁则」

`LoliAPP-键盘源码/native/jsapi/CMakeLists.txt`(267 行) 是最完整的参考实现（含 Rime 全家桶）：

| 铁则 | 原文/原因 | 行 |
|---|---|---|
| **所有交叉配置必须写在 `project()` 之前** | 否则 CMake 用宿主编译器探测，后面再设无效 | `:4-8,97` |
| `CROSS_TOOLCHAIN_PREFIX` 环境变量必需，缺则 `FATAL_ERROR` | CI 里 `export CROSS_TOOLCHAIN_PREFIX=aarch64-linux-gnu-` | `:10-14`；`wifi-login/.github/workflows/build.yml`(交叉编译 step) |
| 让编译器自报 sysroot/triple，别手写 | `-print-sysroot` + `-dumpmachine`，顺带自动判定 aarch64/arm | `:17-32` |
| `CMAKE_FIND_ROOT_PATH_MODE_{PROGRAM,LIBRARY,INCLUDE,PACKAGE}` = `NEVER/ONLY/ONLY/ONLY` | 只从工具链找系统库，不碰宿主 | `:44-47` |
| 依赖库一律 `find_library(... PATHS ${DEPS_ROOT}/lib NO_DEFAULT_PATH REQUIRED)` | curl/sqlite3；rime 那 8 个还加 `NO_CMAKE_FIND_ROOT_PATH` | `:137-157` |
| 源码目录三平台分叉 | aarch64→`src/`（剔除 `RimeIme/`）；rka→`src/`+`src_rka/` 覆盖；arm→`src/`+`src_s6/`，**剔除 `Spell/` 与 `RimeIme/`** | `:116-131,186-217` |
| `stdc++fs` 必须放 `target_link_libraries` 尾部，**不能放 `target_link_options`** | 否则 CMake 把它排到 `.o` 之前，静态库整体被丢弃 | `:236-238` |
| rka 必须 `-Wl,-Bsymbolic-functions` | 作用域里还有设备自带 libstdc++，默认会命中它 | `:245-252` |
| 兜底 `-Wl,-unresolved-symbols=ignore-all` | 掩盖了「s6 分支不编 Spell 但 bridge 无条件引用」这个真缺口 | `:241`；`analysis/02:282,344` |

**编译期最阴的一个坑**：`bridge.cpp` 无条件 `#include "Spell/Spell.h"` 并调用 `SpellBridge::CreateClass`，而 arm/s6 分支把 `src/Spell/*.cpp` 剔了——靠 `-Wl,-unresolved-symbols=ignore-all` 才链接通过（`analysis/02:282`）。**推测**：s6 上把 Spell 相关调用真正跑到就会崩；写终稿时应写成「要么补 `#ifdef`，要么该平台别走 Spell 分支」。

### 2.5 打包：`.so` 放哪，谁来决定用哪个

| 规则 | 结论 | 依据 |
|---|---|---|
| 应用私有 .so | vue 工程根 `libs/`，脚手架自动打进 `.amr`；安装/升级时 PMS 解到应用安装目录 | `posc-docs/jsapi/jsapi_use_mode.md:9-27` |
| 命名 | 入口库必须 `libjsapi_<name>.so`（miniapp 主动 dlopen）；**它的依赖库不得以 `libjsapi_` 开头** | 同上 `:24-27` |
| 公共 vs 私有 | `/etc/miniapp/jsapis/` 全局共享；**私有优先级高于公共**；不同 app 可同名隔离 | 同上 `:40` |
| 多架构 | `libs/<arch>/` 或 `libs/<arch>-<sku>/`；PMS 按芯片架构解对应目录；细分目录不存在才回退 `libs/arm64` | `posc-docs/jsapi/arch.md:12-40` |
| 组合包 | 前端打包器把 `ui/libs/**` 全打进一个 `.amr`；单包模式下平铺 `ui/libs/libjsapi_bridge.so`，**组合包模式下这个平铺文件不得存在**（会与子目录方式冲突） | `组合包打包规范.md:30-34,79-88` |
| rpath | 需自行实现 `patchelfSetRpath(filename,newrpath)` 并编译进打包工具 | `jsapi_use_mode.md:30-36` |

---

## 3. 依赖与 libc / libstdc++ 坑

### 3.1 症状 → 根因对照

| 症状（真机日志/报错） | 根因 | 解 | 置信 |
|---|---|---|---|
| `version 'GLIBCXX_3.4.30' not found` / `GLIBC_2.38 not found` | 出包工具链比设备新，符号版本超了 | 静态链 libstdc++/libgcc：`-static-libstdc++ -static-libgcc`；再加 `--exclude-libs,ALL` 隐藏符号 | 文档（`LoliAPP-键盘源码/README.md:255-267`、`posc-docs/practice/build.md:49-63`） |
| 同一条「静态链 libstdc++」在 rka 上**反而炸** | uClibc 1.0.30 工具链 vs 1.0.43 设备，malloc 校验崩 → **首次网络请求后 SIGABRT** | rka 一律 `-DLOLI_STATIC_LIBSTDCXX=OFF`，动态链设备自带 libstdc++ 6.0.28 | 文档（`CMakeLists.txt:260-267` 注释） |
| `undefined symbol: _ZN6JQuick10ThreadPool7executeERKNSt3__112basic_string...` | zig 默认用自带 **libc++**，符号是 `std::__1`；固件导出的是 libstdc++ `std::__cxx11` | 用 buildroot GCC7.3 的 libstdc++ 头 + `-lstdc++`；**头文件顺序：C++ 头 → glibc 头 → （zig libcxx 最后）**，否则 `include_next` 落回 zig 包装头 | 实测（`笔上浏览器/cvis-port/README-CVIS.md:97-109`） |
| 目录明明存在却报 `runtime dir missing` | 32 位 `stat()` 非 LFS，overlayfs inode 超 32 位 → `EOVERFLOW`；`access()`/`stat64` 正常 | 编译加 `-D_FILE_OFFSET_BITS=64 -D_LARGEFILE_SOURCE` | 实测（`README-CVIS.md:127-142`，真机同款必带） |
| zip 编译报 `unable to create compilation: AccessDenied` | Windows 侧 zig 缓存/路径权限 | `ZIG_LOCAL_CACHE_DIR`/`ZIG_GLOBAL_CACHE_DIR`/`TMP` 全指到工作区可写目录，路径保持纯 ASCII（junction） | 实测（`笔上浏览器/_analysis/build_err.log`、`cvis-port/build_jsapi_armv7.ps1:15-19`） |
| 打开应用黑屏、日志 `could not load module` | 依赖 .so 没打进包 / 名字带 `libjsapi_` 被当入口 / SKU 目录不匹配 | `readelf -d` 看 `NEEDED` 逐条补；SKU 目录必须与设备 ABI 一致（`libs/arm64-y02_1/`，纯 `libs/arm64/` 回退未实测） | 文档（`posc-docs/pstore/GUIDE.md:257,353`） |

### 3.2 验证依赖闭包（每条命令都在装配脚本/CI 里出现过）

```bash
# 1) 架构与入口符号（wifi-login CI 原样）
aarch64-linux-gnu-readelf -h ui/libs/libjsapi_panet.so | grep -E 'Class|Machine'
aarch64-linux-gnu-readelf -d ui/libs/libjsapi_panet.so | grep NEEDED
aarch64-linux-gnu-nm -D ui/libs/libjsapi_panet.so | grep custom_init_jsapis
```
依据：`wifi-login/.github/workflows/build.yml`（Cross-compile step）。

```bash
# 2) 只解析依赖、不运行 —— 判断能不能 dlopen（设备侧，换成本机 ld-linux）
/lib/ld-linux-aarch64.so.1 --list /tmp/libjsapi_demo.so
```
依据：`posc-docs/practice/build.md:72-76`。

```bash
# 3) 设备侧基线版本（先量设备，再量产物）
/lib/libc.so.6 | head -1
strings /lib/libstdc++.so.6 | grep '^GLIBCXX_' | sort -V | tail -1
# 4) 出包后核对最高符号版本（posc-docs 推荐 objdump；组合命令，待验证）
objdump -T build/libjsapi_bridge.so | grep -o 'GLIBCXX_[0-9.]*' | sort -V | tail -1
```
依据：`posc-docs/practice/build.md:65-70,63`；第 4 条是**组合命令**，本工作区未跑过 → 待验证。

已知量级：X7(rk) 设备自报 **glibc 2.36 / 最高 GLIBCXX_3.4.29**（`LoliAPP-键盘源码/README.md:267`）；CV1826 一份取证写 **glibc 2.23**（`docs-digest.md:254-257`），而 S7pro 移植手册假设设备 **glibc 2.33**（`BUILD-ARMV7.md:25,38`）——**同一 SoC 三个数，终稿必须标成「按机型实测，勿跨机型套用」**。

### 3.3 重型依赖（Rime 全家桶）的锁定方式

`LoliAPP-键盘源码/tools/rime/build_rime_deps.sh` 把版本钉死并在开头 `verify_commit` 逐个校验（错一个就退出）：`librime de4700e9…`、`boost 1.89.0`(sha256 `9de758db…`)、`glog 7b134a5c…`、`leveldb 99b3c03b…`、`marisa 3e87d53b…`、`opencc 556ed224…`、`yaml-cpp 2f86d137…`、`miniz 77d0dce8…`（`:48-92`）；全部 `BUILD_SHARED_LIBS=OFF` 出静态库，产物落到 `jsapi/deps/<target>/rime`。词库清单 `rime/package.json` 声明 `librimeVersion 1.16.1`、`archive.size 33916796`、`unpackedSize 77161039`、11 个文件的 sha256。

---

## 4. `.amr` 包结构与打包脚本

### 4.1 两种布局（同一格式的两个流派）

| 流派 | 内容 | 依据 |
|---|---|---|
| aiot-cli 构建 | `.falcon/` = `app.js.bin` + `icon.png` + `manifest.json`；`{appid}.{version}.amr` 本质 ZIP | `_公共开发环境/_ref/docs2/youdao_dictpen_app_dev_guide.md:70-84`、`…POSC-MiniApp-开发文档.md:1820-1835` |
| 真机/手打包 | 根 `manifest.json` + `index.js.bin` 入口 + 每页 `*.js.bin` + `images/*.png` + 可选 `libs/*.so` + 任意 `assets/`（浏览器就用它塞 160MB 引擎） | 同上；`笔上浏览器/_analysis/src/README.md:74-93` |

`manifest.json` 字段与真实取值（**实测文件**）：

```json
// _公共开发环境/_ref_app/x/manifest.json（383B 全文）
{ "appName":"CloudBrowser","version":"0.2.31","appid":"8001792669600001",
  "quickjs":{"version":"20200705","bigNum":false},
  "cert":{ "app.js.bin":{"size":123275,"md5":"b9cec23d…"},
           "libs/libjsapi_cloudbrowser.so":{"size":22441712,"md5":"1e5d5d85…"} } }
```

`_公共开发环境/_ref_settings/x/manifest.json`(2027B) 更完整：`appName/version/appid/icon/quickjs/cert`，`cert` 里同时覆盖 18 个 `.js.bin` + `assets/loli_v1.12.50.amr`(3.9MB 嵌套包) + `libs/libjsapi_Eric.so`(745KB)——**说明 `cert` 是「逐文件 size+md5 的全量清单」，嵌套 amr 也算一个普通文件**。

### 4.2 `cert` 是最容易炸的一处

| 事实 | 依据 | 置信 |
|---|---|---|
| `cert` 必须是 **JSON 对象** `{"file":{"size":N,"md5":"…"}}`，写成数组/别家格式 → `install failed: 2`（解析失败） | `笔上浏览器/_analysis/src/README.md:58-63`（版本历史：v1.4.13「cert 格式修复为 JSON 对象」、v1.4.14「cert 对象格式修复（解决 install failed: 2）」） | 实测 |
| 安装错误码：`1`=amr 不存在、`2`=amr 解析失败、`3`=解压失败 | `posc-docs/jsapi/system/falcon/pm.md:178-184` | 文档 |
| `pm` 模块另有自己的码：`INS_ERROR_FILE_NOT_EXIST=2`、`INS_ERROR_FAILED_INVALID_AMR=3`（**与上表错位，别混用**） | `pm.md:27-34` | 文档 |
| manifest 里 `quickjs.version` 固定 `20200705`（所有实包都是），`cert` 不覆盖 `manifest.json` 自身 | ref_app/ref_settings 实测；`GUIDE:98-100,122` | 实测+文档 |
| PStore 付费会**追加** `signature`/`pages`，且签名输入是 `appid\nversion\ncreated_at\n` + 每页 `key=sha256` 按 key 排序；写签名脚本若整体覆盖 manifest，会丢 `appName/icon/quickjs/cert` → **应用不出现在桌面** | `posc-docs/pstore/CHANGELOG.md:180`、`GUIDE.md:288-297` | 文档（真机 A/B 过） |

### 4.3 两个可直接复用的打包脚本

`笔上浏览器/cvis-port/pack_amr.py`(82 行)：任意目录树 → 重算全量 `cert`(size+md5) → `zipfile.ZipFile(..., ZIP_DEFLATED, compresslevel=6)`，先写临时文件再 `os.replace` 原子落地；模板字段（appName/version/appid/icon/quickjs/props）来自 `manifest.json` 或 `--manifest-template`，`SKIP={"manifest.json"}` 保证不自证。

`笔上浏览器/cvis-port/make_cvi_amr.py`(197 行)：官方包 → 换 `libs/libjsapi_browser_12345.so`（并校验 `head[4]==1 && head[18:20]==b"\x28\x00"` 即 ELF32/EM_ARM，**错了直接 SystemExit**）→ 可选整目录换 `assets/wpe-runtime/` → 在 `run.sh` 的 shebang 后注入 `CVI_ENV_BLOCK`（幂等：已含 `injected by make_cvi_amr.py` 就跳过）→ `--vm-demo` 追加 `WPE_DRM_USE_OVERLAY=0`/`WPE_DRM_SKIP_MASTER=0` 并给两条启动命令行加 `LD_PRELOAD=…/libdrm_xrgb_shim.so` → `--glibc-extra` 补 `libgcc_s.so.1`/`libresolv` → 全量重算 `cert` → 原子出包。

装机/换库的铁律（两个项目都踩过）：

```sh
adb push <app>.amr /userdisk/Favorite/<appid>.amr
adb shell miniapp_cli install /userdisk/Favorite/<appid>.amr
adb shell miniapp_cli start <appid> index          # wins 侧不要写成 --index（见 §8）
```
**覆盖安装同一 appid 不会重新解包 `libs/*.so`** —— 换了原生库必须先 `miniapp_cli uninstall <appid>` 再 install（`wifi-login/README.md:81-84`、`docs/project.md:82-90`，实测）。

---

## 5. 重型移植：浏览器 / WPE、DRM↔fbdev shim

### 5.1 现状与硬约束（全部有取证）

| 事实 | 数值 | 依据 |
|---|---|---|
| 官方浏览器包 | `8002482420830506.1_5_8.amr`，199.3 MiB，728 条目 | `README-CVIS.md:50-52` |
| 引擎 | `assets/wpe-runtime/lib/libWPEWebKit-2.0.so.1` **160 MB，仅 aarch64**；自带 glibc、Mesa `kms_swrast_dri.so`、GStreamer、`wpe-drm-minimal` | 同上 `:53-56` |
| 真机内核 | 32 位 ARM 5.10.4；`boot.img` 内核里 `drm` 字符串出现 **0 次**，只有 `cvifb`/VO/DSI | `FBDEV-VIA-DRM-SHIM.md:5-7`、`README-CVIS.md:239-240` |
| 显示 | 只有 `/dev/fb0`：`xres=1020 yres=240 bpp=32`、`hasDBuffer=0`（双缓冲 `FBIOPUT_VSCREENINFO` 被拒） | `docs-digest.md:132-137`、`BUILD-ARMV7.md:185` |
| 触摸 | tslib 协议 `ABS_X/ABS_Y + BTN_TOUCH`，节点 `/dev/input/by-path/platform-4010000.i2c-event` | `BUILD-ARMV7.md:124`、`docs-digest.md:173-191` |
| 内存 | 512 MB（ION 预留后约 230 MB 可用）；无 GPU、无 VPU/RGA、无 dma-heap | `README-CVIS.md:39,167-169` |
| 第一条真坑 | aarch64 JSAPI 在 32 位 Falcon 里 dlopen → `wrong ELF class: ELFCLASS64` → `could not load module 'browser'` → 黑屏 | `README-CVIS.md:63-76`（实测日志） |

### 5.2 armv7 WebKit 构建要点（`BUILD-ARMV7.md`）

- 工具链：WebKit 2.53 需 **C++20**，Buildroot 2018.11 的 GCC 7.3 不够 → Ubuntu 22.04/24.04 的 `gcc-arm-linux-gnueabihf`(GCC 11/13) + **Debian bullseye armhf sysroot**（glibc 2.31 ≤ 设备 2.33，ABI 向后兼容）。
- 编译参数：`-mcpu=cortex-a53 -mfpu=neon-fp-armv8 -mfloat-abi=hard -mthumb -Os`；**不要 `-march=armv8-a`**（内核是 32 位）。
- 构建机：x86_64 Linux ≥32 核 / 64 GB / 200 GB；现有 aarch64 用 `JOBS=72`；WebKit 走独立 build 目录（`build-drm-armv7/`），别复用 aarch64 的。
- 关键开关：`-DPORT=WPE -DENABLE_SKIA=ON -DUSE_SKIA=ON -DENABLE_WPE_QT_API=OFF -DENABLE_WEBDRIVER=OFF -DENABLE_MINIBROWSER=OFF -DENABLE_VIDEO=ON`（其余从 aarch64 的 `CMakeCache.txt` 照抄，保证补丁一致）；源码 revision 必须与 `wpe-drm/webkit-patches/series` 配套（`clone_sources.sh` 里 WebKit 钉的是 `9effc8745be9b7b0fab96b29cc69716c9a5c4ae0`）。
- 产物：`lib/libWPEWebKit-2.0.so.1` + `libexec/wpe-webkit-2.0/{WPEWebProcess,WPENetworkProcess}` + `lib/gstreamer-1.0/*.so` + `lib/dri/swrast_dri.so`（纯 CPU 光栅）。

### 5.3 显示后端两条路（这是移植真正的难点）

| 方案 | 做法 | 工作量 | 风险 |
|---|---|---|---|
| A 改 WebKit | WPEPlatform 新增 `wpe/fbdev/`：`WPEDisplayFBDev`（open `/dev/fb0` + `FBIOGET_FSCREENINFO/VSCREENINFO` + mmap）、`WPEViewFBDev`（收 WebProcess 的 SHM buffer，按 damage memcpy 到 fb0，30fps 节流） | 2–3k 行 C++，且要重编验证 | 要跟 WebKit API 面走 |
| B **假 libdrm**（推荐） | 写一个 `libdrm.so.2` 替代实现：DRM 调用全在用户态模拟，`drmModeAtomicCommit`/`SetCrtc`/`PageFlip` 时把帧 memcpy 到 `/dev/fb0`；`/dev/dri/card0` 用 **FIFO** 占位，`drmHandleEvent` 从 FIFO 读字节触发 `drm_event_vblank` | 1.2–1.8k 行纯 C | Mesa `kms_swrast`/GBM 也走 libdrm，要一起兼容 |

方案 B 的可行证据：引擎 UI 进程实测加载 `libdrm.so.2`/`libgbm.so.1`/`libepoxy`/`kms_swrast_dri.so` 并两次 open `/dev/dri/card0`；渲染路径是 Skia CPU + SHM 帧，**DRM 只负责「把内存里的帧放上屏」**（`FBDEV-VIA-DRM-SHIM.md:14-24`）。需要实现的 DRM 符号约 **45 个**（`FBDEV-VIA-DRM-SHIM.md:27-42` 全表），核心结构 `struct fake_drm{fd;width=1020,height=240,stride=4080;fb_fd;fb_map;buffers[];fbs[]}`，固定 1 connector/1 crtc/1 primary plane。

**方案 B 的当前卡点（必须写进终稿）**：发行包自带的 `libgbm.so.1` 只有 **22 KB**，是精简实现、直接对 DRM fd 做 ioctl，**不经过 libdrm 符号**，假 libdrm 管不到 → 下一步要再写假 libgbm（22 个 `gbm_bo_*`/`gbm_create_device`，300–500 行）（`README-CVIS.md:226-235`）。

另一个已落地的 shim：`cvis-port/drm_xrgb_shim.c`（LD_PRELOAD，把 ARGB 请求映射成 XRGB，字节布局相同），解决 QEMU `bochs-display` 主平面只有 XR24/BX24 而引擎 SHM 帧是 ARGB8888 → `buffer format 0x34325241 … not supported by DRM plane`（`README-CVIS.md:212-215`）。

### 5.4 CVI 运行期环境变量（`make_cvi_amr.py:38-60` 注入）

```sh
export WPE_PANEL_SIZE=1020x240 ; export WPE_DRM_MODE=$WPE_PANEL_SIZE
export WPE_PANEL_ROTATION=0 ; export WPE_TOUCH_ROTATION=0
export WPE_TOUCH_DEVICE=/dev/input/by-path/platform-4010000.i2c-event
export WPE_DRM_FORCE_SHM=1 ; export WPE_DRM_BUFFER_PATH=shm
export WPE_VIDEO_OVERLAY=0 ; export WPE_DRM_USE_OVERLAY=0 ; export WPE_DRM_RGA_ROTATION=off
export WPE_WEBRTC=0
export WPE_WEB_PROCESS_MEMORY_LIMIT_MB=256   # aarch64 官方包默认 550
export WPE_MEMORY_PROFILE=conservative
```
按 `uname -m` 选运行时目录（`assets/wpe-runtime/` aarch64 vs `assets/wpe-runtime-armv7/`），是 `README-CVIS.md:170-171` 的方案。

> 注意：VM 里跑通 ≠ 真机跑通。S7pro VM 用 **arm64 内核 + armhf 用户态 COMPAT**，能执行 aarch64 二进制而真机不能；VM 只能验证「行为/协议」，不能验证「ABI 可执行」（`README-CVIS.md:42-44`）。

---

## 6. 跨应用协议：键盘 / HttpServer / Rime

### 6.1 为什么需要原生 HttpServer

`Shell.startLocalHttpServer` 是**纯静态 GET/HEAD 文件服务**（其他 method 405），JS 收不到请求回调、连接挂不住、响应体造不了。跨应用键盘要的是「调用方 GET 挂起 → 本应用弹键盘 → 输完随该连接返回」，只能原生实现（`LoliAPP-键盘源码/docs/jsapi-HttpServer.md:6-11`、`analysis/03:60-62`）。

### 6.2 三条通道（结果格式统一 `{value,cancelled,ts}`）

| 通道 | 触发 | 回传 | 前置条件 |
|---|---|---|---|
| ⓪ 推荐 | `GET 127.0.0.1:18090/kb?kbReq=&data=&placeholder=&inputMode=` 长轮询 | 同一连接 200 JSON | LoliAPP ≥1.22.9，`/ping` 探活 |
| ① 旧版/无 HTTP | 写 `/userdisk/loli/datas/kb_ext_pending.db` | 轮询 `kb_ext_result_<kbReq>.db`（400ms，5min 超时） | 有 Shell；心跳键 `kb_ext_heartbeat` 的 ts 在 15s 内 |
| ② 兜底 | `$falcon.navTo('falcon://<appid>/tools_keyboard',{data,kbReq})` | 同一结果文件 / `GET 1808x/@file//<abs>` 旁路 | 任何时候；`$falcon` 自定义事件**仅限本应用** |

常量：`kbReq` **幂等**（同 ID = 同一次输入，重挂不丢）；客户端超时 65s；服务端 hold 上限 60s → `504 hold_timeout`；`409 busy`（在服务别的请求）/`409 replaced`（同 kbReq 新连接顶掉旧连接）；静态服务端口 18080（被占则 18081–18085），动态服务固定 18090 且只绑 `127.0.0.1`；结果文件旁路 `GET http://127.0.0.1:1808x/@file//userdisk/loli/datas/kb_ext_result_<kbReq>.db`（`/@file/` 后是**双斜杠接绝对路径**，与端口占用者/rootPath 无关）。依据：`docs/键盘接入-极简指南.md:9-81`、`docs/软键盘-跨应用调用API.md:34-63`。

### 6.3 HttpServer 原生契约（写原生模块的范本）

| 项 | 语义 |
|---|---|
| `start({port,bind,holdTimeoutSec})` | 返回 bool，**幂等**；`holdTimeoutSec` 默认 60 |
| `setEventCallback(fn)` | 一次投递**数组**；事件 `{type:'request',id,method,path,queryString,query,headers,body}` / `{type:'abort',id}` |
| `respond(id,status,body,contentType)` | **幂等**；id 不存在（已超时/断连/重复）返回 false，不抛 |
| hold-until-respond | 请求读完注册 pending 后挂起，到 `respond` 或超期；**超期由原生直接回 504** |
| 无回调时 | 立即 `503 {"error":"no_handler"}` |
| 资源上限 | **8 个并发 pending**（超出 `503 too_many_pending`）、16KB 头、1MB 体、5s 读超时 |
| `stop()` / App 销毁 | 所有挂起连接回 `503 {"error":"server_stopped"}` |

依据：`docs/jsapi-HttpServer.md:12-41`。

**两条踩过的坑（都很致命）**：
1. **HttpServer 是进程级单例** —— 起第二个端口会把第一个顶掉；所以播控 `/lmc*` 最终并回 18090（`analysis/03:264`）。
2. **`setEventCallback` 是全局唯一**，被别人顶掉后重新 `start` **不会自动恢复**，必须重挂（`analysis/03:139-140,266`）。
3. **绝不能 `require` 未实现的原生模块**：会登记进页面 bundle 模块表，**加载即黑屏**；探测一律走 `$falcon.jsapi.*` 或已有 bridge 导出（`analysis/03:147-148`）。
4. **`require('bridge')` 只在入口/页面作用域可用**，共享 chunk 里拿不到 → 必须 `registerChunkBridge` 显式把 bridge 传进去（`analysis/03:44`，真机教训）。

### 6.4 Rime 词库按需下载（30MB 级资源不随包）

- 安装包只带**小清单**（`rime/package.json`，声明 size/sha256/unpackedSize）；大 zip `wanxiang-pure-17.2.5+loli.1.zip`（`size=33916796`，解压 `77161039`）由前端启动后下到 `/userdisk/loliapp/rime/packages/<同名 zip>`，**C++ 侧按文件名嗅探**并沿用同一套 size/sha256 门禁（`RimeResources.cpp:196-202`，`analysis/02:196-208`）。
- 槽位根靠 `dladdr` 反查 `rime_get_api` 所在 `.so`（即 `libjsapi_bridge.so`），取父父目录 → `<slot>/rime/package.json`（`analysis/02:181-183`）。
- 校验分两级：浅校验只查 `.complete` 封印 + 文件存在/非符号链接/size；深校验才全量 SHA-256（自研 `Sha256`，无 OpenSSL 依赖）。**只在 rime 起不来时才做深校验/修复**，避免每次启动算几十 MB 哈希（`analysis/02:210-254,245-255`）。
- 解压与激活很硬：zip 条目数必须等于清单条数、拒绝目录/加密/清单外/重复条目、逐文件 `chmod 0600`+`fsync`；激活写封印→`fsync`→旧目录 `rename` 成 `.old.<pid>`→新目录 `rename`→失败回滚（`analysis/02:241-243`）。
- 词库缺失/损坏走「修复」而非报错（`repairReason ∈ corrupt/version_changed/missing`）；前端据此显示「正在安装/正在修复」。
- 引擎侧异步：`setStateCallback` 注册后 `processKey` 转后台 worker，**同会话连续按键合批（上限 8 键 / 180ms 预算）**，回推帧带 `kc`（会话累计按键数）供前端对账；连续 3 次超阈值（900ms 级）前端降级本地拼写引擎、**2 分钟后再试 Rime**（`analysis/02:103-148`、`README.md:314`）。这是弱机必须保留的兜底。
- **坑**：`reload()` 必须 `keepCallback=true`；丢了回调 → 异步通道永久失效 → 退化成同步逐键 → **T9 卡死 JS 线程**（`analysis/02:346`，已确认根因）。

---

## 7. 文件管理与 Shell 类原生能力及其风险

### 7.1 `Files` 模块 8 个方法（`Files.cpp:953-972`）

| 方法 | 形态 | 作用 | 页内是否用 |
|---|---|---|---|
| `listFiles(path)` | 同步 | 列目录（`name/type/size/sizeBytes/mtime/isDir/is_dir`），失败**静默空数组** | ✔ |
| `fsAction({cmd,path,newPath})` | 同步 `{code,msg}` | `touch/mkdir/rm/mv(=rename)/cp/write` | ✔ 用 4 个 |
| `getFileIndexStatusAsync()` | Promise | 索引状态 `{status:missing|incompatible|ready,entryCount,builtAt,buildDurationMs}` | ✔ |
| `buildFileIndexAsync()` | Promise | 全盘 DFS 建 SQLite 索引（`/userdisk/loli/indexes/file_search_v1.sqlite3`） | ✔ |
| `searchFileIndexAsync(opts)` | Promise | 子串搜索（`instr(name_fold)`/`instr(path_fold)`，**无分词/FTS**），`maxResults` 默认 500、上限 1000 | ✔ |
| `readFile(path)` | 同步 | 整文件读入内存 | ✘ |
| `getSystemInfo()` | 同步 | statvfs+sysinfo+`/proc/mounts`，`fsType` **硬编码 "EXT4"** | ✘ |
| `patchBluetoothAudio()` | 同步 `{code,msg}` | `system()` 跑 7 步 mount/killall | ✘ |
| ~~`openFile(path)`~~ | **未注册** | 前端调了但原生没有 → 「打开未知类型文件」恒无反应 | ✘ |

依据：`LoliAPP-文件管理源码/README.md:115-130`、`analysis/02-原生层-Files.md:53-62,77-86`。

### 7.2 「超能力」清单与真实风险（这是终稿里最该警示的一节）

| 能力 | 事实 | 风险 |
|---|---|---|
| **无路径沙箱** | 7 个写类 cmd 里**只有 `rm` 做路径归一化并拒绝 `/`**；`touch/mkdir/mv/cp/write` 全用原始字符串，无 allowed-root、无 `realpath` | 能不能改 `/system`/`/data` 只取决于进程 uid，**原生不拦** |
| `touch` | 用 `std::ofstream` 默认 `trunc` → **清空已存在的同名文件**，不是 POSIX touch 语义 | 复用它实现「更新 mtime」会毁数据 |
| `readFile` | 整文件读入无上限 + `c_str()` 交回 JS | NUL 截断（二进制）、GBK 乱码、大文件 OOM |
| 全盘索引 | 从 `/` DFS，只排 `/proc /sys /dev /run` + 索引目录；`lstat` 不跟符号链接；无进度、无取消、无分页 | 弱机耗时不可控；`search` 与 `build` 不共用锁（构建中搜索读到旧库） |
| **降 nice 不恢复** | `setpriority(PRIO_PROCESS,0,10)` 改的是**整进程**，建完索引**没有恢复** | 建过一次索引，整个桥进程长期低优先级 → 「建完索引整体变卡」 |
| `patchBluetoothAudio` | `system()` 执行 `mkdir/mount --bind/echo/chmod/umount/mount/killall -9`，成功判定只看最后一条退出码 | 需 root、**无回滚**、错误被掩盖；`ui/` 内无调用点 = 暴露了特权却没人用 |
| Shell 类 | 合并库 `libjsapi_Eric.so` 的 `Shell` 走 `/bin/sh -c`，返回 stdout/stderr/exitCode/success；**exitCode 可能假 0**（宿主提前回收子进程） | 命令注入面：路径/参数进 shell 即同权执行 |

依据：`文件管理 analysis/02:110-132,229-266,342-355`、`docs-digest.md:237-242`。

**唯一做对的两处**（值得抄）：递归删除用 `lstat`，符号链接只 `unlink` 不跟随（等价 `rm -rf` 不跟链接）；外部命令用 `fork+execvp` 固定 argv + `--` 隔离，避免文件名注入（`Files.cpp:31-52,108-132`）。

整改模板（`posc-docs/practice/jsapi.md:48-67`）：① 白名单写死在代码里，不接受外部输入扩展；② 不可逆操作二次确认并显示具体目标；③ 写文件用临时文件 + rename，失败不留半成品。

---

## 8. 真机加载 / 崩溃 / 被摘除的排查法

### 8.1 按报错首行定位（一表流）

| 现象 | 根因 | 处置 |
|---|---|---|
| `wrong ELF class: ELFCLASS64: dlopen in dynamic_load_jsapi` | 32 位进程加载 64 位 .so（**与内核位数无关，ABI 必须匹配加载者**） | 换对应架构 .so；`file` 先验 |
| `could not load module filename 'xxx'` + 黑屏 | .so 未打进包 / 名字不对 / 依赖缺失 / SKU 目录不匹配 | `readelf -d` 看 NEEDED；`libs/<arch>-<sku>/` 目录名必须与设备 ABI 一致 |
| `undefined symbol: _ZNSt3__1…` | zig/clang 走了 libc++，固件是 libstdc++ ABI | 见 §3.1 |
| `GLIBCXX_3.4.30 not found` | 符号版本超设备 | 静态链 libstdc++/libgcc |
| `runtime dir missing` 但目录在 | 32 位 `stat` 在 overlayfs 上 `EOVERFLOW` | `-D_FILE_OFFSET_BITS=64 -D_LARGEFILE_SOURCE` |
| `install failed: 2` | amr 解析失败（`cert` 格式/字段错是最常见） | 重算 cert（对象格式） |
| `install failed: 3` | 解压失败（zip 损坏/条目非法） | `unzip -l` 验包 |
| 覆盖安装后新 .so 不生效 | PMS **不重新解包 `libs/*.so`** | 先 `uninstall` 再 `install`（会清应用数据） |
| 应用装了但**桌面不出现** | manifest 展示字段被签名脚本覆盖 → `packages.json` 里 appName/icon 为空串 | 在打包器 manifest 之上**追加**签名字段，别整体重写 |
| 页面加载即黑屏（非 .so 问题） | 页面 `require` 了未实现的原生模块（进模块表） | 探测走 `$falcon.jsapi.*`；静态 `import 'global'` 同样黑屏 |

依据：`README-CVIS.md:63-76`、`docs-digest.md:37-99`、`pstore/GUIDE.md:288-297,353-360`、`pstore/CHANGELOG.md:180`、`analysis/03:147-148`。

### 8.2 日志与取证位置

| 位置 | 内容 |
|---|---|
| `/userdata/applog/DictPen_YYYYMMDD_HHMMSS.log` | miniapp 主日志（`runDictPen` 重定向） |
| `/userdata/applog/YD_PEN_APP.log` | 老笔日志；**第三方 `console.*` 不落盘，`miniapp_cli debugApp` 后方可，且只有 `console.warn` 可靠** |
| `/userdisk/corefile/<ver>/miniapp-*.dmp` | Breakpad dump |
| `/userdisk/loli/datas/*.db` | Datas 键值（kb_ext_* 等） |
| `/userdata/miniapp/resources/env.json`、`/etc/miniapp/resources/cfg.json` | 屏幕/主题/面板几何（`dbuffer/direction/tp_direction/xoffset`） |

依据：`docs-digest.md:76-80,117-123`、`pstore/GUIDE.md:331-336`。

### 8.3 操作纪律

- **不要 `killall miniapp`**：watchdog/guardian 会把它拉起来并可能重启设备；"重载 = install + start"（`docs-digest.md:51-57`）。
- **`miniapp_cli start <appid> --index` 是陷阱**：`--index` 被当页面名 → 找 `--index.js.bin` 失败 → 在 `mounted` 前崩；返回 `{"ret":0}` **不等于成功**。同一仓库的 `src/README.md:35` 就写错了，别照抄。
- 第三方 `startService` 一律 `not authorized`（`JSAms::checkPermission`），返回 `{"ret":0}` 是骗人的（`docs-digest.md:51-57`）。
- `miniapp_cli capture` 在部分固件产出无效图（实测恒 1130 字节），排查以日志 + `status.json` 为准（`wifi-login/README.md:226-232`）。

---

## 附：关键坑 TOP12

1. **bridge 不 `#ifdef` 就引用被剔除的模块** → 靠 `-Wl,-unresolved-symbols=ignore-all` 掩盖，运行到才炸（`CMakeLists.txt:241`）。
2. **静态链 libstdc++ 在 rka 上反向致命**：uClibc 工具链 vs 设备 malloc 校验不一致，首次网络请求 SIGABRT（`CMakeLists.txt:260-263`）。
3. **zig 默认 libc++** → `std::__1` 与固件 `std::__cxx11` 不兼容；头文件顺序错了就必然重演（`README-CVIS.md:97-109`）。
4. **32 位漏 LFS**：overlayfs inode 超 32 位 → `stat` 报 `EOVERFLOW`，`access` 却成功，极难定位（`README-CVIS.md:127-142`）。
5. **`cert` 格式写错 = `install failed: 2`**，且没有明确报错（`src/README.md:58-63`）。
6. **覆盖安装不更新 `libs/*.so`**，改原生库必须 uninstall（`wifi-login/README.md:81-84`）。
7. **HttpServer 进程级单例 + 回调全局唯一**：起第二个端口顶掉第一个；回调被顶掉后重新 start 不恢复（`analysis/03:264-266`）。
8. **`require` 未实现模块 → 加载即黑屏**；共享 chunk 里 `require('bridge')` 拿不到，必须 `registerChunkBridge`。
9. **Rime `reload()` 丢回调 → 异步通道永久失效 → T9 卡死 JS 线程**（`analysis/02:346`）。
10. **Files 的 `setpriority` 改整进程且不恢复**；`touch` 会静默清空同名文件（`文件管理 analysis/02:344-345`）。
11. **文件类原生模块没有路径沙箱**：`touch/mkdir/mv/cp/write` 全用原始字符串，"权限模型"完全靠调用方（`文件管理 analysis/02:346`）。
12. **假 libdrm 打不通精简版 libgbm**：22KB 的 `libgbm.so.1` 直接 ioctl，不经 libdrm 符号（`README-CVIS.md:226-235`）。

## 附：可复用命令与代码片段

```bash
# --- A. 原生 .so 出包后四连检（wifi-login CI 同款思路）
file  libjsapi_xxx.so
readelf -h libjsapi_xxx.so | grep -E 'Class|Machine'
readelf -d libjsapi_xxx.so | grep NEEDED
nm -D   libjsapi_xxx.so | grep custom_init_jsapis     # 必须命中，否则运行时注册不到
```

```bash
# --- B. 交叉编译（键盘全量含 Rime，aarch64）
cd jsapi && cmake -B build_docker \
  -DCROSS_TOOLCHAIN_PREFIX=/usr/bin/aarch64-linux-gnu- \
  -DDEPS_ROOT=$PWD/deps/x7 -DRIME_DEPS_ROOT=$PWD/deps/x7/rime \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_SHARED_LINKER_FLAGS='-static-libstdc++ -static-libgcc'
cmake --build build_docker -j4
cp build_docker/libjsapi_bridge.so produce/libjsapi_bridge_x7.so
```
依据：`LoliAPP-键盘源码/README.md:255-265`。

```bash
# --- C. armv7 单模块（panet 式，原生工具链，Linux 构建机）
TC=armv7-eabihf--glibc--stable-2018.11-1
$TC/arm-buildroot-linux-gnueabihf/bin/arm-buildroot-linux-gnueabihf-g++ \
  -fPIC -shared -Os -g -std=c++11 -fexceptions \
  -D__DEBUG -DHAASUI_LOG_TO_SYSLOG -D_GLIBCXX_USE_CXX11_ABI=1 \
  -D_FILE_OFFSET_BITS=64 -D_LARGEFILE_SOURCE \
  -I jsapi -I jsapi/iot-miniapp-sdk/include -I jsapi/src/jsapi_xxx \
  $(find jsapi/iot-miniapp-sdk/src jsapi/src -name '*.cpp') \
  -o out/libjsapi_xxx.so -ldl -lpthread
```
依据：`笔上浏览器/cvis-port/build_jsapi_armv7.sh:12-33`（原文含 zig 版本见同目录 ps1）。

```python
# --- D. 任意目录树 → 合规 .amr（重算 cert，原子落地）
# 用法：python pack_amr.py <tree_dir> <out.amr> [--manifest-template manifest.json]
# 关键：cert[rel] = {"size": os.path.getsize(full), "md5": md5(full)}；manifest.json 自身不计入 cert
```
依据：`笔上浏览器/cvis-port/pack_amr.py`。

```sh
# --- E. 跨应用键盘调用（调用方视角，最短路径）
GET http://127.0.0.1:18090/ping                      # → {"ok":1,"v":"1.22.13"}
GET http://127.0.0.1:18090/kb?kbReq=<ID>&inputMode=text   # 挂起 60s；超时 504 用同 ID 重发
# → 200 {"value":"…","cancelled":false,"ts":1760123456789}
```
依据：`LoliAPP-键盘源码/docs/键盘接入-极简指南.md:9-51`。

## 附：覆盖清单

| 范围 | 已读（全部/摘读） | 未覆盖 / 缺口 |
|---|---|---|
| 键盘源码 | `README.md`(337行全)、`analysis/02`(405行全)、`analysis/03`(276行全)、`analysis/05`(前90行)、`docs/` 4 篇全、`native/jsapi/CMakeLists.txt`(267行全)、`src/bridge.cpp`(99行全)、`src/Spell/Spell.h`(全)、`rime/package.json`(全)、`tools/rime/build_rime_deps.sh`(grep 关键行) | `Spell.cpp`(1355行) 只经 analysis 二次引用、`keyboard.vue`(3644行) 未直读、`analysis/01/04` 未读 |
| 文件管理 | `README.md`(243行全)、`analysis/02`(399行全) | `analysis/01/03/04`、`files.vue`、`Files.cpp` 未直读（引 analysis） |
| LoliAPP 仓库 | 只有 `.git`，且**是一次中断的 shallow clone**：`HEAD`=`ref: refs/heads/.invalid`、`refs/` 空、`objects/pack/` 只有一个 `tmp_pack_rLJUAH`(4.0MB)、`shallow.lock` 残留 → `git log/branch/rev-list` 全部 `fatal: your current branch appears to be broken` | 历史**不可用**；origin 配置存在但含明文凭据，**不得写进终稿** |
| 笔上浏览器 | `cvis-port/{README-CVIS.md,BUILD-ARMV7.md,FBDEV-VIA-DRM-SHIM.md}` 全、`pack_amr.py`/`make_cvi_amr.py`/`build_jsapi_armv7.{sh,ps1}`/`clone_sources.sh` 全、`_analysis/{docs-digest.md}(352行全)、src/README.md` 全、`build_err.log` | `vm-facts.md`(26KB) 只 grep、`run.sh`(33KB)/`unpacked__manifest.json`(97KB) 未读、`fake_libdrm.c`(22KB) 只读文档描述、`WPE4YDPv2/` `youdao-browser-pen/` 目录未展开 |
| wifi-login | `README.md`(274行全)、`docs/{cvi-jsapi-http.md,project.md}` 全、`SKILL.md` 全、`ADAPTER.md` 前120行、`CHANGELOG.md`(grep)、`native/panet/{CMakeLists.txt,panet.cpp 头尾}`、`.github/workflows/build.yml` 前120行 | `ADAPTER.md` 后112行、`h3c-imc-portal.md`(54KB)、`native/sdk/**` 全量头文件未逐个读 |
| 公共开发环境 | `_ref/tc`、`_ref/docs2` 目录清单、`_ref_app/_ref_settings` 的 manifest+文件树（实测）、`_ref/{zig,qjs,miniapp-sdk}` 仅结构 | `_ref/zig/**`(巨量，未读)、`_device_dump`、`_tools` 未读 |
| 官方文档 | `组合包打包规范.md`(全)、`posc-docs/jsapi/{arch,jsapi_use_mode}.md`、`ext/{compile,hello,params}.md`、`practice/{build,jsapi}.md`、`jsapi/system/falcon/pm.md`、`pstore/{GUIDE 节选,CHANGELOG grep}` | `posc-docs/pstore/README.md/SPEC.md`、`all-in-one*.md`(只 grep) |

**待验证清单（终稿若要写必须标注）**：① CVI 到底是 ARM CV1826 还是 RISC-V C906；② CV1826 的 glibc 是 2.23 还是 2.33；③ rka 真机是否真的跑 Spell（CMake 无宏隔离）；④ `readelf --version-info` 那套「最高符号版本」命令本工作区未实跑；⑤ s6/armv7 上 Files 索引是否真的可用（sqlite3 依赖 `deps_stub` 桩）。
