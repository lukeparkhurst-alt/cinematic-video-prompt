# Seedance 2.0 / 2.0 Fast / 2.0 Mini / 2.5 — Canonical Model Reference

Use this file when the target model is any ByteDance Seedance version, on any host (BytePlus/Volcengine Ark, fal, Replicate, Runware, Higgsfield, Dreamina/Jimeng, Morphic and others).
This file holds the CANONICAL Seedance limits, parameters, field names and reference syntax. Other reference files point here; do not restate these numbers elsewhere.
Read §15 (quick rules) first if time is short; read §4–§7 before writing any multi-reference or first/last-frame prompt.

**Evidence labels:** [V] verified against a ByteDance primary source (Seed blog, arXiv abstract, Volcengine official guide) or an official host schema (fal, Replicate, Runware, Comfy Router mirror of BytePlus) · [R] reported by a secondary or practitioner source · [I] inferred skill recommendation · [unverified] could not be confirmed. Facts current to 2026-11-02.

---

## 1. Version map

| Model | Release | Model IDs | Headline capability | Evidence |
|---|---|---|---|---|
| **Seedance 2.0** | China release early Feb 2026; Seed blog 12 Feb 2026; arXiv 2604.14148 on 15 Apr 2026 | BytePlus `dreamina-seedance-2-0-260128` · Volcengine `doubao-seedance-2-0-260128` | Joint audio-video; 4–15 s; native 480p/720p; ≤9 images + 3 videos + 3 audio | [V] |
| **Seedance 2.0 Fast** | Alongside 2.0 ("accelerated version for low-latency scenarios") | `…-seedance-2-0-fast-260128` | Same family, lower latency; max 720p | [V] exists, [V] no 1080p |
| **Seedance 2.0 Mini** | ID suffix implies mid-June 2026 [I] | `doubao-seedance-2-0-mini-260615` | Max 720p [V]; ~half the price of 2.0 [R]; Dreamina claims better motion consistency and adherence than 2.0, publishes no specs [R] | mixed |
| **Seedance 2.5** | Unveiled 23 Jun 2026 at Volcano Engine FORCE [R]; launched 31 Jul 2026 on Jimeng AI and Doubao Pro [V]; BytePlus ModelArk API "opens fully on August 7", gated behind a $30+ balance or a 2.0 resource package [R] | `dreamina-seedance-2-5-260628` · `doubao-seedance-2-5-260628` | 4–30 s; ≤30 images + 10 videos + 10 audio (50 files); 24 fps; draft mode; edit/extend; 480p/720p/1080p on Ark | [V] 30 s and 30/10/10; [V] 1080p in Ark schema |

Rules:
- There is no "Seedance 3".
- **Resolution:** 720p is dependable on every host; 1080p only for **2.5 on Ark/BytePlus**. 2.0 at 1080p conflicts (Ark mirror: "Seedance 2.0, 2.0 fast & 2.0 mini do not support 1080p"; APIYI disagrees). fal and Runware cap 2.5 at 720p. Hosts advertising 1080p/4K for 2.0 are probably upscaling [R/I].
- **4K:** `4k` is in the Ark enum and was *talked about* at FORCE [R], but no model description, APIYI or the 2.5 launch post claims it. Never promise 4K.
- **Jimeng "180 s ultra-long mode":** single source, app only [R]. Ignore for API work.
- **2.5 vs 2.0:** longer, more references, "Prompt adherence improved roughly 20%" (unmeasured) [R]. User "nerf" reports (Feb, Jul 2026) never confirmed [R].

---

## 2. How the model behaves

- "Unified multimodal audio-video joint generation architecture" (text, image, video, audio in), "sparse architecture", "prompt-driven camera planning" [V, Seed blog]. Picture and sound generated together; stereo, multi-track (music, effects, voice) [V].
- Lineage 1.0 → 1.5 Pro → 2.0. The 1.0 report confirms native multi-shot, precise video captioning in training data, video RLHF, ~10x speedup [V abstract]. 2.0 internals unpublished.
- With no camera instruction, the model plans its own camera [V]. Always specify it.
- **Official limitations** [V]: detail stability, hyper-realism and dynamic vitality "still requires ongoing refinement"; multi-subject consistency, **text rendering accuracy** and complex editing have "room for optimization"; occasional audio distortion.
- **Prompting consequences** [I]: write dense, caption-like, filmable prose; clauses compete — eight requirements land "four or five, seemingly at random" [R, heyuan], so rank non-negotiables first; expect shimmer on fine repetitive patterns (mesh, louvres, brick bond, perforated metal), bending thin members and unreliable signage.

---

## 3. Access routes and host field names

Every host renames fields and tags. Before writing the paste-ready block, confirm the host and use its names.

