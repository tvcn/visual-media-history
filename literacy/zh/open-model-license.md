---
id: context.literacy.open-model-license
site: context
type: article
lang: zh
route_role: core
translation_key: context.literacy.open-model-license
translation_status: source
title: "开源模型、权重与数据许可：别把“开源”当“随便商用”"
summary: "本地 AI 创作者怎么查模型许可：代码许可（MIT/Apache）不等于权重许可；输出物商用、训练数据来源、声音/肖像授权要分开判断。非法律意见。"
slug: open-model-license
aliases: [open-model-license]
canonical_site: context
canonical_path: /article/open-model-license/
status: published
diagram: /images/diagrams/zh/open-model-license.svg
diagram_alt: 开源模型许可：代码、权重与输出物分开看
diagram_caption: 非法律意见；不同模型许可差异大，商用前读原文与版本。
difficulty: intermediate
stage: context
format: short-film
authors: [TVCN 编辑部]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [S-GOV, S-USCO, S-WIPO]
depth: deep
deep_minutes: 9
related: []
source_kind: sourced
content_type: compliance-guide
---
<!-- DEEP_DIVE_START -->
<p>任务与结论：结论：看到一个模型“开源”，要分别查代码许可、权重许可、输出物条款与训练数据来源；四件事不能互相替代。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="open-model-license-core">
  <img src="/images/diagrams/zh/open-model-license.svg" width="1280" height="720" alt="开源模型许可：代码、权重与输出物分开看">
  <figcaption>非法律意见；不同模型许可差异大，商用前读原文与版本。</figcaption>
</figure>
<!-- DIAGRAM_END -->

MIT/Apache 等代码许可通常只覆盖训练/推理代码；模型权重常使用自定义协议，可能有用户规模、商用、再分发或署名限制；生成内容还可能涉及第三方作品或肖像。

| 对象 | 常见许可 | 商用前要查 |
| --- | --- | --- |
| 代码 | MIT、Apache 2.0 等 | 保留版权声明/许可文本 |
| 模型权重 | 自定义模型协议、社区许可等 | 是否允许商用、日活/月活门槛、再分发条件 |
| 输出物 | 通常由模型协议或平台条款规定 | 是否可商用、是否需标注 AI 生成 |
| 训练数据/风格 | 来源不明或第三方版权 | 是否涉及受保护作品、角色/声音/肖像 |

## 操作步骤

1. **先分代码与权重**：在仓库里找到 LICENSE 与模型卡（model card），分别保存链接与版本。
2. **读商用与规模条款**：重点看 commercial use、monthly active users、redistribution、attribution 与禁止用途。
3. **查输出物要求**：确认生成视频/音频能否商用、是否需要 AI 标识、能否再训练。
4. **做一张模型台账**：记录模型名、版本、许可 URL、下载日期、用途与限制，交付时一起留档。

例如某模型代码是 Apache 2.0，但权重协议要求月活超过 7 亿需单独授权；如果只看了代码 LICENSE 就商用，就会漏掉真正约束。具体门槛以模型官方协议为准。

## 常见失败与误读

- 把 GitHub 上的代码 LICENSE 当全部许可
- 以为本地跑就等于无版权风险
- 忽略 AI 生成标识与平台规则

- [ ] 能分开代码/权重/输出/数据四项
- [ ] 知道要读模型卡与协议原文
- [ ] 能说出商用/规模/再分发要查什么
- [ ] 会建模型许可台账

<!-- SOURCES_START -->
## 参考与延伸阅读

- [1. 中国政府网政策与法规公开页](https://www.gov.cn/（核对公开法规与政策文本）) — 官方公开页面
- [2. 美国版权局 US Copyright Office](https://www.copyright.gov/（核对美国版权与合理使用公开资料）) — 官方公开页面
- [3. 世界知识产权组织 WIPO](https://www.wipo.int/（核对国际版权/许可基础知识）) — 官方公开页面

<!-- SOURCES_END -->
