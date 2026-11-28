# A6P 机型差异与维护指南

> - 适用设备：有道词典笔 **A6P**（Rockchip RV1106G）
> - 文档版本：v1.0（2026-11-28）　取证基线：2026-11-06 固件/真机快照（测试机 S/N `7EA3000008503406`）
> - 用途：在没有设备时也能判断「这是不是 A6P」「它自带什么基础参数与运行库」「缺什么」「和其它机型差在哪」「怎么维护/移植/排障」。
> - 口径：本文只写有文件或真机证据的结论；推断内容会标「推断」。证据索引见第 8 节与两个附录 CSV。

---

## 0. 结论速览（先看这一页）

1. **A6P 是 RV1106G 小屏机型**：Cortex-A7 / ARMv7（uClibc）、128 MB DDR（内核可见 `MemTotal 105204 kB`）、32 GB eMMC、172×560 竖屏面板、Falcon 逻辑画布 **560×170**、单点触摸 AXS15206、无蓝牙、无硬件视频解码。
2. **基础运行库是齐的**：uClibc 运行时、OpenSSL 1.1 / mbedTLS 2.16.11、libcurl、zlib、FFmpeg 4.x 全家族、OpenCV 3.4.15、glib 2.68、sqlite3 3.39.2、QuickJS + Falcon、RKNN/RGA 都在。rootfs 共 **459 条共享库路径**（258 个实体文件 + 201 个符号链接）。
3. **缺的不是"底层 .so"，而是三层东西**：
   - **L1 封装层**：官方系统级 JSAPI 里 `fs / storage / sqlite3 / zip / crypto` 无实现，`am / nav` 只有别名；Walos 扩展 17 个（`mqtt / gpio / uart / http / httpserver / wdt / nm / webrtc …`）全缺（没有 `libjsapi_wos.so`）。141 个候选模块名真机只有 **32 个**能 `import`。
   - **L2 少量可选库**：`zstd / lz4 / jemalloc / libunwind / libarchive / opus / libsndfile / libusb-1.0 / libgpiod`（都是 KB～MB 级，可按需补）。
   - **L3 内核能力 8 类硬缺口**：无 netfilter/TUN、无 bridge/veth、无 FAT/exFAT/overlayfs/FUSE、无 usb-storage、无 cgroup/pid ns、无可观测性（kprobe/ftrace/perf）、无 io_uring/userfaultfd/bpf、无 suspend。452 个系统调用里 **96 个返回 ENOSYS**。
4. **和别的机型最不一样的四点**：① 屏幕最小（560×170），所有布局/视频区必须按 A6P 单独适配；② 音频是 **TinyALSA**（A7P/A6P/A7 一档），不是 Space/X7 的 ALSA；③ **没有硬件解码**，只能 ffmpeg 软解，必须限 360P 左右；④ 原生库必须直接放包内 `libs/` 根目录（A6P 曾因放进 `libs/arm-y09p/` 黑屏），且 libc 是 **uClibc**，不能拿 Debian/Ubuntu 的 ARM 预编译包。
5. **缺的能力大多有现成补法**：自研 `nekolib`（appid `9000000000000900`）按 app 注入 `libjsapi_fs.so` / `libjsapi_sqlite3.so`，配合 `nkhttp` / `nkws` 引擎 + `jsm/*.js` 可把 `fs / sqlite3 / http / ws / storage` 补齐（见 6.3）。**补不了**的只有需要重编内核或换 SoC 的那些（硬解、蓝牙 HCI、TUN、U 盘、suspend）。

---

## 1. 怎么确认这台设备是 A6P

判断顺序按可靠性从高到低。**不要只看 `/etc/hostname` 或旧目录名**——早期 `_analysis/kernel/README.md` 曾按 uname 主机名把 A6P 误记为「406」，后续硬件证据（同一颗 `axs_ts`、VOP 172×560、DT 默认量程 560×170、`bilionpen` A6P 画布 560×170）都指向 A6P，本仓库一律以 A6P 表述。

| # | 指纹 | A6P 取值 | 取证命令 |
|---|---|---|---|
| 1 | 设备树 compatible | `rockchip,rv1106g-rk816-pear` | `adb shell cat /proc/device-tree/compatible; echo` |
| 2 | 面板 + VOP 模式 | dmesg 出现 `Update mode to 172x560p60` | `adb shell 'dmesg > /tmp/d.log; grep -i "update mode" /tmp/d.log'`（另可再 grep `axs` / `wifi` / `rknpu`） |
| 3 | Falcon 逻辑屏幕 | `cfg.json` 里 `width 560 height 170 direction 270` | `adb shell cat /etc/miniapp/resources/cfg.json` |
| 4 | 内存 | `MemTotal: 105204 kB` | `adb shell grep MemTotal /proc/meminfo` |
| 5 | 触摸节点 | `/dev/input/by-path/axs_ts`，DT 有 `axs15206@3b`（`axs,axs_touch`），**无 x_max/y_max** | `adb shell ls -l /dev/input/by-path/`；DT 里查 `axs15206` |
| 6 | 主机名 / 发行版 | `Pear-1106`、`Welcome to Buildroot` | `adb shell cat /etc/hostname /etc/issue` |
| 7 | 工厂型号 / SKU | 工厂型号字段 `YDPA6-2`；产品目录 SKU `youdao-OVERHEAD_A61_SKU_CHN_STD`（productId 1700649598 → `YDPA6-1`） | 设备信息页 / `DEVICE-CATALOG.md:13` |
| 8 | 授权绑定 | 序列号取 S/N 第 22 字节起 16 字节（`serial_offset 22`、`serial_length 16`、`terminator_offset 38`，`system_info_version 1`） | 见 `bilionpen/variants/a6p/profile.json` 的 `license` |

> 一句话判别：**compatible 含 `rv1106g` + VOP 172×560 + cfg 560×170/270°** 三条同时满足，就是 A6P。

---

## 2. 基础参数（设备级）

### 2.1 硬件基座

