---
id: context.history.open-video-model-history
site: context
type: history
lang: zh
route_role: reference
translation_key: context.history.open-video-model-history
translation_status: source
title: 开源视频生成模型简史：从研究演示到本地可跑
summary: 按论文、仓库与许可可核的时间节点，理清视频生成模型怎样从闭门演示走到 24GB 显存可本地运行，以及开源为什么不等于可商用。
slug: open-video-model-history

depth: deep
deep_minutes: 12
aliases:
- open-video-model-history
canonical_site: context
canonical_path: /article/open-video-model-history/
status: published
diagram: /images/diagrams/zh/open-video-model-history.svg
diagram_alt: 开源视频生成模型五个阶段的时间线示意图。
diagram_caption: 从 2022 年扩散模型进入视频，到 2025 年 7 月 Wan 2.2 以 Apache 2.0 开源，每一阶段都对应可查的论文、仓库或官方发布。
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 研究组
sources:
- arXiv:2204.03458
- arXiv:2311.15127
- arXiv:2408.06072
- arXiv:2412.03603
- GitHub Wan-Video/Wan2.1
- Alibaba Cloud Blog 602413
last_verified: '2026-12-27'
review_due: '2027-06-25'
related: [context.history.ai-video-history, context.history.generative-vfx, context.literacy.ai-label-law]
source_kind: sourced
content_type: historical-analysis
year_start: 2022
year_end: 2025
year_label: "2022–2025"
circa: false
era: "ai-generated-image"
region: ["world"]
track: ["technology"]
timeline_node: true
timeline_order: 20
timeline_note: "2022 扩散模型进入视频，2025 年 7 月 Wan 2.2 以 Apache 2.0 开源。"
---
<p>开源视频生成模型不是某一天突然出现的。它沿着三条线推进：研究论文把视频生成变成可训练的工程问题，开源社区用可复现的代码降低门槛，模型厂商在 2024 年底到 2025 年把十亿参数级模型放到公开许可下。把这三条线分开看，就不容易被“最强模型”之类的宣传词带偏。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="open-video-model-history-core">
  <img src="/images/diagrams/zh/open-video-model-history.svg" width="1280" height="720" alt="开源视频生成模型五个阶段的时间线：2022 扩散进入视频、2023 开源权重、2024 十亿级开源、2025 初 Wan 2.1、2025 中 Wan 2.2。">
  <figcaption>从 2022 年扩散模型进入视频，到 2025 年 7 月 Wan 2.2 以 Apache 2.0 开源，每一阶段都对应可查的论文、仓库或官方发布。</figcaption>
</figure>
<!-- DIAGRAM_END -->

**结论：** 视频生成走向本地可跑，靠的是三件事同时发生——扩散模型方法公开（2022）、开源权重出现（2023）、以及 Apache 2.0 这类宽松许可下的大模型放出（2025）。选模型时先查“有没有权重、什么许可、官方给的显存与分辨率”，再谈效果。

**适用条件：** 你想在本地或自己的服务器上做短视频镜头、分镜预演、素材变体，预算有限，愿意花时间读仓库说明与许可原文。

**不适用：** 要求广播级稳定交付、需要确定性画面控制、或所在机构禁止使用生成式模型时，不要把“本地可跑”当作“可以交付”。

<p><strong>今天怎么用</strong></p>
<ul><li>把模型按“论文出处、首发日期、权重许可、官方显存口径”四项登记成台账，模型更新时只改一行。</li><li>先看官方仓库的 README 与 LICENSE，再看第三方测评；测评只作参考，不作许可依据。</li><li>本地部署前，用官方给出的最小模型或低分辨率档位跑通一条 5 秒样片，再决定是否升档。</li></ul>

