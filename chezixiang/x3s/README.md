# 有道 X3s 国行标准版开发与 PM 适配笔记

实测日期 2026-12-01。本文针对 `OVERHEAD_X3S_SKU_CHN_STD` 和固件 `3.4.5`。X3s 有多个 SKU，准备复用库文件或编译目标时，先核对手头设备的 SKU、固件和小程序进程 ABI。

2026-12-04 补充。下面的 SDK 结果保留原测试日期，后续内核实测和生产候选分别记录，不以新编译产物替换历史实测证据。

## 阅读索引与验证边界

| 文档 | 内容 |
|---|---|
| 本文 | SDK、BigInt 兼容、Falcon 冒烟与隔离诊断 |
| [设备探测结果](probe-results.md) | SKU、系统、显示与输入、外设、路径、运行器、只读复核命令 |
| [内核与 PM 复盘](kernel-pm.md) | ABI 对齐、workqueue 崩溃、hook 竞态、ADRP、实际系统调用入口与装卸结果 |
| [生产迁移与覆盖清单](production-readiness.md) | 保留现有行为、策略恢复、26 项能力边界、身份候选和未完成项 |
| [证据索引与指纹](evidence.md) | 脱敏结果摘要、原厂指纹、历史实测与新候选的区分 |

状态使用「真机实测」「静态/离线核对」「候选未运行」「待验证」。设备节点存在不代表业务功能可用，控制面通过不代表全应用覆盖。所有结论都限定上述 SKU 和固件。

## 设备指纹

| 项目 | 实测 | 复核来源 |
| --- | --- | --- |
| SKU | `OVERHEAD_X3S_SKU_CHN_STD` | `yd_misc_info_tool -r YD_LINUX_SKU_ID -t string` |
| PCBA | `Cherry-3566_V0` | 此固件的 `/usr/bin/get_pcba_version` 使用设备树分支 |
| SoC 和板型 | Rockchip RK3566，CHERRY LP4 HUSB311 | `/proc/device-tree/model` 与 `compatible` |
| 固件 | `3.4.5` | `/Version` 的 `Version` 字段 |
| 系统 | Linux `4.19.161`，Buildroot `2018.02-rc3` | `uname -srm`、`/etc/os-release` |
| 小程序原生 ABI | AArch64、ELF64 LSB、glibc `2.29` | `file /usr/bin/miniapp /usr/bin/miniapp_cli` 和 `/lib/libc.so.6` |
| 动态加载器 | `/lib/ld-linux-aarch64.so.1` | `file /usr/bin/miniapp` |
| QuickJS | `2020-07-05` | `libquickjs.so` 的版本字符串及实机运行 |
| 显示 | DRM 模式 `480×800`，Falcon 逻辑尺寸 `800×254`、旋转 `270` | `/sys/class/drm/card0-DSI-1/modes` 和 `/etc/miniapp/resources/cfg.json` 的 `screen` |

设备同时带有 32 位兼容库。小程序原生模块需匹配 **AArch64 的 `/usr/bin/miniapp`**。布局按逻辑视窗使用 `vw` 和 `vh`。物理面板模式与逻辑尺寸分别记录，触控坐标另行标定。

```sh
yd_misc_info_tool -r YD_LINUX_SKU_ID -t string
grep '^Version:' /Version
tr '\000' '\n' </proc/device-tree/compatible
file /usr/bin/miniapp /usr/bin/miniapp_cli /usr/lib/libquickjs.so
/lib/libc.so.6 | head -n 1
strings /usr/lib/libquickjs.so | grep -m 1 'QuickJS memory usage'
```

## 原生库加载失败时先看进程 ABI