| 项 | 取值 | 备注 |
|---|---|---|
| SoC | Rockchip **RV1106G** | Cortex-A7 单核，ARMv7 rev5 (v7l)，NEON / VFPv4 |
| 内存 | DDR 128 MB 级（推断），`MemTotal 105204 kB ≈ 102.7 MiB` | 采样时 `MemAvailable 48620 kB`；`SwapTotal 262140 kB`（≈256 MiB，未取 `/proc/swaps`，疑似 zram） |
| 存储 | eMMC `30531584 KB ≈ 29.1 GiB`（标称 32 GB） | 见 2.2 分区 |
| 显示 | 面板 **172×560** 竖屏，VOP `172x560p60`；逻辑层 **560×170**，`direction 270`，bpp 16，双缓冲 | `/dev/fb0` |
| 触摸 | **AXS15206**（i2c@ff450000，addr 0x3b，`axs,axs_touch`） | 厂商驱动单点；双指需 `axs_ts2`（shadow 模式，见 6.8） |
| 摄像头 | SC2356（i2c-4 / 0x30），V4L2 `/dev/video0..2` | 走 RKISP |
| NPU | `/dev/rknpu` + `librknnmrt.so` | MRT 变体（**不是** `librknnrt.so`） |
| 2D 加速 | `/dev/rga` + `librga.so` | 支持 DMA-BUF 零拷贝 |
| 音频 | **TinyALSA** `libtinyalsa.so.2` + `librkaudio_effect_eqdrc` | **无 libasound**；内核 `snd_soc_core.prealloc_buffer_size_kbytes=16` |
| Wi-Fi | SDIO，运行时按 vendor ID 选型：`0x424c`→BL602/Boliu `bl_fdrv.ko`（本机）、`0x007a`→ATBM603x | DT `wifi_chip_type=ap6354` 与实物**不符**（不影响加载） |
| 蓝牙 | **无**（无 HCI 子系统） | `libbluetooth.so.3.19.5` 是死库，不要以为能用 |
| 视频编解码 | 仅 **VEPU 编码**，**无解码器**（`mpp-srv`/`rkdvbm` 均 disabled） | 播放只能 `/usr/bin/ffmpeg` 软解 |
| PMIC / 充电 | RK816（regulator + 充电 + 电量） | |
| Type-C | HUS320 PD | |
| USB | dwc3 gadget（adb/MTP）+ xHCI host（HID、U 盘控制器有但无 usb-storage 类驱动） | |

**明确"没有"的硬件/能力**：蓝牙、以太网、SPI、6 路 UART（只剩 `ttyFIQ0` 控制台）、看门狗设备节点（驱动编进去了，**DT 没给节点**）、硬件加密引擎、suspend/休眠、FAT/exFAT/NTFS、overlayfs/FUSE。

### 2.2 存储与分区

| 分区 | 大小 / 偏移 | 文件系统 | 挂载 / 用途 |
|---|---|---|---|
| `env` | 32 K | — | 环境变量 |
| `idblock` | 128 K @32K | — | 引导块 |
| `uboot` | 1 M | — | U-Boot |
| `misc` | 64 K | — | 启动标志 |
| `boot_a` / `boot_b` | 32 M / 32 M（`boot_a` @4M） | — | A/B 内核 |
| `recovery` | 64 M | — | 恢复模式 |
| `rootfs_a` / `rootfs_b` | 1280 M / 1280 M | **EROFS（只读）** | `/`，当前 slot `_a`（`/dev/mmcblk0p8`） |
| `userdata` | 256 M | ext4 rw | `/userdata`（`p10`） |
| `userdisk` | 余量 ≈26.2 G | ext4 rw | `/userdisk`（`p11`） |

- 内核 cmdline 关键项：`root=/dev/mmcblk0p8 rootfstype=erofs ... rk_dma_heap_cma=17M androidboot.slot_suffix=_a`，`console=ttyFIQ0`。
- 可写区只有 `/userdata`、`/userdisk`、`/tmp`、`/var`、`/run`（tmpfs）。**`/etc` 与 `/usr` 在只读 EROFS 上，改配置要重打包刷机**。
- 现成可写钩子：`/etc/init.d/S99_run_test_scripts` 会执行 `/userdisk/skip_re/skip_login.sh &`（注意该脚本结尾是 `exit 0`，追加内容等于不执行，要插在开头）。

### 2.3 系统与固件

| 项 | 取值 |
|---|---|
| 内核 | Linux **5.10.160**（`gcc 10.5.0 / crosstool-NG 1.26.0`，`#39 Thu Jul 2 11:07:51 CST 2026`），armv7l THUMB2，`CONFIG_MODVERSIONS=n` |
| 用户态 | Buildroot **2021.11**（`-ga1e8b5d939`），**uClibc**，`/lib/ld-uClibc.so.0` |
| 核心服务 | miniapp 运行时（Falcon）、adbd、wpa_supplicant、busybox |
| 内核模块 | `/lib/modules` 仅 **38 个 .ko**；**无 usb-storage / fat / vfat / nls** |

### 2.4 运行时「基础参数」：`/etc/miniapp/resources/cfg.json`

这是 Falcon 的整机基础参数（换屏/换触摸时必须同步改它，不是改代码）：

```json
{
  "screen":  { "width": 560, "height": 170, "xoffset": 0, "yoffset": 0,
               "dbuffer": true, "direction": 270,
               "tp_direction": 0, "tp_xoffset": 0, "tp_yoffset": 0, "bpp": 16 },
  "device":  { "fb": "/dev/fb0", "tp": "/dev/input/by-path/axs_ts",
               "mouse": "/dev/input/mouse0", "draw_cursor": false },
  "debugger":{ "enable": true, "debug_fps": false, "render_continuously": false,
               "dlopen_global": true, "multi_runtime": false },
  "anrdebug":{ "enable": false },
  "linksdk": { "one_device_one_secret": false,
               "one_type_one_secret_pre_registration": true,
               "one_type_one_secret_no_pre_registration": false },
  "filemanager": { "max_cache_size": 4194304, "big_file_size": 524288 },
  "imageloader": { "image_cache_size": 4194304 }
}
```

要点：逻辑屏 560×170（物理 172×560 旋转 270°）；`bpp 16`；文件缓存 4 MiB、大文件阈值 512 KiB、图片缓存 4 MiB（小内存机型必须守住这三个数）。

### 2.5 小程序的 A6P profile（`bilionpen/variants/a6p/profile.json`）

| 组 | 取值 |
|---|---|
| 画布 / 视口 | 560×170 / 560 |
| 视频层 | 302.222222×170（16:9），渲染间隔 33 ms（≈30 fps） |
| 媒体 | `/usr/bin/ffmpeg` **4.4.1** + ffprobe；TinyALSA |
| 存储 | 缓存/下载统一 `/userdisk/Favorite/cosmos/bili/`，日志 `runtime/` |
| 网络 | `/usr/bin/curl` **7.79.1** 子进程 + 监管进程，包内自带 CA，响应体上限 1 MiB，3 并发 |
| 授权 | Ed25519，绑定 AppID 8001790873150699 + S/N + 有效期 |
| 验证状态 | `device_installed:false`、`latest_candidate_device_verified:false`（2026-10-03 快照，已过期；1.0.7 起用户确认功能正常） |

---

## 3. 运行库盘点：A6P 到底有哪些

### 3.1 总量与口径

| 指标 | A6P | A7P（同 SoC 对照） |
|---|---|---|
| 共享库路径数 | **459** | 491 |
| 其中实体文件 | 258 | 272 |
| 其中符号链接 | 201 | 219 |
| 仅本方有路径 | **0** | 32 |
| 同路径但内容不同（A6P vs A7P） | **105 条** | 见 4.4，禁止跨机型覆盖 |

