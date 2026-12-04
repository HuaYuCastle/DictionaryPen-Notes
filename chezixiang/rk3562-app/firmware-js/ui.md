# 组件、事件与样式

Falcon 使用 Vue 风格的组件声明和设备原生渲染。页面通过 `setRootComponent(component)` 挂载根组件。组件间数据通过 props、事件与应用/页面对象传递。组件引用通过 `this.$refs` 获取，已布局节点可使用容器的 `$dom`，节点方法依组件而定。[前端基础组件](https://www.yuque.com/wcye0k/haasui/ptpl24) · [DOM 模块](https://www.yuque.com/wcye0k/haasui/cinyl2)

## 内置标签

| 组件 | 属性或能力 | 事件和方法 |
|---|---|---|
| `<div>` | 通用布局和子组件容器。尺寸、Flexbox、背景、边框按通用样式 | 通用点击、长按和触摸事件 |
| `<text>` | 静态/动态文字。跑马灯属性 `marquee`、`marquee-speed`、`marquee-gap` | 文本样式见下。Y02 上点击热区可交给有确定尺寸的外层容器 |
| `<image>` | `src`、`resize`，资源可来自应用包、本地或网络。图片格式与路径条件见原文 | `load` 反馈图片装载结果 |
| `<image-frame>` | `src`、`auto-play`、`loop-count`、`interval`。**文档只支持本地图片序列** | `end`、`repeat`，`start()`、`stop()`、`pause()`、`resume()` |
| `<scroller>` | `show-scrollbar`、`scroll-direction`、`over-scroll`、`over-fling`、`scrollEventInterval`、`scrollable`、`scrollWithAnimation`、`scrollAnimationDuration` | `scroll` 的位置/尺寸含 `contentOffset`、`contentSize`。上游 H5 适配缺少 `scrollstart`、`scrollend` |
| `<input>` | `type`、`value`、`placeholder`、`placeholderColor`、`autofocus`、`maxlength`、`cursorColor`、`cursorSize` | `input` 持续报告当前文本，`focus` 和 `blur` 报告焦点变化。编辑可用 `appendText(text)`、`popBack()`、`commitText(text)`、`commitComplete()`、`getCursorPosition(cb)`、`setCursorPosition(index)` |
| `<textarea>` | `value`、`autofocus`、`cursorColor`、`cursorSize`、`softInputEnable`、`showCursor` | `input`、`confirm`，支持 `appendText`、`popBack`、`commitText`、`commitComplete`、`getValue(cb)`、`getCurrentLineValue(cb)`、`getCurrentLine(cb)`、`setCurrentLineValue(text)`、`replaceValue(pos,len,text)`、`getCursorPosition(cb)`、`setCursorPosition(index)`、`moveCursor(direction)` |
| `<slider>` | `vertical`、`auto-play`、`interval`、`index`、`show-indicators`、`infinite`、`scrollable`、`duration`、`item-color`、`item-selected-color`、`item-size`、`enable-acceleration`、`scale-factor`、`previous-margin`、`next-margin` | SDK 文档有 `change`（事件含 `index`）与 `slideTo(index, smooth)`。原生类另有 `scrollToIndex`。两者映射须按固件核对 |
| `<richtext>` | 富文本排版。子节点有专用样式和内联约束 | 点击行为依原生构建与布局，复杂内容先测实际命中 |
| `<canvas>` | `width`、`height`，渲染上下文见下一节 | 画布绘制流程与浏览器 Canvas 2D 有交集，扩展和异步行为需分别确认 |
| `<modal>` | `floating`、`focusable`、`cancelable`、`touch-through` | `dismiss`。焦点和拦截设置影响下层是否接收触摸 |
| `<lottie>` | `lottie-file`、`auto-play`、`loop-count`、`speed` | `end`、`repeat`、`cancel`。`play()`、`cancel()`、`pause()`、`resume()` |
| `<qrcode>` | `value`、`level`、`color` | 组件用于展示二维码。扫描和解码属于原生模块的其他接口 |
| `<seekbar>` | `min`、`max`、`step`、`value`、`active-color`、`background-color`、`track-size`、`handle-size`、`handle-color`、`handle-inner-color` | 上游定义 `changing`（拖动中）和 `change`（一次拖动完成），两者均提供当前 `value` |
| `<latex>` | `value`，上游要求 V1.6，无子节点。Y02 资源目录包含 LaTeX 资源 | 渲染资源的存在不足以确定所有公式命令可用 |

在上游端约束中，`<input>` 的 `click` **不可用**，`<input>` 和 `<textarea>` 的直接 `$el.value = ...` 更新 **不可用**。通过组件属性或编辑方法更新。`<textarea>` 的 URL、email、tel 等输入类型不在普通文本模式的支持范围。Lottie 的图像、文本、蒙版图层 **不受组件实现支持**。[Input](https://www.yuque.com/wcye0k/haasui/ghb8w5) · [Textarea](https://www.yuque.com/wcye0k/haasui/ug87rx) · [Image Frame](https://www.yuque.com/wcye0k/haasui/ghdco1) · [Lottie](https://www.yuque.com/wcye0k/haasui/lm39vd) · [LaTeX](https://www.yuque.com/wcye0k/haasui/idhubolsceon4ike)

## Canvas 绘图接口

| 类别 | 可见成员 |
|---|---|
| 线和填充 | `fillStyle`、`strokeStyle`、`lineWidth`、`lineCap`、`lineJoin`、`miterLimit`、`createLinearGradient`、`createRadialGradient`、颜色停点 `addColorStop` |
| 矩形 | `rect`、`fillRect`、`strokeRect`、`clearRect` |
| 路径 | `beginPath`、`closePath`、`moveTo`、`lineTo`、`quadraticCurveTo`、`bezierCurveTo`、`arc`、`arcTo`、`fill`、`stroke`、`clip` |
| 变换 | `scale`、`rotate`、`translate`、`transform`、`setTransform` |
| 文字 | `font`、`fillText`、`strokeText`、`measureText`，原生桥还提供文字对齐相关属性 |
| 图像和像素 | `drawImage`、`createImageData`、`getImageData`、`putImageData` |
| 状态和混合 | `save`、`restore`、`globalAlpha`、`globalCompositeOperation` 在文档或原生符号可见，具体组合枚举依后端 |

上游示例使用 `createCanvasContext(ref)` 或组件的 `getContext('2d')` 取得上下文。Canvas 的 `createRadialGradient` 和 CSS `radial-gradient(...)` 属不同接口。图片载入位置、像素数组格式和合成模式依画布后端。[Canvas](https://www.yuque.com/wcye0k/haasui/dq5422) · [CSS 渐变](https://www.yuque.com/wcye0k/haasui/nn7d63)

## 事件、指令和样式

| 范围 | 接口 |
|---|---|
| 基础交互 | `click`、`longpress`、`touchstart`、`touchmove`、`touchend`、`touchcancel` 与容器支持的滑动手势。组件事件以标签文档为准 |
| 绑定与插槽 | Vue 风格的 `v-bind`、`v-on`、`v-if/v-else`、`v-for`、`v-model`、`ref`、`key`、slot 和作用域插槽。编译、渲染、组件接收事件三阶段分别约束支持范围 |
| 盒模型 | `width/height`、最小/最大尺寸、`margin/padding`、边框宽/色/圆角、尺寸与位置。百分比布局须有可计算的父容器尺寸 |
| Flexbox | `flexDirection`、`flexWrap`、`justifyContent`、`alignItems`、`alignSelf`、`flexGrow`、`flexShrink`、`flexBasis` 等。按原文的 CSS 拼写和可取值写入模板 |
| 外观 | `opacity`、`background-color`、线性渐变、描边、阴影、透明颜色。设备支持与上游浏览器呈现不同 |
| 变换与动效 | `transform`、`transition` 与页面的 `$animation`。页面级关键帧资源、动画时间、取消语义需按渲染器验证 |
| 文字 | `color`、`font-size`、`font-style`、`font-weight`、`text-decoration`、`text-align`、`font-family`、`text-overflow`、`lines`、`line-height`、`word-wrap` |
| 主题、字体、单位 | 主题资源和字体来自设备或应用包，布局单位使用原始 CSS 规范范围，屏幕尺寸及方向取容器配置 |

**上游原生渲染明确限制。** `em`、`rem`、`pt`、CSS `radial-gradient` 和 Flex 简写不可按浏览器支持来用。文档中的伪类支持范围是 `:active`。Y02 的现场记录还见到无明确尺寸的 scroller 命中区域为零，以及在 scroller 子树中 `<template>`、数组样式、`@click.stop` 的行为差异。浮层可以发生触摸穿透，需按实际遮挡和事件回调验证。[CSS 基础](https://www.yuque.com/wcye0k/haasui/tryec7) · [Flexbox](https://www.yuque.com/wcye0k/haasui/ofrd1k) · [Y02 渲染速查](https://github.com/POSC-PMC/DictionaryPen-Notes/blob/main/chezixiang/rk3562-app/quick-reference.md)

## 渲染器接口和未确认项

原生 `nvue` 模块与 `Vue::_initElmApiCls`、`Vue::getRegisteredComponentTags` 同在固件中。引擎还包含节点、场景、视频、Surface 与绘图等原生类。可见类或渲染器属性不能单凭名字推导出模板标签、浏览器兼容性、参数或权限。公开标签和内部 C++ 绑定的证据见逐项索引。
