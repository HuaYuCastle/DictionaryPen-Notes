# 源笔记 B：设备、系统与逆向

> 阅读员 B / 范围：设备、系统、逆向、机型差异。标注：【实测】本机或日志实证；【文档】他处文档记载（可能非本机）；【推测】；【未验证】。
> 主依据：`参考文档/device_pitfalls_guide.md`、根 `device-capability-Y18-*.md`/`model-maintenance-*.md`/`collect-*.md`、`pen-logs/`、`_temp/verify_device*.sh`；跨代补充见覆盖清单末行。

## 0. 一句话结论

**至少三代四种硬件家族，显示栈、root 通路、分区号、日志命名全不同；所有"玄学"（应用自己消失、黑屏、莫名重启、日志查无此事）都来自 5 个固定机制：日志 2 分钟一清的契约、白名单/pms 侧载移除、A/B 切槽静默 `rm -rf`、`guardian_run` 看门狗、只读 EROFS + 250MB `/userdata`。** 判代际只看四条命令：`/proc/device-tree/model`、`uname -m`、`/dev/dri` vs `/dev/fb0`、`ldd --version`；`adb devices -l` 的 `model:Nexus_4` 是假值【实测】。

## 1. 机型矩阵与代际差异

| 机型 | SoC/CPU | 位数 | libc/C++ | 显示栈 | 内存+swap | 屏幕（面板→逻辑） | 固件 |
|---|---|---|---|---|---|---|---|
| **Y18** `...Pen-019` | Cvitek **CV1813**，**1 核** A53 跑 AArch32 | armv7l | glibc **2.33** / GLIBCXX **3.4.28** | **纯 fbdev**（`cvifb`），**无 DRM** | 264MB + swap 511MB（文件在 `/userdisk/swap/`） | 280×936 竖（`U:280x936p-0`）→ 逻辑 **936×280** | **4.61.0**（2026-07-30） |
| **Y02-1**（X7 Pro 系） | Rockchip **RK3562**，4×A53@1.4G + Mali-G52 + NPU | aarch64 | glibc **2.36** | **DRM/KMS** `card0`，**无 fb0**，无 compositor | 1015MB + swap 1GB（`/userdisk/swap/swap.file`） | DSI 280×936 → 936×280，`direction 270`，TP `sitronix_ts_spi` | 4.34.0（2026-06-02） |
| **CoCo-1826/CV1826** | CV1826 A53 | armv7 | glibc **2.23**，Linux **4.19.164** | **fbdev**（有 `/dev/fb0`），`cvi-disp` | 512MB（内核留 174MB，可用≈348→日常 230）+ swap 262MB tmpfs | TP `SITRONIX cf1216` **254×800 单点** | —（2026-08 采） |
| **x6pro 家族** | RK356x（文档写 RK3566 VOP2，`_sim` pack 写 rk3562 → **记录不一致**） | aarch64 | 2.36 级 | **DRM + Weston 11（`rotate-90`）+ Mali + RGA2** | 1GB 级 | 面板 **480×960** → 逻辑 **960×266** 居中（`yoffset=107`） | — |

其他已知机型（仅矩阵用，未深挖）：YDPX7-1（aarch64，fw 4.8.7，client `orange`）、A6/A7 Pro（rv1106，560×170 / 640×172）、S6/S7/X5 Pro（CV1826，640×260 / 1020×240 / 800×254）、QEMU 假笔 `s7pro`（Debian 内核 6.1，aarch64+armhf 混合 userland，1020×240）。

**代际差异（最容易踩的四条）**：

| 对比项 | Y02-1 系（RK，新） | Y18（CVITEK，次新） | CoCo-1826（老） |
|---|---|---|---|
| 显示 | 只有 DRM → **`miniapp_cli capture` 是坏的** | 只有 fbdev → `capture`/`captureFB` 都出图 | 有 fb0 → `fbshow`/直写 fb0 |
| root adb | 4.34.0 **直接 root**，无解锁，5555 开放 | push `/tmp/.ck_*` 解锁，**每次重启失效** | 双层密码（`adb_auth.sh` SHA256）+ 持久化绕过 |
| 应用主日志 | `DictPen_<ts>.log`（zlog），**无** `YD_PEN_APP.log` | `YD_PEN_APP.log`(`.0~.9`) + `DictPen_<ts>.log` | `/data/{syslog,applog}/` 另一套 |
| 分区号 | p10/p11 A/B rootfs 各 3G、p12 userdata 256M、p13 userdisk 52G | p9/p10 boot、p12/p13 rootfs、p14 userdata 250M、p15 userdisk 52G | 各机 `mount` 为准 |

> 另有 aarch64 机型 `...Pen-484`（Buildroot 2021.11 / kernel 5.10.160）：根在 `mmcblk0p10` erofs、p12=`/userdata`、p13=`/userdisk`【文档】——**分区号必须现场 `mount`，不要背表**。

