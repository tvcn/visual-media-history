# 影像史与影像素养开放知识库 / Visual Media History

> TVCN 的开源影像史内容仓：**152 篇中英双语文章（76 对）**，从暗箱、1839 年达盖尔法、卢米埃尔到流媒体与 AI 影像；另有动画史话与版权、伦理、平台规则等影像素养内容。全部为可检索、可引用的 Markdown。

对应网站：

- 影像史：<https://his.tvcn.org/>（3 大栏目 · 时间线 · 动画史话 · 素养与合规）
- 主站入口：<https://tvcn.org/>
- 姊妹内容仓：[视频制作开放课程](https://github.com/tvcn/video-production-course) · [免费可商用视频资源](https://github.com/tvcn/free-video-resources)


<figure class="article-diagram" data-media-id="reading-path-README">
  <figcaption>Reading path: key takeaway → timeline → production shifts → common misreadings and evidence limits → how to use it today (with a self-check list).</figcaption>
</figure>

## 目录结构

```text
visual-media-history/
├─ history/{zh,en}/       影像史长廊（56 篇 / 28 对）
├─ animation/{zh,en}/     动画史话（8 篇 / 4 对）
├─ literacy/{zh,en}/      素养与合规（88 篇 / 44 对）
├─ images/diagrams/{zh,en}/  原创图解 SVG
├─ index.json             机器可读索引（152 条）
├─ README.md
└─ LICENSE                内容许可（CC BY-SA 4.0）
```

## 三个栏目

| 栏目 | 篇数 | 读什么 |
| --- | ---: | --- |
| **history · 影像史长廊** | 56（28 对） | 摄影术、电影、电视、数字与流媒体的技术—产业时间线；关键人物、代表作品与转折点 |
| **animation · 动画史话** | 8（4 对） | 从赛璐珞到数码上色、3D 与 AI 动画的制作流程迁移 |
| **literacy · 素养与合规** | 88（44 对） | 版权链、授权合同、肖像与隐私、AI 披露、平台规则、媒介素养与事实核对 |

## 怎么读

- **按时间线入门**：先读 [`history/zh/`](history/zh/) 中编号靠前的通史文章，再按兴趣读到 [`animation/zh/`](animation/zh/)。
- **做片子前查边界**：直接进 [`literacy/zh/`](literacy/zh/)，按版权、合同、隐私、平台规则等主题检索。
- **按索引找**：[`index.json`](index.json) 记录 `id`、`lang`、`v5_section`、`type`、`title`、`summary`、`slug`、`file`、`diagram` 与 `deep_minutes`；中英配对共用 `translation_key`。
- **引用格式**：请保留页面标题、TVCN 影像史、原文链接与许可说明；欢迎在论文、课程与科普内容中引用。

## 编辑标准

- **史实优先**：年代、人物、作品与术语以权威机构、博物馆、档案馆或学术来源为准；正文保留参考来源。
- **不写神话**：区分“技术发明”“商业成功”与“文化影响”，避免把复杂历史压成单一英雄叙事。
- **中英对齐**：同一 `translation_key` 的中英文必须落在同一栏目，事实与数字一致。
- **图解原创**：`images/` 中的图解为 TVCN 原创，标注 CC BY-SA 4.0。

## 如何贡献

1. 事实纠错：请提 Pull Request 或 Issue，附可核验的一手来源（机构页面、论文、档案编号或出版物页码）。
2. 新增条目：放入对应 `<栏目>/<语言>/<slug>.md`，同步更新 `index.json`，并确保中英配对落在同一栏目。
3. 新增图解：放入 `images/diagrams/<语言>/`，正文以相对路径引用，并在 `index.json` 填入 `diagram`。
4. 不要提交未经核实的传言、无来源的年表或侵权图片。

## 许可

- 文字、时间线与原创图解：**CC BY-SA 4.0**（见 [LICENSE](LICENSE)）。
- 引用来源中的图片、作品与商标归原权利人，本仓仅作说明与评论引用。
- TVCN 名称与标识不在 CC BY-SA 4.0 授权范围内。

---

## English

Open knowledge base on visual media history from TVCN: **152 bilingual articles (76 zh/en pairs)** across `history/` (28 pairs), `animation/` (4 pairs) and `literacy/` (44 pairs), with original SVG diagrams in `images/`. All Markdown is licensed CC BY-SA 4.0.