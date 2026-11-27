## Verification notes (fact-check pass, 2026-11-02)

**How this pass was done:** each primary source I could reach was fetched directly: the Seed blog, the arXiv abstract, the fal 2.0 and 2.5 schemas and docs, Replicate, the Comfy Router mirrors of the BytePlus schema for 2.0 and 2.5, and the Volcengine official prompt guide. I also fetched APIYI, Runware, Higgsfield, TechNode, Atlas Cloud, DEV, heyuan, Pathcan, RunDiffusion, Morphic and Dreamina.

**Limits of this pass:**
- The shared web-search budget was already used up when this pass started, so no new searches were possible. Only direct page fetches worked.
- The BytePlus ModelArk tutorial and prompt-guide bodies still do not render.
- Runway's help page returned 403.
- The arXiv HTML full text returned 404, so only the arXiv abstract was readable.

**Corrections made:**
1. **2.0 at 1080p is now marked as conflicting.** The Comfy Router mirror of the BytePlus schema says: "Seedance 2.0, 2.0 fast & 2.0 mini do not support 1080p; Seedance 2.5 supports 480p, 720p, 1080p." APIYI says 2.0 standard reaches 1080p. fal, Replicate and Morphic offer only 480p and 720p for 2.0.
   - 2.5 at 1080p on Ark/BytePlus is now **VERIFIED in the schema** (Comfy mirror), with APIYI agreeing.
   - fal and Runware cap 2.5 at 720p. Runware says outright: "Seedance 2.5 tops out at 720p."
2. **2.5 API date.** TechNode (31 Jul) said the Ark API was "expected to arrive soon". DEV says "BytePlus ModelArk API opens fully on August 7", gated behind a $30+ balance or a 2.0 resource package. I found no source for the "mid-July" date, so I removed it.
3. **FORCE date of 23 Jun** is REPORTED (Atlas Cloud). TechNode does not mention it.
4. **The "180 s ultra-long mode"** is reported by one outlet (TestingCatalog, via Atlas Cloud and DEV). Atlas says it is not a confirmed spec, and it applies to Jimeng only, not the API. 2.5 extension is reported as "up to two additional passes".
5. **4K.** At FORCE, native 4K was *described* as coming to the 2.0 series (Atlas Cloud, REPORTED). The `4k` enum value appears in the Ark schema, but no model's description claims it. APIYI says "none of the four models support 4K". DEV says the official 2.5 post "does not claim 4K output". Treat 4K output as unavailable.
6. **2.5 audio-only references now conflict.** APIYI says yes. DEV and fal say audio must come with an image or video. The Comfy mirror contradicts itself.
7. **Higgsfield's "50 reference images" claim** conflicts with the official 30 images + 10 videos + 10 audio clips (50 *files*). Corrected.
8. **Wrong quotes fixed:**
   - heyuan does **not** say "muddled compromise". The actual words are "jitter, drift, or an ugly split of the difference".
   - heyuan says eight requirements land four or five "seemingly at random", **not** that the first 2–3 are reliably honoured.
   - RunDiffusion does **not** name the push-in as "most reliable". It says "subtle motion usually works best", and for people it recommends Seedance 1.5 Pro or other models.
9. **The official >4-people warning** is about **reference persons** (参考人物数量超过4人), not about people in the scene in general.
10. **Seed blog phrases:**
    - "unified multimodal audio-video joint generation architecture", "sparse architecture" and "prompt-driven camera planning" are VERIFIED.
    - The blog does **not** contain "minor deformation artifacts", "high-frequency visual noise" or "complex camera movement". The blog uses "combinations of camera movements". I could not check the paper body, so those phrases are now [unverified].
11. **Seedance 1.0 report:** the abstract confirms native multi-shot generation, RLHF and a ~10x inference speedup. "Decoupled spatial/temporal layers" and "multi-shot MM-RoPE" are not in the abstract. They are said to be in the report body but were not re-checked here.
12. **Added facts:**
    - fal 2.5 pricing and token formula.
    - fal 2.5 combined video/audio reference cap of 30.2 s.
    - fal 2.5 language list.
    - 2.5 edit tasks accept only `duration: -1`.
    - The 2.5 draft must be 480p, and its final render defaults to 1080p.
    - `.mov` is ProRes-like 4:4:4 (H.264 High 4:4:4 Predictive/PCM).
    - fal 2.0 image formats are only JPEG/PNG/WebP.
    - fal names first/last frame `image_url` and `end_image_url`.
    - fal's ratio "auto" equals Ark's "adaptive".
13. **Mini:**
    - It exists in the Comfy/Ark schema and in APIYI (`doubao-seedance-2-0-mini-260615`, 720p cap, about half the price).
    - The "mid-June" date is INFERRED from the ID suffix.
    - Dreamina's page claims Mini improves on 2.0 in consistency and adherence. It gives no specs.

**Still uncertain:** whether standard 2.0 renders at 1080p on Ark, Runway's 1080p mode, the exact English BytePlus wording, audio-only references on 2.5, the 2.0 limitation phrases from the paper, `omni_reference_task_type` (APIYI only), and the Seadanse Blender tool (could not be checked).

---

# Seedance 2.0 / 2.5 Research Brief for SEEDANCE_PROMPT_EXPERT (corrected)

**Scope:** ByteDance Seedance 2.0 (plus its Fast and Mini variants) and Seedance 2.5, written for architectural and arch-viz prompting.
**Date:** 2026-11-02.
**Evidence labels:**
- **VERIFIED**: confirmed in this pass against a ByteDance primary source (Seed blog, arXiv abstract, Volcengine official prompt guide) or an official host schema (fal, Replicate, the Comfy Router mirror of BytePlus).
- **REPORTED**: from a secondary or practitioner source.
- **INFERRED**: a recommendation.
- **[unverified]**: could not be confirmed in this pass.

