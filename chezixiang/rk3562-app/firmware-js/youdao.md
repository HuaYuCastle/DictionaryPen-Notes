# Youdao 核心和 OEM 原生扩展

本机的共享扩展由 `libjsapi_export_core.so` 和 OEM 二次启动目录里的 `libjsapi_export.so` 提供。以下模块名照固件的大小写记录。JS 方法名和原生处理函数名可能不同，尤其是兼容拼写。有窄用途证据的接口说明用途。仅有注册、符号或返回值线索的成员保留“用途未确认”。

## 基础系统与输入

| 模块 | 接口族与证据 | 使用限制 |
|---|---|---|
| `global` | 全局系统桥。可见前台与页面查询 `currentAppId/currentPageName/getPreviousAppId/getLastAppId`，提示和全局 UI，屏幕亮度/熄屏/常亮，文本编辑，扫描、手写、听说跟练、主题、环境和平台开关 | 集合中含系统状态和写操作。由 appid 或系统页上下文决定的路径需实际核对 |
| `systemInfo` | `getDeviceType`、`getVersion`、`getAvailableSpace`、`getDeviceName`、`getHandedness/setHandedness`、`getSystemTime`、`getSKU/getSKUCfg`、`getSystemFlashSize/getStorageInfo` 和设备标识 | SN、UUID、MAC 等是设备标识。ADB 开关、改时间、喂狗以及处理启动标志具有系统副作用 |
| `brightness` | `setBrightness/getBrightness`、`keepScreenOn`、`screenOnOff/getScreenState`、`startAlwaysScreenOn/stopAlwaysScreenOn`、`getTpUpdateStatus` | 亮度的数值范围、自动亮度交互和 TP 状态枚举未确认 |
| `buttonEvent` | `softButtonEvent`、`emitBottomSwipeBackEvent`、`setButtonEventReady`、`isHeadButtonPressed` | 事件注入和 readiness 改变系统交互。按键/触摸姿态的结果以当前设备为准 |
| `gsensor` | `startTest/stopTest`、`businessStartTest`、`setShakeStatus`、`setCurrentPage`、`reportEnable/reportDisable/reportGetAngle`、`wakeupEnable/wakeupDisable` | 依赖传感器与系统服务。报告周期、角度单位、掩码及唤醒策略未确认 |
| `headSetInfo` | `updateHeadSetDevice`、`getCurrentDevices`、`getHeadSetState`、`selectHeadset` | 硬件/状态枚举、输入设备 ID 与返回对象未确认 |
| `volume` | `setVolume/getVolume`、`startVolumeThread/stopVolumeThread`、`getCurrentShowPage` | 音量范围与通道由设备管理。线程控制属于系统操作 |
| `batteryInfo` | `getBatteryCapacity`、`getBatteryStatus`、`isCharging` | 容量单位和状态枚举待核实 |
| `pin` | `getPinStatus` | 存在导出。具体引脚语义、状态枚举和机型条件尚无证据 |

### 文本编辑桥

上级 SDK 在部分机型记录了 `import globalModule from 'global'`、`new globalModule.Global()`、`startTextEdit(configJson) → uuid`、`closeTextEdit()`、`isAsrLocalEnabled()` 以及 `textEditFinished.on/off`。回调可能携带会话 UUID 和 JSON 文本，SDK 类型包括 `contents`、`jsonData`、`editConfirmed`、`editCanceled`。本机原生注册证据覆盖相应方法名。

**语音输入形态限制。** 上级 SDK 的 X7 Pro 实测中，字符串化的配置对象与裸输入类型字符串效果不同，直接传 JS 对象未打开编辑器。配置里的 `closeButtonVisible`、`returnButtonVisible` 与本地 ASR 开关会影响交互。上述形态的 Y02 参数矩阵仍需实测，不能据此假定所有机型都会启用语音。原厂桥还有 `startTextMemory`、`textMemoryComplete`、`sendTextMemoryFinishedSignal`，其 payload 和触发时机未确认。

### 设备操作警告

`resetFactory`、`powerOff`、`reboot`、`rebootRecovery`、`restartMiniapp`、`execShell`、`setAdbEnable`、文件写删、常亮、截图保存等入口可能改变系统设置、用户数据或运行环境。保留这些名称用于分辨副作用。调试器、模拟器和业务 app 对这些入口的权限不保证一致。这里的证据来自注册和原生绑定，未调用设备操作来枚举其行为。

## 联网、通信和账号

