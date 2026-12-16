# `chalkboard-flow` 风格指南：黑板粉笔课堂讲解风流程 / 架构图

基准图：`../assets/chalkboard-flow/reference.png`（2047 × 1152，16:9；MySQL 事务提交流程板书成图）。
本风格面向**课堂 / 培训式流程与原理架构讲解**：把流程链路、概念结构或对比关系画成一块黑板上的粉笔板书，适合教学分享、原理科普、白板推演。适用范围与选型理由见 `style-registry.md`。

## 目录
- [1. 视觉要素拆解](#1-视觉要素拆解)
- [2. 配色与材质](#2-配色与材质)
- [3. 构图与典型版式](#3-构图与典型版式)
- [4. 文字与标注规范](#4-文字与标注规范)
- [5. 可复用提示词模板（英文）](#5-可复用提示词模板英文)
- [6. 负面约束](#6-负面约束)
- [7. 出图参数建议](#7-出图参数建议)

## 1. 视觉要素拆解

整体定位：**黑板粉笔板书 × 课堂讲解示意图**；画面是一块带木质边框的深绿黑板，节点、箭头、要点都用粉笔手绘，边角保留淡色公式与几何涂鸦，像讲师边讲边写出来的原理板。

- **板面与边框**：深绿色黑板为主背景，四周一圈木质黑板边框；板面有粉笔粉尘、擦拭痕迹与轻微磨损，但信息区域保持干净可读。
- **绘画媒介**：粉笔线条（白色为主、黄色强调），线条略带手抖与颗粒感；节点为粉笔描边方框，填充为浅粉笔点绘或留白；箭头为粉笔手绘折线 / 弧线；无扁平矢量硬边、无水彩厚涂、无 3D 与写实投影。
- **装饰母题**：边角淡粉笔画的几何体、公式、无穷号、原子、立方体等小涂鸦，明度低、不抢主体；标题与关键词可用黄粉笔画下划线或高亮；对比两栏之间可用竖向粉笔虚线分隔。
- **气质**：朴素、教学感、即兴推演感；强调“一步步讲清原理”，不追求企业汇报的卡片规整或产品宣传的柔和插画感。

## 2. 配色与材质

| 角色 | 参考色（大致） | 用途 |
| --- | --- | --- |
| 板面 | 深墨绿 `#2f4a3f` / `#335147` | 全幅背景 |
| 粉笔白 | `#f2f0e6` | 标题、节点框、箭头、正文要点 |
| 粉笔黄 | `#f2d97a` | 栏目标题、关键词高亮、下划线、强调节点 |
| 淡彩粉笔 | 粉 `#d9a7b8`、浅蓝 `#9ec6d8`、浅绿 `#a8cfb0` | 边角涂鸦、少量辅助标注 |
| 木框 | 棕褐 `#7a5a40` | 黑板边框 |

规则：彩色粉笔只用于边角涂鸦和极少量辅助标注；主体信息走白 + 黄两色；不使用高饱和霓虹、渐变光泽或塑料反光。

## 3. 构图与典型版式

### 版式 A：流程链路板书

1. **标题**：顶部白色粉笔标题，可保留引号；副标题或分组标题用黄色粉笔 + 粉笔下划线。
2. **流程链**：节点自左向右（或自上而下）排列为粉笔方框，框内短标签 + 简单粉笔小图标；节点间粉笔箭头连接，箭头上可写短关系标注。
3. **要点区**：流程下方分两组粉笔要点（如机制要点 / 作用与保障），白色项目符号 + 黄色高亮关键词；要点 2–4 条。
4. **边角涂鸦**：四角保留淡色公式 / 几何涂鸦，面积小、明度低。

### 版式 B：概念对比板书

1. **标题**：顶部白色粉笔标题（如“概念 A vs 概念 B”）。
2. **左右两栏**：中间竖向粉笔虚线分隔；栏目标题黄色粉笔 + 下划线；每栏上方画粉笔示意图标 / 结构，下方列白色粉笔要点，关键词黄色高亮。
3. **要点对齐**：两栏要点条数与位置大致对齐，便于逐条对照。

### 与其他风格的边界

- 分层支撑关系、复古工程蓝图质感 → `vintage-steampunk`；本风格不画齿轮、拱券、石基座与丝带横幅。
- 轻松产品感单向工序、传送带意象 → `conveyor-pipeline`；本风格不画传送带与滚轮支架。
- 产品升级宣讲、卡通角色与收益徽章 → `handdrawn-pitch`；本风格不用卡通人物、蜡笔淡彩面板与贴纸徽章。
- 企业块状卡片、编号流水线、闭环回流汇报 → `bold-block-diagram`；本风格不做粗黑边框 + 硬偏移投影的贴纸卡片。
- 拓扑网络、时序并发、精确比例图表仍不适用。

## 4. 文字与标注规范

- **标题**：粉笔手写感粗圆体，白色；栏目名与关键词用黄色；标题可带引号，副标题用黄粉笔下划线强调。
- **节点标签**：短名词短语（中文为主，必要英文缩写可保留）；一框一节点，框内不放长句。
- **要点**：每条 ≤ 16 字；关键词黄色高亮，其余白色；全图要点 ≤ 8 条。
- **文字量克制**：流程节点 ≤ 8 个；标签与要点总数 ≤ 15 处；粉笔字渲染容易出现伪文字，标签越短越稳；出现乱码时局部重绘节点框或要点行。
- **对齐**：流程节点等距，要点分行对齐；粉笔线可略带手绘抖动，但整体秩序清晰。

## 5. 可复用提示词模板（英文）

将 `{{...}}` 替换为本次内容；固定风格段落（STYLE BLOCK）保持不变。版式 A / B 二选一。

```text
[STYLE BLOCK]
Chalkboard lecture illustration: a dark green chalkboard with a wooden frame, chalk
dust and erased-smudge texture, hand-drawn white and yellow chalk lines with slightly
rough chalk particle edges. Nodes are chalk-outlined boxes with light chalk stipple fill,
connected by hand-drawn chalk arrows; section titles and key words in yellow chalk with
chalk underline highlights; faint pastel chalk doodles (geometry, formulas, infinity,
cube) in the margins, low contrast and small. No flat vector hard edges, no watercolor,
no 3D, no neon gloss, no cartoon characters. Friendly classroom whiteboard-derivation mood,
clean legible chalk handwriting, balanced spacing.

[CONTENT BLOCK — Layout A: flow chain on the board]
Chalkboard titled "{{TITLE}}" with yellow-underlined subtitle "{{SUBTITLE}}". A left-to-right
chalk flow chain: {{NODE_1}} → {{NODE_2}} → {{NODE_3}} → {{NODE_4}} → {{NODE_5}} →
{{NODE_6}}, each box with a short chalk icon. Below, two groups of chalk bullet takeaways:
left {{LEFT_TAKEAWAYS}}; right {{RIGHT_TAKEAWAYS}}; highlight key terms in yellow chalk.
Small faint chalk doodles in corners only. 16:9 landscape, short legible labels.

[CONTENT BLOCK — Layout B: comparison on the board]
Chalkboard titled "{{TITLE}}" (concept A vs concept B). A vertical chalk dotted divider
splits left and right columns; column titles "{{COL_A_NAME}}" and "{{COL_B_NAME}}" in
yellow chalk with underline. Above each column a chalk diagram or icon; below, aligned chalk
bullet lists: {{COL_A_POINTS}} and {{COL_B_POINTS}}, key terms highlighted in yellow.
16:9 landscape, short legible labels.
```

## 6. 负面约束

不要出现：羊皮纸 / 做旧纸纹、齿轮管道拱券等蒸汽朋克构件、传送带与滚轮支架、粗黑贴纸卡片与硬偏移投影、卡通人物与蜡笔淡彩面板、丝带横幅、3D 渲染与金属反光、渐变光泽、霓虹高光、深色科技风发光线条、工程尺寸标注、复杂网络拓扑与时序并发线、大段模糊伪文字。

## 7. 出图参数建议

- 比例：16:9 横版（基准图 2047×1152；可用 1920×1080 或同等比例）。
- 首选路径：图生图 / 参考图风格迁移，以 `assets/chalkboard-flow/reference.png` 作为风格参考；指令强调“保持黑板板面、粉笔笔触、白黄配色与边角涂鸦不变，仅替换流程节点、要点与标题”。
- 纯文生图路径：使用第 5 节完整模板；STYLE BLOCK 必须完整保留，并在 CONTENT BLOCK 开头标明选用版式 A 或 B。
