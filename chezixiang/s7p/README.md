# S7P 国行 Plus：真机 ABI、构建与权限适配经验

实测日期 **2026-12-04**，整理日期 **2026-12-05**。本文只针对 `OVERHEAD_Y08_SKU_CHN_PLUS`、固件记录 `4.23.0` 的这一轮样本。S7P、S7 Pro、CVI 等名称不能代替 SKU、固件、内核和进程 ABI；换设备或固件必须重新取证。

**本轮完成了只读真机盘点、原厂 ELF/模块静态核对、PenPM 候选的 ARMHF 静态构建和主机回归。候选没有上传或在真机运行，内核强制权限也没有适配完成。** 本文不是 PenPM 的版本发布或安装说明，不提供可直接装载的模块。

## 验证级别先说清楚

| 级别 | 本轮结果 | 不能由此推出 |
|---|---|---|
| 真机只读实测 | SKU、固件记录、设备树、内核、libc、路径、挂载、运行进程和服务管理 | 不能推出业务接口已成功执行 |
| 原厂样本静态核对 | miniapp、QuickJS/JQuick 等库及两个原厂模块的 ELF/ABI 元数据 | 不能推出 SDK 私有结构布局、注入或新模块兼容 |
| PC/WSL 构建与回归 | 真实 ARMHF GCC 静态构建；策略、协议、构建门禁等离线测试 | 不能推出候选在真机可运行或权限已强制执行 |
| 真机候选运行 | **未完成**：后续连接在 SSH banner 前超时，尚未认证、上传或执行候选 | 不能写成“安装成功”“真机通过” |
| 内核及原厂运行时接入 | **未完成**，未装卸自编模块、未注入运行时、未重启原厂 miniapp | 不能写成完整权限保护或生产可用 |

## 这次样本的设备指纹

| 项目 | 观察值 | 复核来源 |
|---|---|---|
| SKU | `OVERHEAD_Y08_SKU_CHN_PLUS` | `yd_misc_info_tool -r YD_LINUX_SKU_ID -t string` |
| 固件记录 | `4.23.0` | `/userdata/cfg/OtherVersion` 的版本字段 |
| 设备树 model | `Cvitek Cv1826 for Youdao Y08 V0 version` | `/proc/device-tree/model` |
| 设备树 compatible | `cvitek,cv181x` | `/proc/device-tree/compatible` |
| 内核 | `5.10.4-tag--g50ee58fab3b9`，`armv7l`，PREEMPT | `uname -srmv`、`/proc/version` |
| 内核构建工具 | Arm GNU 10.3-2021.07，GCC 10.3.1 | `/proc/version` 的编译器字段 |
| miniapp 原生 ABI | ELF32、小端 ARM、EABI5 hard-float，flags `0x05000400` | 原厂 `/usr/bin/miniapp` 的 ELF header/ARM attributes |
| 动态加载器 | `/lib/ld-linux-armhf.so.3` | miniapp 的 program headers |
| libc | glibc `2.33` | `/lib/libc.so.6` 的版本输出 |
| 框架管理 | procd，带 respawn | `/etc/init.d/miniapp` |
| 根文件系统 | erofs，只读 | `/proc/mounts` |
| 可写临时存储 | `/tmp`、`/dev/shm`、`/run` 为 tmpfs | `/proc/mounts` |
| 小程序进程权限 | 观察到 miniapp 的 UID/GID 均为 0 | 对应 `/proc/<pid>/status` |

设备树中的 `Cv1826` 和 `cv181x` 都保留原始标识，不据此自行统一其他笔记中的芯片命名。本文没有测量屏幕分辨率、触摸映射或外设业务功能。

### 设备端只读复核

在自己已授权的设备会话中执行；这里不提供任何设备入口或认证信息：

