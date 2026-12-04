# X3s 设备探测结果与安全复核

采集于 2026-12-01 至 2026-12-04。仅适用于 `OVERHEAD_X3S_SKU_CHN_STD`、固件 `3.4.5`。最后一次远程复测在 SSH 认证前失败，因此下列内容是留存的观测，不代表设备此刻状态。

## 先读身份，不从型号名猜环境

| 项目 | 观测结果 | 状态/复核入口 |
|---|---|---|
| SKU | `OVERHEAD_X3S_SKU_CHN_STD` | 真机，`yd_misc_info_tool -r YD_LINUX_SKU_ID -t string` |
| PCBA | `Cherry-3566_V0` | 真机脚本的设备树分支，不能外推所有 X3s |
| 板型 | Rockchip RK3566 Youdao CHERRY LP4 HUSB311 Board | `/proc/device-tree/model` |
| compatible | `rockchip,rk3566-cherry-lp4-husb311`、`rockchip,rk3566` | 设备树 |
| 固件 | `3.4.5`，`/Version` 记录构建时间 2025-12-10 20:55:28 CST | 与系统内核构建日期是两回事 |
| 内核 | `4.19.161 #2 SMP Tue Nov 5 17:33:41 CST 2024`，aarch64 | `uname -srmv` |
| 原内核工具链 | GCC 6.3.1 20170404，Linaro GCC 6.3-2017.05；GNU ld 2.27 | `/proc/version` |
| 系统 | 定制 Linux，Buildroot `2018.02-rc3` | 不是 Android |
| miniapp ABI | ELF64 LSB，AArch64，glibc 2.29 | `/usr/bin/miniapp`、`miniapp_cli` 与 libc |
| 加载器 | `/lib/ld-linux-aarch64.so.1` | 独立于设备同时存在的 ARM32 兼容库 |
| CPU/内存 | CPU part `0xd05`，在线 CPU `0-3`；MemTotal `1006048 kB` | 一次观测值，不是其他 SKU 的规格 |
| swap | SwapTotal `1310676 kB` | 当时系统状态，不是可用 RAM |

`/etc/version` 仍出现 `RKXXXX_RETROGAME`、`V1.0.0`，不能当作产品 SKU 或固件号。`sys_version` 有多行版本，包含 `1.1.0` 和 `3.4.5`；只取第一行会误判。产品固件与内核日期不同不意味着读错了内核。

只读复核示例，不读取序列号、账号、环境变量或完整用户配置：

```sh
yd_misc_info_tool -r YD_LINUX_SKU_ID -t string
uname -srmv
cat /proc/version
grep '^Version:' /Version
tr '\000' '\n' </proc/device-tree/compatible
cat /etc/os-release
file /usr/bin/miniapp /usr/bin/miniapp_cli
/lib/libc.so.6 | head -n 1
```

缺少 `file`/`readelf` 时，可将目标 ELF 的副本带回 PC 核对。不要仅因为 `/lib32` 存在就编译 ARM32 小程序扩展。

本机还观察到 `/lib32/libc-2.23.so`、`libstdc++.so.6.0.22`；原 AArch64 宿主映射的是 glibc 2.29 与 `libstdc++.so.6.0.28`。库文件名只是线索，最终仍需核对 ELF、符号版本和实际加载路径。

## 显示、输入和外设

| 类别 | 已发现 | 尚未证明 |
|---|---|---|
| 显示 | DRM `card0-DSI-1` 模式 `480×800`；Falcon 逻辑 `800×254`、direction `270` | 触控到逻辑视窗的仿射映射 |
| 触控 | 当次 `SITRONIX` 对应 `/dev/input/event5`，有 ABS 能力 | event 编号的跨启动稳定性、原始范围、旋转/镜像关系 |
| 其他输入 | Typec_Headphone、rk8xx_pwrkey、adc-keys、led_control、fake-keys | 各节点注入行为及副作用 |
| 摄像头 | RKISP 相关 `/dev/video0` 至 `video8` | 哪个节点适合拍照、完整采集参数及应用授权 |
| 音频 | RK817/ALSA，`controlC0/C7`、`pcmC0D0c/p`、其他 capture/playback 节点 | 实际录音、播放、路由和应用级录音权限 |
| 电源 | ac、usb、battery；原生读取电量得到 100 | 宿主绑定、充放电和不同电量状态 |
| 其他 | `/dev/dri`、`/dev/uinput`、`/dev/mem`、`/dev/rfkill`；hci_uart、8723ds 模块 | 蓝牙/网络业务和权限边界 |

**不能使用 X7 Pro 的 936×280 触摸换算公式，也不能沿用它的 event4。** 本机没有完成触控标定，因此没有可发布的触摸注入坐标公式。先枚举输入能力和范围，再用可回滚动作标定。

UI 使用逻辑视窗的 `vw/vh`，不要按物理 DRM 面板尺寸硬编码。细长布局优先左右分布菜单，空间不足使用图片图标；不要依赖原生字体渲染 emoji。保持界面操作与日志证据互相验证。

```sh
cat /sys/class/drm/card0-DSI-1/modes
cat /proc/bus/input/devices
cat /sys/class/power_supply/battery/capacity
```

这些只读查询不需要试拍、录音、注入触摸或访问真人聊天。

## 文件系统、应用与运行器

