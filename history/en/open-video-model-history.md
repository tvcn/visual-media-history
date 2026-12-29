---
id: context.history.open-video-model-history.en
site: context
type: history
lang: en
route_role: reference
translation_key: context.history.open-video-model-history
translation_status: ai_edited
title: 'Open Video Models: From Demos to Local GPUs'
summary: A source-checked timeline of how open video generation moved from closed demos to 24GB local GPUs, and why open source does not automatically mean commercial use.
slug: open-video-model-history

depth: deep
deep_minutes: 12
aliases:
- open-video-model-history
canonical_site: context
canonical_path: /en/article/open-video-model-history/
status: published
diagram: /images/diagrams/en/open-video-model-history.svg
diagram_alt: Timeline diagram of five stages in open video generation models.
diagram_caption: From diffusion models entering video in 2022 to Wan 2.2 shipping under Apache 2.0 in July 2025, each stage maps to a checkable paper, repository or official release.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Research Desk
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
---
<p>Open video generation did not appear on a single day. Three lines moved together: research papers turned video generation into a trainable engineering problem, open communities lowered the barrier with reproducible code, and model makers released billion-parameter weights under public licences between late 2024 and 2025. Keeping these lines apart makes marketing claims much easier to judge.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="open-video-model-history-core-en">
 <img src="/images/diagrams/en/open-video-model-history.svg" width="1280" height="720" alt="Timeline of five stages in open video models: diffusion enters video in 2022, open weights in 2023, 10B-class releases in 2024, Wan 2.1 in early 2025, Wan 2.2 in mid 2025.">
 <figcaption>From diffusion models entering video in 2022 to Wan 2.2 shipping under Apache 2.0 in July 2025, each stage maps to a checkable paper, repository or official release.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** Local video generation became practical because three things happened together — public diffusion methods (2022), open weights (2023), and large models released under permissive licences such as Apache 2.0 (2025). Choose a model by checking whether weights exist, which licence applies, and what VRAM and resolution the publisher states, before comparing quality.

**When this applies:** You want local or self-hosted short shots, storyboard previews or material variants on a limited budget, and you are willing to read repository notes and licence text.

**When it does not:** If you need broadcast-grade reliable delivery, deterministic frame control, or your organisation bans generative models, "runs locally" is not the same as "safe to deliver".

<p><strong>Use it today</strong></p>
<ul><li>Register each model with four fields: paper source, first release date, weight licence, and official VRAM figures. Update only that row when a model changes.</li><li>Read the official README and LICENSE before third-party reviews; reviews are reference, not licence evidence.</li><li>Run one 5-second sample with the smallest official variant or lowest resolution before upgrading.</li></ul>

## Five stages, 2022 to 2025

| Date | Event | Public material | What changed |
| --- | --- | --- | --- |
| 2022-04 | Video Diffusion Models | arXiv:2204.03458 | Applied denoising diffusion to video and showed joint spatio-temporal training works |
| 2022-05 | CogVideo | arXiv:2205.15868; GitHub THUDM/CogVideo | An early open text-to-video codebase and model |
| 2022-09 to 10 | Make-A-Video, Imagen Video | arXiv:2209.14792, arXiv:2210.02303 | Closed demos raised the quality ceiling without releasing weights |
| 2023-11 | Stable Video Diffusion | arXiv:2311.15127 | Image-to-video weights released, letting local users try it |
| 2024-02 | Open-Sora | GitHub hpcaitech/Open-Sora | Reproduced training and inference in public code |
| 2024-08 | CogVideoX | arXiv:2408.06072; GitHub THUDM/CogVideo | 5B-class open model lowered the single-GPU barrier |
| 2024-11 | LTX-Video | GitHub Lightricks/LTX-Video | Focused on faster generation for consumer GPUs |
| 2024-12-03 | HunyuanVideo | arXiv:2412.03603; GitHub Tencent-Hunyuan/HunyuanVideo | 13B open weights under a Tencent community licence, not a generic open-source licence |
| 2025-02-25 | Wan 2.1 | GitHub Wan-Video/Wan2.1 | 14B and 1.3B sizes under Apache 2.0; the 1.3B model is cited at 8.2GB VRAM for 480P |
| 2025-07-28 | Wan 2.2 | Alibaba Cloud Blog 602413 | First open MoE video model: 27B total, 14B active, plus a 5B unified model, Apache 2.0 |

> Reading note: release dates follow the paper or official repository. Models receive small updates (2.1 to 2.2), so record the exact version rather than just "Wan".

| Licence type | Examples | What to check | Common mistake |
| --- | --- | --- | --- |
| Permissive licences such as Apache 2.0 | Wan 2.1, Wan 2.2, Open-Sora | Keep copyright and licence notices; trademark and patent clauses | Assuming the platform owns your outputs, or that you own the base model |
| Community licences with conditions | HunyuanVideo (Tencent community licence) | Regional limits, monthly-active-user thresholds, separate permission | Treating the word "open" as unconditional commercial permission |
| Responsible-use licences | Some models using OpenRAIL-family terms | Use restrictions and downstream sharing obligations | Reading only the code licence and skipping the weight model card |
| Research-only releases | Make-A-Video, Imagen Video and similar | Papers only, no downloadable weights | Mistaking a paper demo for a reproducible product |