- 用 QuickJS `2020-07-05` 的头文件编译。实测用 `aarch64-linux-gnu-g++` 构建 AArch64 模块，CLI 生成的库与编译输出哈希一致。SDK 工作分支中将目标命名为 `x3s-chn-std`，配置的 Zig ABI 参数为 `aarch64-linux-gnu.2.29`。本次用于真机验证的模块由 GNU 交叉编译器构建。
- 用 `readelf -h -d -V <native-library.so>` 核对位宽、架构、依赖和符号版本。在设备上独立启动 QuickJS 验证器时，默认环境缺少 `libyddal_base_log.so` 的搜索路径。比对正常运行的 `miniapp` 使用的库目录后，补齐 `/oem/YoudaoDictPen/output/libs`，验证器即可启动。将该目录只应用于独立验证进程，保留系统运行环境。
- 通过设备自带的 `libquickjs.so` 加载了 AArch64 `helloworld` 模块，模块成功返回目标名。Falcon 应用包装载同一模块的结果待验证。

## QuickJS 报 `SyntaxError: invalid number literal`

该固件的 QuickJS 在载入带有 `1n`、`0n` 字面量的 PM 模块时直接失败。即使应用从未调用权限查询，导入模块也会失败。把权限位图保留为 1–16 位小写十六进制字符串，按位号定位对应字符，再对这一位十六进制数做掩码检查。这个做法保留了高位能力和 `deny > ask > allow` 的优先级，也避开了将整个 64 位掩码转成 `Number` 时的精度损失。

```js
// mask 已校验为 1–16 位小写十六进制字符串，bit 在 0–63 之间。
function maskHasBit(mask, bit) {
  const index = mask.length - 1 - (bit >>> 2);
  return index >= 0 && (Number.parseInt(mask[index], 16) & (1 << (bit & 3))) !== 0;
}
```

同一设备复跑后，SDK 的 PM 模块可载入，高位掩码和无服务回退通过。2026-12-01 的这轮 SDK 测试中，设备的 PM 回环服务未监听。后续受控 PM 测试见[生产清单](production-readiness.md)，尚未完成原厂全部应用端到端验收。

## `ret=0` 后还要验证业务结果

| 验证方式 | 结果 |
| --- | --- |
| 独立 QuickJS 进程 | 九个 SDK 入口通过冒烟测试。包括 core 的视窗和生命周期、受控 KV 上的 storage 和 SHA-256、受控 HTTP 响应、受控相机和扫描端口、benchmark 的空白采样、PM 的高位掩码及回退，以及原生 `helloworld`。 |
| 实际硬件读取 | 从 `/sys/class/power_supply/battery/capacity` 读到了合法的电量百分比。枚举到了 RKISP 摄像节点和 RK817 ALSA 播采节点，实际拍摄、扫描、播放和录音待验证。 |
| Falcon 前台 | 使用 `miniapp_cli start <appid> index` 启动隔离诊断包。新截图和前台切换日志确认诊断页面已渲染。 |
| Falcon 后台与业务接口 | 两次后台启动均返回 `ret=0`，但应用日志、诊断包私有存储和进程映射里未观察到执行完成的证据。Falcon 的真实持久化存储、HTTP、相机和扫描仍需独立验证。 |

短测前确认测试 appid 空闲，在 PC 保存应用登记表与全局偏好的快照。使用新路径抓取启动前、启动后和卸载后的 PNG，结合可见画面和日志判断结果。本次卸载诊断包后，桌面 PNG 与测试前逐字节一致，登记表和全局偏好的 SHA256 也与快照一致。固件启动诊断包时自动发起了版本检查，返回无更新。独立探测的临时文件可放在 `/tmp`，测试所需诊断输出和快照留在 PC。

只有确认本次创建且无原数据的诊断包才适用上述清理。不能把「测试 appid」直接当成空闲证明；卸载已有应用可能连同 storage 一起清除。

## 参考

- [QuickJS 发布页](https://bellard.org/quickjs/)
- [penosext/Cloudpan](https://github.com/penosext/Cloudpan)
- [penosext/miniapp](https://github.com/penosext/miniapp)