| 路径/对象 | 观测与用途 |
|---|---|
| `/` | ext4，只读挂载 |
| `/userdata` | ext2，可写，包含 applog 与配置 |
| `/userdisk` | ext4，可写，小程序主要数据位于此处 |
| `/tmp`、`/dev/shm`、`/run` | tmpfs；各挂载选项不同，必须重新读 `/proc/mounts` |
| `/usr/bin/miniapp` | 原厂共享宿主，观测为 root，存在多线程和包内原生扩展 |
| `/var/run/miniapp-dbg.socket` | 原厂运行器拥有；不得用测试服务抢占、删除或替换 |
| `/userdisk/miniapp/data/mini_app/pkg/` | 包根，索引为 `packages.json`，应用存在 a/b manifest 槽位 |
| `/userdisk/miniapp/data/mini_app/sharedpreferences/` | 含全局偏好，不能只备份 appid 目录 |
| `/userdisk/miniapp/data/mini_app/cache`、`/userdata/applog` | 缓存与运行日志，不等于 app 的独立私有目录 |
| `/etc/miniapp/resources/` | cfg、框架字节码和本地包配置 |
| `/etc/miniapp/jsapis/libjsapi_export.so` | 此固件 OEM 扩展位置，不照搬 Y02 的 secondary 路径 |

当次包索引有 59 处 `appid` 字段，其中 57 项符合 PM 数字 appid 校验。该计数随安装状态变化，不发布具体用户应用标识。索引是带空白的 JSON，搜索固定的 `"appid":"` 得到 0 不等于没有应用。不能把 `a/` 或 `b/` 的任一 manifest 当作永远有效的活动槽位。

原厂监督链观察到 `S50-app-launcher → guardian_run → runDictPen → miniapp`。`runDictPen` 设置工作目录和库搜索路径，轮换日志，调用分区切换脚本，并记录崩溃次数。**直接杀宿主再重启可能触发监督器和崩溃计数；尚无受控重启接入验收。** `/etc/init.d/miniapp` 本机是 ELF，不是可直接按文本编辑的脚本。

正常宿主的库搜索路径含 `/oem/YoudaoDictPen/output/libs` 和 `/lib32`。独立 AArch64 探针曾因缺少 `libyddal_base_log.so` 不能启动；给该探针单独设置正确 AArch64 库目录后启动成功。不要修改系统全局 `LD_LIBRARY_PATH`，也不要设置全局 `LD_PRELOAD`。

宿主映射中还看到了 `libcurl.so.4.5.0`、`libssl.so.1.1`、`libgstreamer-1.0.so.0.1404.0`、`libavcodec.so.58.35.100`、`libavformat.so.58.20.100`、`libavutil.so.56.22.100`、`libasound.so.2.0.0`、`libdrm.so.2.4.0`、`librga.so.2.0.0`、`librockchip_mpp.so.0`，以及 Wayland、DBus、ubus/ubox 和 Youdao HAL/设备服务库。这里记录的是库文件名，不据此推导上游软件发行版本。它们是扩充探测的候选依赖，不代表相应 JS API、硬件、权限或应用调用已经可用。

## 内核与替代方案探测

| 查询 | 留存结果 | 不应推出的结论 |
|---|---|---|
| modules_disabled | `0` | 所有 KO 都可加载 |
| sig_enforce | `N`；参考配置包含 MODULE_SIG | 不需要 ABI 对齐 |
| panic_on_oops / panic | `1` / `5` | SSH 中断一定是网络故障 |
| 原厂样本 | 已加载 `hci_uart`，文件含 DWARF，没有 `__versions` 节 | 可以伪造 Module.symvers 或只改 vermagic |
| 内核配置 | 未提供 `/proc/config.gz` 或配套构建文件；镜像未找到内嵌配置标记 | 不存在任何可行适配路径 |
| fanotify | notification 和 permission 两种初始化均返回 ENOSYS | 能用用户态 fanotify 作为强制入口 |
| seccomp | `PR_GET_SECCOMP` 查询支持，返回 0 | 过滤器安装、所需操作和共享线程模型已经验证 |
| 同步/补丁 | 观察到 `synchronize_sched`、`stop_machine`、`aarch64_insn_patch_text` 等符号 | 符号存在就能不核对 ABI 而调用 |
| ftrace/kprobe | 本次核对的公开导出记录未找到可用注册/注销接口 | 已证明内核所有可能的追踪路径都不存在 |

## 测试与恢复纪律

1. 所有测试先列计划和审查单。SDK、页面、服务、内核数据面分别验收，结束后交接。
2. 尽量在 tmpfs 做短测试，保留原始输入、退出码、日志与文件哈希到 PC，减少设备磁盘 I/O。
3. 挂载 `nodev` 的沙箱中，`mknod` 成功不代表节点可读。离线 chroot 测试只绑定已有 `/dev/urandom`，清理前必须先卸载绑定，不能递归删除仍挂载的目录。
4. 活跃日志或 storage 先在设备端复制成稳定文件，再传回 PC。写 storage 前先退出应用并核对 PC 备份。
5. 测试包标识必须确认无冲突。卸载已有应用会破坏数据。无快照不做持久化修改。
6. `miniapp_cli start <appid> <page>` 不使用 `--`。返回 `ret=0` 之后仍须用日志和新截图证明结果；截图使用新路径并比较字节。
7. 每次操作先确认当前 UI，异步操作等待后再验证，禁止连续盲点 toggle。多会话设备操作串行加锁。
8. 时间戳需当场对照 PC 与设备时钟；没有实测该 X3s 的固定时差，不能套用其他笔的偏移。
9. 连接成功、事件写入成功、模块加载成功和业务成功是不同层次的证据。认证前 SSH 失败不等于密钥已被拒绝。
