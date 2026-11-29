# 源笔记 C：应用实战（Falcon 小程序产品线）

> 阅读员 C｜范围：在词典笔上把应用/游戏做出来并上架的实战经验。路线：Vue 2.6 SFC 子集 + QuickJS + Skia/Falcon + `aiot-vue-cli` + `.amr`(ZIP)。
> 标注：**通用**=多项目共同做法，**个案**=单项目；置信度 **实测**｜**文档**（自述未复验）｜**推测**。

---

## 0. 一句话结论

同一套「960 逻辑宽 + `pageH` 动态算 + 全 vw/vh + DOM `<image>` 当精灵 + JS 逐帧切 class + Node16 打包 + 三平台 .amr」模板被 6~7 个项目反复复用，同类坑也反复出现。**决定成败的不是功能量，而是：首帧即终态（不依赖定时器）、所有原生/图形能力都当作「可能静默失效」来兜底、包内 `libs/*.so` 与 `app.js.bin` 静态 import 严格按平台一一对应。**（通用／实测+文档）

---

## 1. 项目清单与定位

| 项目 | appid | 采集版本 | 定位与技术点（出处） |
|---|---|---|---|
| 笔上砖头 | 8001865309001003 | 1.0.0 / 246 KB | 最小完整样板：整屏贴图、JS 切 class、时间戳防抖（`README.md`、`docs/开发笔记.md`） |
| 笔上诈骗模拟器 | 8001865309001005 | 1.2.9 / 2.16 MB | 文字冒险 2600 节点：节点制剧情引擎、`<scroller>` 分档（`docs/开发笔记.md`） |
| 笔上植物大战僵尸1 | 8001865309001004 | 0.3.27 / rk 15.25 MB | 重度还原：canvas 能力极限实测、DOM 精灵、素材管线（`docs/开发规范.md`、`verify/canvas-capability.md`） |
| 笔上元气骑士 | 8001865309001001 | 2.1.25 / rk 8.54 MB | 纯 canvas 射击：精灵矩形烘焙、静态层（`PERF-OPTIMIZATION.md`） |
| 笔上死神vs火影 | 8001865309001002 | 0.9.10 / app.js.bin 11.98 MB | 格斗：大数据求值 ≈110 MB 堆（`文档/…通读报告.md`） |
| 三角洲摸金 | 8001865309000007 | 1.1.360 | 摸金+服务端：三平台原生库/uClibc、/app-update（`docs/官方规范对齐.md`） |
| 许愿池 WishPool | 8001865309000101 | 1.3.0→实况 1.20.8 | 服务端应用：标准库服务端+SSE、内置拼音输入法（`docs/交接.md`） |
| 笔上浏览器 | — | — | 无根 README，仅 `cvis-port/` 原生移植文档 → 不属本范围 |

> **版本口径漂移是通病**：元气骑士 README 停在 0.1.0 而发布记录到 2.1.25；死神「代码 0.9.10、文档 0.4.0~0.9.0」。接手先以 `package.json`/发布记录为准。（实测）

---

## 2. 通用工程模板

### 2.1 目录骨架（`笔上砖头/README.md` §1 最小可抄）

```
<项目>/
├─ client/（或 ui/）  # POSC 工程 = 构建根，cwd 必须在这里
│  ├─ package.json   # appid/version/icon/quickjs/single-js-bundle
│  ├─ icon.png       # 必需，会打进 .amr
│  ├─ assets/        # 与 src 平级；引用写 assets/x.png（无 ./、无前导 /）
│  ├─ src/{app.js,app.json,base-page.js,pages/**,services/**}
│  └─ node_modules → junction
├─ scripts/{build.ps1,verify-package.ps1,make-variants.ps1}
├─ dist/   └─ docs/{开发笔记,屏幕适配,开发规范,verify}
```

**依赖复用**：禁网时目录联结只读复用 —— `cmd /c mklink /J "…\client\node_modules" "D:\PROJECT2\许愿池-WishPool\wish-pool\client\node_modules"`。最小可打包工程与产物清单见 `笔上砖头/_brick_research/contract.md` §0（实测 42,938 B 的 .amr），性价比最高的入口。

### 2.2 `app.js` 三件事（通用／实测）

```js
onLaunch() {
  $falcon.useDefaultBasePageClass(BasePage)  // ①不写→onLoad/onShow 永不触发
  setViewPort(960)                           // ②960 逻辑宽映射物理宽
  // ③读屏只认 $falcon.env.deviceWidth/deviceHeight（真机 typeof window==='undefined'）
}
```

钩子**必须写在 `methods` 里**（基类转发链 `this.$root.onShow()`）。缺 ① 的症状：启动不拉数据、轮询不启动、**必须点一下屏幕才刷新**、`onLoad` 日志一行都看不到。

### 2.3 构建与产物（通用／实测）

| 项 | 结论 |
|---|---|
| Node | **必须 16**；17+ 报 `No such module: http_parser` |
| 命令 | `node <client>\node_modules\aiot-vue-cli\src\cli.js -c -q -p`，cwd=`client`；`-c` terser、`-q` qjsc、`-p` 打包，`-p` 单跑可编译冒烟；`-c/-q` 会 spawn（受限环境 `spawn EPERM`） |
| **`-q` 有跨固件风险** | 诈骗 1.2.0 起改纯 JS，因不同机型 QuickJS 字节码不匹配→黑屏/闪退（`开发笔记.md` §38） |