```sh
export LC_ALL=C
uname -srmv
yd_misc_info_tool -r YD_LINUX_SKU_ID -t string
tr '\000' '\n' < /proc/device-tree/model
tr '\000' '\n' < /proc/device-tree/compatible
grep -Eo '[0-9]+\.[0-9]+\.[0-9]+' /userdata/cfg/OtherVersion
/lib/libc.so.6
od -An -v -tx1 -N40 /usr/bin/miniapp
```

本机没有可用的 `readelf`，不能把“工具缺失”写成 ABI 通过。ELF 前 40 字节可作初筛：class 为 `01`，machine 字段为 `28 00`；offset 36–39 为 `00 04 00 05`，按小端解释是 `0x05000400`。它不能代替解释器、依赖、符号版本和 ARM attributes 的完整检查。

将所需的**静态**原厂样本只读复制到 PC 后，在样本目录之外运行静态检查工具：

```sh
# ELF 指向自己的样本路径；不要执行样本。
readelf -h -A -l -d -V "$ELF"
```

关键字包括 `ELF32`、`ARM`、`hard-float ABI`、`Tag_ABI_VFP_args`、`INTERP`、`NEEDED` 及 GLIBC/GLIBCXX/CXXABI 版本。不能仅凭系统中有某个加载器或 `uname` 的单个字符串选择用户态工具链。

## 症状：套用其他 S7 Pro/CVI 记录，选错架构或 libc

跨平台汇总中已经记录过 S7 Pro/CVI 的不同硬件、glibc 和模拟器口径，见[原生与移植源笔记](../../wanfeng74/全平台/源笔记/D-原生与移植.md)。本次独立证据是：**ARM32 内核、ARMHF miniapp、glibc 2.33**。不要把它外推成所有 S7 Pro 都如此，也不要用它覆盖其他日期和固件的历史记录。

必须分开核对两层：

1. **内核 ABI**：架构、ARM/Thumb 状态、抢占模式、配置和真实入口。
2. **进程 ABI**：miniapp 的 ELF 位宽、machine、浮点 ABI、解释器、C/C++ 符号版本。

模拟器能执行 AArch64，不能证明这台 ARM32 内核设备可以直接使用 AArch64 产物；其他设备的 32 位兼容库也不能证明其 miniapp 是 ARM32。

## 症状：包能找到，缓存或 manifest 路径却沿用旧机型

本轮实际观察到：

| 用途 | 本机路径/状态 |
|---|---|
| 主包目录/索引 | `/userdata/miniapp/data/mini_app/pkg/`，其中有 `packages.json` |
| 其他已存在包根 | `/userdisk/miniapp/data/mini_app/pkg/`、`/userdisk/secondary/miniapp/data/mini_app/pkg/` |
| 缓存 | `/userdata/miniapp/data/mini_app/cache` |
| 旧 Y02 缓存候选 | `/userdata/miniapp/data/cache`，本轮未观察到 |

多个目录存在不代表它们是别名、都被扫描或有相同用途。逐个检查 `ls -ld`、`readlink -f` 和索引是否存在，再决定适配路径。后续对包根别名和 manifest 布局的补充盘点因连接超时没有完成，不能补写成已确认。

本轮 procd 服务记录了 `/usr/bin/miniapp` 及 respawn。不要把手工 kill 当成稳定停止，也不要为了运行诊断而抢占或改名原厂 miniapp socket。本轮没有执行任何原厂服务停止/重启操作。

## 症状：ARMHF 编译通过，却误报已经在真机可用

本轮用完整的 Bootlin ARMHF GCC 7.3.0 driver 静态构建了用户态候选，输出为 ELF32 ARM EABI5 hard-float 的静态 EXEC，无 INTERP/DYNAMIC；真实目标运行仍未验收。

经验是让匹配的 driver 自行选择 CRT、sysroot、libgcc 和 libc，而不是只替换 `--target` 后继续手工链接 AArch64 `.o/.a`。静态候选不依赖设备动态 libc，**不意味着原生 `.so` 可以忽略设备的 glibc/C++ ABI**。

