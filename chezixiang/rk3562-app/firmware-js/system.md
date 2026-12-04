# 系统模块

## 文件、存储和数据库

| 模块 | 接口与返回 |
|---|---|
| `fs` | `readdir(path, {withFileTypes?}?)` 返回文件名或 `Dirent[]`。`exists(path)` 返回存在性，`stat(path)` 提供 `size`、`atimeMs`、`mtimeMs`、`birthtimeMs`。`readFile(path)` 返回文本。文档中的 `mkdir(path)`、`rm(path)` 处理应用数据目录。原生异步绑定还可见 `writeFile`、`appendFile`、`copyFile`、`rename`、`statfs`，这些额外调用的 JS 参数和返回待核对 |
| `path` | 原生处理函数有 `dirname`、`extname`、`basename`、`normalize`、`resolve`、`join`。路径拼接的结果仍须满足调用模块的路径检查 |
| `storage` | `getStorage(key) → Promise<string>`、`setStorage(key, value) → Promise<number>`、`getStorageKeys() → Promise<string[]>`、`removeStorage(key)`、`clearStorage()`。键值空间按应用划分 |
| `sqlite3.Database` | `new Database()`，`open(path)`、`close()`、`exec(sql)`、`prepare(sql)`，以及 `path` 属性。数据库、语句的公开操作异步返回 |
| `sqlite3.Statement` | `columnNameList()`、`bindParameterList()`、`bind(...args)`、`step()`、`run()`、`all()`、`reset()`、`clearBindings()`、`finalize()`。步进结束可得到空值，执行/绑定结果以对应接口定义为准 |
| `crypto.Hash` | 文档覆盖 `new Hash('md5').hashFile(path) → Promise<string>`。其他算法及接口按固件导出确认。MD5 适用于兼容校验 |
| `zip.ZipFile` | 上游示例为 `new ZipFile(zipPath).extractall(outPath) → Promise<number>`，返回 0 表示成功。上级 SDK 的无参构造声明与示例不同。离线反射确认导出 `ZIP_STORED=1`、`ZIP_DEFLATED=2`、`ZIP_BZIP2=3`、`ZIP_LZMA=4` |
| `util` | 原生默认对象的原型可见 `setObjectBaseProto`。其参数、调用时机和公开用途尚未确认。同名 `util.js.bin` 另有 `inherits` |