## 2. 连接与权限（adb / shell / root）

**USB 枚举与 PID**【文档 pitfalls §1.3；Y18 实测】：MTP only `0x0001`（`adb devices` 空）、ADB only `0x0006`、**MTP+ADB `0x0011`（推荐；Y18 实测 MI_00=WPD、MI_01=WinUSB）**、UMS `0x0000`。同一根线会在 `0011↔0001` 漂移：`adb devices` 空但设备管理器有 `DictPen` → ①按电源唤醒 ②设置切"USB 调试" ③拔插重枚举；**不要反复 `adb kill-server`**。USB 组合由 ConfigFS 决定：`/etc/init.d/.usb_config`（默认）→ **`/tmp/.usb_config`（运行时覆盖，优先）**，加 `usb_adb_en` 后 `/etc/init.d/S98usbdevice restart`。ghost 连接（含 `127.0.0.1:5037`）报 `more than one device/emulator` → `adb -s <serial>`。

**shell 授权四代四法**：

| 机型 | 手法 | 关键命令/文件 | 持久性 |
|---|---|---|---|
| Y18 4.61.0 | 推 cookie 到 tmpfs | `adb push ck_<随机串> /tmp/.ck_<随机串>` → `id` 得 `uid=0` | **重启失效**；cookie 内容/校验逻辑**未逆清**【未验证】 |
| CoCo-1826 | 双层：`/usr/bin/adb_auth.sh`（SHA256）+ `/data/adb_persist/adbd_auth.sh` 可绕过 | 标记 `/tmp/.adb_auth_verified` | 落持久分区即长期 |
| `Pen-484` | 开机钩子补标记 | `S99_run_test_scripts` → `/userdisk/skip_re/skip_login.sh` → `touch /tmp/.adb_auth_verified`；`pidof adbd \|\| ADB_TCP_PORT=5555 /usr/bin/adbd &` | **可持久**（钩子在可写分区） |
| Y02-1 4.34.0 | 无授权（adbd 直接 root） | `adb shell` 即 root | 无需动作 |

- **重启后 USB adb 不自动回来**（笔默认把 USB 给 MTP，`mtp-server` 在跑），需拔插一次；5555 网络 adb 可全自启【484 机型实测】。adbd 会被系统杀掉（`pidof adbd` 空、5555 refused）→ 看门狗每 10s 补标记+重启；**判实例别用 `pgrep -f watchdog`（会把执行命令的 shell 自己匹配进去，连 SSH 一起杀）**，改扫 `/proc/*/cmdline`【文档含事故】。
- 无线 adb：Y18 实测 `adb connect <笔的局域网IP>:5555` 成功、与 USB **双 transport 并存**；同机维护文档却写"连不上"——**冲突未定**，先怀疑 USB 模式/休眠。
- 端口：5555 adbd(0.0.0.0)、5037 adb server(127.0.0.1)、**9307 miniapp DevTools WS(0.0.0.0)**、22 sshd（Y02-1 系未启动；484 自启 dropbear 2222）。定位监听者：`/proc/net/tcp` 取 inode → 遍历 `/proc/*/fd` 找 `socket:[inode]`（Y18 实测 9307=`/usr/bin/miniapp`），脚本 `_temp/verify_device4.sh`。

## 3. 分区、A/B 槽与 OTA

Y18【实测】：`p5=misc`、`p9/p10=boot_a/b`、`p12/p13=rootfs_a/b`、`p14=userdata(250M ext4)`、`p15=userdisk(52G ext4)`，前部 `2nd 2048K`；`/`=**1.3G EROFS 只读**，`df` 显示 100%（只读镜像正常）。Y02-1 系：`p10/p11` 各 3G A/B rootfs(erofs)、`p12` 256M、`p13` 52G；`/tmp /run /dev/shm` 各 478M tmpfs【文档】。

槽位判定（**只信时间戳，不信"日志里没有"**）：

```sh
cat /proc/cmdline                          # slot_suffix=_b root=/dev/mmcblk0p13
cat /userdata/miniapp/resources/slot_info.sh; stat …          # 只在槽变化时被写 → mtime=最近切槽
stat /userdata/cfg/system_info.bin /userdata/cfg/OtherVersion  # 槽变化即删 / 固件版本
update_engine --misc=display               # last_boot / slot prio / tries=3 / crc32
# 两槽是否同版：比 EROFS 超级块（Y18 实测两槽 checksum 0x263C7E、build 2026-06-04 完全相同）
dd if=/dev/mmcblk0p12 bs=1024 skip=1 count=1 | od -An -tx1 -N 48
```