- 也就是说：**A6P 的库路径集合是 A7P 的子集**（路径层面），但内容层面有 105 个同名不同哈希，不能互换。
- rootfs 镜像取证口径：镜像文件 603,979,776 B vs 超级块 604,164,096 B，差 184,320 B（45 个 4 KiB 块），另有 7 个 inode 不可读（集中在 `/usr/share` 下的 `ss`、`terminfo`、`udhcpc`、`xml`、`zoneinfo` 等目录）——**清单完整性约 99.97%，但这些目录内容未纳入统计**。
- 机器可读全量：见附录 [`a6p-运行库清单.csv`](a6p-运行库清单.csv)（459 行，含 size / sha256 / bits / machine / DT_NEEDED）。

### 3.2 L0：启动与 C/C++ 运行时

| 库 | 说明 |
|---|---|
| `ld-uClibc.so.0` → `.so.1` | 动态加载器（uClibc-ng） |
| `libc.so.0` / `libc.so.1` | **自带 `libm / libpthread / libdl / librt` 符号，没有独立 .so**（移植时别找 `libm.so.6`） |
| `libgcc_s.so.1`、`libstdc++.so.6.0.28` | C++ 运行时不缺；`libatomic`、`libgomp`、`libitm`、`libthread_db` 也在 |
| `libcrypto.so.1.1` (1.93 MB)、`libssl.so.1.1` (0.41 MB) | OpenSSL 1.1 |
| `libmbedtls / libmbedcrypto / libmbedx509` | mbedTLS **2.16.11**（与 OpenSSL 并存） |

### 3.3 L1：JSAPI 模块层（真机只有 32 个可 import）

| 来源 | 可加载模块 |
|---|---|
| `libfalcon.so` 内建 | `$am`、`$input`、`$service_proxy`、`pm`、`updater`、`nvue` |
| 框架 JS 层 `js_modules/` | `events`、`util` |
| `/etc/miniapp/jsapis/libjsapi_export_core.so` | `global`、`logmanager`、`soundPlayer`、`bluetooth`、`brightness`、`buttonEvent`、`gsensor`、`headSetInfo`、`systemInfo`、`volume`、`wifi`、`userCenterCommon`、`yStrUtils` |
| `/oem/secondary/etc/miniapp/jsapis/libjsapi_export.so` | `screenCast`、`batteryInfo`、`pin`、`uploadapplog`、`ota`、`resource`、`usbcamera`、`vhuman`、`vhumanonline`、`cvplayer`、`videoPlayer` |

- **应用私有 jsapi**（只对该 app 可见）：`lookup_word`、`dictpenHome`、`mediaPlayer`、`appStoreIndependent`、`capt/poemRecite/record/speech`、`parentControl`、`spell`、`settings`、`userCenter`、`verify`、`bridge`（第三方通用：文件/HTTP/shell/KV）、`bilidanmaku/biliio/bililicense/canvasdecoder/p42c5b34db45263a0`、`chinesebook`、`cloudDisk`、`textbook`、`wordbook`、`listening` 族、`cam`、`pstore_license`、`history`。
- 全机只有 **3 个** jsapi 提供库：`/etc/miniapp/jsapis/libjsapi_export_core.so`、`/oem/secondary/etc/miniapp/jsapis/libjsapi_export.so`、`/usr/lib/libjsapi_proxy.so`。
- `$falcon.jsapi` 是**内建对象而非模块**，自带 `http.request/downloadFile/downloadFileNoCache/downloadAndUnzip` 与 `storage.get/set/remove/clear/getInfo`；`$falcon` 还有 `navTo/closeApp/closePageByName/closePageById/$app/$workspace/$dataDir/$appid/broadcast/startService/...`。
- 两个安全坑：`http.request` 能读 `file://`（等于任意文件读）；`storage.setStorage` 存在路径穿越风险。给第三方 app 用时要加白名单。

### 3.4 L2：用户态库（按能力分类）

| 能力 | 关键库 / 版本 | 备注 |
|---|---|---|
| 网络 | `libcurl`（瘦构建）、`c-ares 2.5.1`、`libnl-3/genl/route/nf/idiag/xfrm`、`libwpa_client`、`libubox/libubus/libblobmsg_json/libjson_script`、`libuwsc`、`libnanomsg`、`libevent 2.1`、`libev`、`libmtpserver` | curl **无** nghttp2 / idn2 / psl / brotli / ssh2；HTTP/2 与 IDN 不可用 |
| 数据 | `libsqlite3.so.0.8.6`（**3.39.2**，0.86 MB）、`json-c`、`cjson 1.7.15`、`expat 1.8.1`、`libmagic`、`zlib 1.2.11` | 只有 zlib 一种压缩库（压缩比约 3:1） |
| 图形/图像 | `libpng16 1.6.37`、`libjpeg-turbo`、`freetype 2.10`、`libqrencode`、**OpenCV 3.4.15**（3.6 MB）、`libv4l1/2/convert/2rds`、`libts` | 无 EGL/GLES/Mali（没有 GPU 用户态） |
| 媒体 | **FFmpeg 4.x**：`libavcodec 10.61 MB`、`libavformat 2.10 MB`、`libavfilter 2.68 MB`、`libavutil/avdevice/avresample/swscale/swresample`；`libFLAC 1.3.3`、`libmp3lame`、`libfaad`、`libogg`、`libspeex 1.5.1`；**`libtinyalsa.so.2.0.0`** + `librkaudio_effect_eqdrc` | 无 `libasound` |
| 脚本/框架 | **`libfalcon.so` 7.52 MB**、**`libquickjs.so` 0.81 MB（2020-07-05）**、`libJQuickBase`、`libjsapi_export(_core)`、`libjsapi_proxy`、`libydhal_*`、`libydubus_*` | QuickJS 是 2020 版，无最新语法/性能特性 |
| AI/语音 | `librknnmrt.so`、`librga.so`、`libYoudaoStitch 5.06 MB`、`libytts 4.18 MB`、`libmini-nmt 2.49 MB`、`libopencc`、`libbf`、`libyd_img` | 离线 TTS/翻译/NMT 都在 |
| 系统 | `libudev 1.6.3`、`libevdev`、`libdrm 2.4`、`libkmod`、`libblkid/libmount/libuuid`、`libi2c`、`libusbhost`（厂商版，非 libusb-1.0）、`libvendor_storage`、`libdmgr 2.41 MB`、`boost 1.77`、`glib 2.68`（3 MB）、`ncurses 6.1`、`readline 8` | 无 fontconfig/harfbuzz，中文渲染靠自带字模 |

### 3.5 L3：内核能力（可用的部分）