`.amr` = ZIP：`app.js.bin` + `icon.png` + `manifest.json` + `assets/**` + `libs/*.so`；`manifest.json` 的 `cert` **逐文件记 size+md5**（最小工程样例 contract §7.3；PvZ 达 3335 条）。→ `verify-package.ps1` 固定套路：**ZIP 完整性 → cert 逐条复算 md5 → 无未登记文件 → assets 体积预算 → appid/版本一致**（PvZ 22/22、死神 3/3）。

---

## 3. 屏幕适配（重点，最容易返工）

### 3.1 计算链路与设备矩阵（通用／实测）

```
setViewPort(960)                      → 1 逻辑 px = 物理宽/960
pageH = round(960 × 物理短边/物理长边) → 基准 266，实测区间 240~576
```

| 物理分辨率 | 逻辑视口 | 机型 | 备注 |
|---|---|---|---|
| 560×170 | 960×291 | 模拟器 a6pro | 与真机**比例不同**，只验功能/构图 |
| 936×280 | 960×287 | y02-1/X7/X7 Pro | 主力验收基线 |
| 960×266 / 960×240 | 同值 | 官方基准 / 最矮短屏 | 设计基准即 266 |
| 800×254 / 1020×240 | — | X5 / S7 Pro（cvis） | X5 同 vw 字号物理小 14.6% |
| 800×480 | 960×576 | X6P | **vw/vh 策略在此翻车** |
| 960×480 | 960×480 | x6pro | 整屏贴图会纵向拉长 |

（PvZ `docs/屏幕适配.md` §四、砖头 README §6、contract §4.1 面板实表、许愿池 `交接.md` X5 段）

### 3.2 单位规则：两派，必须选一派

| 派 | 规则 | 优点 | 风险 | 采用者 |
|---|---|---|---|---|
| A 全 vw | 字号/行高/纵向间距全 vw | 高屏不爆版 | 矮屏内容易过挤 | 诈骗(主)、砖头、许愿池、三角洲 |
| B 横 vw + 纵 vh | 纵向尺寸/字号用 vh，圆形控件两向 vh | 按屏高等比缩放 | **X6P 960×576 放大 2.16 倍严重溢出，实测回退** | PvZ；元气骑士退回纯 pageH 计算 |

- **不要在同一元素上混用 vw/vh 做字号与行高**：936 宽下 `1vw≈9.36px`、`1vh≈2.8px`，系数差 3.3 倍，`line-height` 比字号小会裁字。
- 字号 vw↔vh 切换是**全页面返工**：诈骗 v1.2.0 曾全量改 vh 修 A7P，同一作者在 X6P 又回退。**开工前定轴。**
- 根容器/背景/遮罩一律 `100vw×100vh`，不留状态栏（平台全屏独占、无标题栏配置项）；旧固件 `vw/vh` 异常 → 前置 `px`/`%` 降级声明（X3S 黑屏经验）。

### 3.3 可操作策略

1. 布局先按 100vw/100vh 自适应；只有滚动区/面板必须给数值时才读 `pageH`（诈骗 `_fitScreen()` 读 `this.$app.screenInfo` **切单类名**，不写 `v-bind:style`）。
2. **分档而非连续算**，2~3 档：诈骗标语页滚动区默认 `62vh`，renderHeight 255~279 用 `57vh`、<255 用 `50vh`。
3. 游戏页 canvas 后备尺寸取**逻辑** 960×pageH（取物理像素再二次缩放会让 HUD 只铺 58% 宽，实测踩过）。
4. 「横向固定、纵向吃剩余」最稳：PvZ `COL_W=100` 铺满，`ROW_H=(pageH-GRID_Y0)/ROWS`。

### 3.4 触摸（通用／实测）

统一 `@touchend`+`changedTouches[0]`（`@touchstart` 必误触）；判定 **位移 ≤14px 且按压 ≤900ms**。换算 `logical=phys×960/physW`（Y 同理），首次触摸打一行 `[touch] first raw=… logical=…` 校准。热区 ≥44×44 逻辑 px；**关键按钮距边缘 ≥20 物理 px**（实测注到 (12,35) 直接退出 app）。模拟器注入坐标被 QEMU 放大（实测 (157,93)→(235,118)，≈x1.50/y1.27），**是工具链伪影，不要改真机换算**。

---

## 4. 渲染、动画与性能

### 4.1 平台图像能力的硬事实（实测，`PvZ/docs/verify/canvas-capability.md`）

| 能力 | 结果 |
|---|---|
| `ctx.drawImage` | ⚠️ **存在但静默 no-op**（5 种调用形态 + `<image>` ref 全部像素验证失败，白底仍纯白） |
| `Image`/`createImage`/`ctx.createImage`/`createImageData` | ❌ 均不存在/null → `putImageData` 路线不可用 |
| `fillRect`/`clearRect`/`strokeRect`/`getImageData` | ✅ |
| `fillText`/`measureText` | ✅（中文正常）但 **0.3~0.7ms/次，最贵** |

**判据教训**：「存在、不报错、什么都不画」的空实现**只能靠 `getImageData` 像素回读判**，看是否抛异常会漏。

### 4.2 路线裁决与实测 fps（a6pro 软渲染，仅供相对比较）