---

## 1. Versions that actually exist (as of Nov 2026)

| Model | Status | IDs | Key facts | Evidence |
|---|---|---|---|---|
| **Seedance 2.0** | Released in China in early Feb 2026. Seed blog dated **12 Feb 2026**. arXiv report submitted **15 Apr 2026** | BytePlus: `dreamina-seedance-2-0-260128`. Volcengine: `doubao-seedance-2-0-260128` | Joint audio-video, 4–15 s, native 480p/720p, up to 9 images + 3 videos + 3 audio clips | VERIFIED (Seed blog, arXiv 2604.14148 abstract, Comfy schema) |
| **Seedance 2.0 Fast** | Released alongside 2.0 ("accelerated version for low-latency scenarios") | `…-2-0-fast-260128` | Max 720p | VERIFIED that it exists (arXiv) and does not do 1080p (Comfy schema) |
| **Seedance 2.0 Mini** | ID suffix suggests mid-June 2026 (INFERRED) | `doubao-seedance-2-0-mini-260615` | Max 720p (VERIFIED, Comfy: "2.0 mini does not support 1080p"). About half the price of standard 2.0 (REPORTED, APIYI). Dreamina claims better motion consistency and adherence than 2.0 but publishes no specs | REPORTED |
| **Seedance 2.5** | Unveiled 23 Jun 2026 at Volcano Engine FORCE (REPORTED, Atlas Cloud). Launched **31 Jul 2026** on Jimeng AI and Doubao Pro (VERIFIED, TechNode). BytePlus ModelArk API "opens fully on August 7" (REPORTED, DEV) | `dreamina-seedance-2-5-260628` / `doubao-seedance-2-5-260628` | 4–30 s; up to 30 images, 10 videos and 10 audio clips (50 files); 24 fps; draft mode; edit/extend; **480p/720p/1080p on Ark** | VERIFIED 30 s and 30/10/10 (TechNode, fal); VERIFIED 1080p in the Ark schema (Comfy mirror); 720p cap on fal and Runware |

**There is no "Seedance 3"** (no source found). 4K was *talked about* at FORCE for the 2.0 series (REPORTED, Atlas Cloud), and `4k` appears in the Ark resolution enum. However, no model description claims it, APIYI says none of the four models support it, and DEV says the 2.5 launch post does not claim it. **Skill default:** 720p is the dependable delivery resolution everywhere. 1080p is dependable only for 2.5 on Ark/BytePlus. Claim no 4K output.

---

## 2. How it works (high level)

- **VERIFIED (Seed blog):** "Built with a unified multimodal audio-video joint generation architecture", taking four input modalities. The conclusion cites "the efficiency of a sparse architecture". The model "features prompt-driven camera planning".
- **VERIFIED (arXiv abstract):** "a unified, highly efficient, and large-scale architecture for multi-modal audio-video joint generation". It is the successor to Seedance 1.0 and 1.5 Pro.
- Audio and picture are generated together. Stereo and multi-track output (music, effects, voice) is VERIFIED in the blog.
- **Lineage:** the Seedance 1.0 report abstract confirms "natively supporting multi-shot generation", precise video captioning in data curation, video RLHF and a ~10x inference speedup. DiT details such as decoupled spatial/temporal layers and multi-shot MM-RoPE are in the report body [not re-checked]. ByteDance has not published the 2.0 internals beyond the summary above.
- **INFERRED practical consequences:**
  - It responds to dense, caption-like prose.
  - Multi-shot structure is native.
  - Prompt clauses compete for attention.
- **VERIFIED official limitations (Seed blog):**
  - detail stability, hyper-realism and dynamic vitality "still requires ongoing refinement";
  - multi-subject consistency, **text rendering accuracy** and complex editing effects have "room for optimization";
  - occasional audio distortion.

  The phrases "minor deformation artifacts" and "high-frequency visual noise" do **not** appear in the blog [unverified; possibly in the paper body].
- **INFERRED impact on architecture:**
  - shimmer on fine repetitive patterns (mesh, louvres, brick bond);
  - thin members bending;
  - unreliable signage.
- **VERIFIED:** with no camera instruction, the model plans its own camera language.

---

## 3. Access routes

| Route | Type | Models | Notes | Evidence |
|---|---|---|---|---|
| **Dreamina (CapCut)** | International consumer web app | 2.0, 2.0 Mini, 2.5 | Modes: first/last frame, multiframe, Omni Reference (@ system). "Extend by 3s" tool for Mini | REPORTED |
| **CapCut app** | Consumer | 2.0 | Limited reference controls | [unverified] |
| **Jimeng AI (即梦) / Doubao Pro** | China consumer | 2.0, 2.5 (2.5 launched here first) | Beta ultra-long mode of up to 180 s, reported by one outlet only and not a confirmed spec | VERIFIED for the 2.5 launch (TechNode); REPORTED for 180 s |
| **Volcengine Ark (火山方舟)** | China API | `doubao-seedance-2-0/2-5-*` | Official Chinese prompt guide (docs 82379/2222480) | VERIFIED |
| **BytePlus ModelArk** | International API | `dreamina-seedance-2-0-260128`, fast, mini, `dreamina-seedance-2-5-260628` | English tutorial and prompt-guide pages exist for 2.0 and 2.5 (bodies did not render). 2.5 access is gated behind a $30+ balance or a 2.0 resource package | VERIFIED that the pages exist; REPORTED for the gating (DEV) |
| **fal.ai** | API and playground | `bytedance/seedance-2.0/{text-to-video, image-to-video, reference-to-video}`, same pattern for `seedance-2.5` | 480p/720p only on both | VERIFIED |
| **Replicate** | API | `bytedance/seedance-2.0` | `[Image1]` bracket tags | VERIFIED |
| **Higgsfield** | Platform and API | 2.0 endpoints (`/bytedance/seedance-2.0/{text,image,reference}-to-video`) | The blog claims 2.5 "natively up to 1080p", 30 s, 9:16–21:9, region editing | VERIFIED for the 2.0 endpoints; REPORTED for the 2.5 specs |
| **Runware** | API | 2.5 | Field is named `positivePrompt` (≤10,000 characters); 480p/720p | VERIFIED |
| **Morphic** | Platform | 2.0 | `@Image 1` (with a space); 480p/720p; 4–15 s; 12 files max | VERIFIED (Morphic docs) |
| Also: Runway, Artlist, Adobe Firefly partner models, Comfy Router, Atlas Cloud, Venice | Hosts | various | Each host renames fields and tags, so check the host. Runway "1080p Credits Mode" [unverified; page 403] | REPORTED |

