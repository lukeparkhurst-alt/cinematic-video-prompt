# FLUX 3 Video, FLUX Image Keyframes and Cross-Model Lessons

Use this file when the target is FLUX 3 Video (native BFL API or fal, including FLUX 3 Max), FLUX Video Edit or FLUX Video Upscale; when generating first frames, end frames or keyframes with FLUX 3 Image, FLUX 3 Image Klein or FLUX.2 for Seedance, Kling or FLUX; or when choosing which model handles an architectural shot.
This file is CANONICAL for all FLUX limits, fields and prices. Seedance numbers live in `01_seedance.md`, Kling numbers in `02_kling.md`.

Evidence labels: **[V]** verified on a primary source; **[R]** reported (secondary source or search snippet); **[I]** inferred skill rule; **[unverified]** could not be confirmed. Facts checked 2 Nov 2026.

---

## 1. What exists (Nov 2026)

| Product | Endpoint / ID | Job | Status |
|---|---|---|---|
| **FLUX 3 Video** | `POST https://api.bfl.ai/v1/flux-3-video` | Generation: `t2v`, `i2v` (keyframes), `v2v` (continuation), `draft_enhance` | Blog 4 Aug 2026: "generally available via the BFL API and select partners". Docs: "FLUX 3 is a **preview** model" [V, conflicting]. Treat as production-usable, subject to change. |
| **FLUX 3 Max** (fal only) | `blackforestlabs/flux-3-max/...` | "Post-trained variant of FLUX 3 Video, tuned for stronger prompt adherence"; BFL foundation model, post-training and inference optimisation by fal Research | [V, fal]. Adds `seed` and `reasoning_level`. |
| **FLUX Video Edit [fast]** | `POST https://api.bfl.ai/v1/flux-tools/video-edit-v1` | Text-instruction edit of an existing clip, camera and timing kept | [V] |
| **FLUX Video Upscale** | `POST https://api.bfl.ai/v1/flux-tools/video-upscale-v1` | 2K/4K upscale, 1.5–3× | Blog 20 Aug 2026 [V] |
| **FLUX 3 Image** | `POST /v1/flux-3-image` | Stills, multi-reference edits, bounding boxes | ~Oct 2026; Vercel availability 8 Oct [R]; "1 Oct" [unverified] |
| **FLUX 3 Image Klein** | 5.6B (excl. text encoders) | Open-weight image model, LoRA-trainable | 15 Oct 2026 [V] |
| **FLUX.2** [pro]/[max]/[flex]/[dev], [klein] 4B/9B | — | Image gen/edit; documented JSON + hex prompting | Nov 2025 / Jan 2026 [R, unverified this pass] |
| FLUX 3 Action / FLUX 3 Dev | — | "7B open-weights world action model" (robotics, 23 Sep) / promised open-weight backbone | Irrelevant / unreleased |

Rules:
- "FLUX Kontext video" does not exist. FLUX.1 Kontext is 2025 image-only editing. Map any request for it to FLUX 3 Video or FLUX Video Edit.
- FLUX 3 is one model trained jointly on images, video and audio ("within a unified architecture"), built on BFL's Self-Flow approach; native audio up to 20 s with multilingual dialogue [V].
- **No reference conditioning yet.** "Omni Reference with images and videos will be available soon" [V]. FLUX 3 Video takes keyframes only. For material board + site + building references in one generation, route to Seedance or Kling (section 8).
- `version` accepts only `latest`; dated pinnable tags "to be added later" [V].
- **Cookbook discrepancy [V, two BFL pages]:** the BFL cookbook ("Start a video from images") shows `reference_images` (an "ir2v" mode), `frame_index` at 24 fps and model ID `flux-3-preview-high`. The current API reference uses `keyframes` with `[seconds, image]` pairs. Treat the API reference as authoritative and the cookbook as preview-era.

**BFL benchmark (23 Jul 2026 post, preliminary human preference, 10 s 720p T2V with audio) [V, vendor-reported]:** FLUX 3 preferred vs Luma Ray 3.2 93%, Runway Gen-4.5 77%, Grok Imagine Video 69%, Kling v3 Pro 60%, Happy Horse v1 59%, Happy Horse 1.1 57%, Seedance 2.0 52%, Gemini Omni Flash 52%. The 4 Aug post: I2V "ties Seedance 2.0"; chart caption "FLUX 3 T2V leads the all-vs-all at 1135". The comparison predates Kling VIDEO 4.0 (Oct 2026, see `02_kling.md`). Treat as vendor marketing, not a routing rule.

---

## 2. FLUX 3 Video: native BFL API

### 2.1 Workflow
- Auth header `x-key`. Regional hosts `api.eu.bfl.ai`, `api.us.bfl.ai` [unverified this pass].
- Submit → poll `polling_url` until `status` = `Ready` → read `result.sample` (signed MP4 URL; ~1 h expiry verified for Video Edit, assumed here). Terminal failures: `Error`, `Request Moderated`, `Content Moderated` [V].
- **Strict schema:** every mode sets `additionalProperties: false`; unknown fields are rejected. An unapproved `safety_tolerance` returns 422 listing approved levels [V].

### 2.2 Modes

| `mode` | Required inputs | `duration` | Behaviour |
|---|---|---|---|
| `t2v` | `prompt` | integer 5–20 s or `auto` | Text only. |
| `i2v` | `prompt`, `keyframes` (1–10 images, URL or base64) | integer 5–20 s or `auto` | 1 image = opening frame. 2 images = start and end. 3+ plain images = timeline, `duration` required. `[seconds, image]` pairs pin frames to exact times, e.g. `[[0,"…"],[3.5,"…"]]`; arrays are time-ordered. |
| `v2v` | `prompt`, `start_video` (mp4, URL or base64) | **integer 5–15 s** or `auto` | Continues from the input's final frames; uses "up to four seconds of existing video and audio" as context. Runs without a cut. |
| `draft_enhance` | `draft_cache` (base64 `.bin` bundle, or its URL within expiry) | n/a | Re-renders an approved draft at full quality; original inputs are embedded in the bundle. Accepts only `resolution`, `safety_tolerance`, `user`. |

- **Use the short keys.** Aliases `text-to-video`, `image-continuation`, `video-continuation`, `draft-enhance` appear only in the endpoint description, not the schema enum [V].
- **Always send an explicit `duration` for timestamped keyframes and for 3+ keyframes.** BFL: "Timestamped and 3+ keyframe requests need an explicit `duration`." The claim that `auto` ends the clip at the last pin is [unverified].
- A pin at exactly the final second (e.g. 10 s in a 10 s clip) sits on the last frame; if rejected, move it to 9.5 s [I].