`switchPartition.sh`（由 `/etc/init.d/S01systeminit:612` 以 `> /dev/null 2>&1` 调用）**槽变化时静默清空**【实测原文】：`rm -rf` 掉 `/userdata/miniapp/data/mini_app/pkg`、`/userdisk/secondary/miniapp/data/mini_app/pkg`、`/userdisk/miniapp/data/mini_app/pkg`、`/userdata/miniapp/data/mini_app/sharedpreferences`，并删 `system_info.bin` 与 `env.json`。
**更狠（RK 系）**：`runDictPen` 崩溃看门狗——miniapp 退出即重启，15s 内连崩计数，`app_crash_count>5` 且有 EXT4 错 → 清 `/userdata/miniapp/*` + `update_engine --misc=clear` + reboot。**"疯狂崩溃"会自己清空应用并切槽**【文档 interfaces.md L100】。
OTA 证据：`applog/ota.log`（实测只见 abupdate 请求）、`ota_download_*.log`、`ueventmon.log`。**禁止**手调 `switchPartition`/改 `misc`/手动切槽。

## 4. 安装布局与"应用自动消失"

| 内容 | 路径 | 约束 |
|---|---|---|
| 包体（按 A/B 槽） | `/userdisk/secondary/miniapp/data/mini_app/pkg/<appid>/{a,b,data}/` | 52G 盘 |
| 注册表 | `/userdata/miniapp/data/mini_app/pkg/packages.json`（+ `.pstore-bak`） | **250MB 盘** |
| 核心系统 App / 预置包 | `/userdata/miniapp/data/mini_app/pkg/<2~3 appid>/`；`/etc/miniapp/resources/presetpkgs/<appid>.amr` | — |

实测注册表 **45 条目 / 57 包目录**；每 app 有 `a/`、`b/` 两槽，`installPath` 指生效槽。`miniapp_cli`：`install/uninstall/start/startService/capture/captureFB/memoryApp/memoryUsage/memoryUsageGC/dumpMemory/debugApp/trimImageCache/injectKey/setRenderConfig/beginMonkey/stopMonkey`。

**启动语法代际反转（高频坑）**：Y02-1 的 `start <appid> --index` 返回 `{"ret":0}` 但**必崩**（把 `--index` 当页名，去找 `--index.js.bin`）→ 只能 `start <appid>`【实测】；Y18 记的是**位置参数** `start <appid> index`（`--index` 报错）【实测】。**`ret:0` ≠ 成功，两代语法相反。**

**"应用自动消失"四条路径（按可查性）**：
1. **`AppWhitelistCleaner`（启动时）**：launcher（console tag `8080222437664451`）每次启动跑白名单清理；Y18 日志 `[AppWhitelistCleaner]` + `disabled by test flag, skip cleanUnofficialApps`（`getTestOptionsOn=1`）。**测试开关关闭时是真删**（同类 Y02-1 会卸掉 Chromium、学习计划等非白名单 app）【实测日志+文档】。
2. **pms 运行期移除**：`[APP_UPD] Package(<id>) removed from pms` + `pm name=<名> type=removed iconVisible=?`。**实测因果链**：先 `ERROR:/lib/libstdc++.so.6: version 'GLIBCXX_3.4.29' not found (required by …/libs/libjsapi_bridge_*.so):dlopen in dynamic_load_jsapi` → 随后被 pms 摘除（Y18 11/28 00:08–00:20 连摘 三角洲摸金/元气骑士/许愿池/植物大战僵尸1/超级马里奥）【实测 pen-logs】。
3. **A/B 切槽整目录 `rm -rf`**（§3）：输出被丢弃，**日志零痕迹**。
4. **崩溃看门狗清 `/userdata/miniapp/*`**（§3 末）。

排查序：`grep -a 'AppWhitelistCleaner' -A1` 看 skip/真清 → `grep -aE 'removed from pms|type=removed'` → 查槽位时间戳 → 查崩溃计数/EXT4 错。**拿到其中一条才能写"原因确认"**。

## 5. 日志体系与证据规范

| 目录 | 内容（Y18 实测） | 轮转 |
|---|---|---|
| `/userdata/applog` | `YD_PEN_APP.log`(+`.0~.9`)、`DictPen_<yyyyMMdd_HHmmss>.log`（每次启动一个）、`UserAction.log`、`Capframe_*`、`SoundPlayer/Record.log`、`ResourceManager.log`、`ota.log`、`ueventmon.log`、`wpa.log`、`loli_*_dev.txt` | 各 ≈1.2MB ×10 |
| `/userdata/syslog` | `messages`(+`.0~.9`)、`cron.log`、**`kernel_panic_<ts>/{dmesg,console}-ramoops-0`**、`sleep/powerdown/rtc_msg_before_sleep/rk817_battery.log` | 各 ≈1.2MB ×10 |
| `/userdisk/corefile` | 按版本 `4.34.0/`、`4.61.0/`，Breakpad `miniapp-*.dmp`（`debug.cfg` 的 `save_core=1` 才落） | — |

