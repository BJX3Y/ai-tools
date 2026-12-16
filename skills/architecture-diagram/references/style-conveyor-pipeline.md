# `conveyor-pipeline` 风格指南：扁平传送带流水线流程架构图

基准图：`../assets/conveyor-pipeline/reference.png`（2356 × 1001，约 21:9 超宽横版；MySQL 查询执行流水线成图）。
本风格与 `vintage-steampunk` **相对立**：后者表达自上而下的分层堆叠与支撑关系，本风格表达自左向右的线性流程、工序流转与生命周期。适用范围与选型理由见 `style-registry.md`。

## 目录
- [1. 视觉要素拆解](#1-视觉要素拆解)
- [2. 配色与材质](#2-配色与材质)
- [3. 构图与符号编码](#3-构图与符号编码)
- [4. 文字与标注规范](#4-文字与标注规范)
- [5. 可复用提示词模板（英文）](#5-可复用提示词模板英文)
- [6. 负面约束](#6-负面约束)
- [7. 出图参数建议](#7-出图参数建议)

## 1. 视觉要素拆解

整体定位：**现代扁平矢量插画 × 工厂传送带隐喻**；把一条业务 / 数据流水线画成生产线上依次工位，强调阶段的先后顺序与单向流转。

- **背景**：纯白或近白（`#ffffff` / `#f7f9fc`），无纸张纹理、无做旧污渍、无阴影场景。
- **绘画媒介**：扁平矢量（flat vector），统一粗细的深蓝描边 + 圆角；色块平涂或带极轻微平涂渐变；无钢笔排线、无水彩晕染、无素描阴影。
- **核心母题**：一条横贯画面的**传送带**作为流程脊柱——浅色皮带面带斜向条纹，皮带下方等距布置滚轮（圆环套小圆）和落地支架；流程阶段沿皮带从左到右排列。
- **工位表达**：
  - 起始阶段常画成一台封闭"机器工位"（带控制面板、彩色按钮 / 旋钮），代表输入入口；
  - 后续阶段为独立扁平图标，悬浮 / 坐落在传送带上方；
  - 图标与阶段语义一一对应（对话气泡 = 交互输入，漏斗 = 信息提取，放大镜 + 文件 = 去重融合，书架 / 服务器 = 持久化存储）。
- **气质**：清爽、现代、产品文档与 SaaS 宣传图观感；图形语言简单直观，非技术读者也能按从左到右读懂流程。

## 2. 配色与材质

| 角色 | 参考色（大致） | 用途 |
| --- | --- | --- |
| 背景 | 纯白 `#ffffff` / `#f7f9fc` | 全幅留白 |
| 描边 | 深靛蓝 `#3b4f86` | 所有图标、传送带、机器的统一轮廓 |
| 主色：浅蓝 | `#c9d9ef`、`#dbe7f5`、`#bcd3ee` | 机身、传送带、柜体填充 |
| 强调色：绿 | `#65c792` | 图标、按钮、正向状态 |
| 强调色：橙 | `#f0a35e` | 图标、强调工位、方向提示 |
| 强调色：紫 | `#a494d6` | 图标、区分阶段 |
| 点缀：黄 / 蓝 | `#f2cf5b`、`#7fa8e0` | 指示灯、小面积点缀 |
| 文字 | 深蓝黑 `#2d3a5e` | 标题与标签 |

规则：强调色每阶段取一种、面积小；整体明度高、对比柔和；禁止暗色底、霓虹高光、金属镜面与厚重投影。

## 3. 构图与符号编码

标准构图（横向线性流水线，阶段数 3–6）：

1. **标题**：画面顶部居中，加粗无衬线中文标题；不使用丝带横幅。
2. **传送带脊柱**：传送带从最左工位延伸到最末工位，滚轮与支架等距；流转方向默认为**自左向右**，必要时在皮带末端或阶段间加细箭头。
3. **阶段序列**：阶段等距分布，顺序即业务顺序；每个阶段包含：语义图标 + 阶段标签（基准图在图标上下各标一次，阶段 ≤5 时可保留重复，阶段更多时只保留下方标签）。
4. **起点与终点**：起点工位画成机器入口（含输入控制面板）；终点工位用结果类图标（存储柜、服务器、书架、归档箱）表达产出落库。
5. **可选辅助元素**：阶段间小箭头、皮带上方的物料 / 数据包小图标、底部一行小字说明输入输出；不要引入分层平台、立柱、基座等垂直堆叠构件。
6. **与分层图的边界**：本风格表达的是**时间 / 工序维度的先后链路**；若需求本质是"层与层的支撑、包含、从属"，应改用 `vintage-steampunk`，不要把分层关系硬塞进传送带工位。

## 4. 文字与标注规范

- **标题**：顶部居中加粗无衬线体；基准图为中文标题，默认中文标签；需要对外英文场景时可中英并列，但不照搬分层风格的固定双语规则。
- **阶段标签**：简短名词短语（2–6 字中文，或对应英文短词）；标签与图标一一对应，避免一个图标承担两个阶段。
- **文字量克制**：阶段 3–6 个，每阶段标签 1 行；标签 > 8 个或阶段间存在复杂分支 / 回环时，本风格不适用（见注册表不适用场景）。
- **乱码处理**：扁平字体渲染相对稳定；仍出现伪文字时，局部重绘标签区域或减少标签字数。

## 5. 可复用提示词模板（英文）

将 `{{...}}` 替换为本次内容；固定风格段落（STYLE BLOCK）保持不变。

```text
[STYLE BLOCK]
Modern flat vector illustration on a pure white background, uniform dark indigo-blue
outline strokes, rounded corners, soft light-blue fills with subtle flat gradients, no
paper texture, no ink hatching, no watercolor, no heavy shadows. A single horizontal
factory conveyor belt runs across the image as the spine of the flow: light belt with
diagonal stripe texture, evenly spaced rollers (ring circles) and support legs underneath.
Stages are arranged left to right along the belt; the first stage is an enclosed machine
booth with a control panel and colored knobs, following stages are standalone flat icons.
Accent colors: green, orange, purple, small yellow and blue indicator dots. Clean SaaS
product-diagram look, simple legible flat icons, consistent line weight.

[CONTENT BLOCK]
A left-to-right pipeline titled "{{TITLE}}" on a centered bold sans-serif title at top.
Stages in order:
1. {{STAGE_1_NAME}} — icon: {{STAGE_1_ICON_CONCEPT}} (machine booth input)
2. {{STAGE_2_NAME}} — icon: {{STAGE_2_ICON_CONCEPT}}
3. {{STAGE_3_NAME}} — icon: {{STAGE_3_ICON_CONCEPT}}
4. {{STAGE_4_NAME}} — icon: {{STAGE_4_ICON_CONCEPT}} (final output / storage)
Keep equal spacing between stages; show flow direction left to right with a few simple
arrows where needed. Short labels below (and optionally above) each icon; clean legible
sans-serif typography, 21:9 panorama, generous white space.
```

## 6. 负面约束

不要出现：羊皮纸 / 做旧纸纹、钢笔排线与水彩晕染、齿轮管道拱券木梁等蒸汽朋克构件、丝带横幅标题、3D 渲染、金属反光、厚重投影、深色背景、高饱和霓虹、垂直分层平台与立柱、复杂网络分支与回环、大段模糊伪文字。

## 7. 出图参数建议

- 比例：超宽横版，约 21:9（基准图 2356×1001；可用 1920×816 或同等比例）；阶段越少可适当收窄到 16:9。
- 首选路径：图生图 / 参考图风格迁移，以 `assets/conveyor-pipeline/reference.png` 作为风格参考，指令强调"保持扁平矢量、传送带脊柱、配色与描边语言不变，仅替换流程阶段与图标"。
- 纯文生图路径：使用第 5 节完整模板；STYLE BLOCK 必须完整保留。
