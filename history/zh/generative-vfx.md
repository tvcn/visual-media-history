---
id: context.history.generative-vfx
site: context
type: history
lang: zh
route_role: reference
translation_key: context.history.generative-vfx
translation_status: source
title: 生成式后期：AI 进入修复、合成与重制的边界
summary: 从《犬与少年》的 AI 背景画到 2024 年插卡争议，梳理生成式方法在影视后期能做什么、该在哪些环节停下来，以及片方怎样留证与披露。
slug: generative-vfx

depth: deep
deep_minutes: 11
aliases:
- generative-vfx
canonical_site: context
canonical_path: /article/generative-vfx/
status: published
diagram: /images/diagrams/zh/generative-vfx.svg
diagram_alt: 生成式 AI 进入影视后期的四个落点与边界对照图。
diagram_caption: 修复增强、扩展合成、替换重制、不建议替代四栏，每栏各给做法与留证要求。
difficulty: intermediate
stage: field-note
format: handbook
authors:
- TVCN 研究组
sources:
- ITmedia 2023-02-03
- Netflix Partner Help Center
- C2PA
- CAC 2025-03-14
- SlashFilm 2024-03-22
last_verified: '2026-12-27'
review_due: '2027-06-25'
related: [context.history.vfx-history, context.history.open-video-model-history, context.literacy.ai-label-law]
source_kind: sourced
content_type: historical-analysis
year_start: 2023
year_end: 2024
year_label: "2023–2024"
circa: false
era: "ai-generated-image"
region: ["world"]
track: ["technology"]
timeline_node: true
timeline_order: 30
timeline_note: "从《犬与少年》的 AI 背景画到 2024 年插卡争议，生成式后期进入披露与留证阶段。"
---
<p>生成式方法进入影视后期，先从“补”和“擦”开始，而不是“重拍整场”。真正有记录的公开案例，往往把生成结果当成一层素材，再由美术、合成与调色人员手工接回原流程；问题也多发在这里——观众不接受的通常不是工具本身，而是没有说明、没有留证、或者用生成图替代本该由人完成的工作。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="generative-vfx-core">
  <img src="/images/diagrams/zh/generative-vfx.svg" width="1280" height="720" alt="生成式 AI 进入影视后期的四个落点：修复与增强、扩展与合成、替换与重制、不建议替代，各附做法与留证要求。">
  <figcaption>修复增强、扩展合成、替换重制、不建议替代四栏，每栏各给做法与留证要求。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** 生成式方法适合做背景延展、擦除、修复、概念预览这些“可以被人工复核和回退”的环节；不适合无声无息地替代真实记录、人物表演和需要署名的创作劳动。流程上的关键不是“用不用 AI”，而是**分层留证 + 明确披露**。

**适用条件：** 你是独立导演、后期或内容团队，想把生成式工具接进已有剪辑与合成流程，并且愿意保存每次生成的输入输出记录。

**不适用：** 纪录片涉及新闻事实与证词、合同禁止 AI 的演员或剧组、以及没有能力复核生成结果的赶工项目。

<p><strong>今天怎么用</strong></p>
<ul><li>把生成层单独放在合成时间线上，命名里带“GEN_”，不要和原始板素材混在一层。</li><li>每个镜头留一张生成记录卡：模型、版本、提示词、参考图、种子、修改人。</li><li>交付前逐镜检查三件事：光向是否一致、接触阴影是否正确、有没有不该出现的文字或标识。</li></ul>

## 四个落点与边界

| 落点 | 具体做法 | 适合用生成式 | 不该用生成式 | 留证要求 |
| --- | --- | --- | --- | --- |
| 修复与增强 | 去噪、去划痕、超分辨率、补帧 | 老片修复辅助、轻微失焦补强 | 把补出的细节当现场证据 | 原片与修复版并排对照，记录算法与参数 |
| 扩展与合成 | 背景延展、擦除路人、天空替换、遮罩辅助 | 画幅外延展、非叙事区域清理 | 改写关键事件与人物动作 | 保留原板、生成层与最终合成工程 |
| 替换与重制 | 替换插卡、海报、道具文字 | 风格化短片中的非核心图形 | 真实媒体、档案画面与新闻截图 | 标注生成范围并写明人工修改 |
| 不建议替代 | 关键人物正脸、证词、署名创作 | 仅做概念参考 | 直接进入成片冒充原始素材 | 留原始素材，拒绝“无痕替换” |