DRM/VOP + fbdev、V4L2/vb2/media + RKISP、RGA2、RKNPU、ALSA/ASoC、`dw_wdt`（无节点）、RTC、RK816 PMIC/充电、thermal/cpufreq/cpuidle、DMA-BUF + `rk_dma_heap`（零拷贝）、configfs + FunctionFS（adb）+ MTP、xHCI + HID + USB 声卡、`cfg80211/mac80211` + `bl_fdrv`、pstore/ramoops、seccomp、memfd、loop、ext4、EROFS(LZ4)、kallsyms 可读、`init_module` 可用（无模块签名校验）。

---

## 4. 缺什么（分层清单）

### 4.1 L1：JSAPI 能力缺口

官方系统级 9 个模块里，`pm`、`updater` 有；其余 7 个名字不可 `import`，其中 `am`/`nav` 有内建替代，**真实能力缺口 5 个**：

| 能力 | 官方模块 | 现状 | 后果 | 补法 | 代价 |
|---|---|---|---|---|---|
| 文件读写/列目录/stat | `fs` | 无 | 小程序打不开文件列表（笔上哔哩因此无法浏览） | 自带 `libjsapi_fs.so`；或 `$falcon.jsapi.http` 读 + `storage` 写 | 低 |
| KV 持久化 | `storage` | 名字无，`$falcon.jsapi.storage` 有 | `import storage from 'storage'` 失败 | 用 `$falcon.jsapi.storage.*`，或补同名 JS 层 | 低 |
| SQL 数据库 | `sqlite3` | 库在（3.39.2），包装缺 | 无结构化本地存储 | 自带 `libjsapi_sqlite3.so` 链 `libsqlite3.so.0` | 中 |
| zip 解压 | `zip` | 无 | JS 侧不能解压 | busybox `unzip`；minizip 在 libfalcon 内但未导出 | 低 |
| md5/sha 哈希 | `crypto` | 无 | JS 侧无哈希 | 链 `libcrypto.so.1.1` / `libmbedcrypto`，或纯 JS | 低 |
| HTTP(S) | （无系统级名字） | 有 `$falcon.jsapi.http`，但**回调载荷为空**（实测 200 返回 `{statusCode:0, body:''}`） | 原生 http 不可靠 | 用 `nkhttp` 引擎（libcurl + 后台线程 + JS 轮询） | 中 |
| 应用栈/包管理/OTA | `am` / `pm` / `updater` | 有（`am` 用 `$am`） | — | — | — |
| 导航 | `nav` | 无，用 `$falcon.navTo/closePageBy*` | — | — | — |

**Walos 扩展 17 个全缺**（需 `libjsapi_wos.so`，固件没有）：`algm`、`file`、`mpp`、`mplayer`、`nm`、`gpio`、`uart`、`mqtt`、`http`、`httpserver`、`nfc`、`pid`、`wdt`、`time`、`misc`、`webrtc`、`wos`。
> 结论：这套固件是**「老系统 + 无 JS 模块层」**，不是缺 `.so`。补法是加 JS 模块层（`js_modules/*.js.bin`，按 import 逐个 `stat`，可热补）与按需注入 C 引擎。

### 4.2 L1 补充：官方脚手架 `nekolib` 已能补齐的部分（实测）

| 模块 | 实现 | 状态 |
|---|---|---|
| `fs` | C provider，`exists/mkdir(Sync)/readFile(Sync)/writeFile/appendFile/rm/unlink/rmdir/readdir/stat/sep` | ✔ 可用 |
| `sqlite3` | C provider，`Database` + `prepare/step/all/run/bind/finalize` | ✔ 可用 |
| `http` | `libjsapi_nkhttp.so` + `jsm/http.js`（16 并发槽、64 KB 起按需翻倍至 16 MB） | ✔ 真实状态码/正文；局域网实测 200/1624 B 与 curl 一致 |
| `ws` | `libjsapi_nkws.so` + `jsm/ws.js`（TCP + OpenSSL 做 wss + RFC6455） | ✔ 端到端；echo 突发 20/20，109 ms |
| `storage` | `jsm/storage.js` 包装原生 `jsapi.storage` | ✔ 含 get/set/remove/keys/clear 别名 |
| **仍缺** | — | 响应 headers 未采集；`download(url,path)` 只取正文不落盘；`wss://` 未实测；`httpserver`/`zip`/`crypto`/Walos 17 仍未提供 |

注入机制（5.1 版起）：把 `libjsapi_*.so` 放进目标 app 的私有 `libs/`，app 首次启动时引擎扫目录 → `dlopen(RTLD_GLOBAL)` → `dlsym("custom_init_jsapis")` → 注册 C 模块。**零重启、无开机钩子**（旧 4.x 的全局 bind + `killall miniapp` 方案已废弃）。

### 4.3 L2：相对 A7P 少的 32 条路径（14 个实体文件 + 18 个符号链接）

A6P **没有**以下实体库（全量见附录 [`a6p-vs-a7p-库差异.csv`](a6p-vs-a7p-库差异.csv)）：

| A7P 独有 | 用途 | A6P 是否需要 |
|---|---|---|
| `libasound.so.2.0.0`、`libatopology.so.2.0.0` | ALSA 主库/拓扑 | **不需要**：A6P 用 TinyALSA |
| `libasound_module_pcm_bluealsa.so`、`ctl_bluealsa.so`、`libsbc.so.1.3.0` | 蓝牙音频路由 | **不需要**：无蓝牙 |
| `libsndfile.so.1.0.31` | WAV/FLAC 读写 | 可选（要本地录音/转码时） |
| `libbsd.so.0.10.0` | BSD 兼容函数 | 不需要（依赖它的程序没移植过来） |
| `libical.so.1.0.1`、`libicalss`、`libicalvcal` | iCalendar | 不需要 |
| `libcam_rga.so` | 相机 + RGA 组合 | **观察项**：A6P 有 `librga` 与相机栈，但无此封装 |
| `libpcap.so.1.10.1` | 抓包 | 不需要（无 netfilter/TUN，抓了也没用） |
| `bluetooth/plugins/sixaxis.so` | 蓝牙手柄 | 不需要 |
| `libexec/coreutils/libstdbuf.so` | stdbuf | 不需要 |

> **重要**：A6P 有自己的 `libtinyalsa.so.2.0.0`，SHA-256 与 A7P **相同**——所以「A6P 缺音频库」是错的，缺的是 ALSA/蓝牙那一档。

### 4.4 L2：105 条「同路径不同内容」（禁止跨机型覆盖）

涉及 `ld-uClibc`/`libc`、`libstdc++`、`libgomp`、`libquickjs`、`libfalcon`、`libJQuickBase`、`libjsapi_proxy`、`libjsapi_export_core/secondary`、FFmpeg 全家族、`libcurl`、OpenSSL、各 HAL。
两者 QuickJS 版本串都是 `2020-07-05`、都是 ARM32、ELF flags 都是 `0x05000400`，但哈希不同——**同路径 ≠ 可互换**。把 A7P 的 libc/loader/Falcon/系统 `.so` 覆盖到 A6P 会直接起不来。

