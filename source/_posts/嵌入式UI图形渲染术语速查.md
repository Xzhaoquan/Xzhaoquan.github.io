---
title: 嵌入式 UI 图形渲染术语速查：从像素到送显
date: 2026-12-28 00:00:00
categories: 嵌入式开发
tags:
  - 图形渲染
  - UI
  - 嵌入式GUI
  - 术语
  - 帧缓冲
  - 图片格式
  - 触摸交互
  - 字体
  - 蒙版
  - 遮罩
---

# 嵌入式 UI 图形渲染术语速查：从像素到送显

> 适用读者：正在开发嵌入式图形界面（智能手表、工控屏等）、需要理解 UI 渲染链路与常见图形术语的开发者。
> 本文按主题整理了嵌入式 UI 开发中最常遇到的术语，既可作为入门导读，也可作为日常速查表。

## 一、图形基础

理解屏幕上的东西是怎么画出来的。

| 行话 | 英文 | 通俗解释 |
| --- | --- | --- |
| 像素 | Pixel | 屏幕上的一个小点 |
| 分辨率 | Resolution | 屏幕横纵各有多少个像素 |
| 色深 | Color Depth | 一个像素用多少位表示颜色 |
| 透明度 | Alpha | 能透过当前图形看到多少背景 |
| 混合 | Blending | 前景与背景的颜色如何合成 |
| 抗锯齿 | Anti-Aliasing | 让曲线边缘更加平滑 |
| 渐变 | Gradient | 一种颜色逐渐过渡到另一种颜色 |
| 裁剪 | Clip | 限制允许绘制的区域 |
| 光栅化 | Rasterization | 把几何图形转换成像素 |
| 图元 | Primitive | 矩形、圆形、直线等基础图形 |
| 纹理 | Texture | GPU 绘制时使用的图像数据 |
| 模糊 | Blur | 将相邻像素的颜色进行混合 |
| 画布 | Canvas | 绘制发生的目标区域，所有绘制都落在它上面 |
| 采样 | Sampling | 从图像中按规则取点，缩放时决定像素怎么取值 |
| 变换 | Transform | 对图形做平移、旋转、缩放 |
| 抖动 | Dithering | 用相邻像素模拟缺失的颜色，减少色带 |
| 调色板 | Palette | 用索引代替颜色值，靠一张颜色查找表 |
| 圆角半径 | Corner Radius | 控制矩形圆角的大小 |
| 填充 | Fill | 图形内部填充的颜色 |
| 描边 | Stroke | 图形边缘的线条 |
| 内描边 | Inner Stroke | 向图形内部绘制的边框 |
| 投影 | Drop Shadow | 控件外部的阴影 |
| 外发光 | Outer Glow | 控件外缘向外扩散的光晕 |
| 不透明度 | Opacity | 控件整体显示的浓淡程度 |
| 像素覆盖率 | Pixel Coverage | 图形实际覆盖某个像素的比例，抗锯齿据此算边缘 |
| 毛玻璃 | Frosted Glass | 半透明磨砂玻璃效果 |
| 背景模糊 | Backdrop Blur | 对控件后面的画面做模糊 |
| 胶囊形 | Pill | 两端呈半圆的圆角矩形 |
| 色相/饱和度/亮度 | HSV | 用这三个量描述颜色的模型，调色更直观 |
| 预乘 Alpha | Premultiplied Alpha | 把 alpha 提前乘到 RGB 上，混合更快且边缘更准 |

抗锯齿的直观对比——左侧无 AA，边缘呈锯齿；右侧开启 AA，边缘像素按覆盖率平滑过渡：

![抗锯齿对比](嵌入式UI图形渲染术语速查/antialiasing.svg)

圆角半径与胶囊形：

![圆角半径与胶囊形](嵌入式UI图形渲染术语速查/corner-radius.svg)

填充、描边与内描边：

![填充描边内描边](嵌入式UI图形渲染术语速查/fill-stroke.svg)

渐变——一种颜色逐渐过渡到另一种：

![渐变](嵌入式UI图形渲染术语速查/gradient.svg)

投影与外发光：

![投影外发光](嵌入式UI图形渲染术语速查/drop-shadow-glow.svg)

裁剪——超出边界的内容不显示：

![裁剪](嵌入式UI图形渲染术语速查/clip.svg)

透明度混合——前景按 alpha 与背景合成：

![透明度混合](嵌入式UI图形渲染术语速查/alpha-blending.svg)

基础图元——矩形、圆、直线：

