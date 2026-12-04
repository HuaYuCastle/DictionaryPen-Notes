# X3s 证据索引、指纹与交接

整理于 2026-12-04。范围为 `OVERHEAD_X3S_SKU_CHN_STD`、固件 3.4.5。本文是脱敏后的经验与结果摘要，不含原厂镜像、原厂库、KO、诊断安装包、截图、用户配置或聊天数据。

## 证据如何读

| 标记 | 含义 |
|---|---|
| 真机实测 | 在指定 SKU 和固件上执行，必须注明是独立探针、合成身份还是原厂应用 |
| 静态/离线核对 | ELF、DWARF、原厂镜像、主机测试、交叉编译或 chroot；不等于实机运行 |
| 候选未运行 | 代码或二进制已准备，没有该版本运行结果 |
| 待验证 | 没有足够证据，不能补写为成功 |

下表的文件名来自作者 SDK/PM 工程的本地证据目录，不是本笔记仓库内可下载附件。原始文件保留于作者 PC，公开的结论不能被视为已提供完整可复现实验包。重新测试应记录本轮输入、原始输出、退出状态、构建/配置/产物哈希和清理结果，而不是复制旧日志中的“通过”。

## 历次结果索引

| 阶段 | 本地证据文件名 | 可支持的结论 |
|---|---|---|
| SDK 身份与 ABI | `device-sku.txt`、`device-probe.txt`、`device-linker.txt`、`device-pcba.txt` | SKU、AArch64、glibc、板型、显示/输入与库目录 |
| SDK 九入口 | `runtime/device-smoke.txt` | 独立原厂 QuickJS 冒烟；部分端口由测试提供器提供 |
| Falcon 诊断 | `falcon/device-falcon.txt`、`device-falcon-proof.txt`、`foreground-result/` | 隔离页面启动和渲染、后台 ret=0 但业务无完成证据、回滚核对 |
| PM 只读探测 | `device-probe-20261201T150521Z.txt`、`details.txt`、`package-shape.txt` | 固件、节点、包路径与当时索引形状 |
| 内核与旧镜像比较 | `stock-abi/kernel-images.txt`、`boot-metadata.txt`、`device-abi.txt` | 活动镜像与 3.4.2 不同、原厂模块基准、签名与 panic 设置 |
| 初始 ABI 失败 | `stock-vs-upstream.txt`、`stock-vs-rockchip-*.txt` | 上游与 BSP 布局差异、参考配置迭代过程 |
| 授权崩溃 | pstore 副本、`stock-vs-guard-workqueue.json` | workqueue 的 CPU 枚举失配，不仅是网络故障 |
| hook 准备与卸载 | `owned-hook-device-test.txt`、主机 hook fixture | 自有函数、原调用、睡眠 handler 退出等待和卸载 |
| 逐模块 | `pm-active-{file,dev,exec,net}/device-test.txt` | 合成身份下各数据面的受控操作结果 |
| 全量组合 | `all-module-final-test.txt`、`pm-active-all/device-test.txt` | 七开关组合、受控操作与审计；不是全部能力已生效 |
| 配对守卫 | `full-pair-native-test.txt` | 保护、授权、重放拒绝、过期重新持有、卸载和管理员回滚 |
| 2026-12-04 新构建 | `final-build.log`、`final-daemon-build.log`、`abi.txt`、`workqueue-abi.txt`、`exports.txt`、`dwarf.txt` | 新产物构建及离线 ABI 核对，仍有参考符号表/时间告警 |
| 策略与守护进程 | `offline-regression-green.log`、`control-idle-red-evidence.log` | chroot 恢复、失败回退、单实例、空闲控制连接期间查询；保留先失败后通过证据 |
| 自动身份候选 | `runtime-candidate-build.log`、`runtime-symbols.txt` | AArch64 编译与符号，依赖 GLIBC 2.17、GLIBCXX 3.4.21 等；没有运行证明 |
| 最后连接复测 | `ssh-recheck.log` | SSH 认证前连接关闭，退出 255；不能确定当前设备状态 |

### SDK 与内核测试不是同一次业务验收

2026-12-01 的 SDK 冒烟中，core/storage/http/camera/media 的一些结果来自受控提供器；power 读了实际电量，helloworld 在独立 QuickJS 加载了原生模块。Falcon 前台渲染通过，不表示 KV 持久化、HTTP、相机、扫描或 PM 服务完整通过。

SDK 当轮另记录类型检查通过、PM 定向 13 项通过；Windows 全量测试 105 项通过、1 项跳过、1 项因 POSIX shebang 直接执行失败。同一 CLI 入口在 Git Bash 可执行，但不能将 Windows 那一项记为通过。空白 benchmark 观测到 `[12, 12] ms` 且写盘计数为零，不代表应用性能压测。

