# Lumina SVG 净化转换工坊 — 项目交接文档

**文档版本**：v4.2（明亮工作室 UI 版 · 算法对称与性能加固版）  
**交付形态**：纯前端单文件离线应用（Zero-Dependency Single-File Web App）  
**核心交付物**：
1. `lumina_svg_3.html` — 主程序源码（含完整 HTML 结构、CSS 变量设计系统与原生 ES2020 图像处理/矢量化引擎）。
2. `index.html` — 静态托管入口跳转页（适配 GitHub Pages 直接访问）。
3. `README.md` — 面向终端用户的中英文项目介绍与快速开始指南。
4. `lumina_svg.md` — 本文档，面向后续研发与维护人员的工程交接手册。

---

## 1. 项目概览与运行环境

### 1.1 业务目标
本工具专为多材料 FDM 3D 打印叠色切片软件 **Lumina Studio 2 (Lumina-Layers)** 打造前置图像净化与矢量化管线：
* 将带有纸纹、压缩噪点、抗锯齿灰边的 JPG / PNG / WEBP 位图，清洗为纯净硬边平涂色块。
* 通过**共享弧段拓扑矢量化算法**输出相邻色块 $100\%$ 零白缝的 SVG 路径，且严格保持输入图片的原始像素尺寸（$1:1$ 输出 `width`、`height` 与 `viewBox`）。
* 针对 Lumina Studio 2 最高 $64$ 色叠色能力提供自适应聚类与极少杂色自动忽略机制（绝不硬凑颜色数）。

### 1.2 部署与运行方式
* **部署要求**：无需 Node.js、无需构建打包工具（Webpack/Vite）、无需后端服务器或外部 CDN。
* **本地运行**：直接双击 `lumina_svg_3.html` 即可在 Chrome 90+、Edge 90+、Firefox 90+、Safari 15+ 中离线运行；也可直接托管至任意静态网页空间（GitHub Pages / Nginx / OSS，通过 `index.html` 自动跳转）。

---

## 2. 单文件代码结构地图

`lumina_svg_3.html` 内部按职责严格划分为三大区块，维护时可直接按注释锚点定位：

### 2.1 `<style>` 样式与设计系统（第 7–1622 行）
* **CSS Design Tokens（`:root`）**：定义明亮工作室浅色主题色板（`--bg-app: #F4F6F9`、`--bg-surface: #FFFFFF`、`--accent: #2563EB`）、弹簧缓动曲线（`--spring: cubic-bezier(0.22, 1, 0.36, 1)`）与多层阴影系统。
* **三栏响应式工作台布局**：
  * `.topbar`（固定高度 `56px`）：品牌标识、双模式动态滑动分段切换器（`#modeSegmented`）、快捷键浮层与上传入口。
  * `.workspace`（弹性三栏）：
    * `.panel-left`（固定宽 `360px`）：内置 `#wizardView`（小白 3 步引导）与 `#advancedView`（高级 3 阶段调参），底部固定 `.sticky-export-footer` 常驻导出栏。
    * `.canvas-stage`（自适应主视口）：悬浮视图切换条（`#viewSegmented`）、进度胶囊（`#progressPill`）、缩放平移舞台（`#viewportTransform`）、空状态画廊引导（`#emptyGallery`）及底部控制 Dock（`.floating-dock`）。
    * `.panel-right`（固定宽 `296px`，可折叠）：智能色板列表（`#paletteList`）与底部滑出合并栏（`#mergeBar`）。
  * **全局浮层**：全窗口拖拽蒙层（`#dragOverlay`）、全局参数悬浮说明书（`#globalTooltip`）、Toast 通知栈（`#toastStack`）。

### 2.2 `<body>` DOM 结构（第 1624–2092 行）
* **关键约定**：小白模式与高级模式共用同一套底层表单控件（`#maxRes`、`#denoise`、`#maxColors` 等均挂载在 `#advancedView` 内），小白模式的操作通过 `syncControlsUI()` 与事件代理双向同步，确保单一数据源（Single Source of Truth）。

### 2.3 `<script>` 核心逻辑模块（第 2094–3877 行）
| 模块区块 | 核心函数 / 变量 | 职责说明 |
| :--- | :--- | :--- |
| **配置与文案数据** | `PRESETS`、`TOOLTIPS` | 存储 $12$ 套预设参数、中英双语前置 AI 修图词及 $15$ 项高级参数悬浮说明 |
| **全局状态中心** | `state` | 集中管理画布尺寸、像素缓冲区、调色板、标签矩阵、撤销栈与任务竞态 ID |
| **UI 联动与动效** | `renderPresets()`、`syncControlsUI()`、`updateSliderIndicator()`、`showTooltip()` | 渲染预设卡片、同步双模式控件状态、计算弹簧胶囊滑块坐标、全局边界自适应 Tooltip |
| **阶段一：预处理** | `runStage1()` | 保留透明通道的 $3 \times 3$ 双边保边滤波、边缘锐化、对比度与饱和度调整 |
| **阶段二：量化去杂** | `runStage2()`、`mergeCloseColors()`、`pruneRareColors()`、`removeSmallIslands()` | 5-bit 直方图加速的 CIELAB 加权 K-Means++ 聚类、护线去杂边、多遍 BFS 杂点吞并 |
| **阶段三：零缝隙矢量** | `runStage3()`、`simplifyPolyline()`、`buildBezier()` | 像素网格边界提取、共享弧段追踪与正反复用、尖角保护二次贝塞尔拟合与 SVG 序列化 |
| **历史栈与流水线** | `pushHistorySnapshot()`、`applyHistoryAt()`、`runPipeline(fromStage)` | 色板编辑撤销/重做（最多 $25$ 步）、分阶段增量重算与异步竞态丢弃 |
| **交互与导入导出** | `loadImage()`、`handleFile()`、`fitToViewport()` | 支持点击、全窗口拖拽、剪贴板粘贴图片，以及 SVG / PNG 导出 |

