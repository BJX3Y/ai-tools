# `bold-block-diagram` 风格指南：粗描边块状企业架构 / 流水线信息图

基准图：
- `../assets/bold-block-diagram/reference.png`（2047 × 1152，16:9；MySQL 请求处理与持久化闭环架构成图，对应版式 A；版式 B 编号流水线见指南第 3 节）。

本风格面向**项目整体架构图与流程图**：结构硬朗、信息密度较高、可读性优先，适合研发交付、团队协作、闭环反馈、阶段步骤类的企业内部汇报材料。适用范围与选型理由见 `style-registry.md`。

## 目录
- [1. 视觉要素拆解](#1-视觉要素拆解)
- [2. 配色与材质](#2-配色与材质)
- [3. 构图与两种典型版式](#3-构图与两种典型版式)
- [4. 文字与标注规范](#4-文字与标注规范)
- [5. 可复用提示词模板（英文）](#5-可复用提示词模板英文)
- [6. 负面约束](#6-负面约束)
- [7. 出图参数建议](#7-出图参数建议)

## 1. 视觉要素拆解

整体定位：**新粗野主义（neo-brutalist）块状信息图**：卡片 / 模块用粗黑边框 + 硬偏移黑投影贴在浅米色底上，色块平涂、无渐变，箭头与分组边界用粗黑线，整体像一块块贴上去的标签贴纸，结构一目了然。

- **背景**：浅米白 / 暖灰白（`#f7f5f0` 左右），纯色无纹理；不做羊皮纸、不做纯白冷底。
- **绘画媒介**：二维平面块状图；矩形模块为主，直角或极小圆角；粗黑描边（4–6px 观感）；每个卡片带固定方向的硬边黑色偏移投影（贴纸 / 卡片抬起效果）；无水彩、无排线、无柔和渐变、无写实阴影。
- **形状语言**：
  - 分组区域：黑边或彩边大框，顶部一条彩色标题栏（白字加粗）；
  - 模块卡片：白底黑边 + 同风格偏移投影；标签放在彩色小胶囊 / 黑色胶囊（白字）里；
  - 连接：粗黑直角折线箭头；闭环回流用底部横贯的粗黑线条 + 黑色标签胶囊；
  - 编号阶段：等宽竖列，列头为大编号 + 阶段名，列内堆叠白色步骤卡片。
- **图标**：简单平面 glyph，白色置于纯色小方块 / 圆角方块上；同类图标尺寸与线宽统一。
- **气质**：正式、清晰、信息结构化；偏工程与流程汇报，不追求手绘温度或产品插画感。

## 2. 配色与材质

| 角色 | 参考色（大致） | 用途 |
| --- | --- | --- |
| 描边 / 箭头 / 胶囊文字 | 纯黑 `#171717` | 边框、投影、粗箭头、黑色标签条、标题文字 |
| 皇家蓝 | `#2456d6` / `#2f6bff` | 主分组栏、重大模块、编号阶段列、图标方块 |
| 薄荷绿 | `#7fd8a8` / `#86e0b0` | 次分组、Agent / 角色卡片、状态标签 |
| 明黄 | `#f7d948` | 资产沉淀条、强调阶段列、高亮横条 |
| 警示红 | `#e8564b` | HITL / 人工卡点 / 首期切入点等强调胶囊 |
| 卡片底 | 白 `#ffffff` | 模块卡片、步骤卡片 |
| 浅米底 | `#f7f5f0` | 全幅背景 |

规则：蓝 / 绿 / 黄承担分组与阶段区分，红只用于少数强调点；色块平涂不加渐变与光泽；黑色是最强结构色，优先保证边框、箭头、标签条的一致性。

## 3. 构图与两种典型版式

### 版式 A：项目整体架构 / 反馈闭环

1. **标题**：顶部加粗大标题（黑色粗无衬线），可含主语 + 闭环 / 架构关键词。
2. **左侧输入分组**：堆叠 2–4 张来源卡片，每张含图标方块 + 名称；强调项用红色胶囊标注（如"首期切入点"）。
3. **中央核心分组**：彩色标题栏大框，内部放角色 / Agent / 模块卡片；卡片间用黑色箭头连接，箭头上标注关系（咨询 / 排障 / Bug / 需求等）。
4. **右侧结果分组**：大块彩色模块（如交付系统），内部大图标 + 名称；输入 / 输出可用黑色小胶囊列出要点。
5. **闭环回流**：底部一条横贯粗黑回流线，黑色胶囊标注"结果回流 / 状态同步"；最底部通栏色条（黄或黑）列出过程资产 / 关键词，竖线分隔。

### 版式 B：编号阶段流水线

1. **标题**：顶部加粗标题（如"XX 研发交付流水线"）。
2. **阶段列**：5–7 个等宽竖列自左向右排列；列头为大号白色编号 + 阶段中文名（蓝 / 绿 / 黄交替）；列内自上而下堆叠步骤卡片，卡片含图标 + 步骤名。
3. **人工卡点**：HITL / 人工 Review 类步骤用红色胶囊单独标出；自动化 / 智能体步骤可用绿色或黄色标签区分。
4. **输出列**：流水线末端独立"交付输出"列，列内列产出物卡片。
5. **闭环回流**：底部横贯粗黑回流线，黑色胶囊标注回流对象（如"回流 XX：状态同步与反馈"）。

### 与其他风格的边界

- 表达**垂直分层与支撑关系**、复古工程蓝图质感 → `vintage-steampunk`；本风格不画齿轮、拱券、石基座与丝带横幅。
- 表达**轻松产品感的单向工序隐喻**、需要传送带意象 → `conveyor-pipeline`；本风格不画传送带、滚轮支架，配色也不走柔和粉彩。
- 表达**宣讲对比、卡通角色与收益徽章** → `handdrawn-pitch`；本风格不用手绘抖动线条、卡通人物与蜡笔淡彩。
- 本风格适合卡片化、编号化、带责任分工与闭环回流的架构 / 流程；拓扑网络、时序并发、精确比例图表仍不适用。

## 4. 文字与标注规范

- **标题**：粗黑无衬线，顶部居中或居左；一行说清对象 + 结构（架构 / 闭环 / 流水线）。
- **分组标题**：彩色标题栏内白色加粗；模块卡片内标签为黑色常规字，配图标。
- **阶段编号**：列头大编号 + 阶段名；步骤名短名词短语；一卡一步。
- **标签胶囊**：黑色胶囊白字用于关系 / 输出要点；红色胶囊只标人工卡点或关键切入点；同一图红色 ≤ 2 处。
- **文字量克制**：模块 / 步骤卡片 ≤ 15 张；每卡文字 ≤ 12 字；箭头关系标注 ≤ 6 字；避免在卡片内放长段落。出现伪文字时局部重绘标签区。
- **对齐**：同一版式内卡片宽高、箭头线宽、胶囊样式保持统一；阶段列等宽、步骤卡片左对齐。

## 5. 可复用提示词模板（英文）

将 `{{...}}` 替换为本次内容；固定风格段落（STYLE BLOCK）保持不变。版式 A / B 二选一，CONTENT BLOCK 对应替换。

```text
[STYLE BLOCK]
Bold neo-brutalist block infographic on a light warm off-white background. Rectangular
modules and cards with thick black outlines and a hard offset black drop shadow, flat
color fills with no gradients, no watercolor, no soft shadows, no rounded sticker
cartoon. Palette: royal blue, mint green, bright yellow, warning red used sparingly,
white cards, black borders and arrows, black label pills with white text. Thick black
orthogonal arrows connect modules; group regions are large framed boxes with a colored
header bar and bold white title. Simple flat white icons on solid color squares.
Structured, legible enterprise R&D / process-reporting look, clean alignment, equal
column widths, consistent card sizes.

[CONTENT BLOCK — Layout A: overall architecture / feedback loop]
Title: "{{TITLE}}". Left input group: {{INPUT_SOURCE_CARDS_WITH_ICONS}}. Central core
group titled "{{CORE_GROUP_NAME}}": {{CORE_MODULE_CARDS_AND_ARROW_LABELS}}. Right result
group: {{RESULT_MODULE_WITH_INPUT_OUTPUT_PILLS}}. A thick black feedback line runs along
the bottom with pill label "{{FEEDBACK_LABEL}}". Full-width bottom bar lists process
assets separated by vertical bars: {{ASSET_KEYWORDS}}.

[CONTENT BLOCK — Layout B: numbered stage pipeline]
Title: "{{TITLE}}". Equal-width stage columns left to right:
1. 01 {{STAGE_1_NAME}}: {{STAGE_1_STEP_CARDS}}; HITL / review: {{HITL_1_OR_NONE}}
2. 02 {{STAGE_2_NAME}}: {{STAGE_2_STEP_CARDS}}
3. 03 {{STAGE_3_NAME}}: {{STAGE_3_STEP_CARDS}}
... add up to 7 stages. Final output column: {{OUTPUT_ARTIFACT_CARDS}}. Bottom thick
black feedback line with pill label "{{FEEDBACK_LABEL}}". 16:9 landscape, aligned cards,
short legible labels.
```

## 6. 负面约束

不要出现：羊皮纸 / 做旧纸纹、齿轮管道拱券等蒸汽朋克构件、丝带横幅、传送带与滚轮支架、手绘抖动线条与蜡笔淡彩、卡通人物与星星植物装饰、3D 渲染与金属反光、渐变光泽、深色背景、霓虹高光、工程尺寸标注、复杂网络拓扑与时序并发线、大段模糊伪文字。

## 7. 出图参数建议

- 比例：16:9 横版（基准图 1280×720；可用 1920×1080 或同等比例）。
- 首选路径：图生图 / 参考图风格迁移，以 `assets/bold-block-diagram/reference.png` 作为风格参考；指令强调"保持粗黑边框 + 硬偏移投影、色块平涂、胶囊标签与箭头体系不变，仅替换模块、阶段与文字"。
- 纯文生图路径：使用第 5 节完整模板；STYLE BLOCK 必须完整保留，并在 CONTENT BLOCK 开头标明选用版式 A 或 B。
