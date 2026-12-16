# `vintage-steampunk` 风格指南：羊皮纸 × 蒸汽朋克分层架构图

基准图：`../assets/vintage-steampunk/reference.png`（2047 × 1152，约 16:9 横版；MySQL 分层架构成图）。
本文件沉淀该风格的视觉规律、可复用提示词模板与构图规则。风格的适用范围与选型理由见 `style-registry.md`。

## 目录
- [1. 视觉要素拆解](#1-视觉要素拆解)
- [2. 配色与材质](#2-配色与材质)
- [3. 构图与符号编码](#3-构图与符号编码)
- [4. 文字与标注规范](#4-文字与标注规范)
- [5. 可复用提示词模板（英文）](#5-可复用提示词模板英文)
- [6. 负面约束](#6-负面约束)
- [7. 出图参数建议](#7-出图参数建议)

## 1. 视觉要素拆解

整体定位：**中世纪手抄本插画 × 蒸汽朋克工程蓝图 × 建筑剖面图** 的混合体，
用一座"机械建筑"隐喻软件系统的分层结构。

- **纸张基底**：做旧羊皮纸 / 老图纸质感，暖米色（cream / parchment），边缘为不规则撕边或毛边，纸面有轻微污渍、年代感阴影，但保持干净可读。
- **绘画媒介**：钢笔淡彩（pen-and-ink line art + muted watercolor wash）。墨线为深灰黑、略带手绘抖动与交叉排线阴影；颜色以低饱和度薄涂晕染，不做厚涂。
- **装饰母题**：
  - 石砌基座、砖墙拱券、木梁柱与斜撑（对应"基础设施 / 地基"）；
  - 铁齿轮、管道、铆钉、金属支架（对应"机械联动 / 模块协作"）；
  - 羊皮卷、放大镜、书本、公文柜、网络节点图等小图标，每个功能组件配一个具象符号；
  - 顶部标题用丝带横幅（ribbon banner）承载，横幅正中央配一个纹章式小饰件（可随主题替换，如数据库圆柱、钥匙、星盘、盾牌）；
  - 细实线尺寸标注线、引出线与刻度箭头，模仿建筑施工图 / 蓝图的标注语言。
- **气质**：复古、沉静、手作感；技术内容通过物理机械装置被"翻译"成可见结构，而非现代扁平 UI。

## 2. 配色与材质

| 角色 | 参考色（大致） | 用途 |
| --- | --- | --- |
| 纸张底 | 暖米白 `#f4ecd9` / `#efe5cf` | 全幅背景、留白 |
| 墨线 | 深灰黑 `#3a3632` | 轮廓、标注线、文字 |
| 主色 1：灰青 / 鼠尾草蓝 | `#9db8b4`、`#7fa3a0` | 一侧结构、金属构件、主图标 |
| 主色 2：砖红 / 陶土 | `#c08a76`、`#b4715f` | 另一侧结构、强调箭头、联动齿轮 |
| 辅助：木棕 / 石灰 | `#a98f77`、`#c9c2b4` | 梁柱、石基座 |
| 点缀：低饱和青绿光 | `#9fd8d2` | 节点网络、数据流发光点（面积要小） |

规则：饱和度整体压低，色彩只用于区分区域与流向；禁止高饱和霓虹色、纯黑硬阴影、塑料反光。

## 3. 构图与符号编码

标准构图（自上而下分层，基准图为 4 层，可按系统实际伸缩为 3–4 层）：

1. **顶层 · 接入 / 功能层（Top）**：对外能力或接入组件，画在木梁平台上；每个组件配一台"小机器"或具象物件，组件间用管道、齿轮、箭头连接。
2. **上层核心 · 服务 / 处理层**：核心处理流水线，画成串联的多工位机械装置；工位之间由管道和啮合齿轮衔接，流向箭头沿流水线方向。
3. **下层核心 · 抽象 / 引擎层**：可插拔或可替换的模块组，用导轨、抽屉式模块、啮合齿轮环表达模块边界与协作关系。
4. **底层 · 存储 / 基础层（Bottom）**：石砌基座，放置文件、数据库、日志、节点网络等基础能力；可用一根粗向上箭头表达"自底向上支撑"。
5. **标注体系**：
   - 左侧：分层名称（英文层名 + 中文层名，如 `Layer 1 (Bottom): File System 文件存储层`）；
   - 右侧：架构语义标注（如 Client Access / Query Processing / Storage Abstraction / Physical Foundation）；
   - 组件上方：英文技术名词标签；
   - 流向：细曲线箭头、砖红色强调箭头表示数据 / 控制流向。

母题可随主题替换：纹章饰件、核心图标按领域调整；齿轮、拱券、羊皮卷、管道等通用母题保留。

## 4. 文字与标注规范

- **标题**：丝带上的衬线字体（serif），深墨色；格式 `English Title`，可保留中文副标题。
- **组件标签**：英文技术名词为主，手写感无衬线 / 衬线小字；分层标签采用**英文 + 中文**双语，与基准图一致。
- **文字量克制**：每图标题 1 行、组件标签 ≤ 12 个、层标签 2–4 个；标签短而准，避免长句，以降低模型生成乱码的概率。
- **乱码处理**：若生成图出现伪文字 / 错字，优先用图生图或局部编辑重绘标签区域；不要让模型在小字里塞长段落。

## 5. 可复用提示词模板（英文）

将 `{{...}}` 替换为本次内容；固定风格段落（STYLE BLOCK）保持不变。

```text
[STYLE BLOCK]
Hand-drawn pen-and-ink illustration with muted watercolor wash, vintage medieval
manuscript meets steampunk engineering blueprint on aged parchment paper (warm cream
parchment background, torn deckled edges, subtle paper stains). Desaturated palette:
sage teal-blue, dusty brick red, warm wood brown, stone gray, ink-dark line work, with
small muted cyan glow accents. Cross-hatched pencil shading, thin architectural dimension
lines and leader arrows, ribbon banner title with a small heraldic emblem, gears, pipes,
stone arches, wooden pillars, scrolls and small hand-drawn icons. Calm, retro, crafted
look; no photorealism, no modern flat UI.

[CONTENT BLOCK]
A layered architectural section drawing of {{SYSTEM_NAME}}:
- Top access/functional layer: {{TOP_LAYER_COMPONENTS_AND_FLOWS}}
- Upper core service/processing layer: {{SERVICE_LAYER_PIPELINE}}
- Lower core abstraction/engine layer: {{ENGINE_OR_ABSTRACTION_MODULES}}
- Bottom foundation/storage layer: {{FOUNDATION_STORES_AND_DATA}}
Title on the top ribbon: "{{TITLE}}". Component labels in concise English, layer labels
bilingual English + Chinese: "{{LAYER_LABELS}}". Encode each component as a physical
contraption or icon; connect components with pipes, meshing gears and flow arrows;
mark data flow with a few brick-red arrows; annotate layers on the left side and layer
semantics on the right. 16:9 landscape, clean legible short labels, balanced spacing
like an architectural blueprint.
```

## 6. 负面约束

不要出现：霓虹 / 赛博朋克高光、3D 渲染、金属镜面反射、现代扁平风界面与对话框、
高饱和纯色、粗重卡通描边、照片质感、杂乱背景、大段模糊伪文字、深色背景。

## 7. 出图参数建议

- 比例：16:9 横版（基准图 2047×1152；可用 1920×1080 或同等比例）。
- 首选路径：图生图 / 参考图风格迁移，以 `assets/vintage-steampunk/reference.png` 作为风格参考，
  指令强调"保持风格、纸张、配色、线条语言与标注体系不变，仅替换架构内容"。
- 纯文生图路径：使用第 5 节完整模板；STYLE BLOCK 必须完整保留。