---

## 4. Modes, limits and parameters

### 4.1 Modes
1. **Text-to-video (T2V).** VERIFIED.
2. **Image-to-video, first frame (I2V).** The image is frame 1. fal uses `image_url`; Ark uses role `first_frame`. VERIFIED.
3. **First + last frame.** fal uses `end_image_url`; Ark uses roles `first_frame` + `last_frame`. VERIFIED.
4. **Multimodal reference (Omni / reference-to-video).** Roles `reference_image`, `reference_video`, `reference_audio`. References guide the result; none of them is locked as frame 1. VERIFIED.
5. **Video edit.** VERIFIED (Seed blog). On 2.5 Ark, edit tasks accept only `duration: -1` (VERIFIED, Comfy).
6. **Video extension.** VERIFIED (Seed blog). For 2.5, "up to two additional passes" (REPORTED, DEV and Atlas). Backward extension and track completion are [unverified this pass].

**Mode exclusivity:** APIYI states the first-frame, first+last and multimodal-reference modes "三种图生场景互斥" (are mutually exclusive). REPORTED; consistent with fal's separate endpoints.
- Dreamina and Morphic use "@Image 1 as the first frame" inside Omni Reference (VERIFIED on the Morphic page). INFERRED: treat that as a strong instruction, not a pixel lock.
- **INFERRED rule:** for a pixel-exact frame 1, use I2V first-frame mode.

### 4.2 Input limits

| Item | Seedance 2.0 family | Seedance 2.5 | Evidence |
|---|---|---|---|
| Reference images | ≤9. fal: JPEG/PNG/WebP, ≤30 MB. APIYI/Ark: jpeg/png/webp/bmp/tiff/gif/heic/heif, aspect ratio 0.4–2.5, each side 300–6000 px | ≤30 | VERIFIED counts (Seed blog, fal, TechNode); REPORTED Ark formats and pixel limits (APIYI) |
| Reference videos | ≤3, mp4/mov, combined 2–15 s, total <50 MB, each between ~480p (640×640) and ~720p (834×1112) | ≤10, combined ≤30.2 s (fal). DEV reports 480p–4K video input | VERIFIED (fal) |
| Reference audio | ≤3, mp3/wav, ≤15 MB each, combined ≤15 s, needs ≥1 image or video | ≤10, combined ≤30.2 s. **Conflict:** fal and DEV require an image or video; APIYI says audio can be the only reference; the Comfy mirror contradicts itself | VERIFIED (fal) for 2.0; conflicting for 2.5 |
| Total files | **12** (fal, Morphic) | **50** (fal) | VERIFIED |
| Prompt length | APIYI: Chinese ≤500 characters, English ≤1000 words. Runware cap 10,000 characters | same | REPORTED; VERIFIED (Runware) |
| Real human faces | Using real portraits as subject references needs identity verification or prior legal authorisation (Seed blog). Ark rejects realistic faces; virtual-portrait assets and `asset://` IDs are the routes (APIYI; a BytePlus "portrait asset guide" page exists) | same | VERIFIED (blog); REPORTED (APIYI); false flags of synthetic faces [unverified] |

