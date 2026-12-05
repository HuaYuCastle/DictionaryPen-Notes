# chezixiang — 有道词典笔 Y02（RK3562）笔记

设备：**Y02**（`rockchip,rk3562-y02-v10`）/ Cortex-A53 aarch64 / glibc 2.36（Buildroot）/ 内核 5.10.160 / Falcon 4.9.9 / 936×280。
设备相关结论注明真机、离线或上游文档依据。换机型或固件请重新核对指纹。

## 其他机型（独立实测记录）

| 文档 | 适用范围 |
|---|---|
| [`x3s/README.md`](x3s/README.md) | X3s 国行标准版：独立设备探测、SDK 与内核/权限复盘 |
| [`s7p/README.md`](s7p/README.md) | S7P 国行 Plus，SKU `OVERHEAD_Y08_SKU_CHN_PLUS` / 固件 4.23.0：ARMHF ABI、构建经验与未完成验收边界 |

以上入口各自限定 SKU、固件和验证级别；不能套用本页下面的 Y02 结论。

## 文档

| 文档 | 分层 | 讲什么 |
|---|---|---|
| [`device-capability-probing.md`](device-capability-probing.md) | 方法 | 拿到一台陌生词典笔，如何系统摸清「能不能做某件事」。四层探测（身份 / 约束 / 能力 / 源码交叉验证）、常见误判、方案选择决策树 |
| [`rk3562-kernel/kernel-module-inline-hook.md`](rk3562-kernel/kernel-module-inline-hook.md) | 内核 | 在无 SDK、无编译工具的设备上跑自编 `.ko`：从 ABI 取证到 `aarch64_insn_patch_text` inline hook，含 9 个坑与 panic 取证方法 |
| [`rk3562-kernel/modular-build.md`](rk3562-kernel/modular-build.md) | 内核 | 把单文件内核模块拆成每个 hook 独立开关：5 模块划分、头文件兜底、Makefile 写法、7 个踩坑，实测省 43% 体积 |
| [`rk3562-permission/permission-interception-architecture.md`](rk3562-permission/permission-interception-architecture.md) | 权限 | 在「全 root + 单进程」设备上做强制管控：三层架构、app 身份追踪、文件/执行/网络三个面的拦截设计、已知限制清单 |
| [`rk3562-permission/permission-model-delegation.md`](rk3562-permission/permission-model-delegation.md) | 权限 | 云控 + 用户配置的委托模型：三级权限（locked/delegated/user_choice）、合并算法、签名链、防回滚、开机同步 |
| [`rk3562-app/falcon-app-development.md`](rk3562-app/falcon-app-development.md) | 应用 | Falcon 小程序实战：KV 静默软重启、`fs.readFile` 的 `\0` 截断、构建白屏、`scroller` 模板限制、真机抓帧调试、AI 协作纪律 |
| [`rk3562-app/miniapp-socket-hijack-incident.md`](rk3562-app/miniapp-socket-hijack-incident.md) | 应用 | **事故复盘**：`/var/run/miniapp-dbg.socket` 被抢占 → 桌面/设置/下拉菜单全部打不开。含反汇编取证（框架 `stat → remove → bind`，路径硬编码）、恢复步骤、为什么"占住这条路径"从根上不可行 |
| [`rk3562-app/firmware-js-reference.md`](rk3562-app/firmware-js-reference.md) | 应用 | 原厂 JavaScript 接口、后台服务、原生模块、组件样式及已知限制 |
| [`rk3562-app/quick-reference.md`](rk3562-app/quick-reference.md) | 速查 | 上一份的一页版：命令 + 症状对照表 |

## 四个层的分工

```
方法论   这台机器到底能做什么？   → device-capability-probing.md（动手前先做）
内核层   能改系统行为吗？        → rk3562-kernel/（模块、hook、自保护、模块化）
权限层   怎么管住小程序？        → rk3562-permission/（架构、委托模型）
应用层   小程序怎么写才不炸？     → rk3562-app/（存储红线、模板坑、调试）
```

**建议阅读顺序**：先看方法论确定方案可行，再按需要进内核 / 权限 / 应用层。

## 一句话总结这台机器的脾气

- **能做的事比预期多**：`CONFIG_MODVERSIONS` 没开，自编内核模块只要 vermagic 对上就能加载。
- **不能做的事比预期少**：kprobe / ftrace / LSM / fanotify / sys_call_table / OverlayFS **全部不可用**，用户态想拦截只剩 LD_PRELOAD（单进程）。
- **应用层最大的陷阱是静默失败**：KV 写爆会让引擎软重启且不报错；`fs.readFile` 遇 `\0` 会静默截断；`capture` 用旧路径会返回旧帧。这三个都属于「看起来正常，其实全错」。
- **权限层最大的陷阱是「以为有强制力」**：用户态进程可以被 kill，JS 层网关能被 native `.so` 绕过。真正的强制力只能在核态，且必须承认 root 防不住。