> Y02-1（4.34.0）**没有 `YD_PEN_APP.log`**，主日志是 `DictPen_<ts>.log`，`messages` 只到 `.5`，框架 **zlog**【文档】——按 Y18 文件名去 Y02-1 grep 会一无所获。

**自动清理契约（"日志会消失"根因）**【实测原文】：`*/2 * * * * /usr/bin/check_user_space.sh`、`*/1 * * * * /sbin/hwclock -w`（均丢弃输出）。`/userdata` >90%（Dictpen2.0 系为 50%）→ 清 corefile（留最新）、清 `syslog/kernel_panic*`、清 applog（留最新、其余截断）、清 CapData；仍超则**全量清空**。叠加 10 份快速轮转，实测曾 **2 分钟**刷掉 10 份，最早可用 App 日志只到 11/27 11:42:24。
**证据规范**：①留证必须外部 `adb pull`（或镜像到 `/userdisk`），**不要改清理脚本阈值**；②硬证据用**文件元数据**（`stat` mtime、EROFS 超级块比对）——"日志里没有"永远不是证明；③`console.warn` 比 `console.log` 更稳落盘；④panic 看 `ramoops-0`（pstore 跨重启存活）；⑤app 级删除记录**只在** `applog/YD_PEN_APP.log|DictPen_*.log`，`syslog/messages` 里没有 `removed from pms`。

## 6. 显示栈与输入（DRM vs fbdev / 背光 / 分辨率 / FPS）

**一眼判栈**：`ls /dev/dri`（有 `card0`→DRM）、`ls /dev/fb*`（有 `fb0`→fbdev）、`cat /sys/class/graphics/fb0/{modes,virtual_size,stride,bits_per_pixel,name}`、`cat /sys/class/drm/card0-*/modes`。

| 机型 | 栈 | 关键差异 |
|---|---|---|
| Y18 | fbdev `cvifb`，`modes=U:280x936p-0`，`virtual_size=280,1872`（**双缓冲 936×2**），stride 1120，32bpp | 无 DRM → 截图只能 fb 或应用层 |
| Y02-1 | DRM `card0`，无 fb0，VOP2；miniapp 运行时**独占 DRM master** | `capture` 坏、`captureFB` 无对象 |
| CoCo | fbdev + `cvi-disp` | `fbshow`/写 fb0 可显示 |
| x6pro | DRM + **Weston**（`weston.ini` 对 DSI-1 `transform=rotate-90`） | 旋转在合成器层 |

- **背光**：`/sys/class/backlight/backlight/{brightness,max_brightness}` 0–255 可写（Y18 当前 5/max 255）。**"程序跑通但屏幕全黑"第一嫌疑永远是背光=0**——Y02-1 LVGL PoC 原话："看不到画面不是渲染失败，是背光亮度为 0"，验证前先 `echo 150 > …/brightness`【文档，已复现】。
- **逻辑视口 ≠ fb 尺寸**：Y18 面板 280×936（竖）→ 逻辑 **936×280**（以 `SCREEN_FIT W=936 H=280` 为准）；Y02-1 物理 936×280 + `direction 270`；x6pro 面板 480×960 → 逻辑 **960×266 居中条带（`yoffset=107=(480-266)/2`）**，配置在 `/etc/miniapp/resources/cfg.json` 的 `screen{width,height,direction,dbuffer,xoffset,yoffset,tp_*}`。**UI 取 `$falcon.env.deviceWidth/deviceHeight`，别读 fb；Falcon 页面里 `typeof window === 'undefined'`**（真机 diag 实证，导致一批机型误落 960×266 兜底）【文档×3】。
- **刷新率可算**：`/sys/kernel/debug/dri/0/summary` → `clk[30000] real_clk[29700]`，H 480/486/492/498，V 960/980/986/1006 ⇒ `29.7e6/(498×1006)=**59.28Hz**`（标称 60）。**应用层被锁 30FPS**：`libfalcon.so` 的 `greenui::Choreographer` 构造 `mov w0,#0x1e`(30) 写 `mRefreshRate`，再读 `JQuick::getConfig("screen")["fps_max"]` 覆盖；官方 cfg.json **无** `fps_max` → 落 30（33.33ms/帧）。强改 `fps_max:60` **花屏/撕裂**（16.6ms 内双缓冲栅栏来不及，Weston 读旧帧与 Falcon 写新帧竞争）【文档含反汇编】。
- **截图手段**：Y18 `miniapp_cli capture|captureFB <path>`（`{"ret":0}`，PNG 280×1872，可 pull）；Y02-1 `capture` 坏、`captureFB` 无对象 → 用 **`/var/run/miniapp-dbg.socket` UNIX socket 触发帧抓取**（VNC 方案，960×266 BGRA）；fbdev 机型 `fbshow`/直读 fb0。
- **输入**：TP 驱动逐代不同——Y18 `sitronix_ts_spi`(event3)、Y02-1 `sitronix_ts_spi`、CoCo `SITRONIX cf1216`(I2C-4@0x4e,254×800 单点,event4)、x6pro `fts_ts`(480×960)。**坐标须仿射标定**，VNC 实测：`touchX=clamp(round(Y_ui*450/H_ui+15),0,480)`、`touchY=clamp(round((W_ui-1-X_ui)*960/W_ui),0,960)`（含 90° 旋转+X 镜像+15px 边缘）。按键注入 `miniapp_cli injectKey`（存在，Y18 未实测）。