| 方案 | 结果 |
|---|---|
| DOM 20/40/60~80 个动态 `<image>` @33ms | ~9（最优档）/ ~6 / ~3-6（负载上限）；60 个**静态** ~20（几乎免费） |
| canvas fillRect 200 / 1000 / 3000 / 6000 | 1.1~2.2ms/帧（便宜）/ 单帧 43 / 86 / 219ms（**调用开销大，帧率反低于 DOM**）；30~60 次 fillText/帧 → 45~165ms（fps 2~5） |

**裁决**：`DOM <image>` 精灵层 + 透明 canvas 矢量层（格线/弹道/特效）+ `DOM <text>` 中文 HUD；实体层节流 **10~12fps**、HUD **4fps**、弹道 30~60fps。PvZ 与元气骑士都收敛到此（元气骑士纯 canvas 逐格靠 §4.4 压到可用）。

### 4.3 动画：JS 逐帧切 class（通用／实测）

- `transition` 简写会让 falcon-styler 的 shorthand-parser 抛 `Cannot read properties of null` **构建失败**（砖头首次构建即踩）；线上工程 `transition/animation/transform` 出现 0 次。
- **首帧即终态（最有价值一条）**：砖头 v1/v2 的「启动 360ms 下落动画」在模拟器 4 轮冷启多种连拍只出 2 种帧，**从未被证实**。v3 定稿：板砖静态停在标题上方、启动无动画，只有点击反馈才动；且每个「定时器卡住」的中间态都必须可看（标题最大 12.9vw 仍居中、白闪最高 0.22、下压 1.5vh）。
- **防抖不能用「busy 标志+定时器解锁」**：实测连点后解锁定时器不跑→**永久锁死**。改时间戳 `if (Date.now()-last<380) return`。

### 4.4 四个结构性优化（元气骑士 2.1.8：ops −60%、栅格面积 −79%，实测）

先造尺子：`ops/帧` + `栅格面积/帧`（Σ w×h，软件光栅成本≈面积）+ `ms/帧`，并给 render 加**分阶段钩子**归因（props 38%+enemies 33%+player 11%=82%）。

| # | 手法 | 原理 |
|---|---|---|
| 1 | 精灵「行段」→**二维贪心矩形** | 像素等价，矩形数骤减（16×16 木箱原 54 个 fillRect） |
| 2 | **视口裁剪** `inView()` | 房间 1280×416 > 视口 936×287，半屏外物件每帧都在画 |
| 3 | **静态物件烘焙进静态层**（ImageData 一次写、`staticKey` 变才重建） | 不动的箱子原本每帧重画 260+ 次 |
| 4 | **省掉冗余全屏清屏**（+震屏走 `blitStatic`、省 save/restore、缓存 font） | 936×287=26.8 万像素曾占栅格面积 79% |

> **反面教训（必读）**：真机装优化包后**画面整体发灰**。本地假 Canvas A/B（平均亮度 59.6 vs 59.7、灰像素均 15.3%）证明本地没变灰 → 问题在真机 Canvas 差异。根因按可能性：`putImageData` 静默无效（省了清屏，blit 没画就露底色）、`createImageData` 返回副本、`save/restore` 不完整致 `globalAlpha` 泄漏。**兜底**：首次 blit 后**回读一像素**与静态层比对，不一致即永久降级「清屏+逐格绘制」；`drawSprite` 始终显式设 `globalAlpha`，每帧开头 alpha 归 1。

### 4.5 循环与生命周期（通用／实测）

```js
tick(){ var now=Date.now(), dt=now-this.lastTs; this.lastTs=now
        if (dt>100) dt=100                     // 钳制防穿模
        this.engine.update(dt); this.engine.render()
        this.loopToken=setTimeout(tick,16) }    // 自递归 setTimeout，不要 rAF
```

`requestAnimationFrame` 不可靠；`setInterval` 真机**9 小时日志一次都没触发**；`setTimeout` 也不能做「失败重试/轮询」关键路径（重试要在失败回调里**立即递归**，自动刷新改「触摸时检查数据是否过期」）。`onHide`→`stopLoop()`+暂停音频+落盘；`onShow`→重启循环+`resume()`+`lastTs=Date.now()`：**PvZ 0.3.1、三角洲 1.1.276 都踩过「锁屏回来画面静止」**。另：元气骑士原 `this.fps` 写死 60，HUD 是假值导致「体感卡但看不出卡」→ 改 0.5s 滑窗 + renderMs EMA。

---

## 5. 平台能力限制与兜底

### 5.1 红线清单（违反即黑屏/白屏/花屏，通用，逐条都有真机事故）