![图元](嵌入式UI图形渲染术语速查/primitives.svg)

光栅化——几何图形转成像素：

![光栅化](嵌入式UI图形渲染术语速查/rasterization.svg)

色深——位数越多颜色过渡越细腻：

![色深](嵌入式UI图形渲染术语速查/color-depth.svg)

抖动——用相邻像素模拟缺失颜色：

![抖动](嵌入式UI图形渲染术语速查/dithering.svg)

HSV 颜色模型：

![HSV](嵌入式UI图形渲染术语速查/hsv.svg)

变换——平移、旋转、缩放：

![变换](嵌入式UI图形渲染术语速查/transform.svg)

例如之前的毛玻璃效果，就涉及采样、缩放、模糊和透明度混合。

## 二、颜色与图片格式

这是嵌入式 UI 中与内存直接相关的部分。

| 格式 | 每像素占用 | 特点 |
| --- | --- | --- |
| RGB565 | 2 字节 | 节省内存 |
| RGB888 | 3 字节 | 颜色丰富 |
| RGBA8888 | 4 字节 | 支持透明度 |
| A8 | 1 字节 | 常用于字体和遮罩 |
| TSC6 | 6 bit | GPU 支持的压缩格式 |
| 有损压缩 | Lossy Compression | 牺牲部分细节换更小体积，如 JPEG |
| 无损压缩 | Lossless Compression | 还原后与原图完全一致，如 PNG |
| 缩放 | Scaling | 改变图像尺寸，常见最近邻/双线性/双三次 |
| 纹理图集 | Texture Atlas | 把多张小图拼成一张大图，一次加载、按区域取用 |
| 屏幕密度 | DPI / PPI | 每英寸像素数，决定 UI 是否需要按分辨率适配 |

有损与无损压缩的对比：

![有损无损压缩](嵌入式UI图形渲染术语速查/compression.svg)

缩放采样——最近邻 vs 双线性：

![缩放采样](嵌入式UI图形渲染术语速查/scaling.svg)

纹理图集——多张小图拼成一张大图：

![纹理图集](嵌入式UI图形渲染术语速查/texture-atlas.svg)

以我们手表的 448 × 368 分辨率为例。

| 格式 | 一整屏占用 |
| --- | --- |
| RGBA8888 | 644 KiB |
| RGB565 | 322 KiB |
| TSC6 | 120.75 KiB |

这就是为什么嵌入式设备需要关注图片格式和压缩。

## 三、渲染与显示

这部分与你熟悉的底层驱动最接近。

| 行话 | 英文 | 通俗解释 |
| --- | --- | --- |
| 渲染 | Render | 把界面内容画出来 |
| 帧 | Frame | 一幅完整的画面 |
| 帧缓冲 | Framebuffer | 保存画面的内存 |
| 双缓冲 | Double Buffering | 一块用于显示，另一块用于绘制 |
| 刷新率 | Refresh Rate | 屏幕每秒刷新多少次 |
| 帧率 | FPS | 每秒生成或显示多少帧画面 |
| 垂直同步 | VSync | 协调画面更新与屏幕刷新时机 |
| 撕裂 | Tearing | 同一屏出现两帧不同的内容 |
| 掉帧 | Frame Drop | 画面没有按预期及时更新 |
| 脏区 | Dirty Region | 需要重新绘制的区域 |
| 命令列表 | Command List | CPU 提交给 GPU 的绘制指令集合 |
| 送显 | Display Transfer | 把画面数据传输给屏幕 |
| 合成 | Compositing | 把多个图层/图像合并成最终画面 |
| 图层 | Layer | 独立绘制、可分别混合的一层画面 |
| 绘制调用 | Draw Call | 一次提交给渲染器的绘制指令 |
| 批处理 | Batching | 把多个小绘制合并成一次，减少开销 |
| 帧时间 | Frame Time | 生成一帧实际耗时，与帧率互为倒数 |
| LTDC | LCD-TFT Display Controller | MCU 内把显存按时序刷到 LCD 的控制器 |
| DSI | MIPI Display Serial Interface | 主机与显示屏之间的串行接口 |
| DMA2D | Chrom-ART | 硬件完成图层混合、复制、格式转换、透明度混合 |
| 着色器 | Shader | 在 GPU 上运行的小程序，负责计算像素颜色 |

典型的数据流程如下。

```
应用业务数据
      ↓
UI 页面与控件
      ↓
CPU 组织绘制命令
      ↓
GPU 执行绘制
      ↓
Framebuffer
      ↓
显示控制器 / DMA
      ↓
屏幕
```