## 7. 高风险操作与内核/系统坑（必读）

1. **ISP `poll()` 空指针 → 必崩（最致命）**：对 `/dev/video100`(cvi_vip/vip-isp) 做 `select/poll/epoll`，在 `cvi_isp_poll+0x164/0x1d8 [cv182x_vip]` 对 `0x37323039`（ASCII `o20`）`add_wait_queue` → Oops → panic → 重启。Python `select.select`、C `poll/epoll_wait` 同样触发，阻塞 `read()` 可能绕过但未验证。**CoCo 全系禁碰**；Y18 无 `/dev/video*`（走 `/dev/cvi-sys` 厂商通道），别平移结论。
2. **swap 放 eMMC 文件 → 读错误直接 panic**：Y18 11/15 实测 `EXT4-fs (mmcblk0p15): failed to convert unwritten extents … error -30`、`Read-error on swap-device (179:0:19002216)`、`Kernel panic - not syncing: Attempted to kill init! exitcode=0x00000007`；panic 前还有 `mmc0: cache flush error -16` → `mmc_bus_suspend returns -16` → suspend/resume 反复抖动。**排查序：swap 文件完整性 → eMMC 读错误 → 电源/休眠**，别先怀疑应用。
3. **别 kill `miniapp`**：`guardian_run /usr/bin/runDictPen` 数秒内复活并**抢回 DRM master**（`drmSetMaster: Device or resource busy`），`killall miniapp` 甚至触发看门狗重启整机。要独占屏幕先 `kill -9 <guardian_run pid>` 再杀 miniapp，收尾 `guardian_run /usr/bin/runDictPen &`（带完整 `LD_LIBRARY_PATH`）或重启【PoC 实测】。
4. **`AppWhitelistCleaner` 会真删侧载应用**（§4）；测试标志持久化位置**未确认**【未验证】。
5. **eROFS 只读根**：`mount -o remount,rw /` 部分机型可用（CoCo 修 `ld-linux.so.3` 即此法），但压缩 erofs 改 `/etc` **不持久**；正解走已有 bind-mount（`/usr/bin/bluealsa`、`/etc/input-event-daemon.conf` 都是可写分区文件 bind 覆盖）或从可写分区的开机钩子挂入。
6. **`/userdata` 仅 250MB**（Y02-1 可用 ~103MB）：注册表/日志/配置全在上面，塞满即触发清理。
7. **MSYS2 路径改写**：`adb shell cat /data/x.sh` 被改成 `F:/Git/data/x.sh` → 设备端 heredoc 或 push 后执行。
8. **USB HID 不可写**：Telink BLE 接收器自定义描述符、只有 IN 端点，SET_REPORT 被 Windows 拦、`interruptWrite` 返回 `NOT_FOUND` → **"HID 模拟键盘建 `/tmp/.adbON`"根本不通**（已排除）。
9. **ffmpeg 无 v4l2**：CoCo 上 `ffmpeg -devices` 为空（`--disable-indevs --disable-libv4l2`），不能采摄像头；拍照只用 `CaptureFrame`/`hal-camera`。
10. **Weston 花屏**只在改 `fps_max=60` 后（§6）；VM 化时厂商 Weston 依赖 Mali+RGA，QEMU 无 `/dev/mali` `/dev/rga` → `Failed to init output pixman state`（无软件路径），需换 Debian Weston 纯软件合成。

## 8. 性能与资源红线

| 指标 | Y18【实测】 | Y02-1【文档】 | CoCo【文档】 |
|---|---|---|---|
| CPU | **1 核**（load 2.0–2.2，空闲 90.9%，单核 load>1 已排队） | 4×A53@1.4G | A53 |
| 内存 | 264MB；`free` 仅 2.6MB / available 164MB；`oom_reaper` 在场 | 1015MB，available≈217MB | 512MB（内核留 174MB）→ available≈230MB |
| swap | 511MB（`swap.file` 在 `/userdisk`） | 1GB swap.file | 262MB tmpfs |
| 大户 | miniapp VSZ 679MB、SoundPlayer 142M、SoundRecord 125M、ota_mgr 66M | miniapp RSS **378MB**（UI 主体） | Falcon JS 框架 80–100M、hal-camera 常驻 |
| 写速 | `/userdisk` 20MiB→**150MB/s**；`/userdata` 512KiB→**66MB/s** | — | — |