**Official recommendation (VERIFIED, Volcengine guide):** "不建议用满素材上限，过多素材会导致模型难以判断特征优先级" (don't use the full asset limit; too many assets make it hard for the model to rank features). The recommended setup totals **4–5 assets**. Runware likewise calls the caps "ceilings, not targets".

### 4.3 Output parameters

| Parameter | Values | Evidence |
|---|---|---|
| `duration` | 2.0 family: 4–15 or `-1`/`auto`. 2.5: 4–30 or `-1`; edit tasks `-1` only. APIYI: 2.0 default 5, 2.5 default −1. "Clips under ~5 s get heavily compressed" [unverified] | VERIFIED (fal, Comfy) |
| `resolution` | **2.0 / Fast / Mini:** 480p, 720p (Comfy/Ark: "does not support 1080p"; APIYI disagrees for standard 2.0). **2.5:** 480p/720p/1080p on Ark; fal and Runware only 480p/720p. `4k` is in the enum but no model claims it | VERIFIED (Comfy, fal, Runware); conflict on 2.0 at 1080p |
| `ratio` / `aspect_ratio` | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16` (+ `9:21` on Ark) and `adaptive` (Ark/Replicate) / `auto` (fal). **2.5 first-frame and first+last modes on Ark accept only `adaptive`; a concrete ratio gets a 400 error** | VERIFIED (fal, Comfy, Replicate) |
| Pixel sizes | 720p: 16:9 1280×720 · 4:3 1112×834 · 1:1 960×960 · 3:4 834×1112 · 9:16 720×1280 · 21:9 1470×630. 480p: 864×496 · 752×560 · 640×640 · 560×752 · 496×864 · 992×432 | VERIFIED (Replicate) |
| fps | 24 | VERIFIED (Comfy, fal 2.5) |
| `generate_audio` | default `true`; same cost either way on fal | VERIFIED |
| `seed` | −1 (random) to 4294967295. The same seed gives similar, not identical, results | VERIFIED (Comfy, fal) |
| `return_last_frame` | default false; returns the final frame for chaining | VERIFIED (Comfy) |
| `watermark` | default false | VERIFIED (Comfy) |
| 2.5 `draft` | `draft: true` needs `resolution: 480p`. The draft task ID is valid 7 days. The final render passes `draft_task` as the only content item, reuses prompt, assets, duration, ratio, seed and generate_audio, and defaults to 1080p. Draft and final are billed separately | VERIFIED (Comfy); REPORTED billing (APIYI) |
| 2.5 `output_format` | `mp4` (default) / `mov` (H.264 High 4:4:4 Predictive/PCM, yuv444p; better for grading) | VERIFIED (Comfy) |
| 2.5 `omni_reference_task_type` | auto/edit/extend | REPORTED (APIYI); absent from the Comfy mirror |
| **`camera_fixed`** | APIYI: 1.x only, ignored or an error on 2.x. The Comfy mirror still lists a generic `--camerafixed` prompt flag without saying which models it applies to; fal has no such field. **Write static cameras into the prompt** | REPORTED |
| **Negative prompt** | **No negative-prompt field** on any 2.0 or 2.5 schema checked (fal 2.0 R2V/I2V, fal 2.5, Replicate, Comfy/Ark). Runware names its field `positivePrompt` | VERIFIED |
| Pricing (fal 2.5) | $0.0214 per 1k tokens; tokens = H×W×seconds×24/1024. About $0.47/s at 720p 16:9 and $0.22/s at 480p. Video references bill input plus output seconds ×0.6 | VERIFIED (fal) |

---

## 5. Reference addressing syntax

Tags point to array or upload order. Runware: "The address is the index." Reordering assets rebinds every tag (VERIFIED, Runware; fal: "numbered by their order in the list").

| Platform | Syntax | Evidence |
|---|---|---|
| Volcengine official (Chinese) | `图片1、图片2……图片n` ("Image 1, Image 2 … Image n"), often with @ | VERIFIED |
| fal, Runware, Dreamina | `@Image1`, `@Video1`, `@Audio1` (2.5 up to `@Image30`) | VERIFIED (fal, Runware) |
| Morphic | `@Image 1` (with a space) | VERIFIED |
| Replicate | `[Image1]`, `[Video1]`, `[Audio1]` | VERIFIED |

**Binding rules:**
- Runware (VERIFIED): "The lowest-index references hold identity most consistently", so the hero building goes in as `@Image1`. The model "binds each reference to the role you give it"; "Role names are yours to invent".
- From the original pass, attributed to the Volcengine guide, not re-seen this pass because the page text was truncated [unverified]:
  - "the [features] in Image N is Subject N" with 2–3 stable traits;
  - write "extend @Video1" rather than "reference @Video1" for edits;
  - `asset://` IDs are still addressed as Image N;
  - realistic photos pull the style toward photo-real, so state the style.

**Practitioner rules (REPORTED):**
- heyuan: the most common failure is the "naked reference" with no stated purpose, which bleeds the clip's lighting, framing and pacing into the result.
- Give each reference one stated job, and name the part to carry over.
- Do not print labels onto reference images [REPORTED, not re-checked].

**Role vocabulary for architecture (INFERRED):**
- "`@Image1` is the building: hold its massing, openings and façade rhythm exactly."
- "`@Image2` sets the materials: board-formed concrete and smoked oak."
- "`@Image3` sets the light and colour grade."
- "`@Video1` provides the camera path, framing and timing only."
- "`@Audio1` sets the ambient soundscape and pacing."

---

## 6. Official ByteDance prompt guidance (Volcengine Seedance 2.0 series guide; VERIFIED unless noted)

1. **Formula:** 精准主体 + 动作细节 + 场景环境 + 光影色调 + 镜头运镜 + 视觉风格 + 画质 + 约束条件 (precise subject + action detail + scene + light/colour + camera move + visual style + quality + constraints).
   - Runware (VERIFIED) separates "the shot, the subject, the action, the light, and the audio" and says "Name the shot first".
2. **Storyboard:** write a simple "镜头 1 / 镜头 2 / 镜头 3" (Shot 1 / 2 / 3) breakdown for each segment, then merge them into one prompt. The per-shot ordering (camera first) is [REPORTED, not re-checked].
3. **One camera move per shot:** "一个镜头里尽量只指定 1 种运镜方式，不要同时要求推拉摇移，会增加画面的不稳定性" (keep each shot to one camera move; combining push, pull, pan and track adds instability). heyuan (REPORTED) says stacked moves give "jitter, drift, or an ugly split of the difference".
4. **Timestamps:** "模型对精确时间（如 0–3 秒）的支持不稳定，强行限制时长可能导致生成结果异常" (exact timings such as 0–3 s are unstable, and forcing them can break the result). Let the model pace the shots.
   - For 2.5, Runware (VERIFIED) supports `[0-3s]` ranges at about 1 s granularity, continuous and without gaps, "not for high-frequency micro-control". fal, quoting BytePlus, says ranges allocate screen time rather than pin exact frames.
   - INFERRED: use coarse timestamps on 2.5 only.
5. **Cinematography terms:**
   - Runware 2.5 (VERIFIED): dolly-in/push-in, dolly-out/pull-back, orbit/arc, crane/boom, handheld, static/locked-off, dolly zoom/Vertigo, plus one-shot, FPV, bullet time and speed ramp.
   - INFERRED: pair the specialist terms with a plain description of the result.
6. **Quality words:** "高清，细节丰富，电影质感，色彩自然，光影柔和" (high definition, rich detail, cinematic texture, natural colour, soft light).
7. **Audio markers:** （）music, <>sound effects, {}dialogue, 【】subtitles. fal (VERIFIED) puts spoken lines in double quotes for lip sync. INFERRED: in English, use a plain "Audio:" sentence.
8. **On-screen text and logos:** use common words in the prompt's language, and supply exact logos as images [REPORTED, not re-checked].
9. **Effects:** effects described only in text are inconsistent, so supply a reference effect video [REPORTED, not re-checked].
10. **Extension seams:** cut 6 frames from the end of the earlier clip and 1 frame from the start of the next (verbatim in the guide). Degradation over repeated extensions and audio clicks at clip ends are [not re-checked].
11. **People:** "当参考人物数量超过 4 人时，模型输出稳定性下降" (with more than 4 referenced people, output stability drops). That means **more than 4 reference persons** cause wrong counts or duplicated figures.
12. **Constraints:** the official guide itself uses negative phrasing ("保持无字幕" keep subtitle-free, "不要生成水印" don't generate watermarks), and Runware says exclusions "read most reliably at the end". **The skill does not use this form** (see §10).
13. **Prompt length:**
    - ByteDance's answer on a recommended length was "no" (REPORTED, heyuan).
    - heyuan's "debugging step one" is to cut below 100 words.
    - Runware: "Past a few hundred well-chosen words… details drop out".
    - heyuan: eight requirements "typically honors four or five, seemingly at random".

**INFERRED length targets:**
- single shot: 70–140 words;
- 2.0 multi-shot (≤15 s, ≤3 shots): 120–200 words;
- 2.5 sequence (≤30 s): 180–300 words.

Put the non-negotiables first: geometry fidelity, the camera move and the light.

---

## 7. Camera behaviour and vocabulary

- **VERIFIED:** the Seed blog cites "combinations of camera movements" and prompt-driven camera planning, and camera transfer from a reference video is a supported use.
- **INFERRED:** expect one clean move per shot.
- For exact paths, a reference video beats text: "follow the camera movement of @Video1".
- Describe camera motion and environment motion in separate clauses (REPORTED).
- RunDiffusion (VERIFIED): "For architecture, subtle motion usually works best". Its suggested moves are a slow forward dolly, lateral glide, orbit and upward tilt, or a locked frame with environmental motion. Its FAQ says "Shorter clips are often the most effective for architecture".

| Term (prompt phrasing) | Architectural use | Notes |
|---|---|---|
| "locked-off tripod shot, the frame holds perfectly still" | Light studies, elevations, weather | Replaces 1.x `camera_fixed`. Pair it with environmental motion |
| "slow forward dolly at eye level" / "slow push-in" | Approaches, interiors | Recommended by RunDiffusion (it does not rank moves) |
| "slow dolly-out / pull-back revealing…" | Context reveal | Listed by Runware |
| "smooth lateral tracking glide, parallel to the façade" | Façade rhythm | Keep it slow on fine repetitive façades (INFERRED) |
| "gentle orbit / slow arc, ~45°" | Pavilions | State the arc size and side (INFERRED) |
| "slow upward tilt from plinth to roofline" | Verticality | RunDiffusion example |
| "crane / pedestal rise from ground level to above the canopy" | Reveals | Crane/boom listed by Runware |
| "high aerial establishing, slow forward drift" | Sites, masterplans | Describe the landing framing |
| "top-down bird's-eye, slow rotation" | Masterplans | Community usage [unverified] |
| "first-person walkthrough at 1.6 m eye height, steady gimbal" | Interiors | INFERRED |
| "FPV glide through the atrium" | Competition shots | Listed by Runware; also describe the path |
| "dolly zoom (Vertigo effect)" | Thresholds | Listed by Runware |
| "macro slide across the surface" | Material details | INFERRED |
| "rack focus from foreground railing to façade" | Detail-to-context | Higgsfield prompts specify focus per segment (REPORTED) |
| "one continuous uninterrupted take" | Single-move shots | "One-shot" listed by Runware |

**Lens vocabulary:**
- Higgsfield 2.5 prompts give the field of view in degrees (REPORTED).
- INFERRED usage:
  - 24/35 mm for spaces;
  - "tilt-shift look with perfectly vertical, parallel verticals";
  - 85–100 mm macro for materials;
  - deep focus around f/8–f/11 for façades;
  - shallow depth of field for details.

---

## 8. Multi-shot and cut syntax

- **VERIFIED (Seed blog):** "15-second high-quality multi-shot audio-video output". It can reference text-based storyboards.
- **Syntax:**
  - `Shot 1: … Shot 2: …`, or 镜头1/镜头2 (VERIFIED official);
  - "cut to" markers (REPORTED, heyuan: "handles multi-shot natively with explicit 'cut to' markers");
  - for 2.5, "Hard cut" and match cuts, declaring the cut count up front (REPORTED, Higgsfield examples, not a formal spec). Higgsfield's examples go as dense as "Seventeen shots, 30 seconds total".
- **INFERRED pacing for architecture:** at most about 3 shots per 15 s on 2.0 and about 4–6 per 30 s on 2.5. Geometry-critical films favour fewer, longer shots.
- **Continuity:** use `return_last_frame` and feed the PNG back as the next first frame, with the same seed, style and material clause, or use extension.
  - INFERRED default: one shot per generation, cut together in the edit.

---

## 9. Strengths and weaknesses for architecture

| Area | Assessment | Evidence |
|---|---|---|
| Camera language and camera transfer | Strong | VERIFIED claim |
| Light moods, weather, foliage, water | Strong. Lets teams "compare how light changes the perceived character of a design" | REPORTED (Pathcan) |
| Native audio | Strong. An empty audio slot "buys you a soundtrack you didn't pick" | REPORTED (heyuan) |
| Geometry fidelity | Moderate. "Generated perspective can make a room appear wider, taller, or more continuous than the design allows". Drift "especially around doors, stairs, and structural elements" | REPORTED (Pathcan) |
| Material accuracy | "may create a convincing visual effect that does not match the specified material" | REPORTED (Pathcan) |
| Fine repetitive detail | Detail stability is an official refinement area. Shimmer on fine patterns is INFERRED | VERIFIED limitation / INFERRED |
| Text and signage | Weak (official) | VERIFIED |
| Fast motion | Slow moves recommended | REPORTED |
| People | Real-portrait rules (official). >4 reference persons unstable (official). RunDiffusion advises against people in 2.0 arch scenes because "This may lead to moderation" | VERIFIED / REPORTED |
| 2.5 vs 2.0 | Longer clips, more references, "Prompt adherence improved roughly 20%" (unmeasured claim) | REPORTED (DEV) |
| Quality complaints | User "nerf" reports (Feb, Jul 2026). ByteDance never confirmed them | REPORTED (Atlas Cloud) |

**Best arch shot types (REPORTED, Pathcan and RunDiffusion; INFERRED grouping):**
- eye-level approach;
- elevated descent;
- near-static shot with light and weather supplying the motion;
- exterior-to-interior threshold;
- interior daylight studies;
- material studies;
- smooth orbit;
- upward tilt revealing massing.

RunDiffusion's hero-image advice: clear perspective, readable lighting, strong focal points and clean material separation. "If the image feels flat, the animation often feels flat too."

---

## 10. Negative prompts: how to achieve the same thing positively

**Facts:**
- No Seedance 2.x schema has a negative-prompt field (VERIFIED).
- The official guide and Runware use inline exclusion phrases. The skill's HARD RULE replaces them with descriptions of the wanted state plus parameters.

| Unwanted outcome | Positive prompt phrasing | Parameter or workflow support |
|---|---|---|
| Warping geometry | "rigid, structurally exact architecture; straight, parallel verticals; every edge, mullion and floor line holds its exact shape and position from first frame to last" | First-frame mode; slow single move |
| Element-count drift | "the façade keeps exactly twelve bays and four storeys throughout; constant proportions" | Explicit counts (REPORTED, Higgsfield style) |
| Flicker or shimmer | "steady, even exposure; consistent, continuous light across every frame; crisp, stable fine texture" | Slower camera; 720p+ |
| Camera shake | "smooth, gyro-stabilised glide at a constant slow speed" | — |
| Cuts in a single shot | "one continuous uninterrupted take" | — |
| Chaotic motion | "slow, measured camera travel, roughly walking pace" | Longer duration for long moves (INFERRED) |
| Subtitles or captions | "pure picture: the full frame is given to architecture and landscape" | Write no dialogue; `generate_audio: false` |
| Stray text or logos | "clean, unbranded surfaces; signage panels in plain matte finish" | Exact signage via an image reference |
| Watermark | — | `watermark: false` (the default) |
| Unwanted music | "Audio: natural ambient field recording only: wind, footsteps on stone, distant birdsong" | `generate_audio: false` |
| People appearing | "the plaza lies empty and still in quiet early-morning calm" | — |
| Duplicated figures | "a single distant figure, small in frame, for scale" | ≤4 reference persons (official) |
| Style drift | "photoreal architectural film, natural colour, true-to-life materials" | — |
| Reference bleed | "@Video1 provides the camera path only; @Image2 provides materials only" | One role per asset |
| Over-dramatic grade | "natural, true-to-life colour; gentle filmic contrast" | `.mov` 4:4:4 on 2.5 Ark for grading |

---

## 11. Workflow playbook for architecture (INFERRED unless marked)

1. **Hero still first.** Prepare it at the target ratio. Remember that 2.5 first-frame on Ark forces `adaptive`, so the image ratio *is* the output ratio (VERIFIED). Aim for clear perspective, readable light and separated materials (REPORTED, RunDiffusion).
2. **Choose the mode:**
   - **Exact frame 1** → I2V.
   - **Exact start and end** → first+last frame. Build the end frame by editing the start frame (VERIFIED, fal guidance).
   - **Exact camera path** → R2V with a grey clay or white-model fly-through as `@Video1` (≤15 s combined on 2.0, ≤30.2 s on 2.5; within ~480p–720p on 2.0), plus material and light stills. A dedicated Blender clay-pass tool is reported [unverified]. Exact path reconstruction is not guaranteed.
   - **Mood** → T2V.
3. **Use 3–5 assets** (the official recommendation is 4–5 in total), each with one role.
4. **Iterate cheaply:**
   - use 480p, or the 2.5 draft (480p → 1080p final on Ark, ID valid 7 days);
   - fix the seed;
   - change one variable per pass.
5. **Chain shots** with `return_last_frame`. Trim seams by 6 frames and 1 frame (official).
6. **Audio:** describe it fully, or set `generate_audio: false`.
7. **Label outputs as conceptual,** and log the references, prompt, question, aspect ratio and approved output (REPORTED, Pathcan).

### Prompt skeleton (single shot)
```
[SHOT] <shot size>, <one camera move with speed and direction>, <lens>, one continuous take.
[SUBJECT] <building type + 2–3 defining traits>.
[MATERIALS] <3–4 specific materials with finish, weathering, joint detail>.
[MOTION] <environmental motion: light, weather, foliage, water>.
[LIGHT] <time of day, sun direction, quality, colour temperature, shadows, reflections>.
[STABILITY] rigid, exact architecture; straight verticals; constant proportions.
[STYLE] photoreal architectural film, <grade>, rich fine detail.
[AUDIO] <ambient sounds> | or set generate_audio=false.
```
Write the slots as flowing sentences; the labels are optional.

---

## 12. Model-tuned example prompts (all positive phrasing)

**E1. T2V exterior approach** (2.0, 16:9, 10 s, 720p)
> Eye-level slow forward dolly along a raked gravel path toward a low concrete pavilion at golden hour, 35mm lens, one continuous take at walking pace. The pavilion has board-formed concrete walls with crisp timber-grain imprint and neat tie-holes, a thin cantilevered roof slab, and floor-to-ceiling glazing with slender bronze mullions. Warm low sun rakes across the concrete from the left, picking out every formwork seam, while long soft shadows stretch across the gravel. Tall meadow grasses sway gently and the glass holds calm reflections of a pale amber sky. The architecture stays rigid and exact, verticals straight and parallel, proportions constant from first frame to last. Photoreal architectural film, natural colour, gentle filmic contrast, rich fine detail. Audio: soft wind through grass, gravel underfoot, distant birdsong.

**E2. I2V first-frame interior** (approved render as `image_url`; ratio auto/adaptive; 8 s)
> Starting from this exact frame, a slow, steady push-in toward the window wall, gimbal-smooth, one continuous take. Morning sunlight enters low from the right and a bright band of light glides slowly across the honed travertine wall and the oak herringbone floor, revealing the stone's pores and the floor's fine grain. Sheer linen curtains breathe gently in a light draught. Every element holds its exact form, position and material from the first frame: the travertine wall, the brass pendant, the low walnut bench, the window mullions. Calm, true-to-life colour and soft natural contrast. Audio: quiet room tone, faint birdsong outside, a soft rustle of linen.

**E3. First + last frame time study** (frame A afternoon; frame B blue hour, made by editing A; 12 s)
> Locked-off tripod shot; the frame holds perfectly still for the whole clip. Time flows smoothly from late afternoon to blue hour: the shadow edge of the neighbouring block sweeps slowly up the terracotta façade, the sky deepens from pale gold to indigo, and the interior lights warm up floor by floor until the building glows like a lantern, arriving precisely at the final frame. The façade's fins, window grid and roofline stay fixed and identical throughout. Steady, continuous exposure and natural colour. Audio: city ambience settling into evening calm, distant tram bell.

**E4. Multi-reference with clay-pass camera** (R2V; @Video1 = 10 s white-model fly-through; @Image1 hero render; @Image2 material board; @Image3 light reference. Use `[Video1]`/`[Image1]` on Replicate and `@Image 1` on Morphic.)
> @Video1 is a grey white-model fly-through of the building: follow its camera path, framing and timing exactly, and keep the massing, every opening and the roof geometry exactly as modelled. @Image1 is the finished building: match its façade composition and landscape. @Image2 sets the materials: weathered Corten steel panels with fine rust bloom, a pale limestone plinth with sharp arrises, and fluted glass. @Image3 sets the light: soft overcast northern daylight with a cool silver sky. Birch trees and wild meadow move gently in the breeze. Rigid, precise architecture with straight verticals throughout. Photoreal architectural film, restrained natural grade, rich material detail. Audio: wind in birch leaves, distant water.

**E5. Material macro** (T2V or I2V, 16:9, 8 s)
> Extreme close-up with a 100mm macro lens, a slow lateral slide along a façade of charred timber cladding, one continuous take. The alligator-textured char catches raking late sun, its deep black cracks and silvery ridges in razor-sharp detail, with the clean shadow line of each board joint passing steadily through frame. Shallow depth of field melts the background into warm bokeh. Tiny dust motes drift slowly in the light. The boards stay perfectly straight and evenly spaced. Rich, tactile, photoreal detail, warm natural grade. Audio: soft breeze, faint creak of timber.

**E6. Seedance 2.5 multi-shot competition sequence** (21:9, 24 s; on 2.0, keep Shots 1–3 at 15 s. On fal and Runware 2.5 renders at 720p; on Ark use draft → 1080p.)
> A 24-second architectural film in four shots, hard cuts, photoreal, one consistent overcast-to-sunbreak light. The building: a timber-and-glass bathhouse stepping down a granite shoreline beneath steep mountains, with vertical larch cladding silvered by weather and deep-set glazing. Shot 1: high aerial establishing, slow forward drift toward the bathhouse as the sun breaks through low cloud. Cut to Shot 2: eye-level slow dolly along the boardwalk toward the entrance, rain-darkened larch glistening. Cut to Shot 3: interior, locked-off wide shot of the pool hall, steam rising slowly over still water, daylight pouring through a long slot window. Cut to Shot 4: macro detail, slow rack focus from water droplets on glass to the mountains beyond. The bathhouse keeps identical form, cladding rhythm and window positions in every shot. Audio: sea swell, wind, gentle water lapping, steady rain on timber.

**E7. Atmospheric monumental study** (observable choices associated with Denis Villeneuve and Roger Deakins; T2V, 21:9, 12 s)
> Extreme wide shot, very slow push-in, 24mm lens, deep focus, one continuous take. A monolithic brutalist museum of sand-coloured cast concrete rises from a flat plain in dense, luminous haze; its vast blank wall is broken only by one tall, narrow slot of warm light. A single distant figure, tiny at the base, gives the immense scale. Soft diffused sunlight filters through the haze, with a muted ochre and grey palette, subtle gradients and quiet shadows. The concrete surface shows fine aggregate and faint formwork lines. Rigid, exact geometry; perfectly vertical edges. Large-format photoreal film look, restrained grade. Audio: low wind, deep resonant ambience.
>
> INFERRED: describe visual traits rather than naming directors. Keep any figure tiny and distant.

**E8. Night rain façade, locked camera** (I2V, 10 s)
> Locked-off frame holding perfectly still on the glass-and-anodised-aluminium tower entrance at night. Steady rain streaks through the warm glow of the canopy downlights; water sheets down the glazing in fine rivulets and the wet granite paving mirrors the lobby's amber light in long, rippling reflections. The tower's mullion grid and canopy edge stay crisp, straight and exactly placed. Rich contrast, deep blue night ambience, true-to-life colour. Audio: rain on stone and glass, soft drip from the canopy edge.

---

## 13. Quick rules for the skill (INFERRED from everything above)

1. **Mode first.** Exact frame → I2V; exact start and end → first+last; exact path → R2V with a clay-pass video; mood → T2V. The three image modes are mutually exclusive per request.
2. **Shot and camera first:** one move, its speed and direction, the lens, and "one continuous take".
3. **Building and materials:** name the building with 2–3 identity traits, then 3–4 materials with finish, joints and weathering.
4. **Environmental motion:** add light, weather, vegetation or water so the camera can stay slow.
5. **Stability clause:** always include a positive stability clause, with counts where they matter.
6. **References:** one role per reference, hero asset first, 3–5 assets, host tag syntax (`@Image1` / `[Image1]` / `@Image 1` / 图片1).
7. **Audio:** write it deliberately, or set `generate_audio: false`. Express exclusions only as descriptions of the wanted state.
8. **Length and timing:** 70–140 words per shot. On 2.0, at most 3 shots and no timestamps. On 2.5, coarse `[0-6s]` beats only.
9. **Iteration:** use the seed, 480p or 2.5 draft previews, and `return_last_frame` chaining. Change one variable per pass.
10. **Resolution claims:** 720p everywhere, 1080p only for 2.5 on Ark/BytePlus, never 4K.
11. **People:** keep them few, small and distant. Supply only virtual-portrait or authorised assets for any person reference.

---

## Sources

**Primary / official (checked this pass)**
- ByteDance Seed, *Official Launch of Seedance 2.0* (12 Feb 2026): https://seed.bytedance.com/en/blog/official-launch-of-seedance-2-0
- arXiv 2604.14148 (15 Apr 2026): https://arxiv.org/abs/2604.14148
- Volcengine Ark, Seedance 2.0 series prompt guide: https://docs.volcengine.com/docs/82379/2222480
- BytePlus ModelArk docs index (bodies did not render): https://docs.byteplus.com/docs/ModelArk/2291680 · https://docs.byteplus.com/en/docs/modelark/seedance-2-0 · https://docs.byteplus.com/en/docs/modelark/seedance-2-5
- Seedance 1.0 tech report: https://arxiv.org/abs/2506.09113v1
- Comfy Router schema, Seedance 2.0: https://docs.comfy.org/ja/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code
- Comfy Router schema, Seedance 2.5: https://docs.comfy.org/ja/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code
- fal.ai, Seedance 2.0 reference-to-video: https://fal.ai/docs/model-api-reference/video-generation-api/bytedance-seedance-2.0-reference-to-video.md
- fal.ai, Seedance 2.0 image-to-video: https://fal.ai/docs/model-api-reference/video-generation-api/bytedance-seedance-2.0-image-to-video.md
- fal.ai, Seedance 2.5 workflows: https://fal.ai/learn/tools/seedance-2-5-workflows
- Replicate, bytedance/seedance-2.0: https://replicate.com/bytedance/seedance-2.0
- Higgsfield Seedance 2 API docs: https://docs.higgsfield.ai/docs/models/seedance-2.md
- Runware, Seedance 2.5 prompting: https://runware.ai/docs/models/bytedance-seedance-2-5/guides/prompting
- Runware, Seedance 2.5 multi-reference: https://runware.ai/docs/models/bytedance-seedance-2-5/guides/multi-reference-production

**Secondary / practitioner (checked this pass)**
- TechNode, Seedance 2.5 launch: https://technode.com/2026/07/31/bytedance-launches-seedance-2-5-video-generation-model/
- APIYI, Seedance 2 API notes: https://docs.apiyi.com/api-capabilities/seedance2/video-generation.md
- DEV Community, Seedance 2.5 for developers: https://dev.to/sinpo_wang_259d6993245baa/seedance-25-what-developers-need-to-know-about-bytedances-30-second-video-generation-api-4b0k
- Atlas Cloud, Seedance 2.5 delay: https://www.atlascloud.ai/blog/tips/why-is-seedance-2-5-delayed
- Higgsfield, Seedance 2.5 prompting guide: https://higgsfield.ai/blog/seedance-2-5-prompting-guide
- heyuan110, Seedance 2.0 prompt guide: https://www.heyuan110.com/posts/ai/2026-07-11-seedance-2-prompt-guide/
- RunDiffusion, Seedance 2.0 for architecture: https://www.rundiffusion.com/seedance-2-0-for-architecture
- Pathcan/Jivochat: https://www.jivochat.com/blog/communication/pathcan-seedance-2-0-turn-architectural-concepts-into-spatial-experiences.html
- Morphic, Seedance 2.0 docs: https://morphic.com/docs/models/seedance-2.0
- Dreamina, Seedance 2.0 Mini vs 2.0: https://dreamina.capcut.com/seedance/seedance-2-0-mini-vs-seedance-2-0

**Listed in the original brief, not re-checked this pass [unverified]**
- Runway help (403): https://help.runwayml.com/hc/en-us/articles/50488490233363
- Dreamina, Seedance 2.5 architecture page: https://dreamina.capcut.com/seedance/seedance-2-5-architecture-video-generator
- RunDiffusion prompt guide: https://www.rundiffusion.com/seedance-2-0-prompt-guide
- Seadanse Blender: https://sourceforge.net/p/seadanse-blender/
- Magic Hour: https://magichour.ai/blog/how-to-use-seedance-20
- Artlist: https://help.artlist.io/hc/en-us/articles/35245474706333-Seedance-2-0
- Adobe Community thread: https://community.adobe.com/questions-404/reference-content-can-t-include-real-human-faces-when-using-seedance-2-0-and-seedance-2-0-fast-1631867
- aven1989/seedance2-skill: https://github.com/aven1989/seedance2-skill
- ByteDance agentkit-samples skill: https://www.skills.sh/bytedance/agentkit-samples/byted-ark-seedance-guide