### 4.5 L2：建议补的库（按优先级）

| 优先级 | 库 | 大小 | 理由 |
|---|---|---|---|
| P0 | `zstd` + `lz4` | ~1 MB | 现在只有 zlib（~3:1），日志/资源/OTA 包都能受益 |
| P0 | `jemalloc` | 200–400 KB | 小内存 + 长跑进程，碎片控制 |
| P0 | `libunwind` / `libbacktrace` | 100–300 KB | 已有 `core_pattern=/userdisk/corefile/core-%e-%p-%t`，但没有栈回溯 |
| P1 | `libarchive` | ~400 KB | zip/tar/7z 统一入口（补 `zip` JSAPI 也靠它） |
| P1 | `opus` + `libsndfile` | ~600 KB | 语音/录音编解码 |
| P1 | `libusb-1.0` | ~120 KB | 现在只有厂商 `libusbhost`，通用设备难接 |
| P1 | `libgpiod` | ~50 KB | 有 `/dev/gpiochip*` 但无库 |
| P2 | `harfbuzz` + `fontconfig`(+ICU) | 1–3 MB | 复杂文本排版（内存吃紧，慎上） |
| P2 | `libxml2` / `protobuf` / `libseccomp` | 数百 KB | 按需 |

**补不了的库**：EGL/GLES/Mali（无 GPU）、MPP/rkvdec（无硬解单元）、蓝牙 HCI 用户态（内核就没有子系统，补库无用）。

**两条硬约束**：① libc 是 uClibc → Debian/Ubuntu 的 ARM 预编译包不能用，必须用 Rockchip 工具链重编或全静态；② 根是 EROFS 只读 → 新库只能放 `/userdata`、`/userdisk` 配 `LD_LIBRARY_PATH`，或者重打包刷机。

### 4.6 L3：内核 8 条硬缺口（96/452 系统调用 ENOSYS）

| # | 缺什么 | 影响 | 能补吗 |
|---|---|---|---|
| 1 | netfilter / iptables / TPROXY | 透明代理不可能 | 只能重编内核 |
| 2 | TUN / TAP | wireguard-go、sing-box 的 tun 起不来；只能 socks5 + `LD_PRELOAD` | 重编内核 |
| 3 | bridge / veth / VLAN / macvlan | 不能做容器/网桥 | 重编内核 |
| 4 | FAT/VFAT/exFAT/NTFS/squashfs/**overlayfs**/FUSE | U 盘、SD 卡挂不上；只读根没有可写 overlay | 重编内核 |
| 5 | usb-storage | 插 U 盘没有块设备节点 | 重编内核 + 加模块 |
| 6 | cgroup / memcg、pid/user namespace、策略 LSM | 只剩 uid + chroot + seccomp，隔离做不深 | 重编内核 |
| 7 | kprobe / ftrace / tracepoint / debugfs / `perf_event_open` | 无可观测性，`/usr/bin/perf` 白装 | 重编内核 |
| 8 | io_uring / userfaultfd / bpf | 高 IO、用户态缺页、eBPF 全不可用 | 重编内核 |

### 4.7 死文件与可清理空间（约 6.5 MB）

| 文件 | 大小 | 问题 |
|---|---|---|
| `libMobileAPI_SHARED.so` | 5.01 MB | **AArch64**（EM_AARCH64），ARM32 根本加载不了 |
| `/usr/share/alsa/libqsqlite.so` | 0.86 MB | AArch64 + Qt5，且 A6P 没有 ALSA |
| `Equalizer_3326.so` / `Equalizer_3566.so` | — | 别的 SoC 的均衡器 |
| `/usr/bin/TouchTest`、`event`、`get_img_info` | — | AArch64 或调试残留 |
| `libbluetooth.so.3.19.5` | — | 无蓝牙子系统，纯占位 |

清理收益有限（6.5 MB / 600 MB 镜像），**不建议为省空间去动只读根**；但如果要做 A/B 差分包，这些是第一批可裁的。

---

## 5. 和其它机型有什么不一样

### 5.1 七机型总表（源码视角，来自 `bilionpen/docs/model-maintenance.md`）

| 型号 | 维护目录 | 版本 | 画布 / viewport | 架构 / libc | 包内原生库位置 |
|---|---|---|---|---|---|
| **A7P**（默认） | 仓库根 | 1.0.26 | 1020×240 / 1020 | ARMv7 hardfloat，**uClibc** | `libs/arm-y09p/` |
| **A6P** | `variants/a6p` | 1.0.22 | **560×170 / 560** | ARMv7 hardfloat，**uClibc** | `libs/` |
| **A7**（专版） | `variants/a7-640x172` | 1.0.22 | 640×172 / 640 | ARMv7 hardfloat，**uClibc** | `libs/` |
| **X8P** | `variants/x8p-no-fs` | 1.0.22 | 560×170 / 560 | ARMv7 **32 位，glibc 2.33** | `libs/` |
| **Space**（Y07） | `variants/space` | 1.0.22 | 568×1210 竖屏 / 568 | **AArch64，glibc 2.36** | `libs/` |
| **X7P**（Y02-1） | `variants/x7p` | 1.0.22 | 936×280 横屏 / 936 | **AArch64，glibc 2.36** | `libs/` |
| **X7**（RK3562） | `variants/x7` | 1.0.24 | 960×266 横屏 / 960 | **AArch64，glibc 2.36**；系统 ALSA | `libs/` |
| 旧 A7/X8 副本 | `variants/a7-x8-no-fs` | 1.0.11 | 560×170（A6P 1.0.7 原 UI） | ARMv7 | `libs/` |

> 每个目录是**源码副本，不是 Git 分支**；一个型号的更新不会自动同步到其它型号。新 A7 功能做在 `a7-640x172`，不要做在旧 `a7-x8-no-fs`。所有「笔上哔哩」包共用 AppID `8001790873150699`，同机安装会互相覆盖。

### 5.2 差异一：ABI 与 libc 分两档

| 档 | 机型 | 结论 |
|---|---|---|
| **ARMv7 + uClibc** | A7P、A6P、A7 | 原生库可共用工具链产物，但**同名库仍可能哈希不同**，别混拷 |
| ARMv7 + glibc 2.33 | X8P | 32 位但 glibc，`stat/dirent` 布局与 uClibc 不同 |
| AArch64 + glibc 2.36 | Space、X7P、X7 | 64 位，A6P 的 `.so` 一个都不能用 |

维护铁律：ARMv7 头文件来自 musl **不代表**宿主是 musl；uClibc/glibc 的 `stat/dirent` 结构不能混用，保留 `getdents64`、ARM `_llseek` 与显式内核结构适配。

### 5.3 差异二：屏幕与缩放（最容易出错）

Falcon `setViewPort(width)` **只按宽度缩放，不会自动重排**：

