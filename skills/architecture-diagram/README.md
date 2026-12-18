# Architecture Diagram Skill

用于生成技术架构图、系统原理图、流程图、流水线图、升级对比图与闭环信息图。当前内置 6 种经过基准图验证的视觉风格，可根据图的结构与使用场合进行选择。

> 基准图规则：每种风格的示例图统一使用 MySQL 架构、查询执行、存储机制或版本能力等概念，便于在同一技术语境下比较视觉表达；该规则不限制用户实际出图的业务主题。

## 支持的风格

| 风格 ID | 风格名称 | 最适合表达 | 推荐画幅 |
| --- | --- | --- | --- |
| [`vintage-steampunk`](#vintage-steampunk) | 羊皮纸 × 蒸汽朋克工程蓝图 | 分层架构、层级堆叠、支撑关系、机制隐喻 | 16:9 |
| [`conveyor-pipeline`](#conveyor-pipeline) | 扁平传送带流水线 | 3–6 阶段的线性流程、数据或业务管线、生命周期 | 约 21:9 |
| [`handdrawn-pitch`](#handdrawn-pitch) | 手绘马克笔宣讲对比风 | 产品升级、版本对比、能力对照、架构讲解 | 16:10 |
| [`bold-block-diagram`](#bold-block-diagram) | 粗描边块状企业信息图 | 项目整体架构、协作闭环、研发流水线、编号步骤 | 16:9 |
| [`chalkboard-flow`](#chalkboard-flow) | 黑板粉笔课堂讲解风 | 流程链路、原理架构、概念对比、教学推演 | 16:9 |
| [`soft-rounded-flow`](#soft-rounded-flow) | 淡彩圆角企业文档流程图 | 业务流程、协作链路、步骤阶段、能力收益说明、PRD 与 Wiki 配图 | 16:9 |

### `vintage-steampunk`

羊皮纸、钢笔淡彩与蒸汽朋克机械建筑相结合，用齿轮、管道、拱券、木梁和石砌基座把软件系统的层级关系“物化”。适合表达自上而下的分层架构、模块支撑关系和机制型原理图。

不适合复杂时序、网络拓扑、ER 图、精确数据图表或需要现代品牌感的对外物料。

![vintage-steampunk 风格示例](assets/vintage-steampunk/reference.png)

详细规范：[style-vintage-steampunk.md](references/style-vintage-steampunk.md)

### `conveyor-pipeline`

以横贯画面的传送带作为流程脊柱，用统一深靛蓝描边、浅蓝主体与绿／橙／紫强调色表现自左向右的工序流转。适合数据处理管线、业务流程、生命周期和 3–6 个阶段的单向步骤序列。

不适合垂直分层、复杂分支回环、并发时序或阶段过多的流程。

![conveyor-pipeline 风格示例](assets/conveyor-pipeline/reference.png)

详细规范：[style-conveyor-pipeline.md](references/style-conveyor-pipeline.md)

### `handdrawn-pitch`

使用暖米白纸底、手绘马克笔轮廓、蜡笔淡彩面板和卡通角色，突出“现状与目标”“旧版与新版”“能力与收益”的并排讲解。适合产品升级宣讲、方案汇报、培训配图和轻量架构说明。

不适合精确工程拓扑、复杂时序、严肃合规公文或要求统一企业 VI 的正式物料。

![handdrawn-pitch 风格示例](assets/handdrawn-pitch/reference.png)

详细规范：[style-handdrawn-pitch.md](references/style-handdrawn-pitch.md)

### `bold-block-diagram`

采用粗黑边框、硬偏移投影、平涂色块、胶囊标签和直角箭头，形成结构硬朗的新粗野主义企业信息图。适合项目整体架构、团队与系统协作闭环、研发交付流水线、编号阶段和结果回流。

不适合复古隐喻、柔和产品插画、复杂网络拓扑、并发时序或超过 15 张卡片的超密集图。

![bold-block-diagram 风格示例](assets/bold-block-diagram/reference.png)

详细规范：[style-bold-block-diagram.md](references/style-bold-block-diagram.md)

### `chalkboard-flow`

以木框深绿黑板为背景，使用白色与黄色粉笔绘制节点、箭头、短标签和机制要点，并在边角加入低对比度的公式与几何涂鸦。适合课堂或培训中的流程链路、原理架构、概念对比和白板推演式步骤图。

不适合正式企业卡片式汇报、复杂网络拓扑、并发时序、精确比例图表或标签极密集的图。

![chalkboard-flow 风格示例](assets/chalkboard-flow/reference.png)

详细规范：[style-chalkboard-flow.md](references/style-chalkboard-flow.md)

### `soft-rounded-flow`

以浅灰大圆角容器承载白色或浅灰蓝模块卡片，搭配细边框、极淡柔和阴影、深蓝灰与墨绿配色，以及等距排列的编号圆圈和细箭头。适合内部文档、PRD、Wiki、需求汇报中的业务流程、协作链路、编号步骤与能力收益说明。

不适合高对比企业闭环汇报、复杂网络拓扑、并发时序、精确比例图表或超过 6 张卡片的密集图。

![soft-rounded-flow 风格示例](assets/soft-rounded-flow/reference.png)

详细规范：[style-soft-rounded-flow.md](references/style-soft-rounded-flow.md)

## 如何选择

- 强调“层与层的包含、支撑、从属”时，选择 `vintage-steampunk`。
- 强调“阶段与阶段的先后、流转、生命周期”时，选择 `conveyor-pipeline`。
- 强调“现状与目标、能力与收益的对照讲解”时，选择 `handdrawn-pitch`。
- 强调“整体架构、责任分组、编号流程或反馈闭环”时，选择 `bold-block-diagram`。
- 强调“课堂板书、原理推演或教学讲解”时，选择 `chalkboard-flow`。
- 强调“内部文档、PRD 或 Wiki 中的流程与协作说明”，需要柔和圆角、克制配色时，选择 `soft-rounded-flow`。

完整的适用范围、禁忌和新增风格规范见 [风格注册表](references/style-registry.md)。Skill 的执行流程见 [SKILL.md](SKILL.md)。