2026-12-03 的内核测试采用合成进程/线程身份与 tmpfs，未操作用户文件、录制音视频或向外部发送测试消息。危害性系统调用使用信号查询或无效参数。

2026-12-04 的守护进程测试是主机 Linux chroot，没有把真实设备 `/proc` 暴露给测试。自动身份适配库未运行。最后 SSH 失败后，没有新一轮设备部署、原厂宿主注入或持久化启动修改。

## 原厂构建的文件指纹

这些摘要用于识别研究对象，不表示其他 SKU 使用相同文件，也不构成原厂文件下载或再分发。

| 文件/对象 | SHA256 |
|---|---|
| `/usr/bin/miniapp` | `6f9e36a663d678d7035131bce0e423929d3beaa4861ca07c23b643ad3a477820` |
| `/usr/bin/miniapp_cli` | `2276732edbdcaee7a2604a067a0ec8e6c18fd7350869987e067600fc6d606b0e` |
| `/usr/lib/libquickjs.so` | `4db92e16dfc07c24a217b8b193d5ac82e015dfa5eb46154733797cd22327b42b` |
| `/usr/lib/libJQuickBase.so` | `b742030a1a8985d6785b1bfdd495dcf7f6baea423c3ced17d44842db5c04a081` |
| `/usr/lib/libjsapi_proxy.so` | `5dd97d09d648bdbfd2411c7b3b649feaae67edebc9822803993d35060b48acad` |
| `/usr/lib/libfalcon.so` | `78641507d870f159af817ef4f298399f4fc9fbd84d4d1673593341a9586a572a` |
| 原厂 `hci_uart.ko` 样本 | `87bac9e9b2aaafe8092dfe469550e5d44ff06692205f0d837c68407210dcf426` |
| 3.4.5 活动内核 Image，11726856 字节 | `4f4b9fb0b1463bdd6f3d15758bcaa86b4d0a0920b42507e55fabe8662eeb041e` |
| 3.4.2 公开内核 Image，同样字节数 | `b35233bcab3c61bc73138c72bb82fab4a7a93665d6e526369359e0f625dfb8bc` |

## 历史实测产物与新候选分开

以下是本次本地构建的识别信息，不是通用发布包。编译器、构建目录和调试信息都可能改变文件哈希。

| 阶段 | 文件 | SHA256 | 验证级别 |
|---|---|---|---|
| 2026-12-03 | fs-audit.ko | `e9f89edb8b4e3301dd28bfce1af9d96d1a983e00cb3cdad0cd7bde9660f01da0` | 全量合成操作、审计与配对装卸实机通过 |
| 2026-12-03 | mod-guard.ko | `44f85f2a9f176e414dd1b8ff704e196ad3aa77a47c0c719cede83dd1b03da741` | 配对授权、重放、过期与回滚实机通过 |
| 2026-12-04 | fs-audit.ko | `99b278ba9219885d774de95b548605724d3bc06221cffc25711f3e9c2e086ea6` | 离线 ABI 核对，新版本未实机测试 |
| 2026-12-04 | mod-guard.ko | `b3f81350e8bc553551cb1ea23c0363454e729856be49c139db3fa14b2b9465d3` | 离线 ABI 核对，新版本未实机测试 |
| 2026-12-04 | pm-guard | `b9b7729cd2e87cac222bb0e2483e1939edd6ddd606e584560d4cf237b2eb97ec` | AArch64 编译；对应源码主机/chroot 通过，非该二进制实机验收 |
| 2026-12-04 | libpm-runtime-scope.so | `16ec9be58869cbec895f65e18d7b4a7231a2ef3f405620557e42a4914c09519b` | 编译候选，未运行 |

## 发布与交接规则

- 笔记按实际 SKU 组织，其他 X3s 的探测另建记录，不覆盖本页指纹。
- 社区信息冲突时按 Cloudpan、miniapp 示例、上级 SDK 的顺序查证；最终设备行为仍须实测。
- 仓库只收人工整理的经验与证据摘要，不收固件、第三方库、构建物、快照、生成索引或可生成归档。
- 私钥、反代地址/端口、主机密钥、设备序列号、账号、令牌、用户 appid 列表、业务数据和个人 PC 路径不公开。
- PM 的 KO 开发与研究说明放在相应笔记，不进入 SDK 的开发指南。
- 文档发布不修改设备，也不为尚未验证的原厂运行器生成自启部署方案。下一步以[生产清单](production-readiness.md)的未完成项为准。