```
实际显示高度 = 设计高度 × 屏幕可用宽度 ÷ viewport 宽度
```

A7 用旧 viewport 560 时：`170×640÷560 ≈ 194.29 > 172`，播放器底部被裁。A6P 因为 viewport 恰好等于屏宽 560，`170×560÷560 = 170`，**不裁**——但这也意味着任何为 1020 或 936 宽设计的 UI 搬到 A6P 会被横向压扁，必须重排。

| 型号 | 视频显示区 | 注意 |
|---|---|---|
| A7P | 426.666667×240，贴左占满高 | 视频缓冲 426×240，低内存约束严格 |
| **A6P** | **302.222222×170** | 小屏 UI 是 1.0.8 起适配，不是旧 1.0.7 UI |
| A7 | 305.777778×172 @(0,0) | 视频/弹幕保留 302×170 缓冲，显示尺寸单独传 |
| X8P | 302.222222×170 | 设计坐标，不随 A7 专版改 |
| Space | 568×319.5；全屏 1210×568 | 应用内旋转 90°，不改系统方向 |
| X7P | 497.777778×280 @(0,0) | 视频 480×270，弹幕按物理像素绘制 |

**A6P UI 1.0.8 布局基线**（改版必须守住的数）：侧栏 48、内容 504、顶栏 34、普通滚动区 136；首页两列各 226，搜索/历史/UP 各 248；封面 72×40.5，标题两行 15 px，元数据 13 px；UP 头 80；列表行高 64/52；详情播放器 302.22×170，右侧 257.78；**最小字号 12**；二维码 130×130。
CSS 约束：只支持显式单类选择器（避免后代选择器）、`flex:1` 可用；`@media` 被静默忽略，`calc()`/`var()` 被拒，`rem/em` 被剥离，`grid/block` 被拒。

### 5.4 差异三：音频栈三种、视频四种

| 型号 | 媒体环境 | 必须保留的差异 |
|---|---|---|
| A7P / **A6P** / A7 | `/usr/bin/ffmpeg` + ffprobe；**TinyALSA `.so.2`** | 自制画布播放器、低帧率、单线程约束 |
| X8P | FFmpeg 4.4；`/usr/lib/libtinyalsa.so` | card **1**、device 0；旧 `pcm_write` 是**字节**语义且成功返 0（不是 `pcm_writei` 的帧语义） |
| Space | `/bin/ffmpeg` 4.4.1；`/lib/libasound.so.2` | ALSA `hw:0,0`；异步 PCM 生命周期；BlueALSA 路由 |
| X7P | MPP/GStreamer → BGRA appsink → 画布 | H.264 MP4 优先 MPP，失败回退 FFmpeg；音频仍 FFmpeg→ALSA |
| X7 | RK3562 系统 ALSA | 动态加载 `libasound.so.2`，扬声器走 `default`（`/etc/asound.conf`） |

共同要求：封面占位、点击才播、默认 360P、带 UA/Referer、不向 CDN 转发账号 Cookie、保留备用地址与取消代际、切页/退出必须回收会话。

### 5.5 差异四：文件/网络/进程契约

| 项 | A7P 根目录 | A6P / A7 / X8P / Space / X7P |
|---|---|---|
| 文件/存储 | 用固件 `fs/http/storage` + 预编译 `bridge` | 自制 `biliio.Files` / `Process` + `services/files.js`、`http.js`、`storage.js` |
| 网络 | 固件 http 模块 | `curl` 子进程（A6P 7.79.1），自带 CA |
| 持久化 | 固件 storage | 缓存目录下 `.state/` |
| 前置依赖 | 必须有 fs/http/storage/bridge | **不要求**固件提供这些 |

所以：**A6P 上能跑的代码不能假设 `import fs` 可用**（这也是为什么 6.3 的注入方案重要）。

### 5.6 差异五：其他容易忽略的

- **系统 CA**：A6P 系统 CA 不足，curl 会报 `60`；副本构建打包 Mozilla 根证书并显式 `--cacert`，**不许用 `-k`**。
- **SIGCHLD**：A6P 宿主 `SigIgn=0000000000011006` 含 SIGCHLD，且主进程自动 `wait()`；子进程若自己等子进程会拿到 `Cannot collect worker`。只在子监督进程内恢复 SIGCHLD，用非阻塞完成管道回传。
- **ffmpeg 参数**：4.4.1 对 `-headers "User-Agent...\r\nReferer..."` **无效**，必须用 `-user_agent` / `-referer`。
- **授权**：Ed25519 绑定 AppID + S/N（offset 22），换 S/N 或改 AppID 就失效。

---

## 6. 维护指南（操作手册）

### 6.1 只读巡检（复制即用）

```bash
adb shell 'uname -a; cat /proc/device-tree/compatible; echo; cat /etc/hostname'
adb shell 'grep -E "MemTotal|MemAvailable|SwapTotal" /proc/meminfo'
adb shell 'df -h / /userdata /userdisk /tmp'
adb shell 'dmesg | grep -iE "update mode|axs|wifi|rknpu|rga" | tail -30'
adb shell 'cat /etc/miniapp/resources/cfg.json'
adb shell 'ls /dev/input/by-path/ /dev/fb0 /dev/rga /dev/rknpu 2>&1'
adb shell 'ls /lib/modules/$(uname -r)/ | wc -l; ls /lib/modules/$(uname -r)/'
adb shell 'getprop 2>/dev/null | grep -iE "model|slot|version"'
```

判读要点：`MemAvailable` 长期 < 30 MB 就会开始杀进程；`/userdisk` 剩余 < 500 MB 时缓存清理要先做；`lsmod` 里没有 `bl_fdrv` 就是 Wi-Fi 没起来。

### 6.2 加库/改系统的三条合法路径

| 路径 | 做法 | 适用 | 风险 |
|---|---|---|---|
| A. 用户区放库 | 拷到 `/userdisk/lib/`，运行前 `LD_LIBRARY_PATH=/userdisk/lib` | 临时验证、单 app | 每个进程都要设；重启后仍在（磁盘持久） |
| B. 打进 app 包 | 放 app 私有 `libs/` 根目录（**不是** `libs/arm-y09p/`） | 给单个 app 用 | 每个 app 重复占空间 |
| C. 重打包 rootfs | 解 EROFS → 加库 → 重签/刷机 | 系统级、长期 | 需刷机与救砖能力，A/B slot 只改一侧可回滚 |

**必须先确认 ABI**：`readelf -h` 看 `EM_ARM`/`EM_AARCH64` 与 `Tag_ABI_VFP_args`；A6P 要 ARMv7 hardfloat + uClibc 链接。用 `-nostdlib` 自编译时，显式链设备自己的 `libc.so.0`、`libgcc_s.so.1`，避免 GLIBC 版本符号。

### 6.3 新增 JSAPI 模块（标准流程）

