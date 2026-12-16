# `handdrawn-pitch` 风格指南：手绘马克笔宣讲对比风架构图

基准图：
- `../assets/handdrawn-pitch/reference.png`（1942 × 1214，约 16:10；MySQL 5.7 → 8.0 升级宣讲对比成图，对应版式 A；版式 B 架构讲解见指南第 3 节）。

本风格面向**架构讲解与产品升级宣讲**：既可画版本前后对比、能力升级对照，也可把模块关系画成带卡通角色与批注的手绘架构示意。适用范围与选型理由见 `style-registry.md`。

## 目录
- [1. 视觉要素拆解](#1-视觉要素拆解)
- [2. 配色与材质](#2-配色与材质)
- [3. 构图与两种典型版式](#3-构图与两种典型版式)
- [4. 文字与标注规范](#4-文字与标注规范)
- [5. 可复用提示词模板（英文）](#5-可复用提示词模板英文)
- [6. 负面约束](#6-负面约束)
- [7. 出图参数建议](#7-出图参数建议)

## 1. 视觉要素拆解

整体定位：**手绘马克笔 / 蜡笔思维导图 × 宣讲对比海报**；线条与色块带手作抖动和粉笔涂抹质感，气氛轻松、亲和，适合面向人讲方案、讲升级、讲架构分工。

- **纸张基底**：暖米白 / 浅奶油色纸底（`#fbf7ec` 左右），带轻微纸纹与粉笔涂抹痕迹；不是纯白冷底，也不是做旧羊皮纸。
- **绘画媒介**：马克笔描边 + 淡彩粉笔 / 蜡笔薄涂；轮廓线是不规则圆角手绘线（可实线可虚线），色块填充有可见笔触及留白；无钢笔排线、无扁平矢量硬边、无 3D 与厚重投影。
- **装饰母题**：
  - 圆角手绘面板、气泡框、胶囊标签（pill badge）；
  - 可爱卡通角色：思考 / 困惑的用户、开心的用户、笑脸机器人（角色可带职能小标签，如 PMO / Server / FE）；
  - 四角与空白处点缀小星星闪光（黄 / 青 / 橙）、小植物枝叶、动作放射线；
  - 手写感粗箭头、弯角批注箭头、步骤链胶囊。
- **气质**：像产品经理 / 架构师在白板或纸上边讲边画的说明图；信息可读但不冷峻，强调"前后对照"与"收益落点"。

## 2. 配色与材质

| 角色 | 参考色（大致） | 用途 |
| --- | --- | --- |
| 纸底 | 暖米白 `#fbf7ec` / `#f7f1e2` | 全幅背景 |
| 马克笔蓝 | `#3b7dd8`，填充 `#dbe9f7` | 标题描边、旧版 / 现状面板、主图标 |
| 马克笔绿 | `#57b98a`，填充 `#dcf1e6` | 新版 / 目标面板、收益正向模块 |
| 马克笔橙 | `#f5a65b`，填充 `#fde7d4` | 收益徽章、强调步骤、强调箭头 |
| 点缀紫 | `#9b8bd0` | 区分角色 / 模块的小面积色 |
| 文字 | 深蓝黑 `#2f3a52` | 标签与说明文字 |
| 荧光笔黄 | `#f6d76b` | 标题下划线、高亮 |

规则：色块保持半透明淡彩感，描边与填充同色系；颜色承担"阵营区分"（蓝=旧 / 现状，绿=新 / 目标，橙=收益 / 强调）；不使用高饱和纯色平涂与霓虹高光。

## 3. 构图与两种典型版式

### 版式 A：版本 / 前后对比（宣讲场景）

1. **顶部标题区**：居中大号手写感标题（可含版本号与箭头，如 `2.0 → 3.0`），下方黄色荧光笔划线的副标题（一句价值主张）。
2. **左右对照面板**：左栏旧版 / 现状（蓝调面板），右栏新版 / 目标（绿调面板）；两栏之间一支粗手绘大箭头；面板内可放角色群像与机器人小图。
3. **能力行映射**：面板下方逐行对照——左侧旧能力（蓝底图标 + 文字）→ 中间箭头 → 右侧新能力（绿底图标 + 文字）→ 最右橙色收益徽章（关键词，如"沟通统一""团队灵活""流程更简"）；行与行等距对齐。
4. **可选底部图例**：彩色胶囊横条总结 2–3 个核心结论；图下可留一行小字批注（如执行约束、补充说明）。

### 版式 B：架构讲解（模块关系场景）

1. **分栏或分层面板**：新旧 / 主次两栏并列，或按职责嵌套模块盒；模块盒内放图标 + 名称 + 一行职责小字。
2. **链路表达**：模块间用手绘箭头连接（向下表示调用 / 流向，横向表示协作，双向箭头表示会话 / 同步）；遗留或外部系统用虚线灰框弱化。
3. **步骤链**：执行类环节画成"澄清 → 方案 → 编码 → 部署"式胶囊链；弯角批注箭头补注前置 / 补建关系。
4. **底部图例条**：2–3 个彩色胶囊 + 一句话总结（如"一个对外入口 / 中心统一业务事实 / 本机多 Agent 执行"）；角落小星星与植物装饰。

### 与其他风格的边界

- 表达**垂直分层与支撑关系**、追求复古工程蓝图质感 → 用 `vintage-steampunk`；本风格不画齿轮、拱券、石基座与丝带横幅。
- 表达**自左向右的单向工序流水线**、追求清爽 SaaS 矢量感 → 用 `conveyor-pipeline`；本风格不画传送带与滚轮支架。
- 本风格的结构可以混合对照、模块盒、步骤链与角色插图；但当图需要精确数量比例、网络拓扑或时序并发表达时，不适用（见第 6 节与注册表）。

## 4. 文字与标注规范

- **标题**：手写感粗圆体，深蓝；版本演进用 `A → B` 形式；副标题用黄色划线强调，一句话说清价值主张。
- **标签**：以中文为主，短名词短语；机器人 / 角色身上可挂职能短标签（英文缩写可保留）；模块盒内标签 + 一行职责小字，不塞长段落。
- **收益徽章**：2–6 字关键词，橙色胶囊；对比行数量 3–5 行为宜，与阶段能力一一对应。
- **文字量克制**：全图标签 ≤ 12 个；小字批注 ≤ 2 行；出现伪文字时局部重绘标签区，不要靠缩小字号硬塞信息。
- **角色标注**：卡通人物不承担信息标注；信息一律由图标盒、徽章、箭头批注承载。

## 5. 可复用提示词模板（英文）

将 `{{...}}` 替换为本次内容；固定风格段落（STYLE BLOCK）保持不变。版式 A 与版式 B 二选一，CONTENT BLOCK 对应替换。

```text
[STYLE BLOCK]
Hand-drawn marker-and-crayon sketch on warm cream paper, irregular rounded hand-drawn
panels with wobbly outlines, light blue / light green / light orange pastel wash fills
with visible brush texture, no flat vector hard edges, no 3D, no heavy shadows. Cute
cartoon users and smiling robot characters with small role labels, sparkle stars, small
plant sprigs, hand-drawn thick arrows and pill badges. Friendly whiteboard-pitch mood,
clean legible handwritten-feel rounded typography, blue = current/old, green = new/target,
orange = benefit or emphasis, yellow highlighter underline on the title.

[CONTENT BLOCK — Layout A: before/after comparison]
Pitch slide titled "{{TITLE}}" with yellow-highlighted subtitle "{{SUBTITLE}}".
Left blue panel "旧版 / 现状": {{OLD_PANEL_CHARACTERS_OR_ROBOTS}}.
Right green panel "新版 / 目标": {{NEW_PANEL_CHARACTERS_OR_ROBOTS}}, connected by a
big hand-drawn arrow. Comparison rows:
1. old: {{OLD_FEATURE_1}} → new: {{NEW_FEATURE_1}} → benefit badge: {{BENEFIT_1}}
2. old: {{OLD_FEATURE_2}} → new: {{NEW_FEATURE_2}} → benefit badge: {{BENEFIT_2}}
3. old: {{OLD_FEATURE_3}} → new: {{NEW_FEATURE_3}} → benefit badge: {{BENEFIT_3}}
Optional bottom legend pills: {{LEGEND_PILLS}}; one small annotation line: {{NOTE}}.

[CONTENT BLOCK — Layout B: architecture explanation]
Architecture sketch titled "{{TITLE}}" with subtitle "{{SUBTITLE}}". Panels and modules:
{{MODULES_WITH_ICONS_AND_RESPONSIBILITIES}}; arrows show {{FLOWS_AND_RELATIONSHIPS}};
legacy/external systems in dashed gray boxes; execution step chain: {{STEP_CHAIN}};
optional bottom legend pills: {{LEGEND_PILLS}}; one small annotation line: {{NOTE}}.
16:10 landscape, equal row spacing, generous white space, short legible labels.
```

## 6. 负面约束

不要出现：羊皮纸做旧、齿轮 / 管道 / 拱券 / 石基座等蒸汽朋克构件、丝带横幅、传送带与滚轮支架、纯白冷底硬边扁平矢量、3D 渲染与金属反光、深色背景、霓虹高光、精确比例尺与工程尺寸标注、复杂网络拓扑与并发时序线、大段模糊伪文字。

## 7. 出图参数建议

- 比例：16:10 横版（基准图 1280×800；可用 1600×1000 或 16:9 同等比例）。
- 首选路径：图生图 / 参考图风格迁移，以 `assets/handdrawn-pitch/reference.png` 作为风格参考；指令强调"保持手绘马克笔笔触、面板色块、角色卡通风格与徽章体系不变，仅替换标题、模块与对照内容"。
- 纯文生图路径：使用第 5 节完整模板；STYLE BLOCK 必须完整保留，并在 CONTENT BLOCK 开头标明选用版式 A 或 B。