双缓冲——一块用于显示、另一块用于绘制，下一帧交换：

![双缓冲](嵌入式UI图形渲染术语速查/double-buffering.svg)

撕裂——上下两半显示不同帧：

![撕裂](嵌入式UI图形渲染术语速查/tearing.svg)

垂直同步——画面更新与屏幕刷新对齐：

![垂直同步](嵌入式UI图形渲染术语速查/vsync.svg)

## 四、页面与控件

这是 UI 软件架构的核心。

| 行话 | 英文 | 通俗解释 |
| --- | --- | --- |
| 控件 | Widget | 按钮、文字、图片等界面元素 |
| 容器 | Container | 装其他控件的控件 |
| 窗口 | Window | 管理内容显示区域和交互 |
| 视口 | Viewport | 窗口里实际可见内容的区域 |
| 滚动 | Scroll | 内容在视口内移动以显示不同部分 |
| 滚动条（滚动指示器） | Scrollbar | 指示并可拖动滚动位置的控件 |
| 轨道 | Track | 滚动条上供滑块滑动的长条 |
| 滑块 | Thumb | 滚动条上可拖动的圆或块 |
| 滚动偏移 | Scroll Offset | 内容相对视口滚动了多少距离 |
| 滚动范围 | Scroll Range | 内容总长减去视口长度，即最大可滚动距离 |
| 自动滚动 | Auto Scroll | 由程序触发的滚动，而非手指拖动 |
| 控件树 | Widget Tree | 控件之间的父子关系 |
| 布局 | Layout | 控件如何排列 |
| 层级 | Z-order | 谁显示在谁上面 |
| 遮罩（蒙版） | Mask | 决定哪些区域显示、显示多少；两者是同一词的两种译法 |
| 弹窗 | Popup | 覆盖在页面上的提示或操作界面 |
| 模态 | Modal | 弹出后限制操作下层页面 |
| 页面栈 | Page Stack | 管理页面跳转和返回 |
| 失效 | Invalidate | 标记某个区域需要重绘 |
| 焦点 | Focus | 当前接收输入的那个控件 |
| 动画 | Animation | 让属性随时间平滑变化，如淡入、位移 |
| 转场 | Transition | 页面切换时的过渡动画 |
| 列表 | List | 一列纵向排列的条目 |
| 列表项 | List Item | 列表里的每一行，如血氧、血压、睡眠 |
| 前置图标 | Leading Icon | 每行左侧的彩色图标 |
| 标签 | Label | 图标旁边的文字 |
| 滚动容器 | Scroll View | 承载可滚动内容的控件 |
| 网格布局 | Grid Layout | 把控件排成多行多列的布局 |
| 二级菜单 | Submenu | 设置项下的子级菜单，如恢复出厂 |
| 快捷设置面板 | Quick Settings Panel | 下拉展开的快捷开关面板 |
| 磁贴 | Tile | 面板里 Wi-Fi、4G、电量这类独立控件 |
| 轮播控件 | Carousel | 左右切换多个页面的控件 |
| 分页指示器 | Page Indicator | 表示当前处于第几页的小圆点 |
| 缩略图 | Thumbnail | 缩小后的预览图 |
| 复选框 | Checkbox | 方形勾选开关 |
| 环形仪表 | Radial Gauge | 圆弧形的仪表，如心率、步数 |
| 波形图 | Waveform | 动态绘制的曲线，如心电波形 |
| 浮层 | Overlay | 覆盖在原页面上方的界面 |
| 轻提示 | Toast | 短暂出现后自动消失的提示 |
| 横幅通知 | Banner | 页面顶部的通知条 |
| 对话框 | Dialog | 需要用户选择或确认的提示框 |
| 模态弹窗 | Modal Dialog | 必须处理后才能操作底层的弹窗 |
| 遮罩层 | Scrim | 弹窗后面压暗背景的半透明层 |
| 主按钮 | Primary Button | 界面里最主要的操作按钮 |
| 次按钮 | Secondary Button | 次要操作按钮 |
| 按压态 | Pressed State | 按下控件时的显示状态 |
| 选中态 | Selected State | 当前被选中的高亮状态 |
| 禁用态 | Disabled State | 不可操作时的置灰状态 |
| 默认态 | Default State | 控件正常未操作时的状态 |
| 内边距 | Padding | 控件内容与自身边界的间距 |
| 外边距 | Margin | 控件与相邻控件或父级边界的间距 |
| 对齐 | Alignment | 内容在容器内的对齐方式，如左对齐、居中 |
| 状态栏 | Status Bar | 屏幕顶部的状态显示区，如电量、时间 |
| 进度条 | Progress Bar | 表示任务完成进度的控件 |
| 滑块控件 | Slider | 拖动调节数值的控件，如音量、亮度 |
| 开关 | Switch | 在开与关之间切换的控件 |
| 常显 | AOD / Always-On Display | 熄屏时仍常亮显示时间等少量信息 |
| 抬手亮屏 | Wake on Wrist Raise | 抬腕自动点亮屏幕 |
| 屏幕方向 | Orientation | 内容横向还是纵向排布 |

