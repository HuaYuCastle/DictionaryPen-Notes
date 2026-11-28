# chezixiang — 有道词典笔 Y02（RK3562）笔记

设备：**Y02**（`rockchip,rk3562-y02-v10`）/ Cortex-A53 aarch64 / glibc 2.36（Buildroot）/ 内核 5.10.160 / Falcon 4.9.9 / 936×280。
所有结论均在该机型真机上验证，换机型或固件请重新核对指纹。

## 文档

| 文档 | 分层 | 讲什么 |
|---|---|---|
| [`device-capability-probing.md`](device-capability-probing.md) | 方法 | 拿到一台陌生词典笔，如何系统摸清「能不能做某件事」。四层探测（身份 / 约束 / 能力 / 源码交叉验证）、常见误判、方案选择决策树 |
| [`rk3562-kernel/kernel-module-inline-hook.md`](rk3562-kernel/kernel-module-inline-hook.md) | 内核 | 在无 SDK、无编译工具的设备上跑自编 `.ko`：从 ABI 取证到 `aarch64_insn_patch_text` inline hook，含 9 个坑与 panic 取证方法 |
| [`rk3562-app/falcon-app-development.md`](rk3562-app/falcon-app-development.md) | 应用 | Falcon 小程序实战：KV 静默软重启、`fs.readFile` 的 `\0` 截断、构建白屏、`scroller` 模板限制、真机抓帧调试、AI 协作纪律 |
| [`rk3562-app/quick-reference.md`](rk3562-app/quick-reference.md) | 速查 | 上一份的一页版：命令 + 症状对照表 |

## 三层的分工

```
内核层   能改系统行为吗？        → rk3562-kernel/（模块、hook、自保护）
应用层   小程序怎么写才不炸？     → rk3562-app/（存储红线、模板坑、调试）
方法论   这台机器到底能做什么？   → device-capability-probing.md（动手前先做）
```

**建议阅读顺序**：先看方法论确定方案可行，再按需要进内核或应用层。

## 一句话总结这台机器的脾气

- **能做的事比预期多**：`CONFIG_MODVERSIONS` 没开，自编内核模块只要 vermagic 对上就能加载。
- **不能做的事比预期少**：kprobe / ftrace / LSM / fanotify / sys_call_table / OverlayFS **全部不可用**，用户态想拦截只剩 LD_PRELOAD（单进程）。
- **应用层最大的陷阱是静默失败**：KV 写爆会让引擎软重启且不报错；`fs.readFile` 遇 `\0` 会静默截断；`capture` 用旧路径会返回旧帧。这三个都属于「看起来正常，其实全错」。
