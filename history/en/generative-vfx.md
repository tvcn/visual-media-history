---
id: context.history.generative-vfx.en
site: context
type: history
lang: en
route_role: reference
translation_key: context.history.generative-vfx
translation_status: ai_edited
title: 'Generative Post: Where AI Helps Restoration, Compositing and Remakes'
summary: From AI-assisted backgrounds in The Dog & the Boy to the 2024 intertitle row, what generative methods can do in post, where they should stop, and how crews keep records.
slug: generative-vfx

depth: deep
deep_minutes: 11
aliases:
- generative-vfx
canonical_site: context
canonical_path: /en/article/generative-vfx/
status: published
diagram: /images/diagrams/en/generative-vfx.svg
diagram_alt: Four-column chart showing where generative AI fits in post-production and where it does not.
diagram_caption: Restore and enhance, extend and composite, replace and remake, do not substitute: each column lists practice and record-keeping duties.
difficulty: intermediate
stage: field-note
format: handbook
authors:
- TVCN Research Desk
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
---
<p>Generative methods entered film post-production through patching and erasing before they were used to remake whole scenes. Documented public cases usually treat generated output as one layer of material that artists, compositors and colourists bring back into the existing pipeline by hand. Disputes tend to arise not from the tool itself but from missing disclosure, missing records, or generated images standing in for work that should have been done by people.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="generative-vfx-core-en">
 <img src="/images/diagrams/en/generative-vfx.svg" width="1280" height="720" alt="Four places generative AI enters post-production: restore and enhance, extend and composite, replace and remake, and do not substitute, each with practice and record duties.">
 <figcaption>Restore and enhance, extend and composite, replace and remake, do not substitute: each column lists practice and record-keeping duties.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** Generative methods suit tasks that a person can review and roll back — set extension, object removal, restoration, concept previews. They do not suit quietly replacing factual records, performances, or credited creative labour. The key process question is not whether AI is used, but whether work is **layered, logged and disclosed**.

**When this applies:** You are an independent director, post house or content team adding generative tools to an existing edit and compositing pipeline, and you can keep input and output records for each generation.

**When it does not:** Documentaries dealing with news facts or testimony, actors and crews whose contracts ban AI, and rushed jobs with no capacity to review outputs.

<p><strong>Use it today</strong></p>
<ul><li>Put generated layers on their own compositing track, named with a GEN_ prefix, never mixed into the original plate layer.</li><li>Keep a record card per shot: model, version, prompt, reference, seed and editor.</li><li>Before delivery check three things on every shot: light direction, contact shadows, and stray text or logos that should not be there.</li></ul>

## Four areas and their limits

| Area | Typical task | Use generative tools | Do not use generative tools | Record needed |
| --- | --- | --- | --- | --- |
| Restore and enhance | Denoise, scratch removal, upscaling, frame interpolation | Archive restoration support, mild focus recovery | Presenting invented detail as on-site evidence | Side-by-side original and restored frames, algorithm and parameters |
| Extend and composite | Set extension, object removal, sky replacement, matte support | Out-of-frame extension, clearing non-narrative areas | Rewriting key events or action | Original plate, generated layers and final project file |
| Replace and remake | Swapping intertitles, posters, prop lettering | Stylised graphics in non-core moments | Real media, archive footage, news screenshots | State the generated extent and manual edits |
| Do not substitute | Key faces, testimony, credited authorship | Concept reference only | Final delivery posing as original material | Keep source material; no invisible substitution |

## Checkable public milestones

| Date | Event | Practice | Dispute or lesson |
| --- | --- | --- | --- |
| 2021 | C2PA founded by Adobe, Arm, BBC, Intel, Microsoft and Truepic | Developed content provenance and edit records (Content Credentials) | Provenance and labelling become an industry topic |
| 2023-01-31 | Netflix short The Dog & the Boy released | Backgrounds for all shots start from hand-drawn concepts, pass through image generation and are adjusted by hand; credited AI + Human | Pushback in Japan and abroad over labour-saving claims; the credit line is widely discussed |
| From 2023 | Runway, Adobe Firefly and peers bring generative video and fill into creative tools | Generative expand, style transfer, object removal | Confirm asset-library licences and training-data statements before commercial use |
| 2024-02 | OpenAI unveils Sora demos | Long text-to-video demonstrations | Demo quality is still far from controllable delivery |
| 2024-03 | Theatrical film Late Night with the Devil draws criticism over three AI-generated intertitles | Directors say three stills were further edited and shown briefly | Even small uses affect audience trust when disclosure is missing |
| 2025-09-01 | China's Measures for Labelling AI-Generated Synthetic Content take effect | Explicit and implicit labels required for generated content | Platform distribution in China follows these rules |