| 模块 | 可确认用途 | 需要核实或警告 |
|---|---|---|
| `httpbridge` | OEM HTTP 桥。默认导出含 `HttpBridge`，原型有 `httpBridge` | 回包、参数和与旧桥 `http` 的关系未确认 |
| `sseBridge` | 流式 HTTP 桥，绑定 `request/cancel/cancelAll` | 事件格式、取消范围和重试策略未确认 |
| `wifi` | 核心扩展绑定 `open`、`scan`、`close`、`connect`、`disconnect`、`isOpen/isConnected`、`getWifiQual`、`getState`、`getIP` 和质量定时器 | Wi-Fi 密钥/密码回调属于敏感数据。网络重配会影响设备连接 |
| `bluetooth` | 开关与扫描 `open/close/scanStart/scanStop`，`connect/disconnect/remove`，BLE 开关/状态，以及设备信息查询 | 配对、服务 UUID、权限及事件数据未确认。连接、解绑改变真实设备状态 |
| `lte` | `open/close/getStatus`、飞行模式、信号质量定时器、运营商与标识查询 | 依赖蜂窝机型、运营商支持及后端 |
| `tel` | 电话状态、拨号、接听/挂断、多路通话、SIM、音量、数据流、GPS 与转接。可见 `sendMessage` 等真实外发接口 | 依赖设备通话能力、SIM 和权限。即时生效的呼叫、短信、转接和配置不可用作探测 |
| `andlink` | `startInit`、`devDataReport`、`getAdlDeviceID` | AndLink 后端、开通条件和报文结构用途未确认。设备 ID 和上报内容为敏感数据 |
| `userCenterCommon` | 登录态、登出、查询个人资料及 `userId/userName/userAvatarPath/userTag/userGender/userIdentity/userGradeKey/userGradeName/isAIPro` | 账号字段可含个人数据。请求、登出和账号权限须按实际场景控制 |
| `alipay` | 支付、绑定、收款、订单、乘车码与账号管理的实际注册族，包含同步/异步成对成员 | **账号、开通与后端能力为前置条件。** 枚举到成员无法证明当前机型能支付。付款、绑/解绑、恢复和隐私账户入口可产生真实副作用 |

## 视听、扫描和资源

| 模块 | 可确认用途 | 需核对的接口 |
|---|---|---|
| `soundPlayer` | `playFile/play/playBase64/playOnlineAudio/playMediaSection`、`playTts/playStreamTts`、`stop/quickStop`，自动发音与 TTS 参数设置 | 编码、输入长度、分段时间单位、队列/回调、音频焦点未确认 |
| `streamTTS` | `requestTts`、`playTts`、`stop` | 网络依赖、音色列表、流的中止与回调协议未确认 |
| `videoPlayer` | OEM 入口 `requestVideoPlayer` | 请求配置、可用 SKU、渲染 surface 和支持格式未确认 |
| `cvplayer` | `setDataSource/play/pause/resume/stop/seek`、`setRate/getRate`、`setAudioDeviceType`、`videoCrop`、`setVideoSurface` | 开关、时间与裁剪单位、帧源格式、回调协议未确认 |
| `screenCast` | `startService/stopService/playMedia/stop` | 依赖设备服务与网络。连接目标、配对和媒体协议未确认 |
| `camera`、`cameramodule` | 两个注册名都可见枚举、选择、预览/照片格式、`start/stop`、`takePicture`、数据缓冲区、旋转与相机选项。兼容拼写 `setTakepictureRusult/getTakepictureRusult` 见固件 | 需实际支持的相机和模式。不要混用旋转单位、像素格式或缓冲区持有者 |
| `headCamera` | `startCaptureHeadCamera/stopCaptureHeadCamera`、`controlCameraPreview`、`setImageDataBuffer/releaseImageDataBuffer`、`width/height` | 头部扫描/相机设备能力、数据格式和线程要求需核实 |
| `qrcode` | `decodeImage`、`decodeImageFile`、`decodeImageFileAsync`、`saveImageFile` | 输入类型、返回结构、可读格式与写入位置未确认 |
| `stitch` | 扫描拼图与手写。绑定有 `resetArticle`、`enableHandwritten/disableHandwritten`、`getArticleImage/getArticleImageBase64` 和文章图像转换/清理 | 依赖扫描链路和当前文章状态。图像与文章数据属于用户内容 |
| `vhuman`、`vhumanonline` | OEM 各自导出 `VHuman` 和 `VhumanOnline` 两个构造器。离线反射的两个原型均只见构造器绑定 | 仅凭命名可定位虚拟形象相关代码。实例属性、硬件、联网、模型、初始化和参数尚未确认 |
| `resource` | `check`、`setListeningList` | 资源类型、监听所需字段、回调和更新副作用未确认 |
| `yStrUtils` | `trimPunctuation`、`createUuid`、`guessTextLanguage` | 字符范围、UUID 表示、语言代码值未确认 |

## 升级和日志

| 模块 | 可确认的接口族与边界 |
|---|---|
| `ota` | 系统升级桥。可见版本和描述、检查更新、下载开关/进度、升级步骤、重启和数据迁移入口。与应用层 `updater` 分开。升级和迁移会修改系统或用户数据 |
| `logmanager` | 原生注册含 `writeToFile`、`logSpy`、`uploadStartupLog`、`getCurAppIdPageName`、`addClock/addClockToPrint`、`printReport/clearReport`、`writeErrorLog`。格式、日志目录权限与内部时钟单位未确认 |
| `uploadapplog` | `uploadApplog`、`detectingCrashLogs`、`gzipApplogDir`、`getUploadStatus`、`clearRecoveryLogDir`、`checkRecoveryLogDirExist`。压缩、清理和上传会产生持久化或外发效果 |

## 包内私有提供器

实测进程还映射了 `dictpen_home`、`lookup`、`mediaplayer`、`appstoreIndependent`、`softvideo`、`record`、`parentcontrol`、`littlep`、`wordbook`、`settings`、`user_center`、`gbaemu` 对应的包内 `libjsapi_*.so`。宿主另加载了 `/etc/miniapp/messageknife/libgetdevicename.so`，符号表可见 C/C++ 设备信息接口，未找到 JS 模块注册。包内库的来源、清单、模块和方法合同由各应用决定。社区 `langningchen` 和 `pstore_license` 同样依赖对应的扩展库。[包内 JSAPI 分发](https://www.yuque.com/wcye0k/haasui/tao59ua) · [社区扩展示例](https://github.com/penosext/miniapp/tree/main/jsapi)