1. 写一个 `libjsapi_<name>.so`，导出 `custom_init_jsapis`；模块 loader 必须返回 `JSModuleDef*`：先 `JS_NewCModule(ctx,name,init)`，再 `JS_AddModuleExport`。
2. 只链设备已有的库（`libsqlite3.so.0`、`libcurl`、`libcrypto.so.1.1`、`libc.so.0`）。
3. 把 `.so` 放进目标 app 的私有 `libs/`（与 app 的其它 `.so` 同级），app **首次创建/启动**时引擎会 `dlopen(RTLD_GLOBAL)` 并 `dlsym("custom_init_jsapis")`。
4. 若要补 `http`/`ws`/`storage` 的 **JS 层**（`js_modules/*.js.bin`），需要 bind mount 或重打包——框架对裸模块名是**每次 import 现 `stat()`**，所以热补是可行的，不用重启 miniapp。
5. 验证：装 `capprobe` 探针 app，读 `/userdisk/capprobe/REPORT-latest.txt`，看模块名/方法表/请求计数。

**七个必须知道的坑**（都有真机 abort 证据）：
1. loader 返回 `int` 会被当模块指针 → `abort`。
2. **`http` / `storage` 这两个名字不能注册成 C 模块** → `abort`（`fs`/`sqlite3`/`nkhttp`/`nkws` 安全）。
3. `js_modules/` 里的相对 import（`./x.js`）会让整个框架崩。
4. 模块 init 里往 `globalThis` 挂对象会 abort → 改静态 import。
5. `jsapi` **不是全局变量**，它是 `$falcon.jsapi`（另有扁平表 `$falcon.__JSAPI`）。
6. 动态 `import()` 会挂住不返回 → 必须静态 import。
7. C 侧构造 JS 数组下标要规范化（`v=10` 拼成 `"01"` 会导致第 11 条起事件全丢）。

### 6.4 小程序构建 / 安装 / 启动（A6P）

```bash
# 构建（在 bilionpen/ 下）
node variants/a6p/tools/build-a6p.cjs
# 产物：variants/a6p/artifacts/bili-a6p-no-fs.amr

# 测试 / UI 预览
cd variants/a6p && npm.cmd test
node tools/preview-ui.cjs          # 浏览器近似，不等于 Falcon 真机渲染

# 安装与启动（index 是位置参数，不能写 --index）
adb shell miniapp_cli install /userdisk/Favorite/bili-a6p-no-fs.amr
adb shell miniapp_cli start 8001790873150699 index
```

构建约束：所有原生 `.so` 必须在 `libs/` **根**，并加 manifest 断言（防再次黑屏）；不要引入 `http/storage` 的固件导入。

### 6.5 网络与 TLS 维护

- 走 `/usr/bin/curl` 子进程（7.79.1），**不要依赖 `import http`**（原生回调载荷为空）。
- 包内带 Mozilla 根证书（取自 Node v22 的 trust roots），显式 `--cacert <bundle>`；**保留 peer 与 hostname 校验，禁用 `-k`**。
- 响应体 1 MiB 上限、文本/文件不同限额；下载与弹幕不能共用一个大上限。
- 大文件/断点：用 `-C -` + 备用地址；请求要能被取消（代际号 + 进程组 kill）。

### 6.6 进程与信号

- 宿主忽略 SIGCHLD 且在**主进程**里 `wait()`；任何「自己 fork 再 wait」的逻辑都会失败。
- 只在**子监督进程**里 `signal(SIGCHLD, SIG_DFL)`，用非阻塞管道把退出码传回 JS。
- 不要改共享宿主的信号设置；不要用可能被复用的 PID 取消任务。

### 6.7 媒体（软解 + TinyALSA）

- **只能软解**：1080P 会直接跑不动，默认 360P；`-skip_frame noref` 不要用于直播（实测 751 帧丢 246 帧，内容只有 20.2 fps）。
- 直播用**墙钟配速 + 重锚**，不要用音频时钟（欠载时 `pipe_write` 阻塞 → 画面冻结声音正常）。实测 30 fps 可稳定：点播 30.39 fps、直播 30.55 fps。
- 点播 CDN 403 → 用 `-user_agent` / `-referer`，别用 `-headers`。
- 音频走 TinyALSA：`pcm_open` 的 card/device 要按实际枚举（不要照抄 X8P 的 card 1）；内核预分配 16 KB，缓冲区别开太大。
- 内存上限：单段 4 MiB / 10000 条弹幕、最多两个相邻分段；缓存 4 MiB。

### 6.8 触摸与双指

- AXS15206 单点：DT **没有** `x_max/y_max`，厂商驱动回退默认 `0x230`(560) / `0xaa`(170)。换屏必须同步改 DT 或驱动默认值，否则坐标缩放错位。
- 双指方案：`axs_ts2` 走 shadow 模式，读 vendor 私有结构 `g_axs_data`（`.bss+0x0`）、帧在 `priv+0xd4`、帧长 `+0xe4`；5.10.160 真机版模块已实测加载并双指上报，但**强依赖 vendor 驱动结构，换驱动要重新逆向**。
- 双指帧是 15 字节（2 点 × 6 + checksum）；真机上大量 `bad_flags`（`buf[1]>>4 != 0`）帧被丢弃是**正常现象**（原驱动同样丢）。
- 手势映射：`tp_direction=0` 与 `direction=270` 必须成对验证，否则左右/上下颠倒。

### 6.9 内存预算与保活

| 项 | 建议 |
|---|---|
| 系统可用内存 | `MemAvailable` 约 48 MB（采样），目标常驻 ≤ 35 MB |
| 图片缓存 | 4 MiB 上限（`imageloader.image_cache_size`） |
| 文件缓存 | 4 MiB，大文件阈值 512 KiB |
| 视频缓冲 | 302×170 RGBA 单帧 ≈ 205 KB，双缓冲 + 队列控制在 3 帧内 |
| 弹幕 | 单段 4 MiB / 10000 条 |
| Swap | 256 MiB（疑似 zram），可作兜底，但**不要把视频缓冲放 swap**（延迟爆炸） |

### 6.10 升级与回滚

- 系统是 A/B：`boot_a/boot_b`、`rootfs_a/rootfs_b`（各 1280 MB），当前 `slot_suffix=_a`；升级只写非活动槽，回滚改 slot 即可。
- `/userdata`、`/userdisk` **不随系统升级清空**，app、缓存、`skip_login.sh` 都保留——这也是「免刷机打补丁」的基础。
- 刷 rootfs 前先备份 `/userdisk` 关键目录；`recovery` 64 MB 可进恢复。
- app 升级：`miniapp_cli install` 新 `.amr` 会覆盖同 AppID 旧版本，**先确认用户数据目录**（缓存不自动迁移）。

### 6.11 故障速查表

