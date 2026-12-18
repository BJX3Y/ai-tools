# `soft-rounded-flow` 风格指南：淡彩圆角企业文档流程图

基准图：`../assets/soft-rounded-flow/reference.png`（2047 × 1152，16:9；MySQL 主从复制流程成图）。
本风格面向**企业内部文档式流程与架构说明**：模块为柔和圆角卡片，配色克制低对比，适合 PRD、内部 Wiki、需求汇报、协作链路与步骤阶段的图文说明。适用范围与选型理由见 `style-registry.md`。

## 目录
- [1. 视觉要素拆解](#1-视觉要素拆解)
- [2. 配色与材质](#2-配色与材质)
- [3. 构图与三种典型版式](#3-构图与三种典型版式)
- [4. 文字与标注规范](#4-文字与标注规范)
- [5. 可复用提示词模板（英文）](#5-可复用提示词模板英文)
- [6. 负面约束](#6-负面约束)
- [7. 出图参数建议](#7-出图参数建议)

## 1. 视觉要素拆解

整体定位：**现代企业文档扁平插画**：浅灰大圆角容器内排列白色 / 浅灰蓝圆角模块卡片，细边框加极淡柔和阴影，整体克制、规整、易读，像产品文档或方案说明页里的配图。

- **容器与卡片**：最外层浅灰白大圆角卡片；内部模块为白色或极浅灰蓝圆角矩形，细浅灰边框，阴影极淡、方向统一；圆角半径较大，直角与硬边投影不出现。
- **绘画媒介**：二维扁平矢量；色块平涂、无渐变光泽；图标为简单线性 / 实心小图标，置于圆形或方块底上；编号圆圈为深蓝与墨绿交替。
- **连接**：细箭头或细基线连接模块；箭头颜色浅灰或墨绿，线条细、不抢主体；分组标签放在卡片组上方，墨绿或深灰蓝小字。
- **气质**：正式、温和、文档感；信息结构化但不刻意强调对比和冲击，适合把流程、分工、收益讲清楚的内部材料。

## 2. 配色与材质

| 角色 | 参考色（大致） | 用途 |
| --- | --- | --- |
| 容器底 | 浅灰白 `#f4f6f8` | 最外层大圆角背景 |
| 卡片底 | 白 `#ffffff` / 浅灰蓝 `#edf1f5` | 模块卡片、填充分组 |
| 主色：深海军蓝灰 | `#2e3d4d` | 标题、卡片标题、编号圆圈、主图标 |
| 主色：墨绿青 | `#3f8f7e` | 强调编号、分组标签、强调箭头、关键结论 |
| 次要文字 | 灰蓝 `#7c8a99` | 说明文字、副标题、次要标签 |
| 边框 | 浅灰 `#dde4ea` | 卡片细边框、分隔线 |

规则：全图只走深蓝灰 + 墨绿青两色体系，强调色用墨绿而非高饱和色块；不引入红、黄、紫等强对比强调色（例外：需标注风险时可用小面积红，但基准风格默认不用）。

## 3. 构图与三种典型版式

### 版式 A：模块卡片链路

1. **标题区**：顶部深灰蓝粗体标题 + 灰蓝副标题；卡片组上方放小字分组标签（如"组织与会话延续"、"路由与工程执行"）。
2. **卡片行**：模块卡片自左向右排列，等宽、等距；卡片内标题加粗 + 1–2 行次要说明；卡片间细箭头连接。
3. **补充条**：链路下方可放一条通栏浅色圆角条，写续接流程或约束说明；关键结论用墨绿字。

### 版式 B：收益要点行

1. **标题区**：标题 + 一句机制说明副标题。
2. **要点基线**：2–4 个圆形图标节点排在一条细基线上；图标下为加粗要点标题 + 两行说明；强调节点用墨绿圆，其余用深蓝灰圆。
3. **收益脚注**：底部一行灰蓝小字，说明预期收益与衡量口径。

### 版式 C：编号步骤流程

1. **标题区**：标题 + 副标题。
2. **编号基线**：5 个左右编号圆圈（深蓝 / 墨绿交替）排在细基线上，圆圈间细箭头连接；每步下方为步骤标题 + 一行次要说明；关键条件用墨绿字。
3. **总结胶囊条**：步骤下方一条圆角总结条，左侧对勾图标，其后关键词以竖线或间距分隔（如真实接口、业务状态、修复结论、验收清单、代码位置）。

### 与其他风格的边界

- 分层支撑关系、复古工程蓝图质感 → `vintage-steampunk`；本风格不画齿轮、拱券、石基座与丝带横幅。
- 轻松产品感单向工序、传送带意象 → `conveyor-pipeline`；本风格不画传送带与滚轮支架。
- 产品升级宣讲、卡通角色与收益徽章 → `handdrawn-pitch`；本风格不用卡通人物、蜡笔淡彩与贴纸徽章。
- 企业块状闭环汇报、粗黑边框 + 硬偏移投影、高饱和蓝绿黄红 → `bold-block-diagram`；本风格边框细淡、阴影柔和、配色克制。
- 课堂板书、粉笔涂鸦 → `chalkboard-flow`；本风格无黑板板面与粉笔颗粒质感。
- 拓扑网络、时序并发、精确比例图表仍不适用。

## 4. 文字与标注规范

- **标题**：深灰蓝粗无衬线；副标题灰蓝、常规字重；标题一行，副标题一行。
- **卡片文字**：标题加粗深灰蓝；说明为灰蓝次要色，每条 ≤ 2 行、每行 ≤ 16 字；一卡一主题。
- **编号与标签**：编号 1–5 为主；分组标签、收益关键词用墨绿；箭头关系标注 ≤ 6 字。
- **文字量克制**：模块 / 步骤卡片 ≤ 6 张；全图标签 ≤ 12 处；说明文字短而平，不塞长段落。出现伪文字时局部重绘卡片或步骤行。
- **对齐**：卡片等宽等距，编号圆圈与箭头基线对齐；同一版式内圆角、边框、阴影统一。

## 5. 可复用提示词模板（英文）

将 `{{...}}` 替换为本次内容；固定风格段落（STYLE BLOCK）保持不变。版式 A / B / C 三选一。

```text
[STYLE BLOCK]
Modern enterprise documentation flat illustration: a large light off-white rounded
container holding white and very light blue-gray rounded module cards, thin light-gray
borders and an extremely soft subtle shadow, generous rounded corners. Restrained palette
of dark navy-slate, muted teal-green, light blue-gray and secondary gray-blue text; numbered
circles alternate navy and teal; thin gray or teal arrows on a baseline. Bold dark slate
title, gray-blue subtitle, small teal group labels; simple flat line icons. Clean, formal,
calm product-document look, aligned equal-width cards, generous white space. No thick
black outlines, no hard offset sticker shadows, no saturated red/yellow blocks, no cartoon
characters, no watercolor or chalk texture, no 3D.

[CONTENT BLOCK — Layout A: module card chain]
Title "{{TITLE}}", subtitle "{{SUBTITLE}}". Group label "{{GROUP_LABEL}}" above a row of
equal-width cards connected by thin arrows:
{{CARD_1_TITLE}} — {{CARD_1_BODY}} → {{CARD_2_TITLE}} — {{CARD_2_BODY}} →
{{CARD_3_TITLE}} — {{CARD_3_BODY}} → {{CARD_4_TITLE}} — {{CARD_4_BODY}}.
A light full-width strip below notes "{{STRIP_NOTE}}" with key conclusion in teal.

[CONTENT BLOCK — Layout B: benefit row]
Title "{{TITLE}}", subtitle "{{SUBTITLE}}". 2–4 circular icon nodes on a thin baseline:
{{BENEFIT_1}} (teal node), {{BENEFIT_2}}, {{BENEFIT_3}}; each node has a bold title and
two-line body. Footer small gray-blue line: "{{FOOTER_NOTE}}".

[CONTENT BLOCK — Layout C: numbered step flow]
Title "{{TITLE}}", subtitle "{{SUBTITLE}}". Numbered steps 1–5 on a baseline with thin arrows:
1 {{STEP_1_TITLE}} — {{STEP_1_BODY}}; 2 {{STEP_2_TITLE}} — {{STEP_2_BODY}};
3 {{STEP_3_TITLE}} — {{STEP_3_BODY}}; 4 {{STEP_4_TITLE}} — {{STEP_4_BODY}};
5 {{STEP_5_TITLE}} — {{STEP_5_BODY}}. A rounded summary bar below with a check icon and
keywords: {{SUMMARY_KEYWORDS}}. 16:9, short legible labels.
```

## 6. 负面约束

不要出现：粗黑边框与硬偏移黑投影、高饱和蓝绿黄红色块、黑色胶囊标签、齿轮管道拱券等蒸汽朋克构件、传送带与滚轮支架、卡通人物与蜡笔面板、黑板粉笔质感、丝带横幅、3D 渲染与金属反光、渐变光泽、深色背景、霓虹高光、工程尺寸标注、复杂网络拓扑与时序并发线、大段模糊伪文字、半透明水印。

## 7. 出图参数建议

- 比例：16:9 横版（基准图 2047×1152；可用 1920×1080 或同等比例）；收益要点行可按内容收窄到 16:10。
- 首选路径：图生图 / 参考图风格迁移，以 `assets/soft-rounded-flow/reference.png` 作为风格参考；指令强调"保持柔和圆角卡片、细边框淡阴影、深蓝灰 + 墨绿配色与基线对齐方式不变，仅替换模块、步骤与文字"。
- 纯文生图路径：使用第 5 节完整模板；STYLE BLOCK 必须完整保留，并在 CONTENT BLOCK 开头标明选用版式 A / B / C。