---

## 3. 核心状态机与数据流

### 3.1 `state` 核心字段约定
```javascript
state = {
  uiMode: 'wizard' | 'advanced',      // 当前界面模式
  activePresetId: 'high_fidelity_64', // 当前选中的预设 ID
  origW, origH,                       // 原图真实宽高（导出 SVG 严格以此为 1:1 尺寸）
  workW, workH,                       // 受 maxRes 限制后的内部工作分辨率
  originalImageData,                  // 缩放后的原图 ImageData
  preprocessedData,                   // 阶段一输出 ImageData
  labels: Int32Array,                 // 长度 workW * workH；-1 代表透明像素，0..N-1 代表色板索引
  palette: Array,                     // 色板对象数组：{ r, g, b, lab, hex, count, percent, regions, excluded }
  baseLabels, basePalette,            // 阶段二刚结束时的快照，供「重置色板」使用
  history: Array, historyIdx: Number, // 色板手动操作（合并/改色/剔除/清理极少色）的撤销/重做栈
  runId: Number                       // 递增任务令牌，用于丢弃过期异步任务
}
```

### 3.2 分阶段增量流水线（`runPipeline(fromStage)`）
为保证调参时的流畅度，系统按改动范围从指定阶段切入重算，避免无意义的重复计算：
* `fromStage = 1`：修改分辨率上限、去噪、锐化、对比度、饱和度或切换预设时触发（完整执行 Stage 1 → Stage 2 → Stage 3）。
* `fromStage = 2`：修改目标颜色数上限、去杂边、护线模式、极少占比忽略阈值、杂点过滤倍率或 $\Delta E$ 阈值时触发（复用 `preprocessedData`，执行 Stage 2 → Stage 3）。
* `fromStage = 3`：修改曲线简化容差、尖角保护阈值、按颜色分组开关，或在右侧色板中合并/改色/隐藏颜色时触发（复用 `labels` 与 `palette`，毫秒级重跑 Stage 3）。

---

## 4. 关键算法细节与工程防坑说明（重要）

后续接手维护时，以下 10 项底层机制已针对生产边界做过专项加固，修改时务必保留其约束：

1. **透明通道（Alpha）全流程隔离**
   * `alpha < 128` 的像素在阶段一滤波与锐化时直接跳过，防止透明区域默认的 `(0, 0, 0, 0)` 污染边缘颜色。
   * 阶段二中透明像素的 `labels[i]` 固定标记为 `-1`；阶段三构建边界边时，`top = -1` 或 `bot = -1` 均视为外部透明边界，从而天然输出透明背景 SVG，不会产生死黑底。
2. **千万像素无碰撞边哈希编码**
   * 在 `runStage3()` 的 $(W+1) \times (H+1)$ 像素网格中，每个顶点最多向右（水平边 `isVert = 0`）和向下（垂直边 `isVert = 1`）各引出一条边。
   * 边键统一编码为 `ek = minV * 2 + isVert`，彻底规避了大乘数拼接在超高分辨率下整数进位导致的哈希碰撞。
3. **开放共享弧段正反贝塞尔严格对称（零缝隙核心保证）**
   * `buildBezier()` 处理开放弧段时通过 `prevSharp` 状态标记，确保任意尖角后紧邻平滑点时均补齐 `L mid(p, c)` 再接 `Q c mid(c, nx)`，使 `arc.fwd` 与 `arc.rev` 在几何上严格镜像重合，杜绝相邻色块缝隙。
4. **四向交点左转贴内选边（防 8 字形自交路径）**
   * `runStage3()` 中所有有向弧均保持色块内部在前进方向左侧；在棋盘格四向交点通过 `pickNextArc()` 优先左转 `(inDy, -inDx)` 贴紧同色内部，将自触接点拆分为独立无自交闭环，提升 3D 切片器布尔兼容性。