| 时间 | 事件 | 公开材料 | 改变了什么 |
| --- | --- | --- | --- |
| 2022-04 | Video Diffusion Models | arXiv:2204.03458 | 把去噪扩散模型用于视频，证明时空联合训练可行 |
| 2022-05 | CogVideo | arXiv:2205.15868；GitHub THUDM/CogVideo | 较早开源的文本到视频代码与模型 |
| 2022-09 至 10 | Make-A-Video、Imagen Video | arXiv:2209.14792、arXiv:2210.02303 | 闭门演示把质量上限抬高，但权重未公开 |
| 2023-11 | Stable Video Diffusion | arXiv:2311.15127 | 图生视频放出权重，本地玩家第一次能上手 |
| 2024-02 | Open-Sora | GitHub hpcaitech/Open-Sora | 用公开代码复现训练与推理全流程 |
| 2024-08 | CogVideoX | arXiv:2408.06072；GitHub THUDM/CogVideo | 5B 级开源模型，单卡可跑的门槛下降 |
| 2024-11 | LTX-Video | GitHub Lightricks/LTX-Video | 主打更快的生成速度，面向消费级显卡 |
| 2024-12-03 | HunyuanVideo | arXiv:2412.03603；GitHub Tencent-Hunyuan/HunyuanVideo | 13B 开源权重，但使用腾讯社区许可，不等于通用开源 |
| 2025-02-25 | Wan 2.1 | GitHub Wan-Video/Wan2.1 | Apache 2.0 下的 14B 与 1.3B 两档；1.3B 官方称 8.2GB 显存可生成 480P |
| 2025-07-28 | Wan 2.2 | Alibaba Cloud Blog 602413 | 首个开源 MoE 视频模型：总参 27B、每步激活 14B，另有 5B 统一模型，Apache 2.0 |

> 读表提醒：发布时间以论文或官方仓库为准；同一模型后续常有小幅更新（2.1 → 2.2），台账里记清版本号，不要只写“Wan”。

## 开源不等于可商用：四类许可

| 许可类型 | 代表模型 | 要核对什么 | 常见误区 |
| --- | --- | --- | --- |
| Apache 2.0 等宽松许可 | Wan 2.1、Wan 2.2、Open-Sora | 保留版权与许可声明；商标与专利条款 | 以为生成内容自动归属平台，或反过来以为平台拥有你的提示词 |
| 社区许可（带条件） | HunyuanVideo（腾讯社区许可） | 地域限制、月活门槛、是否需要另行申请 | 看到“开源”二字就当成可无条件商用 |
| 负责任使用类许可 | 部分模型采用 OpenRAIL 系许可 | 用途限制清单、下游分发是否需同样限制 | 只看代码仓库 license，忽略权重仓库的模型卡 |
| 未放权重的研究模型 | Make-A-Video、Imagen Video 等 | 只能读论文，没有可下载权重 | 把论文演示当作可复现产品 |

**核对顺序：** 代码仓库 LICENSE → 权重仓库（Hugging Face / ModelScope）模型卡 → 官方 FAQ 与商标条款 → 平台规则与行业规范。四处有一处不确定，就按“不可商用”处理，直到问清楚为止。

| 动机 | 具体收益 | 代价 |
| --- | --- | --- |
| 数据不出本机 | 客户素材、未公开剧本留在本地硬盘 | 需要自己承担环境、驱动与安全更新 |
| 成本可预测 | 一次装好后按电费和折旧算 | 显卡采购或租用前期投入高 |
| 版本可锁定 | 模型权重与推理代码可存档复现 | 老版本可能缺修复补丁，需自行记录 |
| 工作流可拼装 | 可以和剪辑、字幕、配音脚本串起来 | 没有客服兜底，出问题要读日志与 issue |

## 完整例子：24GB 显存怎么选模型

某三人内容小组要做 5 秒、720P 以下的产品镜头预演，准备了一台 24GB 显存的显卡。按官方公开口径做一版选型表（未在本机实测，仅作预算推演）：

| 候选 | 官方公开口径 | 24GB 显存判断 | 建议 |
| --- | --- | --- | --- |
| Wan 2.1 1.3B | 官方称 480P 约需 8.2GB 显存 | 富余，先跑通全流程 | 作为第一档试跑 |
| Wan 2.1 14B | 官方推荐更高显存档位，未给 24GB 结论 | 需要量化或分块推理，速度下降 | 只在 1.3B 验证通过后再试 |
| Wan 2.2 TI2V-5B | 官方称可在消费级显卡运行，输出 720P 24fps | 较可行，需按仓库说明调整 | 需要 720P 时优先试 |
| Wan 2.2 A14B 系列 | 总参 27B、激活 14B | 24GB 下吃紧 | 先看官方显存说明再决定 |

