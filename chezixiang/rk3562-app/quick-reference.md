# Falcon 小程序速查卡（RK3562 / Y02）

> 一页版。论证与证据见 [`falcon-app-development.md`](falcon-app-development.md)。全部在 Falcon 4.9.9 / RK3562 / glibc 2.36 上验证。

## 构建 / 安装 / 启动

```bash
npm run build:device                    # 绝不要加 -c
export MSYS_NO_PATHCONV=1               # Git Bash 下必须
adb push x.amr /userdata/tmp.amr
adb shell "miniapp_cli install /userdata/tmp.amr"
adb shell "miniapp_cli start <appid> index"
```

| 症状 | 原因 |
|---|---|
| 真机白屏、preview 正常 | 构建加了 `-c`，terser 破坏 Vue 运行时绑定 |
| 装完行为没变 | 只 install 没 start |
| `blocked by PM Guard: app denied` | `/userdata` 满 / 连续安装太频繁（不是要绕过的机制） |
| 找不到 `store.js.bin` | 产物名带内容哈希，用 `ls store-*.js.bin` |

## 交叉编译原生库

```bash
zig cc -target aarch64-linux-gnu -shared -fPIC -O2 -D_GNU_SOURCE \
  -I<openssl> -I<quickjs> src.c -o libjsapi_x.so libssl.so.1.1 libcrypto.so.1.1 -lpthread
```

**三项必对**（只看「编过了」会漏符号缺失，运行时才炸）：

```bash
readelf -d new.so | grep NEEDED
readelf --dyn-syms -W new.so | grep -c FUNC
readelf -V new.so | grep -o 'GLIBC_[0-9.]*' | sort -u
```

本项目基线：`NEEDED` 4 项 / 导出符号 **77** / GLIBC **2.17**（设备 2.36）。

## 真机调试

```bash
# 抓帧：必须每次换新路径，否则拿到旧帧
adb shell "miniapp_cli capture /tmp/s1.png" && adb pull /tmp/s1.png .

# 日志：稀疏文件，先 cp 再 pull，然后去 NUL
adb shell "cp <log> /tmp/x.log" && adb pull /tmp/x.log . && tr -d '\000' < x.log | grep ...
```

| 现象 | 含义 |
|---|---|
| capture 得到雪花图 | 屏在休眠，不是应用崩了 |
| 日志只有半截行 | 稀疏文件 / 轮转，前面是 NUL |
| `injectKey` 没反应 | 对应用无效，后台类场景只能人工 |

**触摸坐标换算**：`raw_x = y`，`raw_y = 936 - x`（写 `/dev/input/event4`）。

## 存储红线

| 规则 | 违反后果 |
|---|---|
| KV 总量 < ~1 MB | **引擎静默软重启**，无 JS 报错、catch 抓不到 |
| 大数据落文件，KV 只存索引 | KV 写爆 |
| KV 值需**两次** `JSON.parse` | 「对象读出来是 string」 |
| 二进制不走 `fs.readFile` | 遇 `\0` 截断，拿到半截数据 |
| `/userdata` 只有 256 MB | 测试包堆满 → `install` 报 PM Guard |

## 「点了没反应」排查表

按顺序排除，别一上来改事件：

1. 容器有**显式宽高**吗？（无宽度 div 命中区为 0）
2. 被 `flex:1` 的兄弟盖住了吗？
3. `<text>` 是不是直接绑 `@click`？（要包 `<div class="tap">`）
4. `scroller` 子树里写了 `<template>` 吗？（改 `<div>`）
5. 靠 `@click.stop` 了吗？（失效，用状态位判重）
6. 弹窗缺空 `@click` 吸收穿透事件了吗？
7. `:style` 传数组了吗？（不支持，只传对象）

> 土办法：给容器加背景色。**色出现但点不动 = 绑定问题；色都不出现 = 布局问题。**

## 内存

```bash
adb shell "miniapp_cli memoryUsage"   # 看 memory allocated 的 SIZE 列
```

- `memory used` 的 SIZE 不可信（会算出负 overhead，10 MB vs 60 MB）。
- 进程 RSS 含图形缓冲，**不能当应用内存**（实测 755 MB 里绝大部分不是 JS 堆）。
- 退后台主动置空大数组，只留必要字符串：堆可从 ~50 MB 降到 ~9 MB。

## AI 协作纪律

| 要 | 不要 |
|---|---|
| 先写能复现的测试再改代码 | 改一处跑一遍、看着对就收工 |
| 要求真机证据（抓帧 + 日志行） | 接受「单测全绿 = 修好了」 |
| 标注「真机验证 / 离线验证 / 推断」 | 把推断当事实继续往下推 |
| 一次只改一层 | 同时改构建参数 + 布局 + 原生库 |
| 改 `preferences.json` 前先 `cp` 备份 | 直接改，出问题找不回基线 |