| 限制 | 症状 → 兜底 |
|---|---|
| 必须 `useDefaultBasePageClass(BasePage)`；钩子写 `methods` 里 | 生命周期全不触发 → §2.2 |
| CSS **只支持单类名**选择器 | `.a .b`/`.a.b` 静默丢弃 → 拆独立类 `.st-doing` |
| 文字必须在 `<text>` 内；无 `text-stroke` | `<div>` 不渲染（中文零成本，用系统字体）→ 4 层 `<text>` 偏移叠加 |
| `<div>` 不能滚动；`pointer-events` 不生效 | 用 `<scroller>`+显式宽高；handler 里判触摸，可点元素放 DOM 最后（全覆盖 `.stage` 会拦触摸） |
| 不支持 `v-bind:style` 对象语法 / `render(h)` | **黑屏** → 用 `:class`+`cls()` 按值预生成类名；只用 `<template>` |
| **不支持 `<block>` 等 Weex 标签** | 整页花屏 → 只认 `div/text/image/scroller`，条件节点各写 `v-if`（许愿池 v1.16.6） |
| 无 `border`/`box-shadow` 简写；`border-radius` 单值 | 拆 `border-width/-style/-color` |
| 不支持 `background-image:url()` 贴图 | 移除类名时**不复位**→残影 → 走 `<image>`；CSS 里 `url()` 实测 0 处 |
| 无 `em/rem/pt`，`px` 不可省；**WebP 不支持**；`flex` 只接受数字；`<div>` 层级 ≤14 | 只用 `px/rpx/%/vw/vh`；统一 PNG（JPEG 可用）；别写 `display:flex` |
| 真机 `window===undefined`；**不渲染动态嵌套 `<div>`** | 只用 `$falcon.env`；模板扁平化（同级节点+`v-if`/`:class`，PvZ M0 实测 HUD 缺块） |
| `computed` 不能当函数调用；`setInterval` 不可靠 | 黑屏（许愿池 v1.18.1）；见 §4.5 |

### 5.2 原生模块：静态 import 的两难与裁决（**最重要**）

| 方向 | 事故 |
|---|---|
| 静态 import 了包里没有的 `.so` | `import EricModule from 'Eric'` 在 cvis/rka 无对应 `.so` → **整页白屏，try/catch 拦不住**（ESM 求值前须解析全部 import）。证据：`app.js.bin` 头部依赖表 `['app.js','updater','Eric']`→`['app.js','updater']`（许愿池 v1.16.5，X5 实测） |
| 改运行时 `require` 懒加载 | 真机 `require('panet'/'Eric'/'updater')` **全返回 null** → 系统键盘/文件存储/OTA 全灭（许愿池 v1.20.0~1.20.1，日志 `native: panet=false eric=false updater=false`） |

**裁决（通用／实测）**：**原生模块只能静态 import，且必须按构建目标生成 import 列表**；收敛到生成物文件（`native-mods.js`/`syskb-mods.js`，随 `--targets` 生成，构建 `finally` 还原 rk 默认）。门禁 —— 打包后核对 `app.js.bin` 头部依赖表与包内 libs 一一对应：

```
python -c "import zipfile,re;b=zipfile.ZipFile('x.amr').read('app.js.bin')[:300];print(re.findall(rb'[ -~]{3,30}',b)[:8])"
```

> PvZ `docs/开发规范.md` §3.1 写「不静态 import、动态 require+try/catch」，那是官方文档口径；许愿池真机事故证明本运行时下不可用。**合并时以「按目标生成静态 import」为准。** 其它：不接受 `.apply()/.call()`（QuickJS 限制）；`.vue` `<script>` 里裸 `require` 会被构建器提升为顶层静态 import。

### 5.3 存储：最曲折的一条（个案但极典型，诈骗 `开发笔记.md` §32~§53）

| 阶段 | 结论 |
|---|---|
| 动态 `require('storage')`/`$falcon.jsapi.storage` | 拿不到模块，写入是空操作 |
| `import storage from 'storage'` | 能导入；但 `getStorage` 的 **Promise 可能永远挂起**（回调不执行→按钮永不显示） |
| 静态 import 的代价 | X5 无 `storage.js.bin` → `could not load module 'storage'` → **启动崩溃黑屏** |
| 最终探测顺序 | `$falcon.jsapi.sharedpreferences` → `require('storage')` → `$falcon.jsapi.storage` → fs 文件 → 内存快照；该固件实测 `setStorage` 后 `getStorage` 一律 `{error=3,'get storage failed!'}`，等 3.2s 仍失败 → 写入通道不可用 |

**可复用**：存储统一封装 `save.js`；读优先 fs + **1.5s 超时** + storage 兜底 + 内存兜底；缺失静默降级，绝不抛到页面层。

### 5.4 网络（通用／实测，许愿池 `交接.md` §8.1 最全）

| 现象 | 真相 → 处置 |
|---|---|
| POST 请求体为空 | 真机原生 `http` **POST body 会丢** → 写操作全改 `GET+query` |
| 响应解析成空 / `JSON.parse` 失败 / 乱码 | `resolve` 可能是 `{error,result}` 包装；有的固件把**响应头**一起返回（按 `\r\n\r\n` 剥）；不能依赖 `escape()/decodeURIComponent()` → 手写 UTF-8 解码 |
| 回调不触发 / 4xx 无响应体 | 自加看门狗（14s）+ 启动**并发发两次**（框架吞掉启动后第一个回调）；4xx body 也被吞 → **业务错误一律 200+`ok:false`** |
| `downloadFile` 永不 resolve | 下载必须走原生 `updater`/curl |

### 5.5 音频（平台差异，实测）