### 2.3 Shared fields

| Field | Values | Default |
|---|---|---|
| `prompt` | string; no length limit stated | required |
| `aspect_ratio` | `21:9`, `2:1`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `9:21`, `auto` | `auto` |
| `resolution` | `hd`, `fhd`, `qhd`, `uhd` | `hd` (`fhd` for `draft_enhance`) |
| `duration` | integer seconds or `auto` | `auto` |
| `generate_audio` | bool | `true` |
| `draft` | bool; returns fast hd preview + `draft_cache` | `false` |
| `safety_tolerance` | int; model page 0–4, API reference 0–7 (max set by route and organisation) | 2 |
| `version` | `latest` only | `latest` |
| `user` | string 1–256 chars, no null bytes, or null | null |

**Fields that do not exist natively [V]:** `negative_prompt`, `seed`, `prompt_upsampling`, any camera-control parameter, any reference-image field. (Only fal FLUX 3 Max adds `seed`.) Camera, motion and exclusions all live in positive prose.

### 2.4 Resolution and frame rate [V, FLUX 3 Video page]
- `hd` is the native generation. `fhd`/`qhd`/`uhd` = same generation finished by BFL's video upsampler on a larger canvas. The blog describes "HD (720p) and Full HD (1080p), the latter via upscaling". A "480p or 720p" quickstart snippet is [unverified].
- All dimensions are multiples of 32; crop to exact delivery sizes in edit.
- 24 fps [V on fal and Video Edit docs; not stated on native generation page].
- Drafts always render `hd`; a draft at any other resolution is rejected. `draft_enhance` accepts all four, default `fhd`.

| Aspect | hd | fhd | qhd | uhd |
|---|---|---|---|---|
| 21:9 | 1440×608 | 2176×928 | 2912×1248 | 4352×1856 |
| 2:1 | 1344×672 | 2016×1024 | 2720×1376 | 4032×2048 |
| 16:9 | 1280×704 | 1920×1088 | 2560×1440 | 3840×2176 |
| 4:3 | 1088×800 | 1632×1216 | 2176×1632 | 3264×2432 |
| 1:1 | 960×960 | 1440×1440 | 1920×1920 | 2880×2880 |
| 3:4 | 800×1088 | 1216×1632 | 1632×2176 | 2432×3264 |
| 9:16 | 704×1280 | 1088×1920 | 1440×2560 | 2176×3840 |
| 9:21 | 608×1440 | 928×2176 | 1248×2912 | 1856×4352 |

Architecture note [I]: native `21:9` and `2:1` suit competition films and panoramic site shots; 16:9 `uhd` is 3840×2176, so crop 16 px to 2160.

### 2.5 Draft → enhance (the native reproducibility lock)
- No seed natively, so takes are not reproducible [R, Scenario]. Lock an approved take with `draft: true` → review → `draft_enhance`. BFL: `draft_enhance` "reproduces that generation at full quality" [V]. A claim that the full render reinterprets the draft is [unverified].
- Judge drafts on event legibility, composition, camera path and continuity, never on texture [I].

---

## 3. fal hosting: FLUX 3 core and FLUX 3 Max [V, fal how-to and `llms.txt`]

