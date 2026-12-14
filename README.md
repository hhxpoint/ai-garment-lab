# ai-garment-lab

**AI × 服装：从多模态输入（图像 / 3D / 建模数据）逆向恢复缝纫版片（sewing pattern）与缝合信息（stitches）** —— 调研 + 可交互可视化实验场。

> **目标方向**：输入是图片、3D 扫描或建模数据，输出是可直接用于制造/仿真的
> **2D 版片集合 + 缝合关系**（GarmentCode `specification.json` 形态）。
> 这个方向（image/3D-to-pattern）做的人不多——Sewformer / ReWeaver / DressWild 一线，
> 是版型生成领域的"逆问题"蓝海。

## 🎬 Live Demos（动图均为真实录屏，点击标题直达源码）

### ★ [Pattern-from-Image](demos/pattern-from-image) —— 核心演示：图像 → 版片 + 缝合

<img src="assets/demo-pattern-from-image.gif" width="100%" alt="Pattern-from-Image 演示">

单步执行完整重建管线：**binarize → 边界行走 → DP 简化 → canonical 规范化 → 缝合推断 → 真值评测**。
右侧指标实时结算（合成输入 panel 100% / edge recall 100% / stitch F1 100% / L1 0.7px）。
算法参数全部可调（阈值/容差/匹配分数），可上传自己的图像。

### [Cloth Sim](demos/cloth-sim) —— XPBD 布料物理仿真

<img src="assets/demo-cloth-sim.gif" width="100%" alt="Cloth Sim 演示">

24×24 粒子网格，距离约束 Gauss-Seidel 迭代。**鼠标拖拽甩布**、风力、刚度可调；
三场景切换（悬挂/绕杆披挂/旗帜）。这就是 GarmentCodeData 给 11.5 万件服装做悬垂仿真的
求解器范式（Macklin & Müller XPBD）的最小可玩版。

### [Parametric T-Shirt](demos/parametric-tshirt) —— 参数化版型生成器

<img src="assets/demo-parametric-tshirt.gif" width="100%" alt="Parametric T-Shirt 演示">

GarmentCode「**版型 = 程序 + 参数**」范式的前端复刻：11 个滑杆（5 项人体测量 + 6 项设计参数）
实时重算 5 个版片，制版公式派生袖窿深/袖山高/领窝弧长，尺寸标注 + 面料面积 + SVG 导出。
改参数永远合法——因为版型是被计算出来的，不是被画出来的。

### [Pattern Viewer](demos/pattern-viewer) —— 版片 + 缝合可视化器

<img src="assets/demo-pattern-viewer.gif" width="100%" alt="Pattern Viewer 演示">

目标输出的检查工具：三套内置版型（T 恤/A 字裙/衬衫），**缝合关系虚线**悬停看详情，
面板点击查周长/边型，平铺/随机排列，画布平移缩放。

> 所有 demo **零依赖、纯前端、浏览器直开**：`git clone` 后双击 `demos/*/index.html`。

## 🎯 目标任务定义

```
输入: 图像 | 多视图 | 3D mesh / 点云 / 建模文件
输出: panels [2D 多边形版片]
      stitches [边对缝合关系 {edge_a, edge_b, 方向, 多边连接}]
      ↓ 可选下游
      GarmentCode spec → XPBD 布料仿真 → 3D 成衣
```

评测协议（与 Sewformer / AIpparel / AutoSew 论文同族）：
**Panel Acc**（版片数/匹配正确率）、**Edge Recall**（边还原率）、
**Stitch F1**（缝合对精确率/召回）、**Vertex L1**（几何误差）。

## 🔬 Pattern-from-Image 管线（核心 demo 的技术说明）

```
image ──binarize──> mask ──border walk──> contour ──DP simplify──> polygon panels
      ──canonical（方向统一/起点旋转/面板排序）──> 规范版片
      ──stitch infer（lenSim × dirAlign × exp(-dist/σ)，贪心一对一）──> 缝合对
      ──vs 真值──> Panel Acc / Edge Recall / Stitch F1 / Vertex L1
```

三个工程要点（都踩过坑才写下的）：

1. **Canonical 规范化是评测可比的前提**：轮廓跟踪给出的顶点顺序是任意的
   （起点/方向都不可控），不做规范化，预测和真值的边编号活在两个空间里。
2. **缝合打分要用物理直觉**：平铺版片上待缝合的边——等长、近似平行、相邻摆放
   （版师排料惯例）。位置权重过高的打分在平铺图上必然失效（缝合边本就分离摆放）。
3. **评测按几何而非索引匹配**：DP 简化会合并 3px 短边、整体平移边编号，
   几何位置才是稳定锚点（实测：索引匹配 F1=50%，几何匹配 F1=100%）。

这个沙盒是神经方法（Sewformer 两级 Transformer、ReWeaver 3D 缝线预测、
Dress-1-to-3 可微仿真闭环）的 **baseline 起点**：各阶段可替换为学习模型，
评价协议不变。

## 📚 Docs（调研文档）

| 文档 | 内容 |
|---|---|
| [01-ai-fashion-landscape.md](docs/01-ai-fashion-landscape.md) | AI × 服装全景：试穿（diffusion 三代范式）、打版、LLM Agent、世界模型、创业工作流 |
| [02-sewing-pattern-deep-dive.md](docs/02-sewing-pattern-deep-dive.md) | 版型专题：数据结构 → 四条神经网络编码路线 → 缝合预测 → simulation-ready |
| [03-garmentcode-case-study.md](docs/03-garmentcode-case-study.md) | GarmentCode 专项：编程模型、GCD 数据管线、生态（ChatGarment / Design2GarmentCode / AIpparel）、工程坑 |
| [04-research-notes-image-to-pattern.md](docs/04-research-notes-image-to-pattern.md) | 逆向方向论文笔记：Sewformer / ReWeaver / DressWild / AutoSew 方法拆解与指标 |

## 🔗 关键上游资源

- [GarmentCode](https://github.com/maria-korosteleva/GarmentCode) (ETH, MIT) — DSL 本体，`pip install pygarment`
- [GarmentCodeData](https://igl.ethz.ch/projects/GarmentCodeData/) — 11.5 万套版型数据集
- [官方在线 Configurator](https://garmentcode.ethz.ch/) — 浏览器版参数化设计器
- [AI 智能制版 Playground](https://kokomo.xs3ds.com/) — Design2GarmentCode 的 LLM 制版 demo（中文）
- [ChatGarment](https://chatgarment.github.io/) / [AIpparel](https://georgenakayama.github.io/AIpparel/) / [GarmageNet](https://arxiv.org/abs/2504.01483) — LLM×版型三代论文

## Roadmap（对准目标任务）

- [x] 经典 CV baseline（`pattern-from-image`，动图见上）
- [ ] 真实图像输入（照片 → 分割 → 管线，处理噪声/遮挡/弯曲）
- [ ] 3D 输入（mesh/点云 → 展平 → 版片，参考 ReWeaver/DressWild）
- [ ] 缝合推断升级：贪心 → GNN + 最优传输（AutoSew 路线）
- [ ] 神经管线：Sewformer 式两级 Transformer（需训练数据，GCD/SewFactory 起步）
- [ ] 闭环：版型 → XPBD 仿真 → 与输入图像比对（Dress-1-to-3 式可微校正）

## License

MIT