`require('updater')` 返回 null（包内无 `.so`）→ `updater.audio` 不可达 → M0 音频=**失败静默**（`sound.js` 动态 require+try/catch，绝不黑屏）。真机音频需：包里打对应平台 `libjsapi_updater.so` + 音频放 `/userdisk/miniapp/data/mini_app/pkg/<appid>/assets/sounds/*.wav`。**只有 rk 的 updater.so 带 audio**（死神实测 rk 3.19 MB 版含 `playName/musicPlay/gst-launch`；cvis/rka 的 35 KB 版只有 install/download 且**源码不含 audio、无法重建**）→ cvis/rka 静默降级。

---

## 6. 资源与数据管线

| 素材来源 | 做法（项目） |
|---|---|
| Pillow 程序化 | 固定 seed，可重跑、**字节级可复现**（`brickgen.py` seed=20241110；砖头/诈骗） |
| 即梦 AI Seedream 5.5 | `21:9/1.5K` t2i → **中心裁切 1920×560（顺手裁水印）** → gamma 提亮 → JPEG q80~84（单张 80~120 KB；诈骗 §13/15/17/24） |
| 原版解包 | reanim/atlas/particles → 烘焙帧；`gh-proxy.com` 前缀把下载从 1~25 KB/s 提到 100~220 KB/s（PvZ 素材管线 §11） |
| 程序合成 | 精灵 PNG/音频由 `tools/` 生成，重跑**字节一致**（可当回归；元气骑士/死神） |

- **2x 贴图**：设计 960×280 → 素材 1920×560，由 256px 无缝 tile 1x 预拼（不放大以免糊）；帧序列**调色板化 256 色 P+alpha ≈ 原体积 46%**。
- **内容 hash 文件名**（`bg/day.a1461c73.png`）：**Falcon 按图片路径缓存**，真机出现过「包内图已更新但显示旧图/白条」；内容变化即换名，`verify-assets` 断言。大素材一律移出 `client/assets`（历史残留 `ui/titlescreen.png` 多占 701 KB）。
- 音频：关键 sfx 16 kHz/16 bit、其余 8 kHz/8 bit（169 个 3.65 MB）；BGM 由 `mainmusic.mo3` 用 ffmpeg libopenmpt 解 7 个 subsong → 64k mono ogg。死神把规则写进校验器：16 kHz/mono/16 bit、16 SFX+5 BGM、≤2.5 MB。
- 数据表：`data/**`(JSON+schema) → `tools/build-data.mjs` → `.../data/*.js`（`/* GENERATED */` 头，禁手改）；id `lower_snake_case` 全局唯一；数值标 `source`+`confidence`；随机走 `rng.js`（可复现 seed）；**条数断言当门禁**（PvZ：植物 49/僵尸 33/冒险 50/挑战 72/成就 20/图鉴 82）；剧情类用 Node 校验图连通、每抉择恰好 A/B/C、无时间线穿越。
- 体积：死神 `godot-anim.js` 源 19.11 MB → **求值后堆增 ≈88.4 MB**（全量 ≈110 MB）；静态 `import` 解析在 `mounted` 之前 → **loading 遮罩来不及画**，真机首帧白屏/卡顿风险。预算自设：PvZ `.amr` ≤30 MB、assets ≤20（实测 14~17）；元气骑士 10 MB 硬校验；死神 <40 MB；平台硬上限 40 MB。

---

## 7. 服务端、联机与分发

| 项 | 三角洲 `lb_server.py` | 许愿池 `wish_server.py` |
|---|---|---|
| 技术/端口 | 标准库 `ThreadingHTTPServer`+sqlite，4000+ 行，**16513** | 标准库+SQLite+SSE，**零第三方依赖**，**32894** + 17613 内网 |
| 接口/鉴权 | `/app-update`、`/pkg/<file>`、`/api/admin/*`、`/panel`；`X-Admin-Key` | `/api/wishes`、`/api/stream`(SSE)、`/healthz`；`X-Admin-Pass`（认领/释放**服务端强制校验**，非前端遮罩） |

```
GET /app-update?version=<cur>&platform=<rk|cvis|rka>[&sn=<SN>]
 → {hasUpdate, force, latest:{version,url,size,md5}}
→ updater.download(url,path) → updater.install(path) → updater.start(appid)
```

- **一应用一实例一库**：PvZ 复用三角洲协议但必须开独立 16523（「共用 16513/同库会把三角洲客户端推到 PvZ 包上」）；客户端再加**防串包**：校验 `latest.url` 含本作 appid。端口实况：三角洲 16513、死神 16515（回退 16514→16513）、PvZ 16523、许愿池 32894/17613。
- 版本号**按数字比较**（`1.1.9<1.1.10`）；`cvia` 是 `rka` 历史别名，客户端/构建/服务端三层归一化。
- **三条硬约束（真机踩出来的）**：① 三平台 `downloadCapable()` 都 true（接口存在但会挂住）→ 必须**先 `installCapable()` 再 `downloadCapable()`**（否则白等 30 秒）；② **必须等下载真完成**（Eric `exec` 异步，不等就 install=装半包），且 **`curl -o` 不建目录**要先 `mkdir -p`；③ **下载目录必须纯 ASCII**（中文路径卡死），下载/安装/重启带超时降级（180/120/20s）**永不 reject**。
- 触发时机：标题页**渲染回调里** 1.5s 检查一次 ——「唯一经真机验证会执行的路径；onShow/setTimeout 不可靠」。**首次必须手动装一次带原生模块的包**；客户端 `md5` 只透传**不校验**（死神 `update.js` 列风险）。
- 分发：内网直链 `…:16513/pkg/<appid>.<ver>-<platform>.amr`；装机三步 `push`→`install`→`start`，**`miniapp_cli` 退出码不可靠，只解析 JSON 的 `ret`；`start` 返回 0 不代表启动成功（未安装也返回 0），必须截图佐证**。
- 联机：三角洲 **1.1.306 彻底移除联机对战**（包内不留），只保留排行榜/赛季/公告/聊天/反馈；曾引入黑屏（1.1.304）→ **笔上做实时对战成本高于收益**（文档+推测）。
- **远程日志替代 adb**：许愿池三层日志（console / storage 220 条 / `POST /api/log`），管理端 `GET /api/admin/logs?sn=`；三角洲 `/api/log/put`（≤4096/块）——「用户不在身边也能排障」的关键设施。
- 运维：备份四样（`rank.db`、`pkg/`、`sounds/`、**`admin.key`**，缺 key 会导致已发布包签名校验不一致）；管理端失败告警 + 同 IP 10 分钟 5 次封 30 分钟；**笔端不要切 HTTPS**（固件对自定义 CA 信任未知），未备案域名/未放行端口实测形同虚设。

