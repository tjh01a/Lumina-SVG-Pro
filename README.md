# Lumina SVG 工坊 Pro (Lumina SVG Studio Pro)

> 零依赖纯前端双擎位图转 SVG 净化与精修工具 — **全局智绘 × 区域精修 (RAG) × 前置 PS 位图修图**，专为多材料 3D 打印叠色切片打造。
>
> Zero-dependency, offline-ready, dual-engine bitmap-to-SVG studio featuring PS pre-retouching, CIELAB quantization, zero-gap shared-arc vectorization, and RAG regional refinement.

## 📥 下载最新版本

- **推荐下载**：前往 [Releases (Latest)](https://github.com/tjh01a/Lumina-SVG-Pro/releases/latest) 直接下载单文件 `lumina_svg_pro.html`（双击即可 100% 离线运行）。

## 核心特性

- **100% 零依赖 · 离线可用**：单文件 HTML/CSS/JS（无外部字体、CDN 或后端依赖），双击 `index.html` 即可运行，数据全程留在本地浏览器。
- **4 步逐步解锁向导流**：导入图片 → 前置 PS 位图修图（可选） → 矢量处理与精修 → 导出 SVG / PNG。
- **前置 PS 位图修图工坊**：内置 10 套场景预设与 LUT 高速预处理引擎（保边表面模糊、暗部提亮与 S 曲线对比、四方向双侧法向谷值轮廓加深与亮线/白边加固），支持原分辨率导出修图 PNG。
- **双引擎矢量化架构**：
  - **Engine A · 全局智绘**：内置 12 套场景预设（含向导/专业双视图）与 AI 修图提示词，支持保边去噪、无光晕 Shock Filter 边缘收紧、边缘降权显著性 OKLab K-Means++ 量化（线性光加权均值）、全向 8 邻域 + 2px 跨步抗锯齿净边、色差亲和护线小岛过滤、ΔE 相近色合并、色板历史撤销/重做，以及**端点锁定亚像素 Taubin 松弛 + 多尺度真角点 + 对称 Philip Schneider 三次贝塞尔零缝隙矢量化**。
  - **Engine B · 区域精修（RAG）**：先构建高保真矢量拓扑底稿，支持网格切块（1×1 ~ 12×12 等比或非对称）、智能大区聚类与手动画框重点区，动态 RAG 实时更新质心与邻接边权、多信号视觉显著性自动配参，以及持久化的手动合色映射；新增 **3D 打印大片化（关 / 轻 / 中 / 强）**（骨架保护多数投票消雪花 + 形状/对比度感知并岛 + 禁止区域精修造新色 + 全局色数硬上限）与 **Lumina 真·LUT 叠色感知（方法 5）**（零依赖直接导入本机 `.npy` / `lumina_lut.json`，按 5 层配方汉明距离稳层合并，并提供 `L1~L5` 单层光学切片直看预览）。
- **高效交互与对比**：5 种画布视图（对比滑块 / 最终 SVG / 清洗或底稿 / 原图 / 线框）、禅意全屏、按住空格看原图、剪贴板粘贴、全窗口拖拽导入、吸管定位与多色合并、快捷键操作与内置程序化测试样图。

## 快速开始

1. 直接用浏览器打开 [`index.html`](./index.html)（或部署至 GitHub Pages 在线访问）。
2. 拖入 / 粘贴图片，或点击顶栏 **「✨ 测试样图」** 立即体验。
3. 按左侧 4 步向导完成可选 PS 修图与矢量化，最后一键导出零缝隙 SVG、净化 PNG 或复制 SVG 源码。

## 快捷键

| 快捷键 | 功能 |
| :--- | :--- |
| `Ctrl / ⌘ + V` | 粘贴剪贴板图片 |
| `1 ~ 5` | 切换 5 种画布视图 |
| `Space`（按住） | 临时查看原图 |
| `F` | 禅意全屏画布 |
| `0` | 适应画布窗口 |
| `Ctrl / ⌘ + Z` / `Ctrl / ⌘ + Shift + Z` | 全局色板撤销 / 重做 |
| `H` | 显示 / 隐藏区域精修分区线与标签 |
| `↑ / ↓` | 选中区域拉条微调 ±1% |
| `Shift` / `Esc` | 区域多选 / 退出框选模式 |
| 双击对比手柄 | 对比滑块居中 |
| `?` | 打开快捷键面板 |

## 项目结构

```text
.
├── index.html   # 单文件完整应用（Lumina SVG 工坊 Pro）
├── README.md    # 项目说明文档
└── .gitignore   # Git 忽略规则
```

## 浏览器兼容性

支持所有现代桌面浏览器（Chrome / Edge / Firefox / Safari）。建议在较新版本 Chrome 或 Edge 上获得最佳大图矢量化性能。