- **OOM 杀 miniapp 宿主 → 宿主重启 → 桌面清理 + 槽位决策 → "应用突然没了"**（§4）。Y18 单核 264MB 下**任何 Python 解释器（8–10MB RSS）、mmap 多缓冲、并发重活都是自杀**（CoCo 已实测致 OOM/看门狗复位）。
- **不要在设备上编译 / `pip install`**：CoCo 的 pip 因 `LD_LIBRARY_PATH` 污染 `distro`/`uname` 必失败 → PC 交叉编译或 push wheel 手动解压。设备常**无** `python3/node/nc/lsblk/gcc`（Y18 实测全缺），个别机型有 perl/strace 仍无 gcc。
- 大文件/日志放 `/userdisk`（52G、150MB/s），别堆 `/userdata`；**单核"卡"的常见假象不是 CPU 满，而是 swap 抖动 + eMMC 读错误**（§7.2）。

## 9. 逆向方法论与工具

1. **先定代际再动手**：`cat /proc/device-tree/model`（`Cvitek Cv1813 for Youdao Y18 V0` / `Rockchip RK3562 Y02-1 …`）、`uname -m`、`ldd --version` + `strings libstdc++.so.6 | grep '^GLIBCXX_' | sort -V | tail -1`、`ls /dev/dri /dev/fb*`。
2. **ABI 锁定法（可复用套路）**：目标 `.so` strip 且无版本号时，反汇编初始化函数读**写死常量**反推结构体 ABI。Y02-1 LVGL 案例：`lv_disp_drv_init` 里 `mov x1,#0xa0`(=memset 160) ⇒ `sizeof(lv_disp_drv_t)=160`；`hor_res@0/ver_res@4` 间距 4 字节 ⇒ `LV_USE_LARGE_COORD=1`(`lv_coord_t=int32_t`)；再用 host 同版本头文件编译断言 6 个字段偏移全吻合。**用官方默认（int16）会整体错位 8 字节 → memset 越界踩栈崩溃**。适用于任何闭源 GUI 结构体 ABI【文档，两次运行复现】。
3. **QuickJS 包格式与工具链**：运行时 **QuickJS 2020-07-05**（32 位、无 BigNum）；产物 `.js.bin`（qjsc bytecode），用 `qjsc` 反汇编成 `.qdis` 再人工读调用链（REVERSE_REPORT 的 `dict_dump/*.qdis` 即此法）。工作区工具：`参考文档/qjsc_2025_6_16(1).zip`（67 项，含 `es.py/c.py/cs.py` 与 20+ 命名按键页 js）、`参考文档/quickjs加密过程.zip`（65 项，`cli-libs/aiot-qjsc-tool`，**qjsc 版本矩阵 20200412/20200705/20200906 + bn 变体，win32/linux/darwin**）。**版本必须对齐**（bin 与 VM 版本/编译选项不一致即解析异常）。**QuickJS 2020 bytecode 半可逆，约 70–90% 逻辑可还原**。
4. **bin 加固/反加固共同格式**：`[MAGIC][QJS_VER][BIN_LEN][HASH][PAYLOAD]`；攻击面在 `JS_ReadObject`/opcode dispatch/`JS_NewCFunction` 三点，防御即"头部校验 + JSAPI 白名单 + opcode 计数"（研究/防御视角，不含可用 payload）。
5. **WS DevTools(9307)**：CDP 兼容 WebSocket，`{"id":n,"method":"…","params":{…}}`。**只有 `DOM.getDocument` 真返数据**（`baseURL`/`nodeId`/`attributes`/DOM 树）；`Runtime.evaluate`、`Page.captureScreenshot`、`Network.enable` 返回空 `{}`；lookup/settings 等服务动作走内部 DLink，**不从 WS 暴露**。连法：直连 `ws://<ip>:9307`、SSH `-L 19307:127.0.0.1:9307`、`adb forward tcp:9307 tcp:9307`。
6. **原生库取证**：未 strip 时先 `nm -D`/`readelf -d` 数导出符号（CloudBrowser 的 `libjsapi_cloudbrowser.so` 14.46MB/1530 导出，反推出"下载=spawn curl、安装=spawn `miniapp_cli install`、校验=size+sha256+RSA、并发=installer.lock"整套状态机与 79+ 错码）；再 `strings` 主题聚类、C++ 符号反修饰（工具 `_tools/_so_{symbols,strings2,deep}.py`）。
7. **机型映射靠跳表不靠猜**：`libyddal_adapter_core.so @0x505d4` 把 SKU 解析成平台 ID 后查 **41 项跳表**（越界兜底 `coco`）；另一套同源实现 `libyddal_business.so @0xe1d18` 是**机型字符串 compare/branch 链**（34 条），两套交叉印证。**日志校准要加行尾锚定 `$` + 白名单**（实测有截断脏值 `client=orang`）。
8. **交叉工具链与符号上限**：备有 `aarch64--glibc--stable-2018.11-1`、`armv7-eabihf--glibc-*`、`armv7-eabihf--uclibc-*` 三套 sysroot；**uClibc 侧必须 `-fno-unwind-tables`（否则 `__aeabi_unwind_cpp_pr0` 导致 dlopen 失败）**；`DT_NEEDED` 上 rk/cvis 是 `libc.so.6`、rka 是 `libc.so.0`。
9. **VM 化是加速器但有代价**：QEMU 假笔把"起桌面/截图/像素比对"变秒级（x7/x6pro pack 已做到 960×266 全渲染），代价是厂商 Weston 无软件路径、`update_engine` 会动 misc/重启（换 `noop_update_engine.sh`）、机型码来自 `vendor_storage`（VM 无该节点 → 主题/分辨率回退被裁）。**VM 结论不能当硬件结论**。