### 3.1 Core endpoints
- `blackforestlabs/flux-3/` + `text-to-video`, `image-to-video`, `first-last-frame-to-video`, `keyframes-to-video`, `extend-video`; each has a `/draft` twin; plus `blackforestlabs/flux-3/draft-enhance`.
- Common inputs: `prompt`, `aspect_ratio`, `resolution`, `duration`, `generate_audio`, `safety_tolerance` (0–4, default 2).
- `aspect_ratio`: `auto`, `21:9`, `2:1`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`. **fal has no `9:21`.**

| fal endpoint | Mode inputs | Duration |
|---|---|---|
| image-to-video | `image_url` | 5–20 s or `auto` |
| first-last-frame-to-video | `start_image_url`, `end_image_url` | explicit, default 5 s |
| keyframes-to-video | `keyframes`: ≤10 × `{image_url, frame_index}`; indices at 24 fps, unique, ≤ duration × 24 | explicit required |
| extend-video | `video_url` (MP4, ≤15 s, ≤50 MB) | 5–20 s or `auto` |
| draft-enhance | `draft_cache_url`, `safety_tolerance` only (no prompt) | n/a; renders 1080p |

- **fal uses frame indices, BFL uses seconds.** Convert: frame_index = seconds × 24 (5 s → 120, 10 s → 240) [I from V]. A "frame 216 in a 10 s clip" example is [unverified].
- Resolution: how-to lists `720p` (default) and `1080p`; the text-to-video schema also enumerates `1440p` and `2160p`. Check each endpoint's schema. Drafts 720p only.
- Seed: no input on core endpoints; `seed` is returned in output; Draft Enhance reuses the draft's seed.

**fal list price per output second, audio included:**

| Endpoint | 720p | 1080p |
|---|---|---|
| Text, image, first-last, keyframes | $0.17 | $0.29 |
| Extend | $0.41 | $0.53 |
| Draft (text/image/first-last/keyframes) | $0.06 | — |
| Draft (extend) | $0.12 | — |
| Draft Enhance | — | $0.29 |

### 3.2 FLUX 3 Max (fal)
- Duration 5–20 s, default 5. Resolution 720p or 1080p. Aspect enum as fal core; `auto` follows the first image, or 16:9 for text-only.
- Keyframes ≤10, PNG/JPEG/WebP.
- `seed`: optional integer, random if omitted, returned with result. **The only FLUX video route with a seed input.**
- `reasoning_level`: `low` | `high` (default `high`). Schema: "How much effort the harness spends reasoning about the given prompt"; higher is slower. fal's overview says `high` expands the prompt [R]. For tightly specified architectural prompts, test `low` against `high` and keep whichever holds the stated materials verbatim [I].
- Price: promo $0.0425/s (720p), $0.0725/s (1080p) from 15 Oct to 7 Nov 2026; then $0.17/s and $0.29/s.

---

## 4. FLUX Video Edit [fast] and FLUX Video Upscale

### 4.1 Video Edit [V, tool page + editing prompting guide]

| Item | Value |
|---|---|
| `video` | mp4 URL or base64; ≤15 s, ≤50 MiB, ≥160 px per side, ≥17 frames after normalising to 24 fps (~0.7 s). Longer sources are rejected, not trimmed. |
| `prompt` | 1–4,096 characters |
| `safety_tolerance` | 0–4, default 2 |
| Rejected (422) | `mode`, `version`, `seed`, `duration`, `resolution`, `aspect_ratio`, `generate_audio` |
| Output | Length, aspect and 24 fps timing follow the source. Sources above 720p are downscaled to 720p (1920×1088 in → 1248×704 out). Framing, camera and timing stay as shot unless the prompt changes them. Audio carries through unless the prompt changes it; silent in → silent out. |
| Unsupported | Masks, image inputs, video as style/motion reference, audio-only input, clip extension (use `v2v`). Replacement dialogue should match original speech length. |
| Price | Per output second; rate cells blank [unverified] |

Edit-prompt rules [V]:
- "An edit prompt describes a change, not a shot." "Everything it doesn't mention stays as filmed, so the shortest prompt that names the change is usually the right one."
- Add continuity phrasing for what stays fixed (BFL: "Same weave lines, same speeds, same camera overtake.").
- **One change per request; chain results:** "use the first result as the input and describe the next change."
- Describe restyles through physical detail ("through fabric, seams, metal, and reflections, rather than naming a style alone").
- **Blockout → finished scene is a documented use case:** the prompt "names what each box becomes and what stays the same."

Arch use [I, high value]: export a grey clay/massing camera animation (Rhino, Blender, Unreal, ≤15 s) and materialise it pass by pass: pass 1 materials and landscape, pass 2 light, pass 3 people or weather. The exact camera path survives. Output is 720p, so finish with Video Upscale at `creativity: 0`.

### 4.2 Video Upscale [V, blog 20 Aug + docs]

| Item | Value |
|---|---|
| `input_video` | mp4 URL or base64; source ≤20 s, ≤50 MB, ≤2560×1440. Out-of-limit sources rejected and not charged. |
| `upscale_factor` | continuous 1.5–3, default 2 |
| `creativity` | `0` = Precise (4 steps, $0.07/MP/s blog price), `1` = Creative (8 steps, $0.10/MP/s), **default 1** |
| Optional | `prompt`, `safety_tolerance` (0–4), `webhook_url`, `webhook_secret` |
| Output | Frames capped ~14.4 MP (large sources get less than the requested factor). Source audio kept. Docs example: 10 s 1080p ≈ 19.8 MP-seconds. Docs rate cells blank. |

- Blog: takes video "from 480p up" to native 4K. BFL: Precise for "faces, products, and brand assets"; Creative for "generated footage, textures, and scenery" (identity can drift). It targets "gridded artifacts on textures such as water and grass" (wording approximate).
- **Skill rule [I]: set `creativity: 0` explicitly whenever designed geometry must survive** (mullion spacing, brick bond, signage, façade modules, joint lines). Creative is acceptable for pure landscape or sky-dominated shots.

---

## 5. BFL official video prompting rules [V unless marked]

1. **Direct a scene.** "Think of your prompt as directing a scene, not describing a collection of objects."
2. **Concrete, camera-visible nouns and verbs.** "vague adjectives leave the result to chance."
3. **Start short; lengthen only where detail adds control.** Over-stuffed prompts reduce motion coherence [R, fal citing BFL].
4. **One framing term + one movement term + one subject action.** "Too many camera instructions in a single sentence usually make the shot less readable." `low tracking shot` is clear; `low aerial handheld orbit push-in` "usually is not".
5. **Word order — two documented orders.** Camera-terms FAQ: "Usually start with the subject and action, then add framing, movement, and style around it." T2V template: `[camera] shot of [subject] [action] in [environment]`. Skill rule [I]: either order; never stack camera terms.
6. **Video checklist:** (1) subject and action; (2) camera direction ("static, push-in, handheld follow, overhead drift, or rapid pan"); (3) scene and atmosphere; (4) motion qualities ("slow, abrupt, weightless, chaotic, precise, cinematic, or documentary"); (5) continuity constraints ("What must remain stable across the clip").
7. **fal additions:** "Locked-off is the right call on product work"; a "steady frame reads as heavy" — use it for monumental architecture.
8. **No negative field anywhere; BFL's own replacement strategy matches this skill.** FLUX 3 Image technical guide: "FLUX 3 Image has no negative prompt field". Find the unwanted element, decide what occupies that space, describe that. Swaps: "empty / deserted / solitary" for crowds; "monochrome / black and white / grayscale" for colour removal. If it persists, make the replacement more specific and put it earlier [escalation detail unverified].

### 5.1 Accepted prompt formats (all valid, BFL T2V guide)

| Format | Shape | Use for |
|---|---|---|
| Short phrase | "A red fox leaping through fresh snow, telephoto." | Exploration drafts; model chooses framing |
| One-liner | `[camera] shot of [subject] [action] in [environment]. [supporting visual and motion details]` | Default single architectural shot |
| Labelled fields | camera shot / subject and action / depth of field / lighting and palette / motion / style | Adjusting one lever at a time |
| Timestep | `0.0–1.5s — locked wide of a still harbor at dawn`; "two or three for a 5-second clip"; "Mark a hard cut where the angle changes." | Beats within one take |
| Six-element schema | Core summary / Scene / Subject description (kept **identical** across shots) / Dynamic narrative (timed) / Audio / Style & colour | Multi-shot sequences |

- Multi-shot syntax [V]: `SHOT ONE: wide aerial of a desert highway at dawn, a single red car speeding through. HARD CUT.` The 4 Aug blog lists "multiple shots within a single video".
- **Building Identity Block [I]:** put the building's massing, cladding system and roof into the six-element "Subject description" and paste it unchanged into every shot.

---

## 6. Keyframes, continuation and audio [V, BFL guides unless marked]

### 6.1 Start frame (`i2v`, 1 keyframe)
- "your image sets the opening frame and the prompt drives the motion." Frame 0 is preserved exactly, which makes start-frame the most literal mode.
- Spend the prompt on motion. Add one compact **stability clause** naming the materials and geometry that persist ("the board-marked concrete and bronze fins remain crisp and identical throughout") [I — resolves Scenario's "restate the subject" vs eachlabs' "don't re-describe keyframes"].

### 6.2 Start + end frame (`i2v`, 2 keyframes)
- Keep the frames related so "the interpolation has a plausible path between them"; a wider gap gives more freedom and more unpredictability.
- Describe the transition (BFL city example: "daylight fades through dusk to dark", lights "switching on across the towers").
- Best for: reveals landing on a set composition, before/after transformations, construction sequences, loops [I].

### 6.3 Multi-keyframe / timestamped
- "Order matters: the frames are read as a timeline from first to last." Space pins so "each transition is achievable"; keep the look consistent so it reads as one take.
- Describe the progression in order (BFL: "from grey choppy swells to a towering cresting wave").
- Practitioner rules [R, eachlabs 20 Oct 2026]: generate one base keyframe and edit it into the others; render every keyframe at the final aspect ratio; "Three well-chosen ones usually beat eight that fight over the same two seconds."; pins too close together make motion snap; "The model can already see them" — spend words on motion, camera, pacing, sound, stability.
- [R, Scenario]: large scale or position jumps between keyframes distort the in-between motion. Derive all keyframes from one base image.
- Default [I]: 3 pins for a 10 s walkthrough (`[[0,A],[5,B],[9.5,C]]`), explicit `duration: 10`.

### 6.4 Continuation (`v2v`)
- "The original sets the motion, subjects, and look"; the prompt guides how the shot keeps unfolding.
- Write from the clip's final beat and restate light and lens [R, fal]. Extend works best from short sources (hard limit 15 s) [R, Scenario].

### 6.5 Audio
- Layers: speech (dialogue/voiceover), ambience, effects, music — one per line. "You do not need all four." For a busy mix "Keep the one or two layers the scene needs".
- "Specific sources usually work better than broad mood words": "Distant traffic and rain ticking against a metal awning".
- "quiet room tone" can collapse into static or dead air; name a source ("rain against the window", "a soft piano bed").
- "An off-screen voice needs a clear `voiceover` or `narration` cue"; a visible speaker gives "a face to lip-sync".
- **Quoted or spoken lines can render as on-screen text** [V, audio guide troubleshooting]. Fix: frame the line as voiceover narration.
- BFL's and fal's examples end "No music, no on-screen text, no subtitles". **Override [I]:** set `generate_audio: false` when the score is added in post (the default for competition films), or list exactly the sounds wanted.
- Material-driven foley when audio is on [I]: footsteps on terrazzo, rain on a zinc roof, water across a stone weir, gravel under tyres.

---

## 7. FLUX image models as keyframe and first-frame generators

### 7.1 Which image model

| Model | Refs | Resolution / size | Controls | Keyframe notes |
|---|---|---|---|---|
| **FLUX 3 Image** `/v1/flux-3-image` | 1–10 via `images` (URL/base64); per-image limits undocumented ("256²–16 MP" [unverified]) | `resolution`: `768sq`, `1k` (default), `1.5k`, `2k`, `4k`, `match_input` (edits); or `width`+`height` 256–6256 px each, ≤16,822,272 px, ≤4,194,304 px with references | `aspect_ratio` (16): `21:9`, `2:1`, `16:9`, `3:2`, `7:5`, `4:3`, `5:4`, `1:1`, `4:5`, `3:4`, `5:7`, `2:3`, `9:16`, `1:2`, `9:21`, `auto`. Bounding boxes in prompt. Edits keep unedited pixels. `grounding` (web + image search, default `true`). `safety_tolerance` 0–7. | Default choice. No seed, negative or guidance field documented. "Changing the resolution makes a new generation, so the composition can differ from the draft" — draft small for ideas, then switch to the final resolution before approving composition, and keep it fixed for all edits. |
| **FLUX 3 Image Klein** (5.6B) | ≤10 | "native 4K" | Bounding boxes; prompt upsampling and pixel restoration in BFL API | Open weights, FLUX Kommunity License (free commercial use under $5M annual revenue). LoRA-trainable (Diffusers, AI Toolkit): fine-tune a practice's house material language. API (distilled) from $0.009 per 1K image. |
| **FLUX.2** [pro]/[max]/[flex] | ≤8 via API, 10 in Playground; [pro] caps input+output at 9 MP | ~4 MP [unverified] | **JSON structured prompts, hex colours** (documented) | Use when exact palette control by hex matters. |
| FLUX.2 [klein] 4B/9B | ≤4 | ~4 MP [unverified] | Prose | Fast iteration. 4B reported Apache 2.0 [R]. |
| FLUX.2 [dev] | 6 recommended | — | — | Open weights. |

**JSON and hex status:** documented for **FLUX.2 only** [V]. FLUX 3 Image docs use JSON only for bounding-box arrays and never mention hex. Present hex/JSON as "FLUX.2-verified, FLUX 3-untested" and check the rendered colour against the target [I].

### 7.2 Prompt structure [V order; I architecture adaptation]
- BFL template: `[Subject], [location], [style], [camera settings], [lighting], [colors], [effect], [additional elements]`. Skip unused slots.
- Clear sentences for spatial relationships; short phrases for style, colour, light. Drop "beautiful", "iconic", "masterpiece". "Adjust one important detail at a time."
- Camera cues [V, BFL reference cheat sheet covering FLUX 3 Image, FLUX.2, Kontext]: body/stock cues work ("Shot on Hasselblad X2D, 80mm lens, f/2.8, natural lighting."; "shot on Kodak Portra 400"). "f/1.4 – f/2.8" blurs the background; **"f/8 – f/16" keeps the scene sharp** — the architectural default. 85 mm "portrait-ideal, slight background compression"; 135 mm+ strong compression.
- Architecture extension [I]: "24 mm tilt-shift lens, perspective-corrected, perfectly plumb verticals, two-point perspective".

Arch keyframe template [I]:
```text
[Medium + camera body + lens + aperture], [shot size/angle] of [building: typology, massing, storeys] [in setting].
[Primary material: finish, module, joint, edge]; [secondary material]; [detail element].
[Position cues: "occupying the left two-thirds of the frame", "horizon on the lower third"].
[Light: source, direction, quality, time, what it does to each material].
[Atmosphere/weather]. [Palette anchors; hex tied to named surfaces on FLUX.2]. [Context, landscape, figures for scale].
```

### 7.3 Bounding boxes (FLUX 3 Image) [V]
- Tag elements in prose with lowercase ids (`<bldg_1>`), then append a JSON array to the end of `prompt`. No separate box parameter.
- Generation rows: `id`, `bbox`, `desc`. `bbox` = `[top, left, bottom, right]`, integers 0–1000 from top-left.
- Boxes guide placement and scale; they are not hard masks, and an element can extend slightly past its box. The grid stretches with the frame, so send the aspect ratio the boxes were designed for.
- Suffix example: `[{"id":"bldg_1","bbox":[300,0,820,660],"desc":"three-storey library, silver larch boards between concrete fins"},{"id":"tree_1","bbox":[180,760,900,920],"desc":"a single mature silver birch in full leaf"}]`

### 7.4 Multi-reference edits for arch keyframes
- **Naming [V]:** prose uses one-based "image 1 / image 2" ("Turn Image 1 in the Style of Image 2."). Bounding-box edit rows use zero-based `ref_image_0`, `ref_image_1`, referenced as `<ref_image_0>`. Edit rows: `id`, `desc`, `from`, `src_bbox`, `tgt_bbox`. Keep = `from` set, `src_bbox` = `tgt_bbox`; Move = new `tgt_bbox`; New = `from` and `src_bbox` null; Remove = `tgt_bbox` null.
- **Reference stack [I]:** image 1 = clay/massing render or white model (geometry authority); image 2 = material sample or board; image 3 = light/mood; image 4 = site photo. State each role in one clause. With `aspect_ratio: auto` the output keeps the first reference's framing [V], so put the geometry authority first.
- **Edits keep pixels [V]:** "FLUX 3 Image keeps the rest of the image the same"; pixels outside edited boxes "usually stay identical", more reliably with Keep rows. Build end frames and intermediate keyframes from one base image: time of day (blue hour, 2700 K interiors), construction states (frame complete, cladding on lower floors), season (via general editing).
- **Grounding [I]:** set `grounding: false` for unbuilt competition designs with real-sounding names, so the model works only from prompt and references (also faster).

### 7.5 JSON structure (FLUX.2-verified)
Keys [V, FLUX.2 guide]: `scene`, `subjects[]` (`description`, `position`, `action`; `pose`, `color_palette` in examples), `style`, `color_palette` (hex array), `lighting`, `mood`, `background`, `composition`, `camera` (`angle`, `distance`, `focus`, `lens-mm`, `f-number`, `ISO`). Send as a string in `prompt` or flatten to prose.
```json
{
  "scene": "Coastal sauna pavilion on black basalt rocks at the edge of a fjord, Arctic summer evening",
  "subjects": [
    {"description": "Low pavilion clad in charred shou-sugi-ban timber with a crisp folded zinc roof; full-height frameless glazing on the sea side, warm interior glow", "position": "Centre-left on the rock shelf, roof edge on the upper third", "color_palette": ["#1C1B1A charred timber", "#8E9396 pre-weathered zinc"]}
  ],
  "style": "Ultra-realistic architectural photography, true-to-material",
  "color_palette": ["#1C1B1A", "#8E9396", "#C9A77A", "#2E4A5A"],
  "lighting": "Low midnight sun from the right raking across the charred timber grain, long soft shadows",
  "mood": "Calm, elemental, solitary",
  "background": "Still fjord water mirroring granite peaks",
  "composition": "Two-point perspective, horizon on lower third",
  "camera": {"angle": "eye level", "distance": "wide shot", "focus": "Deep focus", "lens-mm": 35, "f-number": "f/11", "ISO": 100}
}
```
Hex rule [V, FLUX.2]: tie each code to a named surface ("the zinc roof in color #8E9396"); loose usage is unreliable. Gradients: "starting with color #… and finishing with color #…".

### 7.6 Handoff checklist: FLUX still → Seedance / Kling / FLUX 3 Video [I unless marked]
1. **Generate at the delivery aspect ratio.** The box grid stretches [V]; cropping changes the implied camera path. FLUX 3 Video has native `21:9` and `2:1`; fal lacks `9:21`.
2. **Resolution:** ≥2K long edge, or the target's maximum input (see `01_seedance.md`, `02_kling.md`). FLUX 3 Video generates at hd; finer detail comes from the upsampler, so make the keyframe final quality anyway.
3. **Leave room for the move.** Push-in: start frame is the wide. Pull-back/reveal: start on the detail, end on context. Orbit/truck: keep the far side legible or supply it as the end frame. Keep arcs under 45° (Wan: "wider orbits risk spatial distortion" [V]).
4. **One lens family per sequence.** All keyframes from one base image via edits: same focal length, horizon height, light logic [R].
5. **Legible modules, not micro-patterns.** Dense perforated mesh and tight louvres shimmer in motion. Describe "large-format panels with clearly read 10 mm shadow joints".
6. **Bake the light into the frame.** Frame 0 is preserved exactly [V]; the motion prompt describes how the light changes.
7. **Reference workflows (Seedance @Image, Kling Omni/Elements):** also export clean close-up detail references (brick bond, mullion profile, parapet) alongside the hero frame; syntax in `01_seedance.md` / `02_kling.md`.

---

## 8. Model routing for architectural jobs [I, from this brief; cross-model limits in 01/02]

| Architectural job | First choice | Why / settings | Alternative |
|---|---|---|---|
| Approved hero render → slow motion, maximum literalness | FLUX 3 Video `i2v`, 1 keyframe | Frame 0 preserved exactly; locked or slow camera | Seedance / Kling first frame |
| Day-to-dusk, seasons, construction sequence on a locked view | FLUX 3 Video `i2v`, 2 keyframes from one FLUX 3 Image base + edit | Prompt describes the transition | Kling / Seedance first+last |
| Choreographed walkthrough with arrival times | FLUX 3 Video timestamped keyframes, 3 pins, explicit `duration` | `[seconds, image]` precision | Kling 4.0 multi-keyframe (`02_kling.md`) |
| Clay/massing camera animation → finished film | FLUX Video Edit (≤15 s, 720p) chained one change per pass → Upscale `creativity: 0` | Exact camera path and timing kept | Kling 4.0 Omni white-model/depth video ref [R] (`02_kling.md`) |
| Building + material board + site in one generation | Seedance 2.x multi-reference or Kling Omni | FLUX 3 Video has no references yet | Bake refs into a FLUX 3 Image keyframe, then FLUX `i2v` |
| Extend an approved shot | FLUX 3 Video `v2v` (5–15 s) | Prompt from the final beat; restate light and lens | Seedance / Kling extend |
| Cheap exploration of camera paths | FLUX `draft: true` → `draft_enhance` | Draft $0.06/s on fal; locks the take | Seedance Fast/Mini, Kling Flash |
| Reproducible takes / seed sweeps | fal FLUX 3 Max (`seed`) | Only seeded FLUX video route | — |
| Strict prompt adherence on a dense material spec | fal FLUX 3 Max | "tuned for stronger prompt adherence" | — |
| Panoramic competition frame | FLUX 3 Video `21:9` / `2:1` | Native ultra-wide tiers | Check Seedance/Kling aspect lists |
| 4K master | FLUX `uhd`, or Video Upscale (≤2560×1440 source, `creativity: 0`) | Upscale also serves Seedance/Kling outputs ≤20 s | — |
| Keyframe/first-frame stills | FLUX 3 Image (10 refs, boxes, pixel-keeping edits) | Geometry authority as image 1 | FLUX.2 for hex/JSON palette; Klein + LoRA for house style |
| Native material foley | FLUX 3 Video `generate_audio: true` with named sources | Audio up to 20 s | Default `false` for scored films |

---

## 9. Transferable lessons from other video models

### 9.1 Version snapshot (Nov 2026; comparison only, not target models)

| Vendor | Current | Facts worth knowing |
|---|---|---|
| Google | **Veo 3.1**; Gemini Omni Flash (Vertex guide) [V] | 4/6/8 s; 720p/1080p; 16:9 or 9:16 only; SynthID; first + last frame; Ingredients reference images. Blog calls it both "generally available" and "in preview" |
| OpenAI | **Sora 2 / 2 Pro** [V, archived cookbook] | `seconds` "4"/"8"/"12"/"16"/"20" (default "4"); sora-2 1280×720 / 720×1280, Pro adds 1792×1024, 1024×1792, 1920×1080, 1080×1920; ≤2 characters; extensions +≤20 s, ≤6 times, 120 s total; `input_reference` (JPEG/PNG/WebP) must match `size` |
| Runway | **Gen-4.5**, **Aleph** (v2v edit), Gen-4 References ≤3 images [R] | Help pages 403 |
| Luma | **Ray 3.2** [R, Scenario] + Edit (≤64 keyframes, `editStrength` presets) + Reframe | 5/10 s; 540p/720p/1080p; six aspects 9:16–21:9; "16-bit" [unverified]. Ray3 FAQ [V]: HDR/EXR 540p/720p only (ACES2065-1), Draft Mode "up to [~5x] faster", "clear 2-4 sentence prompts", "strong spatial reasoning" holding "depth, perspective, and seamless motion" |
| Lightricks | **LTX-2.5** [R, fal] | Open weights, native audio; start + optional end image; Pro 6/8/10 s or auto, ≤1080p; Fast 6–20 s in even steps, ≤2160p; `camera_motion` enum of 8 values, confirmed `dolly_in`, `jib_up`, `static`, `focus_shift` |
| Alibaba | **Wan 3.0 / 2.7 / 2.6** (also 2.5 Preview, 2.2) [V] | 2.7 dropped `shot_type`; "Generate single shot." |
| MiniMax | **MiniMax-H3** [V] | 9 images + 3 videos + 3 audio (12 total); video/audio refs 2–15 s each, ≤15 s combined; output 4–15 s (integers); 768P/2K; prompt ≤7,000 chars; inputs 256–5760 px, aspect 2:5–5:2; `[pan]` `[zoom]` `[static]`. Hailuo 2.3 has a longer bracket list [R], absent from the H3 page |

### 9.2 Lessons that recur across vendors (apply to every target model)

1. **Describe only the wanted state** — the most consistent cross-vendor finding. Veo 3.1: "Describe what you want instead of what you don't" [V]; Vertex discourages "words such as 'no' or 'don't'" and lists unwanted items as plain nouns in its negative field [V]; Runway: negatives "may produce unpredictable or even opposite results" [R]; Luma positive-only [R]; BFL replacement strategy [V]. Veo's own example still says "no buildings or roads"; write "a desolate landscape of bare, wind-rippled dunes running to the horizon".
2. **Formula order varies; content matters more.** Veo `[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]`; Wan `Entity + Scene + Motion + Aesthetic control + Stylization`; Sora prose → Cinematography → Actions → Dialogue; BFL either order [V]. Use the target host's order (`01`/`02`).
3. **I2V prompts describe motion.** Wan `Motion + Camera movement`, plus a fixed-camera instruction when the camera must hold [V]; Luma "lead with motion" [R]. The image supplies building, light, palette; the prompt adds camera, environmental motion and one stability clause.
4. **One camera move + one action per shot.** Sora: "one clear camera move and one clear subject action"; two 4 s clips can beat one 8 s clip [V]; MiniMax ≤3 combined commands [R, unverified]. Split complex flythroughs and cut in edit.
5. **Timestamped beats:** Veo `[00:00-00:02]`, BFL `0.0–1.5s —`, Wan `Shot 1 [0–3 s]` [V]; two or three beats per 5 s.
6. **Observable detail over adjectives** (BFL, Sora [V]; LTX "emotion as something a lens can actually register" [R]): name material, finish, module, joint, edge and the light's effect on it.
7. **Repeat identity text verbatim** at every shot; pronouns lose identity across cuts [V BFL, R LTX]. One canonical Building Identity Block per project.
8. **Keyframes from one image, kept related** (BFL, eachlabs; Veo generates both frames with Gemini 2.5 Flash Image then prompts "a smooth 180-degree arc shot" [V]).
9. **Draft, then final** (BFL draft → enhance, Luma Draft Mode [V]): judge camera and event on drafts, texture on finals.
10. **One variable per iteration** (BFL "Adjust one important detail at a time"; Sora "Editing is for nudging, not gambling" [V]).
11. **Always state the camera; keep arcs small.** Wan: arc "under 45 degrees" [V]; Wan 2.6 with unstated camera "often invents motion that feels like scene warping" [R, unverified]. Write "locked-off tripod" explicitly for static shots.
12. **Sound has a visible source** (BFL [V], LTX [R]): rain on the zinc roof in frame.
13. **Container parameters are not prose.** Sora: parameters are "the video's container" [V]. Set duration, resolution, aspect and audio in fields; on LTX use the `camera_motion` enum or prose camera, never both.

### 9.3 Reference naming across vendors
- Wan 3.0/2.7: "Image 1", "Video 1", numbered separately [V]. FLUX 3 Image: "image 1" in prose, `ref_image_0` in box rows [V]. MiniMax-H3: "reference video 1", "reference images 1 and 2" [V]. Veo Ingredients for characters and settings across shots [V].
- **Rule [I]:** name each reference and state its role in one clause ("image 2 provides the brick and mortar; image 3 provides the light").
- Capacity: FLUX 3 Video 0 references (1–10 keyframes); FLUX 3 Image/Klein 10; FLUX.2 8 (API); MiniMax-H3 12 files; Runway Gen-4 3 [R]; Seedance/Kling in `01_seedance.md`/`02_kling.md`.

### 9.4 Camera vocabulary
- Full vocabulary lives in `04_camera_language.md`. Cross-guide safe movement terms [V, Vertex]: static, pan, tilt, dolly in/out, truck, pedestal, zoom, crane, aerial/drone, handheld, whip pan, arc; plus tracking, POV (Veo); push in, pull out, fixed camera (Wan); tilt-shift, rack focus, dolly zoom (Wan, Veo).
- Vendor-only syntax: MiniMax brackets `[pan]` `[zoom]` `[static]` [V]; Hailuo 2.3 `[Push in]`, `[Pedestal up]` etc. [R]; LTX `camera_motion` enum [R]. Never paste these into Seedance, Kling or FLUX prompts.
- BFL cheatsheet categories [V]: shot sizes and framing, angles, composition, movements, focus, lenses and optics, shutter and time, lighting styles, transitions, POV and specialty rigs, aspect and format, VFX and transformation, art direction, animation and media.

---

## 10. Positive-phrasing conversion table (architectural failure modes)

Left column = intent or failure to prevent (never paste it). Right column = prompt text.

| Intent / failure to prevent | Write in the prompt |
|---|---|
| warping, morphing | rigid, structurally stable architecture; straight plumb verticals and level horizontals; proportions constant through the whole move |
| flicker | steady, continuous light with even, consistent exposure from first frame to last |
| camera shake | locked-off tripod / gimbal-smooth dolly on a level track / heavy, steady motion |
| unwanted cuts | one continuous take from first frame to last |
| crowds | an empty, quiet plaza at first light; a solitary figure for scale |
| stray text or signage | clean, plain façades of continuous honed stone; blank, uniform panel faces |
| subtitles from a spoken line | the line delivered as off-screen voiceover narration |
| lens distortion | rectilinear wide lens, perspective-corrected, two-point perspective |
| texture swimming | the board-marked concrete grain stays crisp and fixed to the surface as the camera passes |
| design drift, extra floors | the building keeps exactly the massing, openings and roofline of the first frame |
| unwanted music | `generate_audio: false`, or "Ambience: wind across the gravel roof. Effects: footsteps on oak boards." |
| blown-out sky | balanced exposure, softly graded sky with full detail in the bright clouds |
| CGI look | photographic realism, natural material imperfection, subtle weathering, fine film grain |
| motion too fast | slow, deliberate pace; the camera travels about two metres over the whole shot |
| mullion/module drift | mullion spacing constant across the whole façade throughout the shot |

---

## 11. Example prompts (positive only, paste-ready)

Fields go in the API body, never in prose. Every sentence below changes pixels or sound.

**Example 1 — FLUX 3 Video, `t2v`, one-liner. `aspect_ratio: "21:9"`, `duration: 8`, `resolution: "fhd"`, `generate_audio: false`.**
```text
Slow, steady dolly forward along the cloister of a new monastery library at dawn: a rhythm of tall board-marked concrete piers at 3 m centres casts long blue shadows across a honed limestone floor, and warm low sun enters between each pier and climbs the inner wall as the camera advances. One continuous take, gimbal-smooth, eye level, 28 mm rectilinear lens, deep focus with every pier sharp and plumb. Rigid, perfectly stable architecture with constant proportions throughout; the timber formwork grain stays crisp and fixed to each pier face. Quiet, monumental, true-to-material colour, fine film grain.
```

**Example 2 — FLUX 3 Video, `i2v` start frame (FLUX 3 Image keyframe of a larch-and-concrete library). `duration: 10`, `aspect_ratio: "auto"`, `generate_audio: true`.**
```text
The camera trucks slowly to the right on a level track, parallax opening between the concrete fins as the silver-grey larch façade glides past; the low sun holds its position and a light breeze stirs the meadow grass. Constant 32 mm framing at eye level, verticals plumb, the truck covering about three metres over the whole shot. Every board joint, fin edge and bronze window frame stays crisp, straight and identical as the camera moves. Heavy, steady, tripod-smooth motion; one continuous shot.
Ambience: wind moving through long grass, distant skylarks.
Effects: a single gravel footstep far off to the right.
```

**Example 3 — FLUX 3 Video, `i2v` first + last frame (end frame = FLUX 3 Image edit of the same view at blue hour). `duration: 10`, `aspect_ratio: "16:9"`, `generate_audio: false`.**
```text
One locked-off frame on a tripod, building and camera perfectly still while time passes: the warm afternoon sun sinks and the fin shadows stretch and soften across the larch boards, the sky deepens through amber into cobalt blue hour, and the reading-room lights switch on floor by floor until the ribbon window glows a steady warm 2700 K gold. The façade geometry, board rhythm and bronze frames remain identical from first frame to last.
```

**Example 4 — FLUX 3 Video, `i2v` timestamped keyframes `[[0,A],[5,B],[9.5,C]]` (A forecourt, B foyer, C atrium, all edits of one base still). `duration: 10`, `aspect_ratio: "16:9"`, `generate_audio: false`. On fal keyframes-to-video use `frame_index` 0, 120, 228.**
```text
0–5s — the camera glides at walking height through the entrance threshold from the gravel forecourt into the double-height foyer, the oak-slatted ceiling at 100 mm centres sliding overhead. 5–10s — the camera continues forward and rises gently as the foyer opens into the full-height atrium, north daylight pouring from the rooflights onto the grey terrazzo stair with its brass nosings. Continuous single take, constant 24 mm lens, steady slow walking pace of about one metre per second, consistent warm-neutral daylight, every slat and nosing straight and true.
```

**Example 5 — FLUX 3 Video (or fal FLUX 3 Max with fixed `seed`), `t2v` multi-shot, six-element schema. `duration: 15`, `aspect_ratio: "21:9"`, `generate_audio: true`.**
```text
Core summary: a dawn-to-morning portrait of a timber concert hall on a lake shore.
Subject description: a low concert hall clad in vertical charred-larch boards beneath a folded copper roof weathered to soft green, set on a pale granite plinth.
Shot 1 [0–5s]: wide aerial establishing shot on a 24 mm lens, drone gliding slowly and level toward the hall over still, mist-covered water; a low concert hall clad in vertical charred-larch boards beneath a folded copper roof weathered to soft green, set on a pale granite plinth; first sun touching the copper ridge. HARD CUT.
Shot 2 [5–10s]: low tracking shot on a 35 mm lens along the granite plinth at slow walking pace, the charred-larch grain sharp in raking light; a low concert hall clad in vertical charred-larch boards beneath a folded copper roof weathered to soft green, set on a pale granite plinth. HARD CUT.
Shot 3 [10–15s]: static detail close-up on a 100 mm macro lens, locked-off tripod, of the copper roof edge meeting the timber fascia, dew beading on the patina, slow rack focus from the drip edge to the lake beyond.
Audio: Ambience: gentle lapping of lake water against granite, a distant loon. Effects: a single drop of dew falling onto copper in shot 3.
Style & colour: photoreal, naturalistic grade, palette of soft copper green, charcoal timber, granite grey and pale morning gold, fine grain.
```

**Example 6 — FLUX Video Edit [fast], clay-to-materials, chained (source = 12 s grey massing flythrough exported from Rhino). Send pass 1; feed its result into pass 2; then Video Upscale `creativity: 0`, `upscale_factor: 2`.**
Pass 1:
```text
The grey massing blocks become a three-storey courtyard housing block clad in pale hand-made brick in Flemish bond with recessed lime mortar joints, deep window reveals with oak frames, and a planted courtyard of birch and grasses under soft overcast daylight. Same camera path, same speed, same framing, same block outlines.
```
Pass 2 (input = pass 1 result):
```text
Warm low evening sun from the left now rakes across the brick, pulling each header into relief and laying long soft shadows across the courtyard paving. Same camera path, same geometry, same brickwork and oak frames.
```

**Keyframe source — FLUX 3 Image, text-to-image base still for Examples 2–4. `aspect_ratio: "16:9"`, `resolution: "2k"`, `grounding: false`. Derive end frames and pins from it by edit.**
```text
Architectural photograph shot on a Fujifilm GFX 100 II with a 32 mm tilt-shift lens at f/11, eye-level two-point perspective with perfectly plumb verticals. A three-storey civic library on a sloping meadow, its long façade clad in vertical larch boards weathered silver-grey, set between deep board-marked concrete fins at 1.2 m centres. A continuous ribbon window of slim bronze-anodised frames runs beneath a thin, sharp roof edge. The building fills the left two-thirds of the frame; a gravel path leads in from the lower right. Low late-afternoon sun rakes across the façade from the left, pulling crisp shadow lines from every board joint and fin, warm light glowing from the reading room inside. Clear, cool air, a few high cirrus clouds, quiet Nordic summer evening. Natural, true-to-material colour, fine grain.
```

---

## 12. Known weaknesses and open questions

Weaknesses [R, Scenario unless marked]:
- Large scale/position gaps between keyframes distort in-between motion.
- No seed on standard routes; use draft → enhance natively or FLUX 3 Max on fal.
- Extend favours short sources (≤15 s hard limit).
- Wording suggestive of explicit violence can be filtered (demolition and blasting language included, [I] caution).
- Quoted speech can render as on-screen text [V].

Open questions (state plainly when relevant): hex/JSON on FLUX 3 (only FLUX.2 documented); reference conditioning ("available soon"); `safety_tolerance` 0–4 vs 0–7; GA vs preview status; `duration: auto` with pins (always send explicit); native `aspect_ratio: auto` with keyframes (fal Max follows the first image); native prompt length limit; Edit/Upscale docs prices; fal 1440p/2160p tiers per endpoint; Runway Gen-4.5, Hailuo 2.3 and Luma's negative-prompt article unread on primary pages.

---

## Sources

**Black Forest Labs**
- https://bfl.ai/blog
- https://bfl.ai/blog/flux-3
- https://bfl.ai/blog/flux-3-video
- https://bfl.ai/blog/flux-video-upscale
- https://bfl.ai/blog/flux-3-image-klein
- https://docs.bfl.ml/flux_3/flux3_overview.md
- https://docs.bfl.ai/flux_3/flux3_video
- https://docs.bfl.ai/api-reference/utility/generate-a-video-with-flux-3
- https://docs.bfl.ai/guides/prompting_video_overview
- https://docs.bfl.ai/guides/prompting_video_text_to_video
- https://docs.bfl.ai/guides/prompting_video_image_to_video
- https://docs.bfl.ai/guides/prompting_video_camera_terms
- https://docs.bfl.ai/guides/prompting_video_audio
- https://docs.bfl.ai/guides/prompting_video_editing
- https://docs.bfl.ai/flux_tools/flux_video_edit
- https://docs.bfl.ml/flux_tools/flux_video_upscale.md
- https://docs.bfl.ml/api-reference/models/upscale-a-video-with-flux-3.md
- https://docs.bfl.ai/guides/prompting_unified_basics
- https://docs.bfl.ai/guides/prompting_unified_technical
- https://docs.bfl.ml/guides/prompting_unified_reference.md
- https://docs.bfl.ml/guides/usecases_t2i_json_prompting.md
- https://docs.bfl.ml/guides/usecases_t2i_hex_color_prompting.md
- https://docs.bfl.ml/flux_3/flux3_image_overview.md
- https://docs.bfl.ml/api-reference/utility/generate-an-image-with-flux-3.md
- https://docs.bfl.ml/flux_3/flux3_image_bounding_boxes.md
- https://docs.bfl.ml/flux_3/flux3_image_klein.md
- https://docs.bfl.ai/llms.txt

**Platforms and practitioners (FLUX)**
- https://fal.ai/learn/tools/how-to-use-flux-3
- https://fal.ai/models/blackforestlabs/flux-3/text-to-video/llms.txt
- https://fal.ai/models/blackforestlabs/flux-3-max/keyframes-to-video
- https://fal.ai/models/blackforestlabs/flux-3-max/keyframes-to-video/llms.txt
- https://fal.ai/models/blackforestlabs/flux-3/text-to-image/llms.txt
- https://help.scenario.com/articles/2415759054-flux-3-video-the-essentials
- https://www.eachlabs.ai/blog/flux-3-video-keyframes-pin-frames-to-seconds
- https://vercel.com/changelog/flux-3-image-now-available-on-ai-gateway

**Other video models**
- https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1
- https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide
- https://developers.openai.com/cookbook/examples/sora/sora2_prompting_guide
- https://help.runwayml.com/hc/en-us/articles/39789879462419
- https://lumalabs.ai/learning-hub/ray3-faqs
- https://help.scenario.com/articles/1727809780-luma-ray-3-2-the-essentials
- https://fal.ai/learn/tools/how-to-use-ltx-2-5
- https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt
- https://platform.minimax.io/docs/guides/video-generation
- https://www.eachlabs.ai/blog/how-to-write-better-hailuo-2-3-prompts [not re-checked]
- https://www.instasd.com/post/mastering-wan-2-6-for-cinematic-video-generation [not re-checked]