例如我们的菜单页面，可以简化理解为：

```
菜单页面 Screen
│
├── 滚动窗口 Window
│   └── 内容容器 Container
│       ├── 脉率按钮
│       ├── 血氧按钮
│       ├── 血压按钮
│       ├── 睡眠按钮
│       └── 设置按钮
│
└── 覆盖层 Overlay
    ├── 滚动条
    └── 敬请期待提示框
```

滚动条由轨道和滑块组成：

![滚动条结构](嵌入式UI图形渲染术语速查/scrollbar.svg)

弹窗场景里的遮罩层与浮层：

![遮罩层与浮层](嵌入式UI图形渲染术语速查/scrim.svg)

层级——z 越大越靠上，会盖住下面的控件：

![层级Z-order](嵌入式UI图形渲染术语速查/z-order.svg)

控件树——控件之间的父子关系：

![控件树](嵌入式UI图形渲染术语速查/widget-tree.svg)

内边距与外边距：

![内边距外边距](嵌入式UI图形渲染术语速查/padding-margin.svg)

对齐——左对齐、居中、右对齐：

![对齐](嵌入式UI图形渲染术语速查/alignment.svg)

网格布局——控件排成行列：

![网格布局](嵌入式UI图形渲染术语速查/grid-layout.svg)

页面栈——跳转压入、返回弹出：

![页面栈](嵌入式UI图形渲染术语速查/page-stack.svg)

焦点——当前接收输入的控件：

![焦点](嵌入式UI图形渲染术语速查/focus.svg)

状态栏：

![状态栏](嵌入式UI图形渲染术语速查/status-bar.svg)

快捷设置面板与磁贴：

![快捷设置面板](嵌入式UI图形渲染术语速查/quick-settings.svg)

轮播控件与分页指示器：

![轮播控件](嵌入式UI图形渲染术语速查/carousel.svg)

环形仪表：

![环形仪表](嵌入式UI图形渲染术语速查/radial-gauge.svg)

波形图：

![波形图](嵌入式UI图形渲染术语速查/waveform.svg)

复选框：

![复选框](嵌入式UI图形渲染术语速查/checkbox.svg)

进度条：

![进度条](嵌入式UI图形渲染术语速查/progress-bar.svg)

滑块控件：

![滑块控件](嵌入式UI图形渲染术语速查/slider.svg)

开关：

![开关](嵌入式UI图形渲染术语速查/switch.svg)

## 五、触摸与交互

| 行话 | 英文 | 通俗解释 |
| --- | --- | --- |
| 命中测试 | Hit Test | 判断手指点中了哪个控件 |
| 热区 | Hit Area | 控件实际可以点击的范围 |
| 按下 | Press | 手指按下 |
| 释放 | Release | 手指松开 |
| 拖动 | Drag | 手指带着内容移动 |
| 滑动 | Swipe | 有方向的滑动操作 |
| 手势识别 | Gesture Recognition | 判断用户想点击还是滑动 |
| 惯性滚动 | Inertial Scrolling | 松手后继续滑动 |
| 回弹 | Bounce | 滑到边界后弹回来 |
| 吸附 | Snap | 滚动结束后自动对齐 |
| 事件冒泡 | Event Bubbling | 事件向父控件传递 |
| 防抖 | Debounce | 避免短时间重复触发 |
| 长按 | Long Press | 按下并保持一段时间 |
| 双击 | Double Tap | 短时间内连续两次点击 |
| 多点触控 | Multi-touch | 同时跟踪多个触点，如双指缩放 |
| 跟手 | Direct Manipulation | 手指移动多少，内容就跟着移动多少 |
| 甩动 | Fling | 快速划动并松手 |
| 居中吸附 | Center Snap | 松手后自动对齐到屏幕中心 |
| 越界滚动 | Overscroll | 到边界后还能继续拉一点 |
| 淡入 | Fade In | 从透明逐渐显示 |
| 淡出 | Fade Out | 逐渐变透明 |
| 缓动 | Easing | 控制动画速度变化快慢的规律 |
| 触觉反馈 | Haptics | 通过振动给触摸操作以反馈 |

