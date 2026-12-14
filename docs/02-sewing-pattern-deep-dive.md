# Sewing Pattern 专题：表示、生成与缝合

> 本文档整理自 2025–2026 公开文献（arXiv / ACM TOG / SIGGRAPH / CVPR / ICCV / IJCAI / WACV），
> 是本仓库两个版型 demo 的理论背景。

## 1. 版型是什么：数据结构

一件成衣 = 若干 **panel（2D 裁片）** + **stitch / seam（缝合关系）** + 面料物性 + 放码规则。
把它写成伪数据结构：

```
Garment = {
  panels: [                          // 数量可变（3 片到 30+ 片）
    { outline: [edge, edge, ...] }   // 封闭边环
  ],
  edges: {
    type:   line | bezier2 | bezier3 | arc,
    params: 起点/控制点/圆弧参数        // 连续数值
  },
  stitches: [                        // 拓扑核心
    { edge_a, edge_b,
      方向标志, 多边连接 }             // 缝反了仿真会穿插
  ],
  附着约束 / 放码规则
}
```

机器学习的三个难点：

1. **panel 数量可变** → 序列长度不定、图结构不定；
2. **边参数连续、缝合关系离散**——两种数据混在一个对象里；
3. **硬约束极多**（缝合边等长、方向配对），生成模型随手一画就是非法版型。

## 2. 四条神经网络编码路线（2024–2026 核心分歧）

| 路线 | 代表工作 | 表示 | 优势 | 短板 |
|---|---|---|---|---|
| R1 序列/边令牌 | SewingGPT → AIpparel → GarmentDiffusion → GarmentGPT | 版型序列化为 token | 对接 LLM，支持补全/编辑 | 慢、数值误差累积 |
| R2 栅格/几何图像 | GarmentImage, GarmageNet | 多通道网格 / 每片一张几何图像 | 跨拓扑连续、可插值 | 需编解码器、可能非法 |
| R3 程序/DSL | GarmentCode → ChatGarment, Design2GarmentCode | 参数化程序（~900 token） | **解码端保证合法** | 表达力受模板限制 |
| R4 潜空间 | SewingLDM, SewFusion | 自编码潜向量 / codebook | 快（亚秒级） | 语义不可解释 |

关键实验（未见拓扑版片 IoU）：槽位式解码 0.31 / query 式 0.43 / **栅格编码 0.81**——
表示方法本身的影响大于模型架构。

## 3. 缝合预测：从附属品到一级公民

- 早期：缝合标签是生成模型顺带输出的 token。
- **AutoSew**（WACV 2026）：GNN + 可微最优传输，纯几何无语义，96% F1，支持多对多。
- **GarmageJigsaw**：点对点缝合，识别精度 99.16%。
- **True Seams**（2026）：预测工艺属性——缝份、缝线类型、贴边、边处理指令。

缝合的本质是**带约束的部分分配问题**，成熟管线为「生成拓扑草图 + 独立几何模块精定缝合」两段式。

## 4. 版型 → 3D：simulation-ready 四条件

1. 结构化版型 + 显式缝合（含方向标志）；
2. 合理 3D 初始布位（Style3D 布局预测 29.97 ms/件）；
3. 几何质量足以让仿真收敛；
4. 最好有可微仿真做闭环校正（Dress-1-to-3）。

布料物理三模型：质点-弹簧（快、视觉可信）/ FEM（准、慢）/ **PBD-XPBD（并行实时，工业主流）**——
本仓库 `demos/cloth-sim` 即为 XPBD 的最小实现。

## 5. 时间线

- **2022–2023 奠基**：NeuralTailor、GarmentCode、Sewformer
- **2024 生成**：SewingGPT（版型即 token）、GarmentCodeData（DSL 即数据集）
- **2025 表示革命**：AIpparel、GarmentDiffusion（100×）、GarmentImage、GarmageNet、SewingLDM
- **2026 收敛**：SewFusion（拓扑+几何分离）、GarmentGPT、AutoSew、True Seams

## 6. 开放问题

- 栅格/潜空间解码可能产出非法版型；
- DSL 表达力天花板（复杂立裁写不出来）；
- 缺「可仿真性」统一度量；
- 多对多/多层缝合数据稀缺（AutoSew 重标 1.8 万套）；
- **终极空白：全领域没有一篇论文给出「生成版型→工厂实产→质检通过」的闭环数据。**