| Host | Type | Models | Endpoints / IDs | Field and tag names that matter | Evidence |
|---|---|---|---|---|---|
| **BytePlus ModelArk** | International API | 2.0, Fast, Mini, 2.5 | `dreamina-seedance-2-0-260128`, `-fast-`, mini, `dreamina-seedance-2-5-260628` | `content[]` items with roles `first_frame`, `last_frame`, `reference_image`, `reference_video`, `reference_audio`; `ratio` (incl. `adaptive`), `resolution`, `duration`, `seed`, `generate_audio`, `return_last_frame`, `watermark`; 2.5 adds `draft`, `draft_task`, `output_format`. `asset://` IDs for portrait assets. English tutorial/prompt-guide pages exist; bodies did not render | [V] schema via Comfy mirror; [R] gating |
| **Volcengine Ark (火山方舟)** | China API | `doubao-seedance-2-0/2-5-*` | as above with `doubao-` prefix | Same schema. Official Chinese prompt guide (docs 82379/2222480). Reference tags `图片1…图片n` | [V] |
| **fal.ai** | API + playground | 2.0, 2.5 | `bytedance/seedance-2.0/{text-to-video, image-to-video, reference-to-video}`; same pattern for `seedance-2.5` | `prompt`, `image_url` (first frame), `end_image_url` (last frame), `aspect_ratio` (`auto` = Ark `adaptive`), `resolution` (480p/720p only), `duration`, `generate_audio`, `seed`. Tags `@Image1`, `@Video1`, `@Audio1` | [V] |
| **Replicate** | API | 2.0 | `bytedance/seedance-2.0` | Bracket tags `[Image1]`, `[Video1]`, `[Audio1]`; ratio accepts `adaptive` | [V] |
| **Runware** | API | 2.5 | Seedance 2.5 | Prompt field is **`positivePrompt`** (≤10,000 characters); 480p/720p; tags `@Image1`…`@Image30` | [V] |
| **Higgsfield** | Platform + API | 2.0 endpoints; 2.5 on platform | `/bytedance/seedance-2.0/{text,image,reference}-to-video` | Blog claims 2.5 "natively up to 1080p", 30 s, 9:16–21:9, region editing | [V] 2.0 endpoints; [R] 2.5 specs |
| **Dreamina (CapCut)** | International web app | 2.0, 2.0 Mini, 2.5 | UI | Modes: First and Last Frame, Multiframe, Omni Reference (type @ to tag uploads). "Extend by 3s" tool for Mini | [R] |
| **Jimeng AI (即梦) / Doubao Pro** | China consumer | 2.0, 2.5 (2.5 launched here first) | UI | 180 s beta mode [R, single source] | [V] launch |
| **Morphic** | Platform | 2.0 | UI | Tags `@Image 1` (with a space); 480p/720p; 4–15 s; ≤12 files | [V] |
| **OpenRouter** | API | 2.5 | `bytedance/seedance-2.5` | `input_references` plus `frame_images` (first_frame/last_frame); integer `seed`, determinism not guaranteed | [R] |
| CapCut app, Runway, Artlist, Adobe Firefly, Comfy Router, Atlas Cloud, Venice | Hosts | various | — | Check each host's own field names. CapCut app: 2.0, limited reference controls [unverified]. Runway "1080p Credits Mode" [unverified] | [R] |

---

## 4. Modes

| # | Mode | What is locked | Ark roles / fal fields | Evidence |
|---|---|---|---|---|
| 1 | **Text-to-video (T2V)** | Nothing; text only | — | [V] |
| 2 | **Image-to-video, first frame (I2V)** | Image becomes frame 1 | Ark `first_frame` · fal `image_url` | [V] |
| 3 | **First + last frame** | Frame 1 and final frame | Ark `first_frame` + `last_frame` · fal `image_url` + `end_image_url` | [V] |
| 4 | **Multimodal reference (Omni / reference-to-video, R2V)** | Nothing pixel-locked; references *guide* identity, materials, camera, sound | Ark `reference_image`, `reference_video`, `reference_audio` | [V] |
| 5 | **Video edit** | Source video | 2.5 Ark edit tasks accept only `duration: -1`. Seed blog lists 2.5 timestamp editing and camera-only edits ("Adjust only the camera movement") | [V] |
| 6 | **Video extension** | Source video end | 2.5: "up to two additional passes" [R]. Dreamina/Jimeng phrasing: "Extend @Video1 by N seconds" [R]. Backward extension / track completion [unverified] | [V] exists |
| — | Multiframe (Dreamina UI) | Several keyframes | UI only | [R] |
| — | **Clay-render reference (2.5)** | Spatial structure, motion path, camera angles and physically consistent lighting from an untextured 3D model | ByteDance examples tag it `@Clay Render 1`; the host field that carries it (reference video or image) is undocumented, so on fal/Ark pass the clay fly-through as `@Video1` / `reference_video` and state its role in words | [V] capability (Seed blog); [unverified] host field |

