# 运行时与生命周期

## 三条 JavaScript 接口路径

| 路径 | 用法与边界 |
|---|---|
| 容器全局 | `$falcon`、`$appid`、`$workspace`、`$dataDir` 由容器注入。页面和服务分别有自己的工作上下文 |
| 旧 JSAPI 桥 | `$falcon.jsapi.<module>.<api>`。上游编译器把 `$jsapi/<module>` 依赖改写成这类访问。部分接口接受成功/失败回调或 Promise |
| 原生 ES 模块 | `import fs from 'fs'` 等导入名称由容器加载器解析。接受默认导出、命名导出和类取决于模块自身 |

共享 JSAPI 位于设备公共目录，私有 JSAPI 由应用包的 `libs/` 提供。包可按 CPU 或机型组织原生库。独立 Linux 进程、浏览器和模拟器需要各自的适配。运行时导入名与 C++ 注册函数名可能不同，尤其是 `am` 与内部 `$am` 这类桥接层。[编译器模块插件](https://github.com/penosext/aiot-vue-cli/blob/master/src/rollup-plugins/falcon-module.js) · [私有库与共享库](https://www.yuque.com/wcye0k/haasui/tao59ua)

## 全局与容器环境

| 接口 | 说明 |
|---|---|
| `$falcon.App`、`$falcon.Page` | App、Page 基类 |
| `$falcon.$app`、`$falcon.getPage(component)` | 当前应用实例和组件所在页面 |
| `$falcon.env` | 文档包含 `platform`、`version`、`apiVersion`、`deviceModel`、`deviceWidth`、`deviceHeight`。这些字段来自容器，目标机尺寸另有固件配置作证 |
| `$falcon.jsapi` | 旧桥根对象。按模块和能力探测实际成员 |
| `$appid: string` | 当前 JS 应用标识。原生权限边界可从实际 `JSContext*` 取标识 |
| `$workspace: string`、`$dataDir: string` | 安装目录和私有数据目录。前者常用于拼接资源路径 |
| `console` | 容器日志通道。字节码可见 `log`、`info`、`warn`、`error` 和 `debug` |
| `setTimeout`、`clearTimeout`、`setInterval`、`clearInterval` | 框架定时设施。应用、页面或服务结束时清理自行注册的定时器 |
| `process`、`process.env` | 框架字节码使用的进程/环境入口。另有同名原生模块，完整 Node.js `process` 契约不可套用 |

独立运行原厂 QuickJS 得到 1,326 个反射路径，含标准对象、构造器、静态方法、原型、符号属性与 getter/setter。例如 `Map`、`Set`、`Proxy`、`Promise`、`Reflect`、`SharedArrayBuffer` 和 `Atomics` 存在。**本机引擎的 BigInt 字面量不可用。** 真机探针中 `typeof BigInt` 为 `undefined`，编译 `1n` 抛出 `SyntaxError`。独立上下文中的 `window`、`document`、`fetch`、`require`、`Buffer` 同样为 `undefined`。容器可以注入额外名称，渲染器的 `$document` 是框架内部对象。[容器全局信息](https://www.yuque.com/wcye0k/haasui/kkq67t8d9dxazhy3) · [全局与应用对象](https://www.yuque.com/wcye0k/haasui/gmp3sdl27sbl7t4g) · [QuickJS 2020-07-05](https://github.com/bellard/quickjs/tree/89007660998db0ee55f0ab3b34bb1a84f86fd3c4)

## App、Page 与组件

入口 `app.js` 导出 `$falcon.App` 的子类。`app.json` 的 `pages` 将页面名映射到 Page 脚本或 Vue 组件。`index` 是约定的默认页面。直接指定 Vue 组件时由容器创建 Page 实例。

| 对象 | 成员 |
|---|---|
| App | `$meta`、`launchOptions`、`$falcon`、`finish()` |
| App 生命周期 | `onLaunch(options)` 首次初始化，`onShow()` 进入前台，`onHide()` 离开前台，`onDestroy()` 销毁。固件另外可见 `onError`，处理参数和传播规则未确认 |
| Page | `$root`、`$pageName`、`$pageId`、`loadOptions`、`newOptions`、`setRootComponent(component)`、`finish()` |
| Page 生命周期 | `onLoad(options)` 首次装载，`onNewOptions(options)` 复用时更新参数，`onShow()`、`onHide()`、`onUnload()`。通常在 `onLoad` 设置根组件 |
| Page 桥 | `$dom`、`$animation`、`$npage`、`on(event, handler)`、`off(event, handler)` |
| Vue 组件 | `this.$app`、`this.$page`、`this.$falcon`，Vue 侧可见 `$refs`、`$el`、`$root`、`$parent`、`$children`、`$attrs`、`$listeners`、`$slots`、`$scopedSlots`、`$props`、`$data`、`$options`、`$emit`、`$on`、`$off`、`$once`、`$watch`、`$set`、`$delete`、`$nextTick`、`$forceUpdate`、`$createElement`、`$mount`、`$destroy` |

页面的 `newOptions` 保留最近一次重开参数。组件移出树和 App 进入后台是两个生命周期，订阅与资源释放按各自的生命周期执行。[应用生命周期](https://www.yuque.com/wcye0k/haasui/suwqxs) · [全局与应用对象](https://www.yuque.com/wcye0k/haasui/gmp3sdl27sbl7t4g)

## 事件与导航

| 接口 | 形态 |
|---|---|
| `$falcon.on(eventName, callback)` | 订阅全局/模块事件。常见载荷 `{type, timestamp, data}` |
| `$falcon.off(eventName, callback?)` | 清理该回调或该事件的订阅。建议用同一函数引用 |
| `$falcon.trigger(eventName, data)` | 触发应用事件。模块事件通常采用 `module.event` 标识 |
| `$falcon.navTo(target, options?)` | 页面名，或容器格式 `falcon://<appid>/<page>`、`falcon://{<category>}/<page>`。跨应用目标须存在 |
| `$falcon.closePageByName(pageName)`、`closePageById(pageId)` | 按名称或实例 ID 关闭页面 |
| `$falcon.closeApp()`、`$falcon.$app.finish()` | 关闭应用。后台服务留存需看框架关闭参数与服务策略 |
| `$page.$npage.setSupportBack(supported)` | 开关容器默认返回处理 |
| `$page.$npage.on('backpressed', handler)`、`off(...)` | 页面返回键事件 |
| `$page.$dom.getComponentRect(ref)` | 文档返回 `{result,size:{left,top,right,bottom,width,height}}` |
| `$page.$dom.scrollToElement(ref, options?)` | 滚动至组件。须处在已布局且可滚动的上下文 |
| `$page.$animation.transition(ref, options, callback?)` | 启动组件样式补间。具体能力随渲染器与属性而变 |
| 原生 `$input.KeyChannel` | 原型含 `unhandledKey` 属性及 `injectKey`、`close`。用于底层输入，事件格式、持有者和普通应用权限待确认 |
| 原生 `im` | 命名导出 `append`、`clear`、`confirm`、`delete`、`searchWord`、`supportChinese`。离线反射读到 `supportChinese=false`，真实输入法面板和硬件上下文会影响行为，形态待核对 |

公共错误边界包括不存在的页面、错误的 URI 以及把模块私有事件名当成所有设备共有名称。导航和关闭操作改变设备当前页面，运行只读测试时跳过。[页面导航](https://www.yuque.com/wcye0k/haasui/ykd74pqzf6ilo37a) · [应用和页面管理](https://www.yuque.com/wcye0k/haasui/zt5iyzoup3y4v0v2) · [DOM 模块](https://www.yuque.com/wcye0k/haasui/cinyl2)

## 后台服务

固件内有独立的 `jsfm-service.js.bin`，其中记录的服务框架版本为 `1.3.0`。原生 `ServiceAppImpl::createContext()` 建立服务的 `JSContext` 并设置自身 appid，事件分发和执行线程与前台页面分离。运行时源码缺失的回调以下按固件证据记录。

| 入口 | 可确认的成员 | 尚待核对 |
|---|---|---|
| `Service`、`$service` | `onCreate`、`onNewOptions`、`onDestroy`、`onConnected`、`onDisconnected`、`onCommand` | 连接对象形状、命令回调返回与错误协议 |
| `ServiceProvider`、`$service_provider` | `onNewOptions`、`onConnected`、`onDestroy`、`onMessage`、`onCommand` | provider 注册声明细节、广播与服务持久化边界 |
| 内部 `$service_proxy` | 独立反射的默认类有 `isConnected`、`connect`、`sendCommand`、`disconnect`、`on` 和 `off` | 建连参数、回包、事件及普通 app 的稳定导入路径 |
| `miniapp_cli startService <appid> <service>` | 容器 CLI 打开应用已声明的服务 | 第三方服务名、常驻选项及配置版本取决于应用包 |

带 `JSContext*` 的原生回调可用 `JQuick::getAppid(ctx)` 取得归属。相同 PID 可同时运行不同 appid，`getTopApp()` 只表达前台。上游 QuickJS 的 `JS_ExecutePendingJob(rt, &ctx)` 在执行任务后才写回 `ctx`。工作队列若要保留调用身份，应在入队时保存 appid。[QuickJS 源码](https://github.com/bellard/quickjs/blob/89007660998db0ee55f0ab3b34bb1a84f86fd3c4/quickjs.c)

**独立 QuickJS 上下文不支持直接启动服务框架。** 本机独立探针直接执行 `jsfm-service.js.bin` 时得到 `TypeError: parent class must be constructor`。该脚本依赖容器预先安装的原生基类与事件桥。

## 框架字节码和内部入口

| 文件 | 作用与可见导出 |
|---|---|
| `js-framework.min.bin` | 页面框架引导脚本。可见 Vue/Weex 兼容层、生命周期及路由的内部属性 |
| `jsfm-nvue.js.bin` | UI 框架模块，依赖原生 `nvue`。可见 `App`、`Page`、`Falcon`、`WeexInstance` 与内部加载方法 |
| `jsfm-service.js.bin` | 服务引导与事件分发，上述服务对象属于容器注入 |
| `events.js.bin` | 离线反射确认 `default` 为 EventEmitter 构造器，另有命名导出 `once`。实例成员有 `on`、`off`、`emit`、`once`、`addListener`、`prependListener`、`prependOnceListener`、`removeListener`、`removeAllListeners`、`listeners`、`rawListeners`、`listenerCount`、`eventNames`、`setMaxListeners`、`getMaxListeners` |
| `util.js.bin` | 离线反射确认默认对象的 `inherits(ctor, superCtor)`。设备同时有同名原生注册，实际选择受加载顺序影响 |
| `qjs-dbus.js.bin` | `default`。依赖 `dbus`、`util`、`events`。可见 Bus、DBusError、Interface、ServiceObject、ServiceInterface 和信号/属性/方法代理，`dbus` 后端的普通应用可用性未确认 |

**内部入口，契约未确认。** 字节码中的 `__applyTo`、`__modular`、`__NAVIGATOR`、`__JSAPI`、`__loadPage`、`__loadModuleDefault`、`__loadKeyFrames`、`__registerThemeBroadcast`、`__unregisterThemeBroadcast`、`__WEEX_CALL_JAVASCRIPT__`、`$_Falcon`、`$requireWeexModule`、`$document` 与渲染或分发层有关，装载时序、形参和可覆写性尚无稳定契约。

## 原生边界

| C/C++ 接口 | 使用点 |
|---|---|
| `registerCModuleLoader(name, LoadCModuleFunction)` | 原生扩展向容器提交 JS 模块 loader |
| `custom_init_jsapis()` | 私有库或公共库进入注册流程的约定符号。OEM 实现还包含启动事件和文件操作 |
| `JQFunctionInfo::GetContext()`、`GetReturnValue()`、`Argv()`、`Length()` | 同步桥上的原生上下文、回包和参数。同步接口运行在 JS 线程 |
| `SetProtoMethod`、`SetProtoMethodPromise`、`JQAsyncInfo::post/postError`、`JQPublishObject` | 同步函数、工作线程 Promise 和原生事件 |
| `postJSMessage(callback, context, argc, argv)` | 从其他线程回送 JS 线程所需的容器接口 |
| `JQuick::getAppid(ctx)`、`getWorkspace(ctx)`、`getDataDir(ctx)`、`getTopApp()` | 原生上下文访问器。`getAppid` 和 `getTopApp` 含义不同 |
| `JQuick::registerAppLifecycle(cb)`、`unregisterAppLifecycle(cb)` | 监听创建、前台、暂停、销毁四类原生通知 |

只在应用提供受信原生库时使用这些入口。C++ 符号和 JS 模块导出在不同 ABI。原生同步函数应处理快速输入转换，阻塞文件或网络 I/O 交给工作线程。[Native 扩展方案](https://www.yuque.com/wcye0k/haasui/tq1sic) · [JSAPI 同步、异步与消息](https://www.yuque.com/wcye0k/haasui/gnfhqhzvtfib1iee)

## 容器诊断 CLI

目标固件的帮助列出 `memoryApp`、`trimImageCache`、`debugApp`、`debugService`、`memoryUsage`、`memoryUsageGC`、`dumpMemory`、`install`、`uninstall`、`start`、`startService`、`capture`、`captureFB`、`beginMonkey`、`stopMonkey`、`injectKey`、`setRenderConfig`。它们是诊断命令，无同名全局 JS API。

**本机启动语法**是 `miniapp_cli start <appid> <page>`。固件帮助中带 `--` 的写法曾在本机导致黑屏。截图复用目标路径可能返回旧帧。`captureFB` 在此前同机测试曾返回错误，无法作为稳定替代。卸载会清除应用存储。dump、GC、猴子测试、按键注入和渲染设置分别会改变诊断目标的状态。[本机实战](../quick-reference.md) · [CLI 原始手册](https://www.yuque.com/wcye0k/haasui/gzwcwy)