## How to do it: a five-step record workflow

1. **Agree the baseline.** Before shooting or post starts, decide which stages may use generative tools and which are reference only; write it into the call sheet or post brief.
2. **Keep originals read-only.** Store original plates separately with read-only access; all restoration and generation happens on copies.
3. **Log every shot.** Each output gets a card: purpose, model and version, prompt, references, seed, parameters, manual edits, reviewer.
4. **Composite in layers.** Name generated and original layers separately, keep a rollback-capable project file, and deliver both the project and the index of record cards.
5. **Disclose and label.** Add explicit labels or end credits as rules require; repeat them on posters and cutdowns, not only in the main film.

A short film needs a 1970s studio backdrop card and cannot afford a set. The team's steps and records (teaching example, not a real project):

| Step | Action | Record | Time |
| --- | --- | --- | --- |
| 1 | Hand-drawn concept fixes the composition | Concept v1, approver | 40 min |
| 2 | Image generation produces 3 base versions | Model name, prompt, reference, three seeds | 25 min |
| 3 | Artist repaints lettering and station logo over the base | Two edit notes, editor | 60 min |
| 4 | Composite into the film, grade to match | Project file GEN_interstitial_03 | 20 min |
| 5 | End credit: contains AI-assisted generated imagery | Screenshot of credit, reviewer | 5 min |

Total 2.5 hours, about 40 per cent less than our estimate for hiring an illustrator to repaint the same card, but with added logging and review costs. The number illustrates a trade-off, not an industry statistic.

## Failures and fixes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Viewers spot the generated look at once | Garbled text, malformed hands or wrong perspective | Use generation for the base only; hand-repaint text and key structures |
| Light does not match live plates | No reference image or light-direction note in the prompt | Put key-light direction in the prompt and add contact shadows in compositing |
| Withdrawal requested after delivery | No prior disclosure of generative material | Agree disclosure wording in the contract and end credits, keep a replacement option |
| Archive restoration accused of rewriting history | Upscaling invented detail absent from the source | Keep the native-resolution version, publish a comparison and state the restoration scope |
| Output cannot be reproduced after a tool shuts down | Closed online model used without saving outputs and parameters | Archive generated layers and parameter logs after the project ends |

## Checklist

- [ ] Written agreement exists on permitted generative uses and disclosure before the project starts.
- [ ] Originals are read-only; generation and restoration run on copies.
- [ ] Every generated shot has a record card with model, version, prompt, reference, parameters and reviewer.
- [ ] Composites keep original and generated layers with a usable rollback path.
- [ ] Film, posters and cutdowns all carry the agreed label or note.

## Limits

- This page covers post-production practice and public reporting, not legal advice; labelling duties follow the official text of the Measures for Labelling AI-Generated Synthetic Content and platform rules.
- For classic effects and keying history read [a short history of VFX](/en/article/vfx-history/); for models and licences read [open video models](/en/article/open-video-model-history/).
- No AI-generated image is used to illustrate this article; the diagram is an original TVCN SVG.

Checked 2026-12-27; next review 2027-06-25.

<!-- SOURCES_START -->
## References and further reading

- [1. ITmedia NEWS, Netflix releases a short anime with AI-generated backgrounds, 2023-02-03](https://www.itmedia.co.jp/news/article/2302/03/1230203141/) — official public page
- [2. Netflix Partner Help Center, Using Generative AI in Content Production](https://partnerhelp.netflixstudios.com/hc/en-us/articles/43393929218323-Using-Generative-AI-in-Content-Production) — official public page
- [3. C2PA, Coalition for Content Provenance and Authenticity](https://c2pa.org/) — official public page
- [4. Cyberspace Administration of China et al., Measures for Labelling AI-Generated Synthetic Content, 2025-03-14](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) — official public page
- [5. SlashFilm, Late Night With The Devil's AI Art Controversy, Explained, 2024-03-22](https://www.slashfilm.com/1545857/late-night-with-the-devil-ai-art-controversy-explained-horror/) — official public page
- [6. OpenAI, Sora introduction page](https://openai.com/index/sora/) — official public page

<!-- SOURCES_END -->