| 症状 | 大概率根因 | 处置 |
|---|---|---|
| 启动黑屏，日志 `could not load module filename 'p8a2b8ae2e1bfd875'` | 原生 `.so` 放进了 `libs/arm-y09p/`，进程没加载 | 全部移到 `libs/` 根，加 manifest 断言 |
| 启动即 P03 / 加密模块报错 | 固件缺 `http` JSAPI，代码却 `import http` | 去掉导入，改 curl 子进程 |
| `curl: (60) SSL certificate problem` | 系统 CA 不全 | 包内 Mozilla 根证书 + `--cacert`；**禁止 `-k`** |
| 授权失败 `Cannot collect worker` | 宿主忽略 SIGCHLD + 主进程 wait | 子监督进程内恢复 SIGCHLD + 完成管道 |
| 点播 403 | ffmpeg 忽略 `-headers` 里的 UA/Referer | 改 `-user_agent` / `-referer` |
| 直播画面冻结、声音正常 | 音频时钟欠载 → `pipe_write` 阻塞 | 直播改墙钟配速 + 重锚 |
| 小程序打不开文件/目录 | 缺 `fs` JSAPI | 注入 `libjsapi_fs.so`，或用 `$falcon.jsapi.http` 兜底 |
| `import storage from 'storage'` 失败 | 无 `storage` 模块名 | 改 `$falcon.jsapi.storage.*` |
| 插 U 盘没反应 | 无 usb-storage + FAT 驱动 | 不可修（需重编内核） |
| watchdog 不生效 | DT 没有 wdt 节点 | 不可修（需改 DT） |
| Wi-Fi 扫描不到/信道不全 | 缺 `regulatory.db`、`bl_settings.ini`；DT 型号写错 | 补固件到 `/userdisk` 并指定路径；DT 不能靠猜 |
| 双指无效 | 原驱动单点 | 上 `axs_ts2`（shadow 模式） |
| 视频卡顿/发烫 | 软解高分辨率 | 限 360P，必要时降帧 |
| 越用越卡、进程被杀 | 内存碎片/缓存过大 | 限缓存 4 MiB，考虑 jemalloc |

### 6.12 回归验收清单（每次改完必过）

- [ ] `uname -a` / `compatible` / `cfg.json` 三处仍指向 A6P（没串机型）
- [ ] 冷启动 3 次不黑屏，日志无 `could not load module`
- [ ] 首页/搜索/历史/详情/播放器五屏无裁切（560×170，最小字号 12）
- [ ] 触摸五点校准 + 双指缩放（若启用）
- [ ] 点播 30 fps ±2，直播 5 分钟不冻结、音画同步
- [ ] HTTPS 请求成功且**没有** `-k`
- [ ] `MemAvailable` 稳态 > 25 MB；连续播放 30 分钟无 OOM
- [ ] 断网/超时/404 有可读错误，不卡死 UI
- [ ] 退出后无残留 ffmpeg / curl 进程
- [ ] 重启后 app、缓存、补丁仍在（`/userdisk` 持久）

---

## 7. 已知风险与不确定项

| # | 项 | 说明 |
|---|---|---|
| 1 | rootfs 镜像不完整 | 文件比超级块少 45 个 4 KiB 块，7 个 inode 不可读；清单可能有 <0.1% 遗漏 |
| 2 | 内存「128 MB」是推断 | 只实测 `MemTotal 105204 kB`，未见 DDR 型号丝印 |
| 3 | Wi-Fi DT 与实际不符 | `wifi_chip_type=ap6354`，实物是 BL602/ATBM；靠 vendor ID 运行时选型 |
| 4 | 无 `regulatory.db` / `bl_settings.ini` | 法规信道与射频参数可能不全，长距/高功率场景需实测 |
| 5 | watchdog 无 DT 节点 | 驱动在但设备节点不存在，「看门狗」类功能不能声称已具备 |
| 6 | profile 验证状态过期 | `device_installed:false`（2026-10-03），1.0.22 未真机回归 |
| 7 | 105 条同路径差异未逐个二进制分析 | 只知哈希不同、QuickJS 版本串相同，具体行为差异未逐库验证 |
| 8 | 双指驱动依赖 vendor 私有结构 | 换固件/换触摸驱动需重新逆向偏移 |
| 9 | 原生 `http` JSAPI 回调载荷为空 | 已在真机复现（200 → `{statusCode:0, body:''}`），必须用 `nkhttp` |

---

## 8. 证据索引

| 主题 | 文件 |
|---|---|
| A6P vs A7P 固件库差异（459/491、14 实文件、105 同路径） | [`Miniapp跨设备兼容性分析-20261106.md`](Miniapp跨设备兼容性分析-20261106.md) |
| 库清单与缺口、P0/P1/P2、死文件 | [`_analysis/LIBRARY-INVENTORY-AND-GAPS.md`](_analysis/LIBRARY-INVENTORY-AND-GAPS.md) |
| JSAPI 32/141、6 个系统模块、Walos 17、nekolib 补法 | [`_analysis/JSAPI-CAPABILITY-GAPS.md`](_analysis/JSAPI-CAPABILITY-GAPS.md) |
| 硬件矩阵与可调用性 | [`_analysis/HARDWARE-INVENTORY-AND-CALLABILITY.md`](_analysis/HARDWARE-INVENTORY-AND-CALLABILITY.md) |
| 内核 96/452 ENOSYS、8 条硬缺口 | [`_analysis/KERNEL-CAPABILITY-GAPS.md`](_analysis/KERNEL-CAPABILITY-GAPS.md) |
| 7 机型源码/ABI/构建/安装/故障史 | [`bilionpen/docs/model-maintenance.md`](bilionpen/docs/model-maintenance.md) |
| A6P profile（屏幕/媒体/网络/授权） | [`bilionpen/variants/a6p/profile.json`](bilionpen/variants/a6p/profile.json)、[`README.md`](bilionpen/variants/a6p/README.md) |
| A6P 触摸/双指/内核 5.10.160 真机模块 | [`a6p-dualtouch/REPORT.md`](a6p-dualtouch/REPORT.md)、[`README.md`](a6p-dualtouch/README.md) |
| 机器可读库清单（459 条含 sha256/needed） | [`device_compat_inventory_verified_20261106.json`](device_compat_inventory_verified_20261106.json) |
| 真机 `/proc` 快照 | `_analysis/full/volatile/`（cpuinfo、meminfo、partitions、cmdline、mounts、dmesg） |
| nekolib 注入工具（5.1，per-app） | [`nekolib/README.md`](nekolib/README.md) |
| **附录 A：A6P 运行库全清单（459 行）** | [`a6p-运行库清单.csv`](a6p-运行库清单.csv) |
| **附录 B：A6P vs A7P 库差异（137 行）** | [`a6p-vs-a7p-库差异.csv`](a6p-vs-a7p-库差异.csv) |

---

*本文档由仓库内取证材料汇总生成；附录 CSV 可用 `python _analysis/tools/gen_a6p_appendix.py` 重新生成。*