## 10. 不可逆操作与安全边界

| 操作 | 后果 | 可逆性 |
|---|---|---|
| 手调 `switchPartition`/改 `misc`/手动切槽 | 静默 `rm -rf` 三个 pkg 目录 + sharedpreferences + env.json（§3），无日志 | **不可逆**（除非事先整目录备份） |
| 连崩 >5 次 + 有 EXT4 错 | 看门狗清 `/userdata/miniapp/*` + `update_engine --misc=clear` + reboot | 不可逆 |
| 改 `check_user_space.sh`/调阈值 | 破坏清理契约，`/userdata` 撑满后行为不可控 | 不建议 |
| cfg.json 加 `fps_max:60` | 花屏/撕裂（改回 30 恢复） | 可逆（需 remount rw + reboot） |
| 对 `/dev/video100` poll/select | kernel panic → 重启 | 每次必现，不能"试一下" |
| 清 `packages.json` 的 `TOP_PANEL` category | 下拉菜单消失；`APP_UPD` 开机查更新**可能刷回**（回潮） | 可逆（备份盖回+重启） |
| 侧载需 GLIBCXX_3.4.29 的 `.so` | dlopen 失败 → 包被 `removed from pms` | 重装+换工具链 |
| 写 `/sys/class/backlight/*/brightness` | 只影响亮度 | 可逆 |

**边界**：只做**只读侦察**、不改原厂专有代码；补丁/hook 只在自建包或可回滚位置；留证外部化（`adb pull`）而非改设备保留策略；`adb 5555`/`9307` 监听 0.0.0.0 + root 无锁屏鉴权是**测试环境风险**，同网段任何人可进，测试完应断网/关端口。读 `/userdata/cfg/{license,loginCookie}`、`wpa_supplicant.conf`、`*_dpd.bin` 属隐私/凭证，**记录存在性即可**；抽取官方 `.so`/模型/AI 资产有授权风险（"借鉴做法安全、抄代码有风险"）。

## 附：关键坑 TOP12

1. 背光=0 被误判"渲染失败/黑屏"（先 `echo 150 > /sys/class/backlight/backlight/brightness`）。
2. 用 `adb devices -l` 的 model 判机型（假值）→ 用 `/proc/device-tree/model`。
3. 在 Y02-1 上加 `--index` 启动（`ret:0` 但必崩）；Y18 反而是位置参数 `index`。
4. 拿 Y18 的 `YD_PEN_APP.log` 名字去 Y02-1 找日志（那里只有 `DictPen_<ts>.log`）。
5. 把"日志里没有"当证明（2 分钟一清 + tmpfs + 静默 `rm -rf`）。
6. 对 `/dev/video100` 做 select/poll → panic。
7. `killall miniapp` → guardian 复活抢 DRM master / 整机重启。
8. 侧载 `.so` 缺 `GLIBCXX_3.4.29` → 包被 pms 摘除（像"应用自己消失"）。
9. 包体放 `/userdata`（250MB）而不是 `/userdisk`。
10. 手动切槽/改 misc → 静默清空全部应用。
11. 改 `fps_max:60` → 花屏；官方 30FPS 是省电设计。
12. USB 落回 MTP(`PID_0001`) 后断言"不支持 adb"；HID 模拟键盘建 `.adbON` 根本不通。

## 附：命令速查（分机型）

