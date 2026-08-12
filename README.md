# 3D 打印机 · 原理图 / 透视图

一个基于 **Three.js** 的 FDM 床式 3D 打印机交互式 3D 展示。半透明结构 + 可拆分爆炸视图 + 打印动画。

> A Three.js interactive visualization of an FDM (bed-slinger) 3D printer — semi-transparent structure, exploded schematic view, and a live printing animation.

## ✨ 功能特性

- **🔧 可拆分爆炸视图** — 拖动「分解」滑块把整机沿装配方向拆开，或点「一键拆分 / 合并」
- **🏷️ 部件标注** — 10 个中文标注 + 引线，随部件一起运动/拆分
- **🎬 打印动画** — 打印头 X 向往复、龙门随打印高度抬升、打印件逐层生长
- **👁️ 全透视 X-Ray** — 一键透视整机内部结构
- **🖱️ 自由交互** — 拖拽旋转 / 滚轮缩放 / 右键平移 / 自动旋转

## 🚀 运行

直接用浏览器打开 `index.html` 即可（需要联网，Three.js 从 CDN 加载）：

```bash
open index.html
```

或启用 GitHub Pages 后访问 `https://<username>.github.io/3d-printer/`。

## 🧩 技术栈

- [Three.js](https://threejs.org/) `0.160.0`（ES Module + import map，CDN 加载）
- OrbitControls — 相机控制
- CSS2DRenderer — 部件标注标签

## 📄 文件结构

```
.
├── index.html   # 全部逻辑（场景、模型、动画、交互）
└── README.md
```

## 📝 说明

- 单位为毫米，Y 轴向上，模型为示意性建模（非精确尺寸）。
- 半透明机架默认可见内部结构；「全透视 X-Ray」会进一步降低所有材质不透明度。
