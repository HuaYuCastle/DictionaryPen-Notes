# DictionaryPen-Notes

汇总在词典笔上开发的经验。

## 目录约定

按 **`<GitHub 用户名>/<机型或项目>`** 分目录：

```
<用户名>/
  README.md            # 可选，目录索引
  <机型或项目>/
    主文档.md           # 结论 + 证据 + 命令
    速查卡.md           # 可选，一页版
    附录.csv            # 可选，机器可读清单
```

已有内容：

| 目录 | 机型 / 主题 |
|---|---|
| [`ptrfufu/a6p`](ptrfufu/a6p) | 有道 A6P（RV1106G，ARMv7 + uClibc）机型差异与维护指南 |
| [`chezixiang/`](chezixiang) | 有道 Y02（RK3562，aarch64 + glibc 2.36）：设备能力探测方法、内核模块 inline hook、Falcon 小程序实战 |
| [`chezixiang/x3s`](chezixiang/x3s/) | 有道 X3s 国行标准版（RK3566，aarch64 + glibc 2.29）：SKU、硬件与运行时探测、SDK、内核 ABI/崩溃复盘、PM 实测和生产覆盖边界 |
| [`chezixiang/s7p`](chezixiang/s7p/) | 有道 S7P 国行 Plus（SKU `OVERHEAD_Y08_SKU_CHN_PLUS`，固件 4.23.0）：ARMHF/glibc 2.33 真机取证、Thumb-2 PREEMPT 内核边界、静态构建和未完成验收 |
| [`wanfeng74/全平台`](wanfeng74/全平台) | 跨机型（Y18/CV1813、Y02-1/RK3562、CoCo-1826、x6pro）全链路开发经验总结：机型代际差异、构建打包、UI/CSS 边界、屏幕适配、渲染性能、原生扩展与多平台发布、排障总表 |
| [`HuaYuCastle/YDX7P`](HuaYuCastle/YDX7P) | YDX7P Falcon miniapp 应用开发踩坑总汇：布局/CSS、构建部署、网络协议、真机调试，以及小笔AI / Castle 天气 / PenMail 三应用共 66 条现象与修法 |

## 写笔记的口径

1. **只写有证据的结论**。关键结论后面跟一条可复核的命令或文件路径；纯推测明确标「推断」。
2. **区分验证级别**。真机验证 / 仅离线跑通 / 未验证，三者不要混着写。
3. **写坑要写现象**。读者是按现象检索的（「点了没反应」「装不上」「白屏」），标题带上现象命中率高得多。
4. **不要贴私有信息**。网关地址、账号、设备序列号、令牌一律不进仓库，示例用占位符。
5. **换机型/固件要重新核对指纹**。不同机型的 libc、ABI、屏幕方向都可能不同，跨机型照抄命令会得到完全不同的结果。

## 怎么提交

fork 后开分支提 PR：

```bash
git clone https://github.com/<你>/DictionaryPen-Notes.git
cd DictionaryPen-Notes
mkdir -p <你的用户名>/<机型或项目>     # 写文档，并在上表补一行
git checkout -b add-<机型>-notes
git commit -m "docs(<机型>): <一句话说明>"
git push origin add-<机型>-notes
gh pr create --title "docs(<机型>): ..." --body "..."
```

PR 里请说明：机型、固件版本、哪些结论真机验证过、哪些还没。

## 机型对照

| 机型 | SoC | 架构 / libc | 屏幕 | 关键差异 |
|---|---|---|---|---|
| A6P | RV1106G | ARMv7 / **uClibc** | 172×560（逻辑 560×170） | 无蓝牙、无硬解；原生库须放包内 `libs/` 根；不能复用 Debian/Ubuntu 预编译包 |
| Y02 | RK3562 | aarch64 / **glibc 2.36** | 936×280（direction 270） | 有 AES/SHA 硬件指令；`CONFIG_MODVERSIONS` 未开（自编模块门槛低）；`/userdata` 仅 256 MB |
| Y18 | CV1813（CV18xx） | ARMv7 / **glibc 2.33**（GLIBCXX ≤ 3.4.28） | 280×936 面板 → 逻辑 936×280 | **纯 fbdev，无 DRM**（`capture`/`captureFB` 可用）；264 MB + swap 511 MB；adb shell 需 push `/tmp/.ck_*` 解锁且**重启失效**；A/B 切槽会静默清空应用目录 |
| X3s 国行标准版 | RK3566 | aarch64 / **glibc 2.29** | 480×800 面板，逻辑 800×254（direction 270） | SKU `OVERHEAD_X3S_SKU_CHN_STD`，固件 3.4.5，QuickJS 2020-07-05，设备另有 32 位兼容库 |
| S7P 国行 Plus | 设备树标识 `Cv1826` / `cv181x` | ARMv7 hard-float / **glibc 2.33** | 本轮未测 | SKU `OVERHEAD_Y08_SKU_CHN_PLUS`，固件 4.23.0；内核 5.10.4、Thumb-2 + PREEMPT；只读取证和离线构建，不代表候选已真机运行 |
| YDX7P | `<待补：真机读取结果>` | `<待补：架构/libc>` | 936×280 逻辑横屏（viewPort 270°） | Falcon miniapp；系统分区 EROFS 只读；Node 16/18/20 构建；禁 `vh/vw/rgba`，动效限 `transform/opacity`；同版本 amr 必须先 uninstall 再 install |