**Check order:** repository LICENSE, then the weight repository (Hugging Face or ModelScope) model card, then the official FAQ and trademark terms, then platform rules. If any of the four is unclear, treat the model as not cleared for commercial use until confirmed.

## Why move to local

| Motive | Benefit | Cost |
| --- | --- | --- |
| Data stays on device | Client footage and unreleased scripts remain on local disks | You own environment, driver and security updates |
| Predictable cost | After setup, cost is electricity and hardware depreciation | High upfront GPU purchase or rental |
| Locked versions | Weights and inference code can be archived and reproduced | Old versions may lack fixes, so document them |
| Composable workflow | Can be chained with editing, subtitle and voice scripts | No support desk; you read logs and issues yourself |

A three-person content team needs 5-second preview shots at 720P or below and has one 24GB GPU. The selection table below uses official public figures only. It is a planning estimate, not a measured benchmark on this machine.

| Candidate | Official public figure | 24GB judgement | Recommendation |
| --- | --- | --- | --- |
| Wan 2.1 1.3B | Official figure of about 8.2GB VRAM for 480P | Comfortable; run the full pipeline first | Use as the first test tier |
| Wan 2.1 14B | Publisher states higher VRAM tiers, no 24GB conclusion given | Needs quantisation or offloading; slower | Try only after the 1.3B path works |
| Wan 2.2 TI2V-5B | Runs on consumer GPUs per publisher; 720P at 24fps | Feasible with repository settings | Prefer when 720P is required |
| Wan 2.2 A14B series | 27B total, 14B active | Tight on 24GB | Read the official VRAM notes first |

**How to log the job:** "5s 720P clip, 8 sampling steps, 3m20s including model load; 2 failures, both from prompts exceeding the token limit and being truncated." That record is far more useful than "looks good".

## Failures and fixes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| CUDA error right after install | PyTorch version does not match the GPU driver | Reinstall following the official README version table instead of mixing old environments |
| Out of memory | Resolution, frame count or precision exceeds the tier | Lower resolution or frames, use a quantised build or a smaller model |
| Flicker or warped objects | Prompt truncated by the length limit, or steps too low | Shorten prompt to the official limit and raise steps |
| Watermark overlay appears | Using weights with marking terms without the required attribution | Add attribution as required or switch to another model |
| Commercial use blocked later | Only the code licence was read | Switch to an Apache 2.0 model or obtain written permission |
| Results differ on every run | Seed and sampler were not fixed | Record seed, sampler and steps together for reproduction |

## Checklist

- [ ] Model name, version and release date are in the register with a paper or repository reference.
- [ ] Code licence and weight licence were checked separately, with links or snapshots saved.
- [ ] Official VRAM, resolution and duration figures are copied into the record and marked whether they were measured locally.
- [ ] At least one sample ran locally on the smallest tier, with duration, failure count and cause logged.
- [ ] Platform rules and AI labelling requirements were checked before commercial release.

## Limits

- This page is history and selection guidance, not legal advice; licences follow the repository and model card text.
- It does not rank image quality and does not promise any GPU will run any model; VRAM figures are publisher statements with sources.
- For output ownership, training-data disputes and labelling duties, read [AI labelling law and platform rules](/en/article/ai-label-law/) and [a short history of AI video](/en/article/ai-video-history/).

Checked 2026-12-27; next review 2027-06-25 (licence terms change often, so confirm against official repositories then).

<!-- SOURCES_START -->
## References and further reading

- [1. Ho et al., Video Diffusion Models, arXiv:2204.03458](https://arxiv.org/abs/2204.03458) — official public page
- Hong et al., CogVideo, arXiv:2205.15868, https://arxiv.org/abs/2205.15868 ; code https://github.com/THUDM/CogVideo
- [3. Blattmann et al., Stable Video Diffusion, arXiv:2311.15127](https://arxiv.org/abs/2311.15127) — official public page
- [4. Yang et al., CogVideoX, arXiv:2408.06072](https://arxiv.org/abs/2408.06072) — official public page
- Kong et al., HunyuanVideo, arXiv:2412.03603, https://arxiv.org/abs/2412.03603 ; repository https://github.com/Tencent-Hunyuan/HunyuanVideo
- [6. Wan-Video, Wan2.1 official repository (Apache 2.0)](https://github.com/Wan-Video/Wan2.1) — official public page
- [7. Alibaba Cloud, Alibaba Releases Wan2.2, 2025-07-29](https://www.alibabacloud.com/blog/602413) — official public page
- [8. Lightricks, LTX-Video official repository](https://github.com/Lightricks/LTX-Video) — official public page
- [9. hpcaitech, Open-Sora official repository](https://github.com/hpcaitech/Open-Sora) — official public page

<!-- SOURCES_END -->