只编用户态时，依赖检查不应强制要求另一架构的内核工具链。使用独立输出目录，错误架构/动态链接等校验失败时不发布产物，不覆盖上一份可用文件。

一个通用的构建检查模式如下；`smoke.c` 是读者自己的最小程序，**此命令不是本轮真机运行证据**：

```sh
: "${ARMHF_CC:?设置完整 ARMHF GCC driver 路径}"
: "${OUT:?设置本仓库已被 Git 忽略的独立输出目录}"
git check-ignore --quiet -- "$OUT" || exit 1
mkdir -p "$OUT/tmp"
TMPDIR="$OUT/tmp" "$ARMHF_CC" -O2 -D_FILE_OFFSET_BITS=64 -static \
    smoke.c -o "$OUT/smoke"
file "$OUT/smoke"
readelf -h -A -l -d "$OUT/smoke"
```

- 32 位构建关注 `_FILE_OFFSET_BITS=64`，避免大文件/大 inode 下的 `stat` 等溢出问题；不能因为测试目录很小就认为所有文件系统都没问题。
- 不盲目给旧 glibc 工具链加 `_TIME_BITS=64`；先核对头文件和运行库支持。
- `-o` 指向 ignored 目录还不够，GCC 的默认中间文件可能进系统 `/tmp`。显式设置目标专用 `TMPDIR`，各型号的 clean 也只清理自身产物。
- 64 位能力掩码保持 `uint64_t`/明确宽度和十六进制编码，不能在 ARM32 上换成 `unsigned long`，或在 JS 中整体转成 `Number`。本轮在主机回归中检查了高位、deny/ask 优先级和保存策略恢复，不将其提升为真机权限结果。

### 工具链下载和 Windows/WSL 文件系统坑

本轮使用的 `armv7-eabihf--glibc--stable-2018.11-1.tar.bz2`：

```text
size=70365206
sha256=c8d4d3ca70442652e0e72f57ae6e878375640508f1e08de3152f63414c43b2e4
```