**Mode exclusivity** [R, APIYI: "三种图生场景互斥"; consistent with fal's separate endpoints]:
- First-frame, first+last and multimodal-reference modes cannot be mixed in one request. Mixing returns HTTP 400 ("first/last frame content cannot be mixed with reference media content") [R].
- Once any reference video or audio is present, every image must be `reference_image`.
- Dreamina and Morphic accept "@Image1 as the first frame" inside Omni Reference [V Morphic]. Treat that as a strong instruction, not a pixel lock [I].
- For a pixel-exact frame 1, use I2V first-frame mode [I].
- First+last frame: the first frame is honoured more strongly than the last; "the last frame drifts" is a common report [R]. State the end view explicitly in text and leave a short hold ("…arriving at the closing view and holding for the final second") [I].

---

## 5. Input limits

| Item | Seedance 2.0 / Fast / Mini | Seedance 2.5 | Evidence |
|---|---|---|---|
| Reference images | ≤9. fal: JPEG/PNG/WebP, ≤30 MB each. Ark (per APIYI): jpeg/png/webp/bmp/tiff/gif/heic/heif; aspect 0.4–2.5; each side 300–6000 px | ≤30 | [V] counts; [R] Ark formats/pixels |
| Reference videos | ≤3; mp4/mov; combined 2–15 s; total <50 MB; each between ~480p (640×640) and ~720p (834×1112) | ≤10; combined video+audio ≤30.2 s (fal); 480p–4K input [R, DEV] | [V] fal |
| Reference audio | ≤3; mp3/wav; ≤15 MB each; combined ≤15 s; requires ≥1 image or video | ≤10; combined ≤30.2 s. **Conflict:** fal and DEV require an image or video alongside; APIYI says audio may be the only reference; Comfy mirror contradicts itself. Default: always pair audio with an image or video [I] | [V] 2.0; conflicting 2.5 |
| Total files | **12** (fal, Morphic) | **50** (fal) | [V] |
| Prompt length cap | APIYI: Chinese ≤500 characters, English ≤1000 words. Runware: ≤10,000 characters | same | [R]; [V] Runware |
| Real human faces | Real portraits as subject references need identity verification or prior legal authorisation [V, Seed blog]. Ark rejects realistic faces; routes are virtual-portrait assets and `asset://` IDs [R]. False flags on synthetic faces [unverified] | same | mixed |
| Reference persons | Stability drops with **more than 4 referenced people** ("当参考人物数量超过4人时，模型输出稳定性下降") — wrong counts, duplicated figures | same | [V] |

**Asset count rule** [V, Volcengine]: "不建议用满素材上限，过多素材会导致模型难以判断特征优先级" — do not fill the asset ceiling; too many assets make feature priority unclear. Recommended setup totals **4–5 assets**. Runware: caps are "ceilings, not targets". Skill default: **3–5 assets, one job each** [I].

---

## 6. Output parameters

| Parameter | Values and behaviour | Evidence |
|---|---|---|
| `duration` | 2.0 family: 4–15 s or `-1`/`auto`. 2.5: 4–30 s or `-1`; edit tasks `-1` only. APIYI defaults: 2.0 = 5, 2.5 = −1. "Clips under ~5 s get heavily compressed" [unverified] | [V] |
| `resolution` | 2.0 / Fast / Mini: 480p, 720p. 2.5: 480p/720p/1080p on Ark; 480p/720p on fal and Runware. `4k` in enum, unsupported in practice | [V]; 2.0@1080p conflicting |
| `ratio` (Ark, Replicate) / `aspect_ratio` (fal) | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16` (+ `9:21` on Ark) and `adaptive` (Ark/Replicate) = `auto` (fal). **2.5 first-frame and first+last modes on Ark accept only `adaptive`; a concrete ratio returns a 400 error** — the input image ratio *is* the output ratio | [V] |
| Pixel sizes 720p | 16:9 1280×720 · 4:3 1112×834 · 1:1 960×960 · 3:4 834×1112 · 9:16 720×1280 · 21:9 1470×630 | [V] Replicate |
| Pixel sizes 480p | 16:9 864×496 · 4:3 752×560 · 1:1 640×640 · 3:4 560×752 · 9:16 496×864 · 21:9 992×432 | [V] Replicate |
| fps | 24 | [V] |
| `generate_audio` | default `true`; same price either way on fal | [V] |
| `seed` | −1 (random) to 4294967295; same seed gives *similar*, not identical, output. **Conflict:** the workflows brief marks fal 2.0 as returning a seed but taking none as input — confirm on the live fal form before relying on a fixed seed there. OpenRouter 2.5: integer `seed`, determinism not guaranteed [R] | [V] Comfy/fal; fal 2.0 input conflicting |
| `return_last_frame` | default `false`; returns the final frame as an image for chaining | [V] |
| `watermark` | default `false` | [V] |
| 2.5 `draft` | `draft: true` requires `resolution: 480p`. Draft task ID valid 7 days. Final render passes `draft_task` as the only content item, reuses prompt, assets, duration, ratio, seed and generate_audio, and defaults to 1080p. Draft and final billed separately [R] | [V] |
| 2.5 `output_format` | `mp4` (default) / `mov` (H.264 High 4:4:4 Predictive + PCM, yuv444p — better for grading) | [V] |
| 2.5 `omni_reference_task_type` | `auto` / `edit` / `extend` | [R] APIYI only |
| `camera_fixed` | 1.x only; ignored or an error on 2.x [R, APIYI]. The Comfy mirror still lists a generic `--camerafixed` prompt flag without naming the models it applies to; fal has no such field. **Write a static camera into the prompt text** | [R] |
| Negative prompt | **No negative-prompt field on any 2.0 or 2.5 schema** (fal 2.0 R2V/I2V, fal 2.5, Replicate, Ark). Runware's only prompt field is `positivePrompt` | [V] |
| Pricing (fal 2.5) | $0.0214 per 1k tokens; tokens = H × W × seconds × 24 / 1024. ≈ $0.47/s at 720p 16:9; ≈ $0.22/s at 480p. Video references bill input + output seconds × 0.6 | [V] |

---

## 7. Reference syntax per host

Tags bind to **upload / array order**. "The address is the index" (Runware); fal: "numbered by their order in the list" [V]. Reordering assets rebinds every tag — re-check tags after any reorder.

| Host | Image | Video | Audio | Evidence |
|---|---|---|---|---|
| Volcengine official (Chinese) | `图片1`…`图片n` (often with @) | `视频1` | `音频1` | [V] image form |
| fal, Runware, Dreamina | `@Image1` (2.5 up to `@Image30`) | `@Video1` | `@Audio1` | [V] |
| Morphic | `@Image 1` (space) | `@Video 1` | `@Audio 1` | [V] image form |
| Replicate | `[Image1]` | `[Video1]` | `[Audio1]` | [V] |
| BytePlus English API | roles in `content[]`; prompt refers by type and order ("image 1", `@image1` on some hosts) | — | — | [R] |

**Binding rules:**
1. Hero building = `@Image1`. "The lowest-index references hold identity most consistently" [V, Runware].
2. Give every reference one stated job. The model "binds each reference to the role you give it"; "Role names are yours to invent" [V, Runware].
3. A "naked reference" with no stated purpose is the most common failure: the clip's light, framing and pacing bleed into the result [R, heyuan]. Name the part to carry over and the part the reference governs.
4. Attributed to the Volcengine guide [unverified]: describe a referenced subject by 2–3 stable traits ("the [features] in Image N is Subject N"); write "extend @Video1" for continuations; `asset://` IDs are still addressed as Image N; photo references pull style toward photo-real, so state the style.
5. Supply exact logos and signage as image references [R]; keep reference images clean of printed labels [R].
6. Keep the **same reference set and order** across every shot of a sequence [R].
7. **Clay renders (2.5):** ByteDance's own examples address an untextured 3D model as `@Clay Render 1` ("Follow the camera path and framing of @Clay Render 1") [V]. Use that tag only where the host shows it; elsewhere pass the clay pass as `@Video1` and write "@Video1 is a grey clay render: follow its camera path, framing and timing exactly" [I].

**Role vocabulary for architecture** [I] — paste and adapt:

| Asset | Role sentence |
|---|---|
| `@Image1` | "@Image1 is the building: hold its massing, openings and façade rhythm exactly." |
| `@Image2` | "@Image2 sets the materials: board-formed concrete and smoked oak." |
| `@Image3` | "@Image3 sets the light and colour grade." |
| `@Video1` | "@Video1 provides the camera path, framing and timing." |
| `@Audio1` | "@Audio1 sets the ambient soundscape and pacing." |

---

## 8. Official ByteDance prompt guidance and structure

Source: Volcengine Seedance 2.0 series prompt guide [V unless noted].

1. **Formula:** 精准主体 + 动作细节 + 场景环境 + 光影色调 + 镜头运镜 + 视觉风格 + 画质 + 约束条件 = precise subject + action detail + scene/environment + light and colour + camera movement + visual style + quality + constraints. Runware separates "the shot, the subject, the action, the light, and the audio" and says "Name the shot first" [V].
2. **Storyboard first:** write a "镜头1 / 镜头2 / 镜头3" (Shot 1 / 2 / 3) breakdown per segment, then merge into one prompt. Per-shot ordering with camera first [R].
3. **One camera move per shot:** "一个镜头里尽量只指定 1 种运镜方式…会增加画面的不稳定性" — combining push, pull, pan and track adds instability. Stacked moves give "jitter, drift, or an ugly split of the difference" [R, heyuan].
4. **Timestamps:** "模型对精确时间（如 0–3 秒）的支持不稳定" — exact timings are unstable and forcing them can break the result. On 2.0, let the model pace shots. On 2.5, Runware supports `[0-3s]` ranges at ~1 s granularity, continuous with no gaps, "not for high-frequency micro-control" [V]; fal (quoting BytePlus) says ranges allocate screen time rather than pin frames [V]. Skill rule: coarse ranges on 2.5 only [I].
5. **Quality words** (official): 高清，细节丰富，电影质感，色彩自然，光影柔和 — high definition, rich detail, cinematic texture, natural colour, soft light.
6. **Audio markers** (official Chinese): （）music · <>sound effects · {}dialogue · 【】subtitles. See §13 for English practice.
7. **On-screen text:** use common words in the prompt's language; supply exact logos as images [R].
8. **Effects:** text-only effects are inconsistent; supply a reference effect video [R].
9. **Extension seams:** trim **6 frames from the end** of the earlier clip and **1 frame from the start** of the next (verbatim in the guide).
10. **People:** more than 4 reference persons destabilises output (see §5).
11. **Constraints:** the official guide uses negative phrasing (保持无字幕, 不要生成水印), and Runware says exclusions "read most reliably at the end". **The skill never uses this form** — convert every constraint to a wanted-state description (§12) or a parameter.

**Prompt length** — ByteDance gave no recommended length [R]. heyuan's first debugging step is to cut below 100 words; Runware: "Past a few hundred well-chosen words… details drop out" [V].

| Use | Target length [I] |
|---|---|
| Single shot (any version) | 70–140 words |
| 2.0 multi-shot (≤15 s, ≤3 shots) | 120–200 words |
| 2.5 sequence (≤30 s, 4–6 shots) | 180–300 words |
| Debug pass after a failed render | cut to <100 words, keep geometry, camera, light |

**Clause order skeleton** [I, combining official formula and Runware's "name the shot first"]. Write the slots as flowing sentences; labels optional:

```text
[SHOT] <shot size>, <one camera move, speed, direction>, <lens>, one continuous take.
[SUBJECT] <building type + 2–3 defining traits, counts>.
[MATERIALS] <3–4 materials: finish, joint pattern, module, weathering, light response>.
[MOTION] <environmental motion: light, weather, foliage, water>.
[LIGHT] <time, sun direction, quality, colour temperature, shadows, reflections>.
[STABILITY] Rigid, exact architecture; straight true verticals; proportions constant from first frame to last.
[STYLE] Photoreal architectural film, <grade>, rich fine detail.
[AUDIO] Audio: <ambient layers>.
```

---

## 9. Camera behaviour

- Seed blog cites "combinations of camera movements", prompt-driven camera planning, and camera transfer from a reference video [V].
- Expect one clean move per shot [I]. For an exact path, a reference video beats text: "follow the camera movement of @Video1" [I].
- Write camera motion and environment motion in separate clauses [R].
- "For architecture, subtle motion usually works best"; "Shorter clips are often the most effective for architecture" [V, RunDiffusion]. Its suggested moves: slow forward dolly, lateral glide, orbit, upward tilt, or a locked frame with environmental motion.
- Runware 2.5 vocabulary [V]: dolly-in/push-in, dolly-out/pull-back, orbit/arc, crane/boom, handheld, static/locked-off, dolly zoom/Vertigo, one-shot, FPV, bullet time, speed ramp. Pair specialist terms with a plain description of the visible result [I].

| Prompt phrasing | Architectural use | Notes |
|---|---|---|
| "locked-off tripod shot, the frame holds perfectly still" | Light studies, elevations, weather | Replaces 1.x `camera_fixed`; pair with environmental motion |
| "slow forward dolly at eye level" / "slow push-in" | Approaches, interiors | RunDiffusion |
| "slow pull-back revealing…" | Context reveal | Runware |
| "smooth lateral tracking glide, parallel to the façade" | Façade rhythm | Very slow on fine façades [I] |
| "gentle orbit, slow 45° arc to the left" | Pavilions | State arc size and side [I] |
| "slow upward tilt from plinth to roofline" | Verticality | RunDiffusion |
| "pedestal rise from ground level to above the canopy" | Reveals | Crane/boom, Runware |
| "high aerial establishing, slow forward drift" | Sites, masterplans | Describe the landing frame |
| "top-down bird's-eye, slow rotation" | Masterplans | [unverified] |
| "first-person walkthrough at 1.6 m eye height, steady gimbal" | Interiors | [I] |
| "FPV glide through the atrium" | Competition shots | Runware; describe the path |
| "dolly zoom" | Thresholds | Runware; sparingly |
| "macro slide across the surface" | Material details | [I] |
| "rack focus from the foreground railing to the façade" | Detail-to-context | Higgsfield [R] |
| "one continuous take" | Every single-move shot | "One-shot", Runware |

**Lens language** [I unless noted]: Higgsfield 2.5 prompts give field of view in degrees [R]. 24/35 mm for spaces; "tilt-shift look with perfectly vertical, parallel verticals" for façades; 85–100 mm macro for materials; deep focus around f/8–f/11 for elevations; shallow depth of field for details. Camera speed: "roughly walking pace", "constant slow speed".

---

## 10. Multi-shot syntax per version

| Version | Capacity | Syntax | Pacing for architecture [I] |
|---|---|---|---|
| **2.0 / Fast / Mini** | "15-second high-quality multi-shot audio-video output"; can follow text storyboards [V] | `Shot 1: … Shot 2: …` or 镜头1/镜头2 [V official]; "cut to" markers [R, heyuan]. No timestamps | ≤3 shots per 15 s |
| **2.5** | 4–30 s per generation [V] | Declare the shot count and cut type up front ("in four shots, hard cuts"); `Cut to Shot N:`; match cuts; coarse `[0-6s]` ranges at ~1 s granularity, contiguous [R Higgsfield examples; V Runware ranges]. Higgsfield examples go to "Seventeen shots, 30 seconds total" — too dense for architecture | 4–6 shots per 30 s |

Rules:
- Geometry-critical films favour fewer, longer shots [I].
- Repeat one identity sentence for the building ("keeps identical form, cladding rhythm and window positions in every shot") and one light sentence across all shots [I].
- **Skill default:** one shot per generation, cut together in the edit; use in-model multi-shot for mood reels, competition teasers and atmosphere sequences [I].
- For continuity between separate generations, see §14.

---

## 11. Strengths and weaknesses for architecture

| Area | Assessment | Evidence |
|---|---|---|
| Camera language, camera transfer from video | Strong | [V] claim |
| Light moods, weather, foliage, water | Strong; lets teams "compare how light changes the perceived character of a design" | [R] Pathcan |
| Native audio | Strong; an unspecified audio slot "buys you a soundtrack you didn't pick" | [R] heyuan |
| Geometry fidelity | Moderate. "Generated perspective can make a room appear wider, taller, or more continuous than the design allows"; drift "especially around doors, stairs, and structural elements" | [R] Pathcan |
| Material accuracy | "may create a convincing visual effect that does not match the specified material" | [R] Pathcan |
| Fine repetitive detail | Detail stability is an official refinement area; shimmer on fine patterns | [V] / [I] |
| Text and signage | Weak (official) | [V] |
| Fast motion | Slow moves recommended | [R] |
| People | Real-portrait restrictions; >4 reference persons unstable; RunDiffusion advises against people in 2.0 arch scenes ("This may lead to moderation") | [V] / [R] |
| Positioning | Seedance's own architecture page positions it for atmosphere and mood; precise technical communication stays with traditional renders | [R] |

**Best architectural shot types** [R Pathcan, RunDiffusion; I grouping]: eye-level approach; elevated descent; near-static frame with light and weather supplying motion; exterior-to-interior threshold; interior daylight study; material study; smooth orbit; upward tilt revealing massing.

**Hero still quality** [R, RunDiffusion]: clear perspective, readable light, strong focal points, clean material separation. "If the image feels flat, the animation often feels flat too."

**Mitigations** [I]: state counts and positions for doors, stairs and structure ("a single central stair of fourteen treads"); for fine patterns use a slower camera, larger pattern scale in frame, 720p+ and a stability clause naming the module ("perforations stay evenly spaced and crisp"); for material fidelity add a material reference plus a systems description. Label outputs as conceptual and log references, prompt, design question, ratio and approved output [R, Pathcan].

---

## 12. Positive alternatives to negative prompts

There is no negative field on any Seedance 2.x schema [V]. The official guide and Runware use inline exclusions; this skill replaces every exclusion with a description of the wanted state plus, where available, a parameter. The left column describes the failure; only the middle column may enter a prompt.

| Failure to prevent | Positive prompt phrasing | Parameter / workflow support |
|---|---|---|
| Geometry warping | "rigid, structurally exact architecture; straight, parallel verticals; every edge, mullion and floor line holds its exact shape and position from first frame to last" | First-frame mode; one slow move |
| Element-count drift | "the façade keeps exactly twelve bays and four storeys throughout; constant proportions" | Explicit counts [R, Higgsfield style] |
| Flicker / shimmer | "steady, even exposure; consistent, continuous light across every frame; crisp, stable fine texture" | Slower camera; 720p+ |
| Camera shake | "smooth, gyro-stabilised glide at a constant slow speed" | — |
| Unwanted cuts in a single shot | "one continuous take from first frame to last" | — |
| Chaotic motion | "slow, measured camera travel at roughly walking pace" | Longer duration for long moves |
| Subtitles / captions | "pure picture; the full frame is given to architecture and landscape" | Write no dialogue; `generate_audio: false` if silence is wanted |
| Stray text / logos | "clean, plain surfaces; signage panels in a plain matte finish" | Exact signage via image reference |
| Watermark | — | `watermark: false` (default) |
| Unwanted music | "Audio: natural ambient field recording: wind, footsteps on stone, distant birdsong" | `generate_audio: false` |
| People appearing | "the plaza lies empty and still in quiet early-morning calm" | — |
| Duplicated figures | "a single distant figure, small in frame, for scale" | ≤4 reference persons |
| Faces / moderation risk | "small distant figures seen from behind, soft in focus, giving scale and life" | Virtual-portrait / authorised assets only |
| Style drift | "photoreal architectural film, natural colour, true-to-life materials" | — |
| Reference bleed | "@Video1 provides the camera path only; @Image2 provides the materials only" | One role per asset |
| Over-dramatic grade | "natural, true-to-life colour; gentle filmic contrast" | `mov` 4:4:4 on 2.5 Ark for grading |
| Last-frame drift (first+last) | "…arriving precisely at the closing view and holding still for the final second" | Build frame B by editing frame A |
| Static camera wandering | "locked-off tripod shot; the frame holds perfectly still for the whole clip" | `camera_fixed` is 1.x only |

"Only" is permitted (it restricts a role). Scan every finished prompt for banned words before delivering it.

---

## 13. Audio handling

- Audio is generated jointly with picture; `generate_audio` defaults to `true`, same price either way on fal [V]. Stereo, multi-track (music, effects, voice) [V]. Occasional audio distortion is an official limitation [V].
- **Always decide audio deliberately** [I]: either write a full `Audio:` sentence or set `generate_audio: false` (for films scored in the edit).
- English practice: one plain sentence at the end, layered from near to far: "Audio: rain on zinc roofing, a soft drip from the gutter, distant traffic hush." [I]. Chinese official markers: （）music, <>sound effects, {}dialogue, 【】subtitles [V].
- Dialogue: put spoken lines in double quotes for lip sync [V, fal]. Architectural films rarely need it.
- `@Audio1` can set soundscape and pacing; Seedance can sync cuts to an audio reference [R]. On 2.0, an audio reference requires ≥1 image or video; on 2.5 pair it with one by default (§5).
- Audio clicks at extension seams [unverified]; trim seams per §8.9 and fix in the edit.
- Architectural audio palette [I]: wind through grass or birch, gravel or stone underfoot, rain on glass/timber/zinc, water lapping, room tone, distant city hum, tram bell, birdsong, timber creak, steam hiss.

---

## 14. Iteration: seed, draft, chaining, extension

1. **Cheap previews:** 480p on any version; on 2.5 Ark use `draft: true` (480p) → approve → final render with `draft_task` as the only content item (defaults to 1080p; reuses prompt, assets, duration, ratio, seed, audio; ID valid 7 days; billed separately) [V].
2. **Seed:** fix it while changing one variable per pass; the same seed gives similar, not identical, results [V]. Treat seeds as weak continuity and references as strong continuity [I].
3. **One variable per pass** [I]: camera, then light, then material, then audio. If a render fails broadly, cut the prompt below 100 words and rebuild [R].
4. **Last-frame chaining:** set `return_last_frame: true`, feed the returned frame back as the next `first_frame` / `image_url`, and repeat the same seed, style sentence, material clause and reference order [V parameter; I method].
5. **Extension:** "extend @Video1" phrasing; 2.5 allows up to two extra passes [R]. Trim 6 frames from the end of the earlier clip and 1 frame from the start of the next [V]. Expect degradation over repeated extensions [unverified].
6. **Exact camera path:** R2V with a grey clay / white-model fly-through as `@Video1` (2.5 advertises dedicated clay-render references, §4, §7) (≤15 s combined on 2.0, within ~480p–720p; ≤30.2 s on 2.5), plus material and light stills. Exact path reconstruction is not guaranteed. A Blender clay-pass helper (Seadanse) is reported [unverified].
7. **First+last frame end frames:** make frame B by editing frame A (same camera, changed light/time/state) [V, fal guidance].
8. **Hero still at delivery ratio:** on 2.5 Ark first-frame modes the image ratio becomes the output ratio [V]; cropping later changes the implied camera [R].
9. **Grading:** on 2.5 Ark export `output_format: mov` (4:4:4) [V].

---

## 15. Quick rules

1. **Mode first:** exact frame → I2V; exact start+end → first+last; exact path → R2V with clay pass; mood → T2V. Image modes are mutually exclusive per request.
2. **Shot first:** one camera move with speed and direction, lens, "one continuous take". Unspecified, the model invents its own camera.
3. **Building, then materials:** 2–3 identity traits with counts; 3–4 materials as systems.
4. **Slow camera, moving environment:** light, weather, vegetation, water, steam.
5. **Positive stability clause every time**, with counts where they matter.
6. **References:** one job each, hero as `@Image1`, 3–5 assets, host tag syntax, same set and order across shots.
7. **Positive prompts only** — no negative field exists; convert with §12.
8. **Audio deliberate:** a written `Audio:` sentence or `generate_audio: false`.
9. **Length:** 70–140 words per shot; 2.0 ≤3 shots, no timestamps; 2.5 coarse contiguous ranges only.
10. **Iterate cheaply:** 480p / 2.5 draft, fixed seed, one variable per pass, `return_last_frame` chaining, 6+1 frame seam trims.
11. **Resolution honesty:** 720p everywhere; 1080p only for 2.5 on Ark/BytePlus; never 4K.
12. **People:** few, small, distant; ≤4 reference persons; authorised assets only.
13. **Host field names** in the paste-ready block (fal `image_url`/`end_image_url`/`aspect_ratio: auto`; Ark roles + `ratio: adaptive`; Runware `positivePrompt`).

---

## 16. Example prompts (architecture)

All examples are positive-only. Each sentence changes visible pixels or audible sound. Swap tags to host syntax as needed (`[Image1]` on Replicate, `@Image 1` on Morphic).

**E1 — Seedance 2.0 · T2V · 10 s · 16:9 · 720p · exterior approach**

```text
Eye-level slow forward dolly along a raked gravel path toward a low concrete pavilion at golden hour, 35mm lens, one continuous take at walking pace. The pavilion has board-formed concrete walls with crisp timber-grain imprint on 150 mm boards and neat rows of tie-holes, a thin cantilevered roof slab with a sharp drip edge, and floor-to-ceiling glazing divided by six slender bronze mullions. Warm low sun rakes across the concrete from the left, picking out every formwork seam, while long soft shadows stretch across the gravel. Tall meadow grasses sway gently and the glass holds calm reflections of a pale amber sky. The architecture stays rigid and exact, verticals straight and parallel, proportions constant from first frame to last. Photoreal architectural film, natural colour, gentle filmic contrast, rich fine detail. Audio: soft wind through grass, gravel underfoot, distant birdsong.
```

**E2 — Seedance 2.0 / 2.5 · I2V first frame (approved interior render as `image_url` / `first_frame`) · 8 s · ratio auto/adaptive**

```text
Starting from this exact frame, a slow, steady push-in toward the window wall at 1.6 m eye height, 24mm lens, gimbal-smooth at a constant creeping speed, one continuous take. Morning sunlight enters low from the right and a bright band of light glides slowly across the honed travertine wall and the oak herringbone floor, revealing the stone's open pores and the floor's fine grain at every board joint. Sheer linen curtains breathe gently in a light draught. Every element holds its exact form, position and material from the first frame: the travertine wall, the brass pendant, the low walnut bench, the four window mullions. Calm, true-to-life colour and soft natural contrast. Audio: quiet room tone, faint birdsong outside, a soft rustle of linen.
```

**E3 — Seedance 2.0 · first + last frame (A = late afternoon render; B = blue-hour edit of A) · 12 s · ratio adaptive**

```text
Locked-off tripod shot, 35mm lens with a tilt-shift look and perfectly vertical, parallel verticals, deep focus; the frame holds perfectly still for the whole clip. Time flows smoothly from late afternoon to blue hour: the shadow edge of the neighbouring block sweeps slowly up the terracotta rainscreen, its extruded baguettes turning from warm orange to deep rust, the sky deepens from pale gold to indigo, and the interior lights warm up floor by floor until the building glows like a lantern, arriving precisely at the final frame and holding still for the last second. The façade's vertical fins, eight-storey window grid and roofline stay fixed and identical throughout. Steady, continuous exposure and natural colour. Audio: city ambience settling into evening calm, a distant tram bell.
```

**E4 — Seedance 2.0 · multi-reference R2V · 10 s · 16:9 · 720p** (`@Video1` = 10 s white-model fly-through; `@Image1` hero render; `@Image2` material board; `@Image3` light reference — 4 assets)

```text
@Video1 is a grey white-model fly-through of the building: follow its camera path, framing and timing exactly, and keep the massing, every opening and the roof geometry exactly as modelled. @Image1 is the finished building: match its façade composition and landscape. @Image2 sets the materials: weathered Corten steel panels in a 600 mm module with fine orange-brown rust bloom and crisp shadow-gap joints, a pale limestone plinth with sharp arrises, and fluted glass that softens the interior behind it. @Image3 sets the light: soft overcast northern daylight under a cool silver sky. Birch trees and wild meadow move gently in the breeze. Rigid, precise architecture with straight verticals throughout. Photoreal architectural film, restrained natural grade, rich material detail. Audio: wind in birch leaves, distant running water.
```

**E5 — Seedance 2.0 / 2.0 Fast · T2V or I2V · 8 s · 16:9 · material macro**

```text
Extreme close-up with a 100mm macro lens, a slow lateral slide along a façade of charred larch cladding, one continuous take. The alligator-textured char catches raking late sun, its deep black cracks and silvery ridges in razor-sharp detail, with the clean shadow line of each 20 mm open board joint passing steadily through frame. Shallow depth of field melts the background into warm bokeh. Tiny dust motes drift slowly through the light. The boards stay perfectly straight and evenly spaced. Rich, tactile, photoreal detail, warm natural grade. Audio: a soft breeze, the faint creak of timber.
```

**E6 — Seedance 2.5 · T2V multi-shot · 24 s · 21:9 · Ark draft 480p → 1080p final (720p on fal/Runware; on 2.0 keep Shots 1–3 within 15 s)**

```text
A 24-second architectural film in four shots, hard cuts, photoreal, one consistent overcast-to-sunbreak light. The building: a timber-and-glass bathhouse stepping down a granite shoreline beneath steep mountains, clad in vertical larch boards silvered by weather, with deep-set glazing in bronze frames. Shot 1: high aerial establishing, 24mm, slow forward drift toward the bathhouse as the sun breaks through low cloud. Cut to Shot 2: eye-level slow dolly at walking pace along the boardwalk toward the entrance, 35mm, rain-darkened larch glistening, each board edge crisp. Cut to Shot 3: interior, locked-off wide shot of the pool hall, 24mm, steam rising slowly over still water, daylight pouring through a long slot window onto honed granite. Cut to Shot 4: 100mm macro detail, slow rack focus from water droplets on the glass to the mountains beyond. The bathhouse keeps identical form, cladding rhythm and window positions in every shot. Audio: sea swell, wind, gentle water lapping, steady rain on timber.
```

**E7 — Seedance 2.5 · multi-reference R2V with coarse timing · 15 s · 16:9 · Ark 1080p** (`@Image1` hero exterior; `@Image2` brick and mortar sample; `@Image3` dusk light reference; `@Audio1` ambient street recording, paired with images)

```text
@Image1 is the library: hold its stepped brick massing, three tall arched openings and copper roof edge exactly. @Image2 sets the brickwork: long, thin buff bricks in a Flemish bond with deeply raked lime mortar joints and a soft, hand-made arris. @Image3 sets the dusk light and colour grade. @Audio1 sets the ambient soundscape and pacing. [0-7s] Slow lateral tracking glide parallel to the street façade at eye level, 35mm lens, the brick bond and mortar shadows crisp and evenly spaced as the low sun warms the buff brick to honey gold. [7-15s] The camera eases to a stop facing the central arch; inside, warm reading lamps glow on as the sky deepens to violet, the copper fascia catching the last light. One continuous take. Rigid, exact architecture, three arches and every course of brick constant from first frame to last. Photoreal architectural film, natural colour.
```

**E8 — Seedance 2.0 / 2.5 · I2V first frame (approved night render) · 10 s · ratio auto/adaptive · night rain façade**

```text
Locked-off frame at eye level, 35mm lens, holding perfectly still on the glass-and-anodised-aluminium tower entrance at night. Steady rain streaks through the warm glow of the canopy downlights; water sheets down the glazing in fine rivulets and the flamed granite paving, wet and dark, mirrors the lobby's amber light in long, rippling reflections. The tower's mullion grid, silver anodised caps on a 1.5 m module, and the canopy's knife-thin edge stay crisp, straight and exactly placed. Rich contrast, deep blue night ambience, true-to-life colour. Audio: rain on stone and glass, a soft drip from the canopy edge.
```

**E9 — Seedance 2.0 / 2.5 · T2V · 12 s · 21:9 · atmospheric monumental study** (observable choices associated with Villeneuve/Deakins, written as visual traits)

```text
Extreme wide shot, very slow push-in at a constant creeping speed, 24mm lens, deep focus, one continuous take. A monolithic brutalist museum of sand-coloured cast concrete rises from a flat plain in dense, luminous haze; its vast blank wall is broken by one tall, narrow slot of warm light. A single distant figure, tiny at the base, gives the immense scale. Soft diffused sunlight filters through the haze, with a muted ochre and grey palette, subtle gradients and quiet shadows. The concrete shows fine exposed aggregate and faint horizontal formwork lines at regular 1.2 m lifts. Rigid, exact geometry; perfectly vertical edges. Large-format photoreal film look, restrained grade. Audio: low wind, deep resonant ambience.
```

**Director-influence note** [I]: describe observable choices (extreme wide, haze, muted ochre palette, tiny distant figure for scale) rather than naming directors; keep any figure tiny and distant.

---

## Sources

**Primary / official**
- ByteDance Seed, Official Launch of Seedance 2.0 (12 Feb 2026): https://seed.bytedance.com/en/blog/official-launch-of-seedance-2-0
- Seedance 2.0 paper page: https://seed.bytedance.com/en/public_papers/seedance-2-0-advancing-video-generation-for-world-complexity
- arXiv 2604.14148 (15 Apr 2026): https://arxiv.org/abs/2604.14148
- Seedance 1.0 tech report: https://arxiv.org/abs/2506.09113v1
- Volcengine Ark, Seedance 2.0 series prompt guide: https://docs.volcengine.com/docs/82379/2222480
- BytePlus ModelArk docs (bodies did not render): https://docs.byteplus.com/docs/ModelArk/2291680 · https://docs.byteplus.com/en/docs/modelark/seedance-2-0 · https://docs.byteplus.com/en/docs/modelark/seedance-2-5
- Comfy Router schema mirror, Seedance 2.0: https://docs.comfy.org/ja/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code
- Comfy Router schema mirror, Seedance 2.5: https://docs.comfy.org/ja/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code
- fal, Seedance 2.0 reference-to-video: https://fal.ai/docs/model-api-reference/video-generation-api/bytedance-seedance-2.0-reference-to-video.md
- fal, Seedance 2.0 image-to-video: https://fal.ai/docs/model-api-reference/video-generation-api/bytedance-seedance-2.0-image-to-video.md
- fal, Seedance 2.5 workflows: https://fal.ai/learn/tools/seedance-2-5-workflows
- Replicate, bytedance/seedance-2.0: https://replicate.com/bytedance/seedance-2.0
- Higgsfield Seedance 2 API docs: https://docs.higgsfield.ai/docs/models/seedance-2.md
- Runware, Seedance 2.5 prompting: https://runware.ai/docs/models/bytedance-seedance-2-5/guides/prompting
- Runware, Seedance 2.5 multi-reference: https://runware.ai/docs/models/bytedance-seedance-2-5/guides/multi-reference-production
- Morphic, Seedance 2.0 docs: https://morphic.com/docs/models/seedance-2.0

**Secondary / practitioner**
- TechNode, Seedance 2.5 launch: https://technode.com/2026/07/31/bytedance-launches-seedance-2-5-video-generation-model/
- APIYI, Seedance 2 API notes: https://docs.apiyi.com/api-capabilities/seedance2/video-generation.md
- APIYI, first-frame / reference mixing FAQ: https://docs.apiyi.com/ko/faq/seedance-first-frame-mixed-with-reference.md
- DEV Community, Seedance 2.5 for developers: https://dev.to/sinpo_wang_259d6993245baa/seedance-25-what-developers-need-to-know-about-bytedances-30-second-video-generation-api-4b0k
- Atlas Cloud, Seedance 2.5 delay: https://www.atlascloud.ai/blog/tips/why-is-seedance-2-5-delayed
- OpenRouter, Seedance 2.5: https://openrouter.ai/bytedance/seedance-2.5
- Higgsfield, Seedance 2.5 prompting guide: https://higgsfield.ai/blog/seedance-2-5-prompting-guide
- heyuan110, Seedance 2.0 prompt guide: https://www.heyuan110.com/posts/ai/2026-07-11-seedance-2-prompt-guide/
- RunDiffusion, Seedance 2.0 for architecture: https://www.rundiffusion.com/seedance-2-0-for-architecture
- Pathcan / Jivochat: https://www.jivochat.com/blog/communication/pathcan-seedance-2-0-turn-architectural-concepts-into-spatial-experiences.html
- Dreamina, Seedance 2.0 Mini vs 2.0: https://dreamina.capcut.com/seedance/seedance-2-0-mini-vs-seedance-2-0

**Not re-checked [unverified]:** Runway help https://help.runwayml.com/hc/en-us/articles/50488490233363 · Seadanse Blender https://sourceforge.net/p/seadanse-blender/ · Dreamina 2.5 architecture page https://dreamina.capcut.com/seedance/seedance-2-5-architecture-video-generator · RunDiffusion prompt guide https://www.rundiffusion.com/seedance-2-0-prompt-guide · Magic Hour https://magichour.ai/blog/how-to-use-seedance-20 · Artlist https://help.artlist.io/hc/en-us/articles/35245474706333-Seedance-2-0 · Adobe Community (real faces) https://community.adobe.com/questions-404/reference-content-can-t-include-real-human-faces-when-using-seedance-2-0-and-seedance-2-0-fast-1631867 · aven1989/seedance2-skill https://github.com/aven1989/seedance2-skill · ByteDance agentkit Ark Seedance guide https://www.skills.sh/bytedance/agentkit-samples/byted-ark-seedance-guide