---

## 8. 发布上架与版本迭代

- appid **16 位、800 开头**，平台分配，只改 `client/package.json` 一处；**版本号两处同步**：`package.json` 的 `version` + 客户端更新比较用的 `APP_VERSION`（许愿池 `updater.js`、PvZ `version.js`），漏改=更新检测异常。
- `buildCode = 主*10000+次*100+修`（1.1.52→10152），写进生成物 `res/version.js`（`clib/isCvi/nowVersion/buildCode/appid/updateDir/platform`），**禁手改**，构建 `finally` 还原 rk 默认；`--release` 自动 patch+1。

| 目标 | 架构/libc | 包内原生库 | 商店 `requested_abis` | 机型 |
|---|---|---|---|---|
| rk | aarch64/glibc | panet+Eric+twofinger+updater | `glibc-x` | X7/X7P/P6/X3S/X6/P5 |
| cvis | armv7/glibc | bridge+updater | `glibc-s`、`glibc-x5` | S6/S7/S7Pro；X5/X5Plus/X8 |
| rka(旧 cvia) | armv7/**uClibc** | bridge+updater | `uclibc-a` | A7p/A7/A6Pro/A7P |

- **rka 必须独立包，不能混 cvis**。家族组合包 `--merge`：同族多代号目录 `<架构>-<代号>/`，真机已验证 PMS 按代号选中并**整目录扁平化+追加数字后缀**；跨家族 `--merge-cross` 能装但原生能力降级（库名带后缀后 `tryRequire` 拿不到）→ **不发布**。组合包必 `objcopy --strip-all` 只 strip bridge 副本（cvis 5.86 MB→282 KB，−95.2%）。
- **PStore 上架**：① 网页后台 `https://store.posc.net/dev#apps` 填 appid/version/分类/免费无内购，逐运行体提交，审核通过才可见；② 开发者 API `POST /api/pstore/dev/packages`（Bearer token；一键脚本 `tools/publish-pstore.mjs --check/--dry/--notes-file`，token 在 `_公共开发环境/_tools/.pstore-token`，读取顺序 `PSTORE_TOKEN`→该文件→`%USERPROFILE%\.pstore\token`）。踩坑（元气骑士 `发布记录.md` §2.1.25）：`requested_abis`/`requested_models` 必须是 **JSON 数组字符串**，逗号分隔串 → `400 Requested_abis 需为 JSON 数组`；上传前先 `/inspect` 预检拿 `abi_candidates`；同版本多包按 ABI 区分各自审核；**包内文件过多（如 1617 项）→ `icon_extracted=false`**「压缩包文件数过多，拒绝解析图标」→ 图标需后台单独传或压减资源数；**中文名称/分类经 API 上传会变乱码**（`ç¬ä¸...`）→ 网页端「编辑信息」修正或撤回重传，旧版待审记录需手动撤回。
- **待审核会堆积**：PvZ 0.3.23~0.3.27 全待审、在架仍是 0.3.22 → **发版前先确认「当前在架版本」**。
- 更新说明/应用介绍/README/CHANGELOG **必须跟版本一起改**：死神「代码 0.9.10、文档 0.4.0~0.9.0」，新人对角色数/招槽数/机制结论全错。
- 0.3.4 事故：PowerShell 批量替换把 `test-engine.mjs` 中文写成 mojibake、引号被吃，`node --check` 失败，全盘**无干净副本**、反解 779 处不可逆 U+FFFD，只能靠会话历史重建。**教训：不要用批量文本替换改代码文件，测试文件先备份。**
- 回滚要能「版本号向下推」：面板改回旧版本号+选旧包，客户端会当成有更新从而回退；极端情况 adb 装旧包。许愿池做过「100% 回归 1.19.2」并用 `app.js.bin` **md5 逐字节一致**验证（1.20.5 与 1.19.2 只差 3 字节=版本字符串）。

---

## 9. 症状 → 原因 → 处置（跨项目）

| 症状 | 原因 | 处置 | 出处/置信度 |
|---|---|---|---|
| 个别机型装不上/打不开 | `manifest.json` 缺 `props.addDesktop`（`aiot-cli` 会丢掉 package.json 的 props） | 打包后 `inject-manifest.py` 注入 32 个 `*_platform` 键；`manifest.json` 不在 cert 列表、改它安全 | 许愿池 v1.18.8／实测 |
| 启动白屏无提示 | 静态 import 了包里没有 `.so` 的原生模块 | 按目标生成 import + 核对 app.js.bin 依赖表 | 许愿池 v1.16.5(X5)／实测 |
| 启动崩溃 `could not load module 'storage'` | 该固件无 `storage.js.bin` | 运行时探测/静态 import 按机型双构建 | 诈骗 v1.2.3／实测 |
| 必须点一下屏幕才刷新 | 漏 `useDefaultBasePageClass` | 补上；钩子写 `methods` | 诈骗、许愿池／实测 |
| 全黑/全灰 | 文字放 `<div>`；`v-bind:style` 对象语法；`putImageData` 静默无效+省了清屏 | 文字进 `<text>`；改 `:class`；blit 后回读像素并降级 | PvZ/元气/许愿池／实测 |
| 页面花屏 | 用了 `<block>` 等 Weex 标签 | 换 `div/text/image/scroller`，条件节点各写 `v-if` | 许愿池 v1.16.6／实测 |
| 构建失败 `Cannot read properties of null` | `transition` 简写被多属性解析炸掉 | 删 transition，JS 逐帧切 class | 砖头／实测 |
| `No such module: http_parser` / `spawn EPERM` | Node 17+；`-c/-q` 需 spawn | 固定 Node 16；放宽权限或冒烟只用 `-p` | 4 项目／实测 |
| 新包某些机型黑屏/闪退 | `-q` 字节码与固件 QuickJS 不匹配 | 该平台出纯 JS 包（不用 `-q`） | 诈骗 v1.2.0／实测 |
| 显示不全/元素溢出 | 用 vh 做等比缩放，高屏放大 2.16 倍 | 退回纯 vw / 纯 pageH | 元气 X6P／实测 |
| 同 vw 字号「看着小」 | 面板更窄（X5 800×254 vs X7 936×280，小 14.6%） | 按物理宽自适应 `uiScale`（≤820px 默认 1.14×） | 许愿池 v1.20.7／实测 |
| 短屏文字被裁 | 字号与 `line-height` 单位不同（系数差 3.3 倍） | 两者同单位 | 砖头 §3／实测 |
| 画面静止/定时器不跑 | `setInterval` 不触发；或 `onHide` 停循环但 `onShow` 没重启 | 自递归 `setTimeout(16)`；`onShow` 重启+`resume()`+`lastTs` 重置 | 4 项目／实测 |
| 连点后按钮永久失效 | 「busy 标志+定时器解锁」 | 改时间戳防抖 | 砖头 v2／实测 |
| 滑动误触 / 列表滚不动 | `@touchstart` 判点击；`<div>` 不能滚动且 `<scroller>` 没给宽高 | `@touchend`+位移 ≤14px+按压 ≤900ms；`<scroller>`+显式宽高/分档 | 许愿池／实测 |
| 贴图改了真机还是旧图 | **Falcon 按路径缓存** | 文件名带内容 hash | PvZ §15.1／实测 |
| 自动更新卡 30s 后失败 / 下完装不上 / 下载卡死 | 先判 `downloadCapable()`（恒 true 但挂住）；`curl -o` 不建目录；未等下载完成；目录含中文 | 先 `installCapable()`；`mkdir -p`；等 Promise；纯 ASCII 目录 | 三角洲、许愿池／实测 |
| 更新把用户推到别家应用的包 | 共用端口/同库发布记录串了 | 一应用一实例一库 + 校验 URL 含本 appid | PvZ／实测 |
| 「一直离线」但网其实通 | `online` 只表示「最近一次列表请求是否成功」 | 别用它拦请求；直接发请求看异常 | 许愿池 v1.16.9／实测 |
| 用户报问题没日志 | 只有 adb | 日志上报 + 启动打印 `[screen]/[build]/[device-env]/[globals]` | 元气/三角洲/许愿池／实测 |
| 截图颜色反了（红变蓝）/ 花屏 | `dpctl screenshot` R/B 通道互换；设备休眠时 capture | 一律 `adb shell miniapp_cli capture`；先点一下唤醒再截 | 砖头/PvZ/诈骗／实测 |
| 模拟器装包 `Error connect` / QEMU 起不来 | 冷启后 miniapp 守护进程比 adb 晚就绪；启动路径含中文（Windows QEMU 不认非 ASCII） | 等守护进程起来重试；在 ASCII 路径下跑 dpctl | PvZ、许愿池 X5／实测 |
| 点击落点偏 1~3 格（模拟器）/ 点 (12,35) 直接退出 app | 注入坐标被宿主放大（≈x1.50/y1.27）；屏幕边缘与系统手势区拦截触摸 | 认作伪影不改真机换算；关键按钮距边缘 ≥20 物理 px | PvZ/砖头／实测 |

---

## 附：关键坑 TOP12

1. **原生模块只能静态 import，且必须按目标生成**——动态 `require` 恒 null，乱静态 import 则整页白屏；两个方向都有真机事故。
2. **首帧必须就是最终画面**——启动动画/淡出/下落在本平台不可证实，所有中间态都要可看。
3. **不要用定时器做关键路径**（解锁、重试、轮询）；连点防抖用时间戳。
4. **canvas 位图不可用**（`drawImage` 静默 no-op，无 `Image`/`createImage`），精灵只能 DOM `<image>`；`fillText` 最贵。
5. **任何「存在但空实现」的 API 都要像素/回读验证**（`drawImage`、`putImageData`）；优化后画面变灰即此类。
6. **单位轴开工前定死**（全 vw 还是横 vw+纵 vh）；中途换轴=全页面返工。
7. **`-q` 预编译字节码有跨固件黑屏风险**，多机型目标建议纯 JS 包。
8. **`manifest.json` 的 `addDesktop` 决定某些机型能否打开**，`aiot-cli` 会丢，必须打包后注入。
9. **Falcon 按图片路径缓存**，换图必须换文件名（内容 hash）。
10. **写操作走 GET+query**（POST body 会丢）；4xx 响应体也可能被吞（业务错误用 200+`ok:false`）。
11. **服务端一应用一实例**（端口/库分开），客户端再校验 URL 含本 appid 防串包。
12. **真机取证只认 `miniapp_cli capture` + JSON 的 `ret`**，退出码与 `dpctl screenshot` 都不可信。

---

## 附：可复用片段

```js
// 1) 屏幕：逻辑宽固定 960，逻辑高实时换算
function screenInfo() {
  var w=0,h=0,src='fallback', env=($falcon&&$falcon.env)||null
  if (env && env.deviceWidth>100 && env.deviceWidth<5000) { w=env.deviceWidth; h=env.deviceHeight; src='env' }
  else if (typeof window!=='undefined' && window.innerWidth) { w=window.innerWidth; h=window.innerHeight; src='window' }
  if (!w||!h) { w=960; h=266; src='fallback' }
  var mn=Math.min(w,h), mx=Math.max(w,h)
  return { w:960, h:Math.max(120,Math.round(960*mn/mx)), pw:w, ph:h, source:src }
}
// 2) 点击判定：位移≤14px 且按压≤900ms
function isTap(e,t0){ var t=(e.changedTouches&&e.changedTouches[0])||e
  var dx=t.pageX-t0.x, dy=t.pageY-t0.y
  return (dx*dx+dy*dy)<=196 && (Date.now()-t0.t)<=900 }
// 3) 防抖：不要用 busy 标志+定时器
if (Date.now()-this.lastActionAt < 380) return
this.lastActionAt = Date.now()
// 4) 游戏循环：自递归 setTimeout(16)，dt 钳 100，可 stop
tick(){ if (this.loopToken==null) return
  var now=Date.now(), dt=now-this.lastTs; this.lastTs=now
  if (dt>100) dt=100
  this.engine.update(dt); this.engine.render()
  this.loopToken=setTimeout(this.tick.bind(this),16) }
```

```powershell
# 5) 构建 + 校验 + 装机取证
powershell -ExecutionPolicy Bypass -File scripts\build.ps1            # release: -c -q -p
powershell -ExecutionPolicy Bypass -File scripts\build.ps1 -Mode dev  # debug: -p
powershell -ExecutionPolicy Bypass -File scripts\verify-package.ps1   # ZIP/cert/assets/appid
adb push dist\<appid>.<ver>.amr /data/tmp.amr
adb shell miniapp_cli install /data/tmp.amr
adb shell miniapp_cli start <appid>
adb shell miniapp_cli capture /tmp/shot.png     # 取证只认这个
```

---

## 附：覆盖清单

- [x] 砖头：`README.md`、`docs/开发笔记.md`、`_brick_research/contract.md`（§0/§4/§7/§8）
- [x] 诈骗：`README.md`、`docs/{开发笔记,开发日记,应用介绍}.md`（1.1 MB `三条线剧情.md` 按要求跳过）
- [x] PvZ：`README.md`、`docs/{开发规范,屏幕适配,素材与数据管线,更新说明-0.3.x,还原度验收}.md`（后三者分段/grep）、`verify/canvas-capability.md`、`server/README-内置更新器.md`；`架构与接口/GDD/M3清单/立项书` 未逐字读
- [x] 元气骑士：`…交接_20261029/README.md`、`PERF-OPTIMIZATION.md`、`docs/技术规范/{屏幕适配,组合包打包,自动更新-三平台逻辑}.md`、`docs/{设备自启动配置,发布记录}.md`
- [x] 死神vs火影：`文档/…开发环境说明.md`、`…通读报告.md`（§5~§10）；`_read/` 分节笔记未读
- [x] 许愿池：`wish-pool/README.md`、`docs/交接.md`（§5~§9、8.0~8.5、黑屏/懒加载/X5/CVI 段）、`交付_许愿池/三包说明.md`
- [x] 三角洲：`…最新文档/README.md`、`docs/{官方规范对齐,device-compatibility}.md`、`…server/SERVER_SETUP.md`；`屏幕适配/组合包打包` 与元气骑士同名文件一致，未重复读
- [x] 笔上浏览器：根目录**无 README**，仅 `cvis-port/` 原生移植文档（不属本范围），已 glob 确认
- [ ] 未覆盖（超出范围）：各项目 `GDD.md`/`还原度验收.md` 全文/`立项书.md`、原生库 uClibc 编译细节、`posc-docs` 官方文档原文