[Cloudpan 工具链发布](https://github.com/penosext/Cloudpan/releases/tag/toolchains)与 [Bootlin 官方校验文件](https://toolchains.bootlin.com/downloads/releases/toolchains/armv7-eabihf/tarballs/armv7-eabihf--glibc--stable-2018.11-1.sha256)的摘要一致。整包下载遇到超时后按字节范围补齐，**最终整包大小和 SHA256 均通过后才使用**；有 `206` 响应或分段长度正确仍不能代替最终校验。

建议在大小写敏感的 Linux 文件系统解包。Windows 挂载可能同时不支持 symlink、又将 `ipt_TTL.h`/`ipt_ttl.h` 等名字合并。本轮工具链中有 16 个这类 netfilter 头文件成员；因此完整 SDK 的逐文件检查失败，不能把该缓存当成大小写保真的通用 SDK。本轮程序未使用这组头文件，真实构建通过也不构成其他项目可用的保证。

资源包视为不可信输入：每份下载/解包进入新目录，自写脚本与资源分离，检查越界路径、内部链接和特殊节点；Python 处理样本使用 `-I`。不能因为文件系统不支持链接就取消链接安全检查。

从 Git Bash 调用 Windows 程序或 WSL 时，`/usr/bin/...`、`/mnt/...` 可能被改写为 Windows Git 安装目录下的路径。本轮取样曾因此出现 `No such file`，不是设备丢文件。对需原样传递的调用，在**单次命令**前设置 `MSYS_NO_PATHCONV=1`，再检查实际参数；不全局修改用户环境。

## 症状：内核版本号接近，就想加载旧模块试一下

本机两个原厂模块的 `.modinfo` 给出（省略末尾空格）：

```text
5.10.4-tag--g50ee58fab3b9 preempt mod_unload ARMv7 thumb2 p2v8
```

同时，ELF 为 ARM32，init/cleanup 符号值最低位为 1，`__this_module` 为 384 字节、64 字节对齐。这些是**本轮原厂样本元数据**，不是任意模块的兼容证明。可在 PC 静态复核：

```sh
readelf -h -A -sW "$STOCK_MODULE"
readelf -p .modinfo -SW "$STOCK_MODULE"
```

结论是现有 ARM64 后端不能直接沿用，非抢占前提的实现也不能套给这台 PREEMPT 内核。还要处理 Thumb-2 指令状态/重定位、实际 syscall/VFS 原型、并发修改、在途调用排空和失败恢复，不能仅将跳转指令换个常量。

本轮没有取得匹配的内核配置或构建目录；这表示**材料未取得**，不是断言设备没有相关能力。实测 `panic_on_oops=1`、`panic=1`，不应以装载试错补 ABI 证据。先取得同一厂商构建的源码/补丁、配置、生成头和符号/布局材料；启用 MODVERSIONS 时还需同构建 `Module.symvers`。

模块可裁剪为 core-only 也不能跳过架构和 ABI 检查。本轮对该 S7P 候选的全部内核构建入口保持拒绝，没有装卸自编模块，没有改自启。内核相关经验只记录在本笔记仓库，不向应用 SDK 添加 KO 开发指南。

## 权限适配：状态保存不等于已强制执行

用户态阶段采用保留现有行为的迁移方式，已有显式策略优先。无内核后端时可以验证策略持久化、失败回退及控制协议，但不能宣称应用已被约束。

本轮候选明确报告 `kernel_backend=unsupported`、`enforcing=false`，不读写未验证的内核接口、不登记运行时身份，也不信任请求参数 appid。原厂运行时的私有结构和异步归属未核对，不能把另一个型号的 preload 候选直接注入。

主机上的回归覆盖三目标策略/HTTP、8 个 S7P profile 模式、7 项探测及构建门禁。最终构建门禁 20 项中 19 项通过，1 项因挂载不能创建 symlink 而跳过；错误认证是预期负例，既有编译警告也单独记录。**主机协议通过、模拟 hook 通过和 ELF 正确都不是内核强制权限的证据。**

## 这次没有做的事与后续验收

本轮后续 SSH 连接在 banner 前超时，尚未进入认证。端口能连不代表后端 SSH 服务可用，也不能据此判定密码错误或候选程序不兼容。随后选择先交付源码/本地产物，没有上传候选、创建设备测试目录、运行 daemon、重启设备/miniapp、安装/卸载应用或写 storage。

后续应先恢复连接、确认主机身份及设备状态，在 PC 记录拟改内容的备份/缺省状态，再进行串行、可恢复的临时验收。先检查实际 tmpfs、端口和已有 PM，测试只用新建隔离目录与测试策略/密钥，清理限本次进程身份和目录。运行中的日志/storage 先做一致性快照，不直接复制半写文件；不把开发工作树备份称为设备快照。

屏幕/触控、Falcon 内原生库加载、真实存储/网络/外设、原厂调用归属、内核装卸和生产覆盖均未在本轮完成。布局使用 `vw`/`vh`、图片图标代替 emoji 等属于通用开发约束，不是本次测得的 S7P 渲染能力结论。

## 参考与公开范围

- [Cloudpan](https://github.com/penosext/Cloudpan)：资源与工具链；与样例冲突时优先核对这里的对应资源。
- [样例 miniapp](https://github.com/penosext/miniapp)：构建和接口实现参考，不能代替本机库/ABI。
- [跨平台原生与移植笔记](../../wanfeng74/全平台/源笔记/D-原生与移植.md)：保留历史歧义，不覆盖其他型号记录。

本轮资料优先级为 Cloudpan > 样例 miniapp > 上级 SDK，但任何其他型号的资料都不能冒充本机实测。原始日志、厂商 ELF/模块和构建产物留在本地；本文只公开脱敏结论和复核方法，不包含连接入口、认证信息、设备序列号或私有主机指纹。