**工期记录写法：** “5 秒 720P 单条，8 步采样，含加载 3 分 20 秒；失败 2 次，失败原因均为提示词过长导致截断。”这种记录比“效果不错”有用得多。

| 失败现象 | 可能原因 | 修复动作 |
| --- | --- | --- |
| 安装完 import 直接报 CUDA 错误 | PyTorch 版本与显卡驱动不匹配 | 按官方 README 的版本表重装，不要混用旧环境 |
| 显存不足（OOM） | 分辨率、帧数或精度超过当前档位 | 降分辨率或帧数，改用量化版或小模型 |
| 生成画面闪烁、物体变形 | 提示词过长被截断，或步数过低 | 缩短提示词到官方上限内，提高步数重试 |
| 画面有水印或标识覆盖 | 用了带标识约束的权重却未按许可署名 | 按许可要求署名或替换为其他模型 |
| 想商用却发现许可不允许 | 只看了代码 license，没看权重模型卡 | 换用 Apache 2.0 模型，或取得书面授权后再用 |
| 同样的提示词每次结果差异大 | 未固定随机种子与采样器 | 记录 seed、采样器、步数，复现时一起带上 |

## 验收清单

- [ ] 模型名称、版本、发布日期已记录在台账，能指出对应论文或仓库。
- [ ] 代码许可与权重许可分别核对过，并保存了页面快照或链接。
- [ ] 官方给出的显存、分辨率、时长口径已抄进记录，标明了是否本机实测。
- [ ] 本机已用最小档位跑通至少一条样片，记录了耗时、失败次数与原因。
- [ ] 商用或对外发布前，已核对平台规则与 AI 标识要求。

- 本页是历史与选型说明，不构成法律意见；许可以仓库与模型卡原文为准。
- 本页不评价具体模型画质排名，也不承诺任何显卡都能运行；显存数字均为官方公开口径并已注明来源。
- 涉及生成内容归属、训练数据争议与平台标识要求，请看[AI 标识法规与平台规则](/article/ai-label-law/)与[AI 视频发展简史](/article/ai-video-history/)。

## 来源与证据

核查日期：2026-12-27；下次复核：2027-06-25（模型许可变化频繁，届时以官方仓库与模型卡为准）。

<!-- SOURCES_START -->
## 参考与延伸阅读

- [1. Ho et al., Video Diffusion Models, arXiv:2204.03458](https://arxiv.org/abs/2204.03458) — 官方公开页面
- Hong et al., CogVideo, arXiv:2205.15868，https://arxiv.org/abs/2205.15868 ；代码仓库 https://github.com/THUDM/CogVideo
- [3. Blattmann et al., Stable Video Diffusion, arXiv:2311.15127](https://arxiv.org/abs/2311.15127) — 官方公开页面
- [4. Yang et al., CogVideoX, arXiv:2408.06072](https://arxiv.org/abs/2408.06072) — 官方公开页面
- Kong et al., HunyuanVideo, arXiv:2412.03603，https://arxiv.org/abs/2412.03603 ；仓库 https://github.com/Tencent-Hunyuan/HunyuanVideo
- [6. Wan-Video, Wan2.1 官方仓库（Apache 2.0）](https://github.com/Wan-Video/Wan2.1) — 官方公开页面
- [7. Alibaba Cloud, Alibaba Releases Wan2.2, 2025-07-29](https://www.alibabacloud.com/blog/602413) — 官方公开页面
- [8. Lightricks, LTX-Video 官方仓库](https://github.com/Lightricks/LTX-Video) — 官方公开页面
- [9. hpcaitech, Open-Sora 官方仓库](https://github.com/hpcaitech/Open-Sora) — 官方公开页面

<!-- SOURCES_END -->