```sh
# 通用：情报与代际
cat /proc/device-tree/model; uname -a; uname -m; cat /etc/os-release; cat /proc/cmdline
ldd --version | head -1; strings /lib/libstdc++.so.6 2>/dev/null | grep '^GLIBCXX_' | sort -V | tail -1
df -h / /userdata /userdisk /tmp; mount | head -14; free -m; cat /proc/loadavg
ls /dev/dri /dev/fb* 2>/dev/null; cat /sys/class/graphics/fb0/{modes,virtual_size,stride,bits_per_pixel} 2>/dev/null
cat /sys/class/backlight/backlight/{brightness,max_brightness} 2>/dev/null; sh -s < verify_device.sh

# Y18（CV1813 / fbdev / 需 cookie）
adb push ck_<随机串> /tmp/.ck_<随机串> && adb shell "id"
adb shell miniapp_cli install /tmp/x.amr; adb shell miniapp_cli start <appid> index
adb shell miniapp_cli captureFB /tmp/shot.png && adb pull /tmp/shot.png .
adb shell "cat /userdata/miniapp/resources/slot_info.sh; update_engine --misc=display | head -20"
adb shell "grep -a 'AppWhitelistCleaner' -A1 /userdata/applog/YD_PEN_APP.log | tail -6"
adb pull /userdata/applog ./applog; adb pull /userdata/syslog ./syslog    # 留证必做

# Y02-1（RK3562 / DRM / root 直通）
adb connect <ip>:5555; ls /sys/kernel/debug/dri/0/summary; cat /sys/class/drm/card0-*/modes
cat /etc/miniapp/resources/cfg.json      # screen{width,height,direction,xoffset,yoffset,tp_*}
miniapp_cli start <appid>                # 不要 --index
grep -a 'removed from pms' /userdata/applog/DictPen_*.log | tail

# CoCo-1826（CV1826 / fbdev / 双层认证 / ISP 禁 poll）
cat /tmp/.usb_config; ls -l /tmp/.adbON /tmp/.adb_auth_verified
cat /usr/configs/sensor_cfg.ini; /usr/bin/CaptureFrame      # 拍照只用原生工具
echo 150 > /sys/class/backlight/backlight/brightness; ffmpeg -devices   # 空=无 v4l2
```

## 附：覆盖清单

| 文档 | 用途 | 读法 |
|---|---|---|
| `参考文档/device_pitfalls_guide.md` | **避坑核心**：ISP poll panic、内存布局、USB PID/认证、GPIO/I2C、Python 坑 | 全篇 392 行 |
| 根 `device-capability-Y18-*.md` / `model-maintenance-*.md` / `collect-*.md` | Y18 实测基线、三条消失路径、OTA 判据、证据规范、cron 原文 | 全篇 |
| `pen-logs/applog/*`、`syslog/*` | **原始日志**：`[AppWhitelistCleaner]`、`removed from pms`、`GLIBCXX_3.4.29`、11/15 ramoops panic | grep 摘取（`messages` 的 oom 仅 2 命中：swap 挂载、`oom_adj` 告警） |
| `_temp/verify_device{,2,3,4}.sh` | Y18 体检脚本（CPU/内存/传感器/背光/DRM/fb/端口归属/工具缺口） | 全篇 |
| `参考文档/REVERSE_REPORT.md` | Y02-1 OCR/global 链路、`--index` 陷阱、`killall miniapp`、history.db | 全篇 |
| `参考文档/有道词典笔_WS_DevTools_逆向手册.md` | 9307 CDP 协议、可用/不可用方法、libfalcon/libjsapi 分层 | 全篇 |
| `参考文档/screen_refresh_rate_*.md` | 59.28Hz 计算、Choreographer 30FPS 反汇编、fps_max 花屏、cfg.json 原文 | 全篇 |
| `参考文档/README.md`（LVGL PoC） | DRM master 抢占、guardian 复活、**ABI 锁定法**、erofs 不可改 | 全篇 |
| `参考文档/device_inline_hook_bin_patch_design(1).md` / `aiot_vue_cli_threat_model…md` | bin 头格式、4 个 hook 点、反调试最小集；攻击面与半可逆 70–90% | 全篇 |
| `参考文档/aarch64_vnc_remote_desktop_guide.md` | 帧抓取 socket、触摸仿射标定、RFB 3.8/3.3 | §1–2（源码长，略读） |
| `参考文档/12-system-behavior-suppression.md` / `06-ocr-and-services.md` | 下拉面板/菜单抑制、扫描归属抢占；global/OCR 事件、`$service_proxy`、httpbridge | 全篇 |
| `参考文档/client_mapping.md` | 34 条机型→client + 41 项平台跳表（机型矩阵关键） | 全篇 |
| `参考文档/SKILL.md` | **实为 Android boot.img 偏移提取技能，与词典笔无关**（判为无关） | 全篇 |
| `_技术研究/CloudBrowser更新机制分析.md` | 自动更新状态机/79 错码/锁文件/ELF 分析法 | 全篇 |
| 交叉引用（超范围但补矩阵） | `_ref/refdoc/.../{adb-device-research,system-architecture,interfaces}.md`（Y02-1 全量实测）、`笔上元气骑士/.../设备自启动配置.md`（484 机型 adb/SSH 持久化）、`笔上砖头/_brick_research/contract.md`（分辨率实表）、`DeltaMojin/_load/03-参考文档.md`（家族/client 矩阵）、`_sim/vmsrc/packs/x6pro/DEVLOG.md`（480×960+Weston 实证） | 摘取相关节 |