命中测试与热区——热区可以比视觉按钮大：

![命中测试](嵌入式UI图形渲染术语速查/hit-test.svg)

惯性滚动、越界滚动与回弹：

![滚动动效](嵌入式UI图形渲染术语速查/scrolling-motion.svg)

事件冒泡——从子控件向父控件传递：

![事件冒泡](嵌入式UI图形渲染术语速查/event-bubbling.svg)

防抖——多次触发合并成一次：

![防抖](嵌入式UI图形渲染术语速查/debounce.svg)

## 六、字体与文字

之前我们遇到的文字不居中，就属于这部分。

| 行话 | 英文 | 通俗解释 |
| --- | --- | --- |
| 字形 | Glyph | 一个字符实际画出来的形状 |
| 字号 | Font Size | 字体的标称大小 |
| 行高 | Line Height | 一行文字占用的高度 |
| 基线 | Baseline | 文字排列时使用的参考线 |
| 字重 | Font Weight | 字体粗细 |
| 字距 | Letter Spacing | 字符之间的距离 |
| 包围盒 | Bounding Box | 包住实际字形的矩形 |
| 点阵字体 | Bitmap Font | 提前转换为像素的字体 |
| 矢量字体 | Vector Font | 用数学轮廓描述的字体 |
| 字符集 | Character Set | 一套字符的集合，如 ASCII、GBK |
| 编码 | Encoding | 字符在内存/文件里的字节表示，如 UTF-8 |
| 省略号 | Ellipsis | 文字超出宽度时用 … 截断 |
| 自动换行 | Word Wrap | 文字到达边界后自动折到下一行 |

字体的基线、包围盒与行高：

![字体度量](嵌入式UI图形渲染术语速查/font-metrics.svg)

点阵字体与矢量字体：

![点阵与矢量字体](嵌入式UI图形渲染术语速查/font-raster-vector.svg)

省略号与自动换行：

![省略号与换行](嵌入式UI图形渲染术语速查/ellipsis-wordwrap.svg)

文字所在的矩形居中，不一定意味着人眼看到的文字居中。这就是之前需要根据字形和基线进行位置修正的原因。

## 七、性能与资源优化

| 行话 | 英文 | 通俗解释 |
| --- | --- | --- |
| 显存 | Video Memory | 存放图形数据的内存 |
| 内存带宽 | Memory Bandwidth | 每秒能够读写多少数据 |
| 过度绘制 | Overdraw | 同一个像素被重复绘制多次 |
| 填充率 | Fill Rate | GPU 每秒能处理多少像素 |
| 局部刷新 | Partial Refresh | 只更新发生变化的区域 |
| 离屏渲染 | Off-screen Rendering | 先画到另一块内存，再合成 |
| 硬件加速 | Hardware Acceleration | 使用 GPU 等硬件完成绘制 |
| 资源缓存 | Resource Cache | 保留已加载的图片、字体等 |
| 帧预算 | Frame Budget | 每一帧允许消耗的时间 |
| 渲染流水线 | Rendering Pipeline | 从绘制命令到最终显示的完整过程 |
| 卡顿 | Jank | 帧率不稳定导致画面断续，常因某帧超预算 |

过度绘制——重叠区域的像素被覆盖多次：

![过度绘制](嵌入式UI图形渲染术语速查/overdraw.svg)

脏区 / 局部刷新——只重绘变化区域：

![脏区局部刷新](嵌入式UI图形渲染术语速查/dirty-region.svg)

离屏渲染——先画到另一块内存再合成：

![离屏渲染](嵌入式UI图形渲染术语速查/offscreen-rendering.svg)

例如目标帧率为 60 FPS，每帧预算就是：

```
1000 ms ÷ 60 ≈ 16.67 ms
```

三帧耗时对比——超出 16.67 ms 预算的那一帧会卡顿：

![帧预算](嵌入式UI图形渲染术语速查/frame-budget.svg)

渲染流水线——从绘制命令到最终显示：

![渲染流水线](嵌入式UI图形渲染术语速查/rendering-pipeline.svg)

如果流水线不能持续以这个速度输出画面，就可能出现卡顿。