`Dirent` 原生类型可见 `name`、`isBlockDevice`、`isCharacterDevice`、`isDirectory`、`isFIFO`、`isFile`、`isSocket` 和 `isSymbolicLink`。原生 `Hash` 还可见 `update`、`digest`、`hexdigest`、`updateFile`。`crypto` 默认对象还暴露 `base64Encode`、`base64Decode`、`aesEncrypt`、`aesDecrypt`。`ZipFile` 另有 `namelist`。补充接口的参数、结果和异常规则尚未实测。[文件模块](https://www.yuque.com/wcye0k/haasui/ysr9v3ma8qq2gzta) · [原生存储](https://www.yuque.com/wcye0k/haasui/cecpi2euwnfffu67) · [数据库](https://www.yuque.com/wcye0k/haasui/xx9g1y39ugvraz7y) · [压缩](https://www.yuque.com/wcye0k/haasui/kgoecc6l2vg3iw4z) · [加解密](https://www.yuque.com/wcye0k/haasui/uqv95c1kqfirxy9g)

**二进制读取警告。** Y02 社区记录曾观察到 `fs.readFile` 返回文本时在 NUL 处截断。使用文本读取接口处理任意二进制数据不可用。KV 存储接近约 1 MB 时曾观察到引擎软重启，该值是现场观察。建议大体积或高频写入数据使用合适的文件/数据库模式。设备上的同步磁盘操作会造成卡顿。[文件模块](https://www.yuque.com/wcye0k/haasui/gqagqq8mry1z6tex) · [Y02 实证](../quick-reference.md)

### 旧桥存储与文件

`$falcon.jsapi.storage` 旧桥使用对象参数。已记录的成员有 `setStorage({key,data})`、`getStorage({key})`、`removeStorage({key})`、`clearStorage({})`、`getStorageInfo({})`。接口可接回调，文档同时提供部分 Promise 用法。旧桥 `getStorage` 返回包含 `data` 的结果，`getStorageInfo` 提供 `keys`、`currentSize` 和 `limitSize`。

固件 `sharedpreferences` 注册函数还把 `setGlobalStorage`、`getGlobalStorage`、`getGlobalStorageInfo`、`removeGlobalStorage`、`clearGlobalStorage` 绑定到旧桥 `storage`。可见全局存储与应用存储的注册名。全局调用的访问条件、作用域、载荷和清理效果尚未验证。

**剪贴板旧桥受配置控制。** `clipboard` 的注册代码读取 `selection_enable`，绑定 `setData`、`getData` 和 `clear`。不同构建或配置可能缺少这三个入口。载荷支持、可读范围和普通应用权限尚未确认。

旧桥 `$falcon.jsapi.file` 记录 `saveFile({apFilePath})`、`getSavedFileInfo({apFilePath})`、`getFileInfo({apFilePath})`、`getSavedFileList({})`、`removeSavedFile({apFilePath})`、`readFile({apFilePath})`。其中输入路径、可读编码和回包格式按旧桥定义。上游已停止维护这两个旧桥模块。[旧版 Storage](https://www.yuque.com/wcye0k/haasui/oevydu) · [旧版 File](https://www.yuque.com/wcye0k/haasui/tqn56l)

## HTTP、下载和网络

| 模块 | 说明 |
|---|---|
| 原生 `http` | 文档覆盖 `request({url,method?,headers?,data?,timeout?})` 和 `download({url,method?,outPath,progress?})`。下载回调 `progress(bytes,totalBytes)`。常见 HTTP 回包包含 `statusCode`、`headers`、`data`、`statusText?`、`error?`。固件还暴露 `postFormData`、`on` 和 `off`，具体参数及事件名待确认 |
| `$falcon.jsapi.http` | 旧桥为对象参数，示例支持回调或 Promise。注册表含 `request`、`downloadFile`、`downloadFileNoCache`、`downloadAndUnzip`。旧手册使用 `header`，社区声明使用 `headers`。键名兼容性与下载变体的参数按固件验证 |
| `downloader` | 上游声明 `download({taskId,url,outDir,fileName?,callbackDuration?,headers?})`、`cancel`、`pause`。`on(taskId, cb)` 的状态包含 `begin`、`progress`、`error`、`finish`。Y02 的独立导入未获固件注册证据 |
| `network`、`net`、`wpa` | `network.getStatus()` 结果结构待确认。`new net.Socket(...)` 的原型提供 `connect/send/close/on/off`、`localAddress/localPort/remoteAddress/remotePort`。`wpa.WpaMonitor` 有 `doCommand/on/off`，默认导出还有 `startWpaMonitorManager/stopWpaMonitorManager`。后端、权限、连接与事件合同待确认 |
| `wifi` | 目标固件有 Youdao 同名扩展。上游 Linux 接口声明 `scan()`、`scanResult()`、`addConfig(ssid, psk)`、`removeConfig(ssid)`、`connect(ssid)`、`disconnect()` 以及 `scan_result`、`connected`、`disconnected` 事件。签名应按各提供器核对 |
| `qjs-dbus.js.bin` | 固件包装层可见 `getBus`、`getInterface`、`callMethod`、`getProperty`、`getProperties`、`setProperty`、信号/对象注册与代理。普通 app 环境中的 `dbus` 后端和权限尚未确认 |

旧桥的 `GET`、`POST`、`PUT`、`PATCH`、`DELETE` 由相关类型声明支持。回包状态码和传输错误分开处理。下载、扫描、连接、关闭连接和操作热点有真实副作用。枚举到函数名仅证明入口存在。[新版 HTTP](https://www.yuque.com/wcye0k/haasui/qbdp9ubv5nytmpev) · [Downloader](https://www.yuque.com/wcye0k/haasui/gv76gzla39khk7hu) · [旧桥 Net](https://www.yuque.com/wcye0k/haasui/rgk6o5) · [Wi-Fi 上游文档](https://www.yuque.com/wcye0k/haasui/tu1gafgx738fpgux)

## 应用、页面和更新

| 模块 | 接口 |
|---|---|
| `nav` | 上游页面导航模块，提供跨页/跨 app 导航。固件页面桥有 `$falcon.navTo`。裸模块、旧桥和页面场景的可用性须分别验证 |
| `am` | 上游文档含 `getTopApp()`、`moveToBack(appId?)`、`hide(appId?)`、`closeApp(appId?,forceFinish?)`、`hasWindowFocus()`、`isAttachedToWindow()`、`on('topApp'\|'windowAttachState', cb)`。固件内置 `$am` 作为底层桥 |
| `pm` | `getPackageInfo(appId)`、`getInstalledPackages()`、`installPackage(path,cb?)`、`removePackage(appId,cb?)`、`on('package',cb)`、`off(token)`、`SUCCESS`。离线另见 `getPackagesByCategory`、`getSecondInstalledPackages`，两个接口的参数和返回待核对。常见应用信息字段包括 `appid`、`name`、`version`、`icon`、`installPath`、`flag` |
| `updater` | `getUpdateInfo(appid,cb?)`、`startDownload(appid,cb?)`、`installUpdate(appid,cb?)`、`isReady()`、`on('ready'\|'updateInfo',cb)`。事件携带 `event` 和 `info`，其中可含 `status`、`checkResult`、`appid`、`downloadPercent` |
| `miniapp` | 默认导出对象提供 `topApp`、`dataDir`、`appid`、`appDir` 四个 getter。对应原生处理函数为 `getTopApp`、`getDataDir`、`getAppid`、`getAppDir`。`topApp` 表示前台，`appid` 关联模块的应用上下文 |
| `process` | 固件单独注册。原生可见 `exec`，子进程类可见 `pid`、`kill`、`signalCode`、`exitCode`、`killed`。这些操作可能创建或终止真实进程，不能拿来验证模块可用性。容器全局 `process.env` 仅覆盖其实际定义的字段 |
| `$input`、`nvue`、`$service_proxy` | 固件内部模块，供输入、渲染、服务的框架桥使用。原生注册得到的导出名称可用于诊断，普通小程序的调用契约待证 |

更新常量按 `ST_*` 状态、`DL_*` 下载结果、`DL_REASON_*` 失败或暂停原因、`INS_*` 安装结果、`EVT_*` 事件分类。离线反射还有 `markCacheExpired`、`registerStudioApp`、`unregisterStudioApp`，调用约束待核对。安装、删除、启动和升级可改变设备状态。**卸载会清除对应 app 的存储**。原厂 `pm` 模块负责安装包查询、安装和卸载。[导航](https://www.yuque.com/wcye0k/haasui/ykd74pqzf6ilo37a) · [应用栈](https://www.yuque.com/wcye0k/haasui/ole8cfa4dsu2qtxn) · [包管理](https://www.yuque.com/wcye0k/haasui/ahva4a1fyzgt0bmb) · [升级](https://www.yuque.com/wcye0k/haasui/cf9861dkv97v2ofy)

## 上游硬件声明与本机边界

| 上游模块 | 已声明的入口 | 可用性 |
|---|---|---|
| `screen` | `getInfo`、`turnOn`、`turnOff`、`setAutoBrightness`、`setBrightness`、`setAutoOff`、`setAutoOffTimeout`、`status` 事件 | **上游基础框架不可用。** 手册明确默认只有接口定义，需要 OEM 实现。Y02 的亮度扩展另有模块 |
| `power` | `getInfo`、`setAutoHibernate`、休眠时长、`shutdown`、`reboot`、电量和充电事件 | **上游基础框架不可用。** 同页方法表 `setHibernateTime` 与示例 `setHibernateTimeout` 不一致。事件表 `batteryChange/batteryLow/batteryEmergency` 和示例 `change/low/emergency` 也有冲突，只有 `charge` 命名一致 |
| `system_kv` | `set(key,value)`、`get(key,defaultValue?)`、`remove(key)`、`clear()` | **上游基础框架不可用。** 需要单独集成。应用内 `storage` 另有实际登记 |
| `system` | `reset`、`getVersion`、`getSN` | 上游文档声明。恢复出厂会清理数据，设备标识属于敏感信息。Y02 的 `systemInfo` 是单独模块 |
| `mediaplayer` | `new MediaPlayer()`、异步 `setDataSource`、`start`、`pause`、`resume`、`seekTo`、`stop`、`release`、`getDuration`、`getPosition`、`isPlaying`，有 `state/error` 事件 | 上游文档声明 `seekTo` 的单位为秒。Y02 的 `soundPlayer`、`videoPlayer` 分属额外扩展，按各自接口使用 |
| `io` | `gpio`、`uart`、`pwm`、`adc` | **Y02 原厂公共模块无对应板卡 API 提供器。** 上游限支持的开发板。UART 方法表与示例的 `read` 参数数量存在差异 |
| `bashi`、Walos 驱动 | `gpio`、`uart`、`nfc`、`mqtt`、`time`、`http`、`httpserver`、`nm`、`webrtc`、`wdt`、`pid`、`mpp`、`mplayer`、`file`、`misc`、`algm` 等另有声明 | **原厂公共提供器没有 `bashi`。** 相关功能依赖项目随包提供的 Walos 原生库及适配后端 |

[Screen](https://www.yuque.com/wcye0k/haasui/ol0k308wz40c8eis) · [Power](https://www.yuque.com/wcye0k/haasui/zbhgznim6tnoq90v) · [System KV](https://www.yuque.com/wcye0k/haasui/cg83lt6gg9yfop3r) · [System](https://www.yuque.com/wcye0k/haasui/hv3c8g0wg1q5n6h5) · [MediaPlayer](https://www.yuque.com/wcye0k/haasui/peecbgy31llulibt) · [板卡驱动](https://www.yuque.com/wcye0k/haasui/anlsm6s7gednhruk)
