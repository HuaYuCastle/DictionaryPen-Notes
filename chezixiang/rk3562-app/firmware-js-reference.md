# RK3562 Y02 原厂 JavaScript 框架接口文档

适用于实测设备的 RK3562-Y02 变体，Linux 5.10.160、AArch64，原厂 `miniapp`、Falcon、QuickJS 与 Youdao JSAPI。接口表以 **2026-11-30 采集的固件**为准。设备屏幕配置是 936 × 280。

| 文档 | 内容 |
|---|---|
| [运行时与生命周期](firmware-js/runtime.md) | 全局对象、App、Page、Service、事件、导航、模块加载与原生扩展 |
| [系统模块](firmware-js/system.md) | 文件、存储、数据库、网络、应用管理、进程、音视频及上游声明 |
| [Youdao 原生扩展](firmware-js/youdao.md) | 核心和 OEM 模块、设备服务、接口限制及风险 |
| [组件与样式](firmware-js/ui.md) | 标签、属性、事件、指令、组件方法和样式支持 |

已复核 54 个直接 C 注册模块和 1 个容器 C++ 注册模块的导出对象，记录 2,291 条属性路径。另在真机独立 QuickJS 中读取 1,326 条内建属性路径，并检查六份框架字节码。路径数包括构造器、原型、描述符和元数据。各章节列出模块、接口和适用边界。

## 接口状态

| 状态 | 依据 |
|---|---|
| 真机验证 | 在目标设备上执行了只读探查或独立 QuickJS 测试，细节附在对应接口旁 |
| 离线反射 | 隔离环境通过同一份固件库创建模块或读取属性描述符，可核对名称、类型和形参长度 |
| 固件注册 | 字节码导出表或原生注册点里出现该名称，可以确认所属层和入口 |
| 文档声明 | 上级 SDK 或上游手册描述了接口，真机实现、机型适配和调用权限需独立核实 |
| 用途未确认 | 已发现入口、属性或符号，仍缺参数、返回、触发条件或行为证据 |
| **不可用** | 有具体证据说明当前限定场景缺少实现、依赖、权限或参数支持，原因写在接口旁 |

形参长度是 JavaScript 的 `function.length`，不等同于可接收的参数数。原生属性描述符中的 getter 和 setter 仅按描述符登记，实际取值和副作用另行标注。二进制符号和字节码里的字符串线索仅作为定向分析材料。

## 不可用接口速查

| 接口或使用方式 | 已知限制 |
|---|---|
| `BigInt`、`1n` | 真机原厂 QuickJS 中构造器缺失，字面量解析抛出 `SyntaxError`。详见[运行时](firmware-js/runtime.md#全局与容器环境) |
| 在独立 QuickJS 中直接执行 `jsfm-service.js.bin` | 真机运行得到 `TypeError: parent class must be constructor`。后台服务的引导需要容器注入 |
| `window`、`document`、`fetch`、`require`、`Buffer` | 独立 QuickJS 未注入这些名称。小程序的容器对象和框架模块见[运行时](firmware-js/runtime.md) |
| 上游 `screen`、`power`、`system_kv` | 基础实现仅有声明，需 OEM 提供器。本机亮度、电池和系统管理走各自的 Youdao 扩展。详见[系统模块](firmware-js/system.md#上游硬件声明与本机边界) |
| 上游 `io` 板卡接口、Walos `bashi` | 本机排查到的原厂公共提供器中无同名模块。板级功能或随包扩展依赖另行集成 |
| `fs.readFile` 读取含 NUL 的二进制 | Y02 社区实测记录存在字符串截断，文本接口不能完整返回此类数据。详见[系统模块](firmware-js/system.md#文件存储和数据库) |
| 输入组件直接赋值 `$el.value`、Lottie 图像/文本/蒙版图层、CSS `radial-gradient` | 上游组件文档明确列出限制。详见[组件与样式](firmware-js/ui.md) |

原生模块反射使用目标固件库和原厂事件线程，在离线隔离环境中运行。离线验证只进行了模块初始化和属性读取，未执行导出方法或 getter。硬件、账号、网络、系统状态和普通应用权限的调用结果须结合具体场景验证。

## 固件指纹

| 文件 | SHA-256 前 16 位 | 作用 |
|---|---|---|
| `/usr/lib/libfalcon.so` | `372e4792c8608e5b` | 容器、页面、服务、渲染、内置原生模块 |
| `/usr/lib/libquickjs.so` | `97d08b9b58276c3a` | JS 引擎与字节码解释 |
| `/usr/lib/libjsapi_proxy.so` | `cb63ece0b7859c2a` | QuickJS 模块适配、原生对象和调用上下文 |
| `/etc/miniapp/jsapis/libjsapi_export_core.so` | `78558d3d3181eb08` | Youdao 核心扩展 |
| `/oem/secondary/etc/miniapp/jsapis/libjsapi_export.so` | `caa5ae5b7477a022` | OEM 设备扩展 |
| `/bin/miniapp_cli` | `6a61082d6f5d8308` | 设备端容器命令 |

框架字节码位于 `/etc/miniapp/resources/framework/`。路径相对于该目录。

| 文件 | 字节数 | SHA-256 前 16 位 |
|---|---:|---|
| `js-framework.min.bin` | 110,905 | `49accd22a398aed0` |
| `jsfm-nvue.js.bin` | 60,023 | `2a1ed2dc7696c4c6` |
| `jsfm-service.js.bin` | 4,991 | `c9a23ebff23c88cf` |
| `js_modules/events.js.bin` | 6,230 | `ccacc2806cba9e8f` |
| `js_modules/qjs-dbus.js.bin` | 14,452 | `44c6e17ffac3e77e` |
| `js_modules/util.js.bin` | 219 | `0424f2f849787c0c` |

可通过 ADB 读取 `uname -m`、`uname -r`，对上表中的绝对路径执行 `sha256sum`。复核模块来源时，可检查三个共享提供器中对 `registerCModuleLoader` 的调用，以及容器的 C++ 模块注册。离线反射从模块命名空间开始读取属性描述符，并访问默认导出对象及其原型。

同一个 `/usr/bin/miniapp` 进程运行页面、服务和包内原生扩展。原厂公共模块和包内私有库属于不同的分发范围。社区示例中的 `langningchen`、`pstore_license`、Walos `bashi` 以及浏览器 mock 需由各项目或设备额外提供。对原厂模块的判断先看这台机子的注册与加载路径。跨机型资料按 Cloudpan、penosext 示例、上级 SDK 的顺序查证。[Cloudpan](https://github.com/penosext/Cloudpan) · [penosext/miniapp](https://github.com/penosext/miniapp) · [HaaS UI 手册](https://www.yuque.com/wcye0k/haasui) · [Y02 开发笔记](falcon-app-development.md)
