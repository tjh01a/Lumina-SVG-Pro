# 流光矢绘 · Lumina SVG Studio

> **流光矢绘 (Lumina SVG Studio)** — 零依赖纯前端图像净化与零缝隙矢量化工具，专为多材料 FDM 3D 打印叠色切片软件（Lumina Studio 2 / Lumina-Layers）打造。  
> **Zero-Dependency, Zero-Gap Bitmap-to-SVG Purifier & Vectorizer** built for multi-material FDM 3D printing color-layering workflows.

---

## ✨ 核心特性 | Key Features

- **纯前端离线运行 (Zero-Dependency Single-File App)**  
  无需 Node.js、无需构建工具、无需后端或外部 CDN，直接用浏览器双击打开 `lumina_svg_3.html` 即可离线使用。
- **三阶段增量处理管线 (3-Stage Incremental Pipeline)**
  1. **预处理 (Preprocessing)**：保留透明通道的 $3 \times 3$ 双边保边滤波、边缘锐化、对比度与饱和度调节。
  2. **量化去杂 (Quantization & Denoising)**：5-bit 直方图加速的 CIELAB 加权 K-Means++ 聚类、护线去杂边、极少杂色自动忽略与多遍 BFS 杂点吞并。
  3. **零缝隙矢量化 (Zero-Gap Vectorization)**：基于共享弧段拓扑（Shared-Arc Topology）的像素网格边界提取、尖角保护二次贝塞尔拟合，输出相邻色块 100% 零白缝的 1:1 像素尺寸 SVG。
- **双模式工作台 (Dual-Mode Studio UI)**  
  - **小白引导模式**：内置 12 套场景预设（高保真、二次元、扁平插画等），3 步快速出图，附带中英双语 AI 前置修图提示词。  
  - **高级调参模式**：15 项精细参数实时微调，支持悬停说明书、画布缩放平移、智能色板合并/改色/剔除与 25 步撤销重做。
- **透明通道全流程隔离 (Full Alpha Isolation)**  
  透明区域不参与滤波与聚类，天然输出透明背景 SVG，避免边缘黑边或灰边污染。

---

## 🚀 快速开始 | Quick Start

1. 下载或克隆本仓库：
   ```bash
   git clone https://github.com/tjh01a/Liuguang-Lumina-SVG.git
   ```
2. 直接双击打开 [`lumina_svg_3.html`](lumina_svg_3.html)（支持 Chrome 90+、Edge 90+、Firefox 90+、Safari 15+）。
3. 拖入、粘贴（`Ctrl+V`）或点击上传 JPG / PNG / WEBP 图片，选择预设或微调参数，即可一键导出 1:1 零缝隙 SVG 或 PNG。

---

## 📁 文件说明 | Repository Structure

| 文件 | 说明 |
| :--- | :--- |
| `lumina_svg_3.html` | 主程序单文件源码（完整 HTML / CSS 设计系统 / ES2020 图像处理与矢量化引擎） |
| `index.html` | 静态托管入口跳转页（适配 GitHub Pages 直接访问） |
| `lumina_svg.md` | 项目技术架构与工程交接文档（状态机、增量流水线、算法防坑说明与二次开发指南） |
| `README.md` | 项目中英文介绍文档 |