5. **小孤立闭合色块防吞噬保护与透明外轮廓防啃缺口**
   * `simplifyPolyline()` 对 `closed === true` 的闭合环简化后，若剩余顶点数 $< 4$（即不足 $3$ 个独立角点），会强制回退保留原始多边形顶点；同时 `runStage3()` 会过滤 `fullClosed` 为空的路径，防止微小色块在简化后静默消失或虚增路径计数。
   * `removeSmallIslands()` 采用最多 $3$ 轮的收敛扫描，且当小色块同时邻接实色与透明像素（`-1`）时优先并入实色邻域，避免透明 PNG 外轮廓被啃出缺口；仅纯悬浮孤立杂点清除为透明。
6. **确定性聚类与最少 2 色保底**
   * `runStage2()` 使用固定种子 `mulberry32` PRNG 初始化 K-Means++，保证微调杂点或 ΔE 参数时色板稳定可复现。
   * `mergeCloseColors()` 与 `pruneRareColors()` 均保留至少 $2$ 种可见颜色，且自动跳过 `excluded` 隐藏色，防止高 ΔE 合并成纯色块或隐藏底色“复活”。
7. **热循环查表与零临时数组优化**
   * `runStage1()` 预计算 `BILATERAL_LUT` 指数查表消除千万次 `Math.exp()` 调用；锐化、去杂边与小岛 BFS 均改用标量偏移与预分配缓冲，消除逐像素临时数组 GC 抖动。
8. **对比滑块裁剪与分辨率自适应视口**
   * CSS 使用 `.layer-stack > canvas` 与固定像素尺寸的 `#canvasCompareLeft`，防止 `.compare-clip` 宽度变化压扁左侧原图；切换 `maxRes` 导致 `workW / workH` 变化时自动调用 `fitToViewport()`。
9. **异步竞态丢弃、防抖清理与 Blob 安全导出**
   * `runPipeline()` 入口先清除残留 `debounceTimer`，并生成递增局部常量 `const myRun = ++state.runId`，在每个 `await nextFrame()` 断点后校验 `if (myRun !== state.runId) return;`。
   * SVG 与 PNG 导出统一使用 `Blob` + `URL.createObjectURL()` 并延迟 `1000ms` 回收，规避大图 `toDataURL` 超过浏览器链接长度限制导致静默下载失败。
10. **Pointer Events 触屏兼容与历史栈一致性**
    * 画布平移、对比滑块与单击取色采用 Pointer Events，兼容鼠标/触屏/手写笔；撤销/重做与重置色板同步还原 `prunedColorsCount`。

---

## 5. 常见二次开发扩展指南

### 5.1 如何新增一套场景预设？
1. 在 `<script>` 顶部的 `PRESETS` 数组中添加一个对象，包含 `id`、`category`（`'fidelity' | 'anime' | 'flat'`）、`emoji`、`name`、`tag`、`desc`、`s`（参数对象）、`promptZh` 与 `promptEn`。
2. **重要检查**：若新预设的 `s.maxRes` 使用了新的分辨率数值（例如 `'2000'`），**必须同步在 HTML 的 `<select id="maxRes">` 中添加对应的 `<option value="2000">`**，否则下拉框无法匹配该值会导致 `parseInt` 异常。

### 5.2 如何新增一个高级模式参数？
1. 在 `#advancedView` 对应的阶段手风琴面板中添加 `.ctrl-row` 结构，并绑定 `data-tip="newParamKey"`。
2. 在 `TOOLTIPS` 字典中补充 `newParamKey: { title, what, effect, tip }` 悬浮说明。
3. 在事件绑定区将该控件 ID 加入对应阶段监听数组（Stage 1 / Stage 2 / Stage 3），并在 `applyPreset()` 与 `syncControlsUI()` 中补全读写与数值格式化逻辑。

### 5.3 如何调整输出 SVG 的物理单位或元数据？
* 定位至 `runStage3()` 函数末尾的 `svgStr` 模板字符串（约第 3131 行）。当前导出格式为原生像素尺寸 `width="${outW}" height="${outH}" viewBox="0 0 ${outW} ${outH}"`。如需写入自定义元数据（如 `<metadata>` 标签记录预设名与色数），可直接嵌入该模板中。

---

## 6. 已知限制与后续演进建议

1. **超大图主线程耗时（Web Worker 化）**：当前阶段一至阶段三均运行在浏览器主线程（通过 `nextFrame()` 分段让出渲染帧）。若用户频繁导入 $3000\text{ px}$ 以上大图并选择「原始分辨率 + 64 色」，建议后续将 `runStage1`、`runStage2`、`runStage3` 封装进内联 `Blob` Web Worker，实现主线程 $60\text{ fps}$ 零阻塞。
2. **耗材 LUT 固定色板吸附**：目前阶段二采用图像自适应 CIELAB 聚类；后续可支持导入 Lumina Studio 的耗材色卡（HEX / JSON），在阶段二直接跳过 K-Means，将所有像素映射到用户实际拥有的耗材颜色集。
3. **多图批量队列转换**：目前一次处理单张图片；可基于现有纯函数管线扩展批量队列模式，循环执行 `Stage 1 -> Stage 2 -> Stage 3` 并打包导出。