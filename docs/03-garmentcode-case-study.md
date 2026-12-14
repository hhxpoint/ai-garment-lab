# GarmentCode 专项：一个 ETH DSL 的基础设施化

> 来源：ETH 官方仓库（maria-korosteleva/GarmentCode @ d449629）、CHANGELOG、论文 PDF、GCD v2 官方文档、PyPI。
> `demos/pattern-viewer` 与 `demos/parametric-tshirt` 是本 DSL 思想的最小前端复刻。

## 1. 定位

GarmentCode（Korosteleva & Sorkine-Hornung，SIGGRAPH Asia 2023，MIT License，559★）：

- **把版型变成合法可执行的程序**：面向对象编程进服装——组件封装几何、语义接口抽象缝合，
  构造器自动维护合法性，是唯一在解码端保证正确的表示路线；
- **参数化 = 免费的 made-to-measure**：同一程序 + 不同人体 YAML = 适配版型；
- **「DSL 即数据集」**：GarmentCodeData（ECCV 2024）从程序空间采样出 11.5 万套版型+仿真+渲染。

四重身份：数据源、评测协议、合法性保证器、LLM 目标语言。

## 2. 编程模型（pygarment 2.0.2）

| 对象 | 是什么 | 关键点 |
|---|---|---|
| `Panel` | 一片 2D 布料 | edges 边环 + interfaces；`top_center_pivot()` / `center_x()` |
| `Edge` 系 | 几何基元 | `Edge` / `CurveEdge` / `CircleEdge` / `EdgeSequence`；`EdgeSeqFactory.from_verts()` |
| `Interface` | 可缝合的一段边 | **语义缝合核心**：上层只认接口名；`ruffle` 抽褶系数（1=无褶） |
| `Stitches` | 连接两个接口 | 多边对多边、抽褶；v2 起缝合方向显式指定 |
| `MetaGarment` | 顶层组件 | 按 design dict 实例化 upper/bottom/waistband |

标准流程：

```python
from assets.garment_programs.meta_garment import MetaGarment
from assets.bodies.body_params import BodyParameters

body   = BodyParameters('./assets/bodies/mean_all.yaml')     # ~26 项测量
design = yaml.safe_load(open('./assets/design_params/t-shirt.yaml'))['design']

piece   = MetaGarment('t-shirt', body, design)
pattern = piece.assembly()          # → VisPattern
pattern.serialize(out_dir, to_subfolder=True, with_printable=True)
```

输出 `<name>_specification.json`：panels + 2D 边环 + 3D placement + stitches + panel_order——
下游所有学习任务的事实交换格式。

## 3. GarmentCodeData 管线

```
Body 采样(CAESAR 1700 扫描 → PCA → 5000 体型, ±15° A-pose)
  → Design 采样(默认值概率 p_i + 人体对齐约束)
  → GarmentCode 程序执行(版型)
  → Box Mesh(边 ~1cm 采样 + CGAL Delaunay, 缝合边按较大顶点数统一)
  → XPBD 悬垂(Warp: 自碰撞/无重力首帧/静止判定/附着约束)
```

三处工程克制：设计参数对齐人体（穿得上）、缝合边留抽褶裕量、保留原始边长让仿真收缩（物理真实缝合）。

## 4. 生态：三个 LLM 方案

| 方案 | 核心设计 | 结果 |
|---|---|---|
| ChatGarment (CVPR 2025) | 浮点不逐位生成：`<ENDS>` embedding → MLP → 76 个数值；GarmentCodeRC 900→350 token | 图/文→版型+编辑+材质推断 |
| Design2GarmentCode (CVPR 2025) | LMM 答多选题 + 浮点量化为整数 token（122 token） | **100% SSR**（DressCode 84% / Sewformer 65%） |
| AIpparel (CVPR 2025 Highlight) | 离散 token 交叉熵 + 连续参数 L2 双头 | GCD-MM 上 panel acc 85.2% |

## 5. 工程事实速查

- Python 3.9 锁定、`numpy<2`、仿真需自建 `NvidiaWarp-GarmentCode` 分支；
- `assets/` 服装程序不在 pip 包内，需从 repo 根导入；
- 验证只有三层 `is_self_intersecting()` + 仿真日志，无统一 validate CLI；
- 版本线：1.0.0 (2023-10) → GCD 首发 (2024-05) → 2.0.0 (2024-08) → GCD v2 (2024-09) → 2.0.2 (2025-04)；
- 在线体验：`garmentcode.ethz.ch`（官方 configurator）、`kokomo.xs3ds.com`（Design2GarmentCode 中文 Playground）。

## 6. 局限

DSL 表达力天花板（复杂立裁写不出）；标准体型训练分布；GCD 材质简单（3 种）；
下游模型继承 GCD 分布偏差（隐形水源污染链）。

> 一句话：谁能让版型表示既保住合法性保证、又跳出模板天花板，谁拿下一张门票。