| 时间 | 事件 | 做法 | 争议或启示 |
| --- | --- | --- | --- |
| 2021 | C2PA 成立（Adobe、Arm、BBC、Intel、Microsoft、Truepic） | 推动内容来源与编辑记录标准（Content Credentials） |  provenance 记录与生成标识开始成为行业话题 |
| 2023-01-31 | Netflix 动画短片《犬与少年》上线 | 全部镜头的背景画由手绘概念稿经图像生成辅助，再人工调整；背景设计署名“AI + Human” | 日本与海外观众对“节省人工”说法出现反对声音，署名方式被广泛讨论 |
| 2023 年起 | Runway、Adobe Firefly 等把生成视频与生成填充带进创意工具 | 生成式扩展画布、视频转风格、物体擦除 | 商用前需确认素材库授权与训练数据声明 |
| 2024-02 | OpenAI 公布 Sora 演示 | 长时长文本生成视频演示 | 演示与实际可控交付之间仍有距离 |
| 2024-03 | 院线片《Late Night with the Devil》因片中三张 AI 生成插卡引发争议 | 导演称三张静帧经美术再编辑后短暂出现 | 即使少量使用，是否披露也会直接影响观众信任 |
| 2025-09-01 | 中国《人工智能生成合成内容标识办法》施行 | 生成合成内容需显式与隐式标识 | 国内平台发布与传播生成内容要按办法执行 |

## 怎么做：五步留证流程

1. **建项目基线。** 在开机或进后期前，约定哪些环节允许生成式工具、哪些只做参考；把约定写进通告单或后期单。
2. **原素材只读。** 原始板素材单独盘存，设置只读权限；所有修复和生成都在副本上进行。
3. **逐镜记录。** 每张生成结果填记录卡：用途、模型与版本、提示词、参考、种子、参数、人工修改说明、复核人。
4. **分层合成。** 生成层与原始层分开命名，保留可回退工程；交付时同时交付合成工程与记录卡索引。
5. **披露与标识。** 按平台与法规要求加显式标识或片尾说明；出海报、投流切片时同步补上，不只在正片里写。

某短片需要一张 1970 年代电视演播厅插卡，预算不允许搭景。团队的做法与记录如下（教学示范，非真实项目）：

| 步骤 | 动作 | 记录内容 | 用时 |
| --- | --- | --- | --- |
| 1 | 先画手绘概念稿确定构图 | 概念稿 v1、批准人 | 40 分钟 |
| 2 | 用图像生成做出 3 版底图 | 模型名、提示词、参考图、seed 三条 | 25 分钟 |
| 3 | 美术在底图上重绘文字与台标 | 修改说明 2 条、修改人 | 1 小时 |
| 4 | 合成进片中插卡，调色匹配 | 合成工程名 GEN_interstitial_03 | 20 分钟 |
| 5 | 片尾标注“本片含生成式图像辅助制作” | 标注截图、复核人 | 5 分钟 |

合计 2.5 小时，比我方请一位插画师重绘同规格插卡的估算工时少约 40%，但多出了一套记录与复核成本。这个数字只用于说明取舍方法，不是行业统计。

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| 观众一眼看出“生成味” | 文字乱码、手部畸变或镜头透视不对 | 生成只做底图，文字和关键结构交给美术重绘 |
| 光影与实拍对不上 | 生成时没给参考图与光向说明 | 把实拍主光方向写进提示词，合成时加接触阴影 |
| 交付时被要求撤回 | 未披露使用了生成式素材 | 在合同与片尾说明中提前约定披露方式，保留替换方案 |
| 老片修复被质疑改史 | 超分补出了原片没有的细节 | 保留原片分辨率版本，公开对照并注明修复范围 |
| 工具停止服务无法复现 | 用了闭源在线模型且未保存输出与参数 | 成片后归档生成层与参数记录，不只依赖在线历史 |

- [ ] 项目开始前已书面约定生成式工具的允许范围与披露方式。
- [ ] 原素材只读存放，生成与修复均在副本上进行。
- [ ] 每个生成镜头都有记录卡，包含模型、版本、提示词、参考、参数与复核人。
- [ ] 合成工程保留原始层与生成层，可一键回退。
- [ ] 正片、海报与切片均按约定与法规做了标识或说明。

## 边界

- 本页讲的是影视后期实践与公开报道，不构成法律意见；标识义务以《人工智能生成合成内容标识办法》原文与平台规则为准。
- 传统特效与抠像的历史请看 [VFX 史](/article/vfx-history/)；模型与许可请看[开源视频生成模型简史](/article/open-video-model-history/)。
- 本文没有使用任何 AI 生成图片作为配图，图解为 TVCN 原创 SVG。

核查日期：2026-12-27；下次复核：2027-06-25。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [1. ITmedia NEWS，Netflixが背景に画像生成AIを使ったショートアニメ公開，2023-02-03](https://www.itmedia.co.jp/news/article/2302/03/1230203141/) — 官方公开页面
- [2. Netflix Partner Help Center，Using Generative AI in Content Production](https://partnerhelp.netflixstudios.com/hc/en-us/articles/43393929218323-Using-Generative-AI-in-Content-Production) — 官方公开页面
- [3. C2PA，Coalition for Content Provenance and Authenticity](https://c2pa.org/) — 官方公开页面
- [4. 国家互联网信息办公室等，《人工智能生成合成内容标识办法》，2025-03-14](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) — 官方公开页面
- [5. SlashFilm，Late Night With The Devil's AI Art Controversy, Explained，2024-03-22](https://www.slashfilm.com/1545857/late-night-with-the-devil-ai-art-controversy-explained-horror/) — 官方公开页面
- [6. OpenAI，Sora 介绍页](https://openai.com/index/sora/) — 官方公开页面

<!-- SOURCES_END -->
