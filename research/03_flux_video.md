# Black Forest Labs Video (FLUX 3) and Transferable Video-Prompting Lessons: Research Brief for SEEDANCE_PROMPT_EXPERT (fact-checked)

## Verification notes

Re-checked on 2026-11-02 against primary pages: the BFL blog index and posts, the docs.bfl.ai / docs.bfl.ml model pages, the API references and prompting guides, the fal model pages and `llms.txt` schemas, the OpenAI Sora cookbook, the Google Cloud Veo 3.1 blog, the Vertex prompt guide, the Alibaba Wan guide, the MiniMax platform docs and the Luma Ray3 FAQ. The web-search budget ran out partway through. After that, checks were made only by fetching known URLs. Claims I could not re-open are marked **[unverified]**.

**Corrected:**
1. **Benchmark source.** The per-competitor win rates come from the **23 Jul 2026** FLUX 3 post, not the 4 Aug post. The Grok figure is **69%**, not "up to 69%". The evaluation was preliminary and used 10 s, 720p text-to-video with audio.
2. **Release status conflict, now flagged.** The 4 Aug blog says FLUX 3 Video is "generally available". The docs overview page calls FLUX 3 "a preview model". The docs also name the missing reference feature: "Omni Reference with images and videos will be available soon."
3. **Mode aliases.** The spelled-out aliases (`text-to-video`, `image-continuation`, `video-continuation`, `draft-enhance`) appear only in the API reference's endpoint description. The schema enumerates only the short keys, and the model page lists no aliases. The skill should use the short keys.
4. **Keyframes with `duration: auto`.** The brief said "with `auto`, the clip ends at the last pin". BFL's image-to-video guide says: "Timestamped and 3+ keyframe requests need an explicit `duration`." The `auto` claim is now marked [unverified]. Rule: always set `duration` when keyframes are timestamped or when there are 3 or more.
5. **Ordering rule.** BFL gives two orders. The camera-terms FAQ says "Usually start with the subject and action, then add framing, movement, and style". The text-to-video one-liner template puts the camera first: `[camera] shot of [subject]…`. Both are now stated.
6. **Over-stuffing advice.** "Start short" and "over-stuffing reduces motion coherence" are not on BFL's video overview page. fal cites the over-stuffing point to BFL, so it is now REPORTED.
7. **fal FLUX 3:**
   - Added draft-extend pricing ($0.12/s).
   - The fal text-to-video schema enumerates `720p`, `1080p`, `1440p` and `2160p`. The how-to page lists only 720p and 1080p.
   - fal's aspect-ratio enum has no `9:21`.
   - fal returns `seed` in the output but takes no seed input on core endpoints.
   - First-last-frame defaults to 5 s.
   - Draft Enhance takes `draft_cache_url` and renders at 1080p.
   - The "frame 216 in a 10 s clip" example is [unverified].
8. **FLUX 3 Max.** fal describes it as BFL's foundation model with post-training and inference optimisation by fal Research, "tuned for stronger prompt adherence". Duration defaults to 5 s. A promo price applies until 7 Nov 2026. That `high` reasoning expands the prompt comes only from fal's overview text; the schema does not say it.
9. **FLUX Video Edit:**
   - Full URL added.
   - `safety_tolerance` is 0–4 (default 2).
   - Fields rejected with 422: `mode`, `version`, `seed`, `duration`, `resolution`, `aspect_ratio`, `generate_audio`.
   - Downscale example added: 1920 × 1088 becomes 1248 × 704.
   - Further unsupported items: video as style or motion reference, audio-only input, clip extension.
   - Prices on the page were blank.
   - The prompting rules are verified on the *editing prompting guide*, not on the tool page.
10. **FLUX Video Upscale (major fixes):**
    - Endpoint: `/v1/flux-tools/video-upscale-v1`.
    - `upscale_factor` is a continuous value from 1.5 to 3 (default 2).
    - The mode switch is `creativity` (0 = Precise, 1 = Creative), and the **default is 1, Creative**. The skill must set `creativity: 0` explicitly for architecture.
    - Input limits: ≤20 s, ≤50 MB, source ≤2560 × 1440.
    - Output is capped at about 14.4 MP. Source audio is kept. An optional `prompt` exists.
    - BFL's own guidance recommends Creative for "generated footage, textures, and scenery" and Precise for "faces, products, and brand assets". The architecture preference for Precise remains INFERRED.
    - The artifact quote is reworded to match the source more closely.
11. **FLUX 3 Image:**
    - `resolution` default is `1k`. `1.5k` is a native BFL tier (not fal-only), and `match_input` exists for edits.
    - The aspect-ratio enum has 16 values.
    - Pixel caps are exact: 16,822,272 px, or 4,194,304 px with references.
    - Grounding uses both web and image search.
    - `safety_tolerance` is 0–7.
    - The per-reference size limit (256² to 16 MP) and "ratios up to 8:1" are not documented; both are [unverified].
    - "No guidance parameter" is undocumented rather than confirmed.
    - The FLUX 3 Image date is now REPORTED as Vercel availability on 8 Oct 2026. The 1 Oct date is [unverified].
12. **Camera-body and aperture cues.** These come from BFL's prompting **reference cheat sheet**, which covers FLUX 3 Image, FLUX.2 and Kontext, not from the FLUX 3 basics page. Exact sample: "Shot on Hasselblad X2D, 80mm lens, f/2.8, natural lighting."
13. **FLUX 3 Action.** The docs describe it as a "7B open-weights world action model".
14. **Secondary-source attributions fixed:**
    - Keyframe warping from scale or position gaps is Scenario's point, not eachlabs'.
    - The eachlabs quote is now verbatim: "Three well-chosen ones usually beat eight that fight over the same two seconds."
    - "Draft and full render interpret differently" and "quoted words render as on-screen text" are not in Scenario. The on-screen-text risk is documented by BFL's audio guide.
15. **Sora 2.** `seconds` takes "4", "8", "12", "16" or "20" (default "4"), not any value from 4 to 20. Each extension adds up to 20 s, up to 6 times, for 120 s in total. The cookbook page is marked archived.
16. **Veo 3.1.** Aspect ratio is 16:9 or 9:16 only. The Vertex guide covers "Gemini Omni Flash and Veo" generically. Its negative-prompt advice is to list unwanted things as plain nouns ("wall, frame") rather than "no" or "don't".
17. **Luma.** The quote is corrected to "depth, perspective, and seamless motion". The Ray3 FAQ says HDR/EXR downloads are limited to 540p and 720p (ACES2065-1). The Ray 3.2 specs are now REPORTED from Scenario: 5 or 10 s; 540p, 720p or 1080p; six aspect ratios. "16-bit" is [unverified].
18. **LTX-2.5** (REPORTED from fal): Pro runs 6, 8, 10 s or auto. Fast runs 6–20 s in even steps and reaches 2160p. `camera_motion` has 8 values, of which `dolly_in`, `jib_up`, `static` and `focus_shift` are confirmed.
19. **MiniMax-H3** (VERIFIED):
    - Video and audio references are 2–15 s each, ≤15 s combined.
    - Dimensions 256–5760 px, aspect ratio between 2:5 and 5:2.
    - The bracket camera commands `[pan]`, `[zoom]` and `[static]` appear in the H3 docs.
    - Hailuo 2.3 is not listed on that page.
20. **Wan.** The Wan guide also names 2.5 and 2.2. Wan 2.7 dropped the `shot_type` parameter.

**Still uncertain:**
- `safety_tolerance` range on FLUX 3 Video: the docs page says 0–4, the API reference says 0–7.
- The native prompt length limit for FLUX 3 Video is not stated.
- How native `aspect_ratio: auto` behaves with keyframes.
- Video Edit and Video Upscale prices (rate cells were blank).
- The FLUX.2 and FLUX.2 [klein] dates and licence: I could not re-verify them after the search budget ran out.
- The Runway Gen-4/4.5 claims.
- The Luma negative-prompting help article.
- The InstaSD Wan 2.6 claim.

---

Research date: 2026-11-02. Evidence labels:
- **VERIFIED**: read on a primary source (BFL docs or blog, an official model guide, or an official API page).
- **REPORTED**: from a secondary source, or a search-index snippet of a primary page.
- **INFERRED**: synthesis or recommendation.
- **[unverified]**: could not be confirmed during fact-checking.

---

## 1. What "FLUX 3 video" actually is (as of Nov 2026)

### 1.1 Short answer
"FLUX 3 video" exists. Its official name is **FLUX 3 Video**, and it is Black Forest Labs' first video model. There is no product called "FLUX Kontext video". The closest real BFL products are:
- **FLUX 3 Video**, for generation (`/v1/flux-3-video`).
- **FLUX Video Edit [fast]**, which edits a clip from a text instruction (`/v1/flux-tools/video-edit-v1`).
- **FLUX Video Upscale**, which outputs 2K or 4K (`/v1/flux-tools/video-upscale-v1`).
- **FLUX.1 Kontext**, which is image-only editing from 2025.

**Status note (VERIFIED, conflicting):** the BFL blog of 4 Aug 2026 calls FLUX 3 Video "generally available via the BFL API and select partners". The docs overview page says "FLUX 3 is a **preview** model". Treat the API as production-usable but subject to change. `version` accepts only `latest`; dated, pinnable tags are "to be added later".

### 1.2 Timeline (VERIFIED from the BFL blog index and posts unless marked)

| Date | Release | Notes |
|---|---|---|
| 25–26 Nov 2025 | FLUX.2 ([pro], [flex], [dev]; [max] later) | Image generation and editing with multi-reference input. REPORTED date [unverified this pass]. |
| Jan 2026 | FLUX.2 [klein] (4B, 9B) | Small or fast variants. The 4B is reported as Apache 2.0. REPORTED [unverified this pass]. On-device ASUS ProArt support followed on 4 Jun 2026 (VERIFIED, blog index). |
| 23 Jul 2026 | **FLUX 3** announced ("FLUX 3 - Real World Models: Towards Multimodal Flow Models as the Backbone of Visual Intelligence") | One multimodal model trained jointly on images, video and audio. Staged rollout: Video was in Early Access, with Image, Action/FLUX-mimic and Dev to follow. A FLUX 3 x mimic robotics post went out the same day. |
| 4 Aug 2026 | **FLUX 3 Video, Part 1: Generation** | Generally available through the BFL API and select partners (the docs say "preview"). |
| 20 Aug 2026 | **FLUX Video Upscale: 2K and 4K** | Standalone tool. `upscale_factor` 1.5–3 (see 2.4). |
| 23 Sep 2026 | Introducing FLUX 3 Action | Docs: "7B open-weights world action model". Not relevant to this skill. |
| ~Oct 2026 | **FLUX 3 Image** | Vercel AI Gateway availability on 8 Oct 2026 (REPORTED). An exact BFL launch date was not found; "1 Oct" is [unverified]. The `/v1/flux-3-image` endpoint is VERIFIED. |
| 15 Oct 2026 | **FLUX 3 Image Klein** (5.6B image generator, excluding text encoders) | Open weights under the FLUX Kommunity License. Up to 10 references. |
| Not yet released | FLUX 3 Dev (open-weight multimodal backbone) | Promised, with no date. |

**Not yet shipped (VERIFIED):**
- The 4 Aug post lists "enhanced controllability" and video generation from combined image, video and audio references as future work.
- The docs overview says "Omni Reference with images and videos will be available soon."
- The current FLUX 3 Video schema has no reference-image input.

**Partner variant (VERIFIED, fal page):** **FLUX 3 Max** is "a post-trained variant of FLUX 3 Video, tuned for stronger prompt adherence". BFL built the foundation model, and fal Research added post-training and inference optimisation. It is a fal product, not a BFL API product. It adds:
- `reasoning_level` (`low` or `high`, default `high`). fal's overview says high expands your prompt; the schema only says "How much effort the harness spends reasoning about the given prompt" and that higher is slower.
- An optional integer `seed`, random if omitted and returned with the result.

### 1.3 Architecture and claims
- **VERIFIED (BFL blog, 23 Jul):** a single multimodal model that "jointly learns from images, videos, and audio within a unified architecture". It builds on BFL's Self-Flow approach, described as "our approach for efficiently aligning multimodal generation and understanding". Audio is generated natively; the post cites "audio up to 20 seconds in length in a single generation" with multilingual dialogue.
- **Benchmarks (VERIFIED as BFL-reported in the 23 Jul post).** These are preliminary human-preference win rates, measured on 10 s, 720p text-to-video with audio. FLUX 3 Video was preferred against each rival at these rates:

| Rival | FLUX 3 win rate |
|---|---|
| Luma Ray 3.2 | 93% |
| Runway Gen-4.5 | 77% |
| Grok Imagine Video | 69% |
| Kling v3 Pro | 60% |
| Happy Horse v1 | 59% |
| Happy Horse 1.1 | 57% |
| Seedance 2.0 | 52% |
| Gemini Omni Flash | 52% |

- The **4 Aug** post (VERIFIED) gives no per-rival numbers. It says text-to-video "outperforms existing SOTA models… by a solid margin". For image-to-video it says FLUX 3 "ties Seedance 2.0" and "beats all other existing SOTA models". A chart caption reads "FLUX 3 T2V leads the all-vs-all at 1135".
- **Skill implication (INFERRED):** BFL itself names "Kling v3 Pro" as the comparable Kling model. That supports the user's "Kling 4" being Kling 3.x in reality. The Kling research thread should confirm this.

---

## 2. FLUX 3 Video: modes, parameters and limits

### 2.1 Native BFL API (VERIFIED, docs.bfl.ai API reference and FLUX 3 Video page)
- **Endpoint:** `POST https://api.bfl.ai/v1/flux-3-video`, with an `x-key` header. Regional hosts are `api.eu.bfl.ai` and `api.us.bfl.ai` [unverified this pass].
- **Workflow:** submit the request, poll `polling_url` until `status` is `Ready`, then read `result.sample`, a signed MP4 URL. Its about-one-hour expiry is VERIFIED for Video Edit and assumed for generation. Terminal failure statuses are `Error`, `Request Moderated` and `Content Moderated`.
- **Strict schema:** all four mode schemas set `additionalProperties: false`, so unknown fields are rejected. Unapproved `safety_tolerance` levels return a 422 listing the approved levels.

| `mode` | Required inputs | Duration | What it does |
|---|---|---|---|
| `t2v` | `prompt` | integer 5–20 s or `auto` | Text only. |
| `i2v` | `prompt`, `keyframes` (1–10 images, URL or base64) | integer 5–20 s or `auto` | 1 image is the opening frame. 2 images set the start and end. With 3 or more plain images, `duration` must be set. `[seconds, image]` pairs pin frames to exact times, e.g. `[[0,"…"],[3.5,"…"]]`, and pair arrays are time-ordered. BFL guide: "Timestamped and 3+ keyframe requests need an explicit `duration`." An earlier claim that `auto` ends the clip at the last pin is [unverified]. |
| `v2v` | `prompt`, `start_video` (mp4, URL or base64) | **integer 5–15 s** or `auto` | Continues from the input's final frames. The blog says it takes "up to four seconds of existing video and audio" as context. |
| `draft_enhance` | `draft_cache` (base64 `.bin` bundle, or its URL within the expiry window) | n/a | Re-renders an approved draft at full quality. The original inputs are embedded in the bundle. It takes only `resolution`, `safety_tolerance` and `user`. |

Mode aliases (`text-to-video`, `image-continuation`, `video-continuation`, `draft-enhance`) are mentioned in the endpoint description, but the schema enumerates only the short keys. **Skill rule: use the short keys.**

Shared fields:

| Field | Values | Default |
|---|---|---|
| `prompt` | string; no length limit stated | required |
| `aspect_ratio` | `21:9`, `2:1`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `9:21`, `auto` | `auto` |
| `resolution` | `hd`, `fhd`, `qhd`, `uhd` | `hd` (`fhd` for `draft_enhance`) |
| `duration` | integer seconds, or `auto` | `auto` |
| `generate_audio` | bool | `true` |
| `draft` | bool; returns a fast hd preview plus `draft_cache` | `false` |
| `safety_tolerance` | int. The model page says 0–4; the API reference says 0–7, with the maximum set by route and organisation | 2 |
| `version` | `latest` only | `latest` |
| `user` | string, 1–256 characters, no null bytes, or null | null |

**Fields that do not exist on native BFL (VERIFIED):** no `negative_prompt`, no `seed`, no `prompt_upsampling`, no camera-control parameter and no reference-image field. The one exception is `seed` on fal's FLUX 3 Max.

**Resolution facts (VERIFIED, FLUX 3 Video page).** `hd` is the native generation. `fhd`, `qhd` and `uhd` are the same generation finished by the video upsampler on a larger canvas. All dimensions are multiples of 32, so crop to exact delivery sizes.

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

- Drafts always render at `hd`; a draft request at another resolution is rejected. `draft_enhance` accepts all four classes and defaults to `fhd`.
- Frame rate is 24 fps. This is VERIFIED on fal and in the BFL Video Edit docs; the native generation page does not state fps.
- The 4 Aug blog describes "HD (720p) and Full HD (1080p), the latter via upscaling". A search snippet of the quickstart mentioned "480p or 720p" [unverified]. Treat hd (about 720p) as the native class.

### 2.2 fal.ai endpoints (VERIFIED, fal "How to use FLUX 3" and model `llms.txt`)
- **Core endpoints:** `blackforestlabs/flux-3/` + `text-to-video`, `image-to-video`, `first-last-frame-to-video`, `keyframes-to-video`, `extend-video`. Each has a `/draft` twin, and `blackforestlabs/flux-3/draft-enhance` is also available.
- **Common inputs:** `prompt`, `aspect_ratio`, `resolution`, `duration`, `generate_audio`, `safety_tolerance` (0–4, default 2).
- **`aspect_ratio` enum on fal:** `auto`, `21:9`, `2:1`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`. There is no `9:21`.
- **Mode inputs:**
  - `image_url` (image-to-video).
  - `start_image_url` and `end_image_url` (first-last-frame). Duration is explicit, default 5 s.
  - `keyframes`: up to 10 entries, each `{image_url, frame_index}`. Indices are at 24 fps, must be unique, and can be at most duration × 24. A fal example of frame 216 in a 10 s clip is [unverified].
  - `video_url` for extend (MP4, at most 15 s and 50 MB).
  - Draft Enhance takes `draft_cache_url` and `safety_tolerance` only, with no prompt.
- **Duration rules:** whole seconds from 5 to 20. First-last-frame and keyframes require an explicit duration; text, image and extend accept `auto`.
- **Resolution:**
  - The how-to page lists 720p (default) and 1080p.
  - The text-to-video schema enumerates `720p`, `1080p`, `1440p` and `2160p`, so higher tiers may be exposed on some endpoints. Check each endpoint's schema.
  - Drafts output 720p only; Draft Enhance renders at 1080p.
- **Seed on fal core endpoints:** there is no seed *input*. A `seed` is returned in the output, and Draft Enhance reuses the draft's seed.
- **Pricing per output second, audio included (fal list price):**

| Endpoint | 720p | 1080p |
|---|---|---|
| Text, image, first-last, keyframes | $0.17 | $0.29 |
| Extend | $0.41 | $0.53 |
| Draft (text, image, first-last, keyframes) | $0.06 | n/a |
| Draft (extend) | $0.12 | n/a |
| Draft Enhance | n/a | $0.29 |

- **FLUX 3 Max on fal (VERIFIED, keyframes-to-video page):**
  - Duration 5–20 s, default 5. Resolution 720p or 1080p.
  - The aspect enum matches fal core. `auto` follows the first image, or uses 16:9 for text-only prompts.
  - Keyframes are up to 10, PNG, JPEG or WebP.
  - Pricing: promo $0.0425/s at 720p and $0.0725/s at 1080p from 15 Oct to 7 Nov 2026, then $0.17/s and $0.29/s.

### 2.3 FLUX Video Edit [fast] (VERIFIED, docs.bfl.ai tool page and editing prompting guide)
- **Endpoint:** `POST https://api.bfl.ai/v1/flux-tools/video-edit-v1`.
- **Inputs:**
  - `video`: mp4 URL or base64, at most 15 s and 50 MiB, at least 160 px per side, at least 17 frames after normalising to 24 fps (about 0.7 s). Longer sources are rejected, not trimmed.
  - `prompt`: 1–4,096 characters.
  - `safety_tolerance`: 0–4, default 2.
- **Rejected with 422:** `mode`, `version`, `seed`, `duration`, `resolution`, `aspect_ratio`, `generate_audio`.
- **Output:**
  - Length, aspect ratio and 24 fps timing follow the source.
  - Sources above 720p are downscaled to 720p; the docs' example is 1920 × 1088 returned at 1248 × 704.
  - Framing, camera and timing stay as shot unless the prompt changes them.
  - Audio carries through unless the prompt changes dialogue or sound, and a silent source returns silent.
- **Not supported:** masks, image inputs, video as a style or motion reference, audio-only input and clip extension (use `v2v` to extend). Replacement dialogue should match the original speech length.
- **Pricing:** billed per output second. The rate cells on the page were blank [unverified].
- **Prompting guide (VERIFIED, `prompting_video_editing`):**
  - "An edit prompt describes a change, not a shot." "Everything it doesn't mention stays as filmed, so the shortest prompt that names the change is usually the right one."
  - Add continuity phrasing for what must stay fixed. BFL's blockout example: "Same weave lines, same speeds, same camera overtake."
  - Make **one change per request** and chain the results: "use the first result as the input and describe the next change."
  - Describe a restyle through physical detail ("through fabric, seams, metal, and reflections, rather than naming a style alone").
  - **Blockout to finished scene is a documented use case:** the prompt "names what each box becomes and what stays the same."
- **Arch-viz relevance (INFERRED, high value):** a grey clay or massing camera animation from Rhino, Blender or Unreal (≤15 s) can be materialised into finished arch-viz while its exact camera path and timing are kept. Delivery is 720p, so follow with Video Upscale.

### 2.4 FLUX Video Upscale (VERIFIED, BFL blog of 20 Aug and docs tool page)
- **Endpoint:** `POST https://api.bfl.ai/v1/flux-tools/video-upscale-v1`. Poll `polling_url` until `Ready`.
- **Inputs:**
  - `input_video`: mp4 URL or base64.
  - `upscale_factor`: 1.5–3, default 2.
  - `creativity`: 0 or 1, **default 1**.
  - Optional: `prompt`, `safety_tolerance` (0–4), `webhook_url`, `webhook_secret`.
- **Limits:** source ≤20 s, ≤50 MB and ≤2560 × 1440. Out-of-limit sources are rejected and not charged. Output frames are capped at about 14.4 MP, so large sources get less than the requested factor. Source audio is kept.
- The blog says it takes video "from 480p up" to native 4K and fixes "gridded artifacts on textures such as water and grass" and smudged faces (wording approximate).
- **Modes:**

| Mode | Steps | Blog price | BFL guidance |
|---|---|---|---|
| **Precise** (`creativity: 0`) | 4 | $0.07 per MP per second | Preserves the source; recommended for faces, products and brand assets. |
| **Creative** (`creativity: 1`, the default) | 8 | $0.10 per MP per second | Adds detail; recommended for generated footage, textures and scenery, but identity can drift. |

  Docs-page rate cells were blank; the docs' worked example is a 10 s 1080p clip at about 19.8 MP-seconds.
- **INFERRED rule for architecture:** set `creativity: 0` explicitly whenever designed geometry must survive (mullion spacing, brick bond, signage, façade modules). Creative is acceptable for pure landscape or sky-dominated shots.

### 2.5 Known weaknesses (REPORTED; consistent with the BFL docs)
- **Scenario:** large differences in scale or position between keyframes distort the motion between them. Derive all keyframes from one base image.
- **Scenario:** there is no seed input on the standard models, so takes are not reproducible. FLUX 3 Max has an optional seed. On native BFL, use `draft` followed by `draft_enhance` to lock an approved take.
- **Scenario:** extend works best with a short source clip (under about 15 s; the hard limit is 15 s).
- **Scenario:** wording that suggests explicit violence can be rejected by the content filter.
- **A full render may interpret the prompt differently from its draft.** [unverified] Scenario does not say this. BFL says `draft_enhance` "reproduces that generation at full quality".
- **Spoken or quoted lines can render as on-screen text** (VERIFIED, BFL audio guide troubleshooting). The fix is a voiceover cue or narration framing.

---

## 3. BFL's official video prompting guidance (VERIFIED, docs.bfl.ai guides)

### 3.1 Core principles
- "Think of your prompt as directing a scene, not describing a collection of objects."
- Use concrete nouns and verbs the camera can see: "vague adjectives leave the result to chance."
- Start short and lengthen only where detail adds control. fal cites BFL as saying over-stuffed prompts reduce motion coherence (REPORTED; not found on BFL's overview page).
- **Camera terms (VERIFIED, camera-terms cheatsheet):** "Start with one framing term, one movement term, and one clear subject action." "Too many camera instructions in a single sentence usually make the shot less readable."
  - BFL calls `low tracking shot` clear; `low aerial handheld orbit push-in` "usually is not".
- **Word order (VERIFIED, two documented orders):**
  - The camera-terms FAQ says "Usually start with the subject and action, then add framing, movement, and style around it."
  - The text-to-video one-liner template puts camera first: `[camera] shot of [subject] [action] in [environment]`.
  - Skill rule (INFERRED): either order is acceptable. Keep one framing term and one movement term, never stacked.
- **Cheatsheet categories:** shot sizes and framing, camera angles, composition, camera movements, focus, lenses and optics, shutter and time, lighting styles, shot transitions, POV and specialty rigs, aspect and format, VFX and transformation, art direction, animation and media.
- **Video checklist (VERIFIED, overview):**
  1. Subject and action.
  2. Camera direction ("static, push-in, handheld follow, overhead drift, or rapid pan").
  3. Scene and atmosphere.
  4. Motion qualities ("slow, abrupt, weightless, chaotic, precise, cinematic, or documentary").
  5. Continuity constraints ("What must remain stable across the clip", especially for edits and extensions).
- **fal's guide (VERIFIED):**
  - Direct the scene rather than inventory its objects.
  - "Locked-off is the right call on product work."
  - Weight is a camera decision: a "steady frame reads as heavy". That is useful for monumental architecture.

### 3.2 Accepted prompt formats (all valid, VERIFIED on the text-to-video guide)
1. **Short phrase**, e.g. "A red fox leaping through fresh snow, telephoto." The model chooses framing and motion.
2. **Natural-language one-liner:** `[camera] shot of [subject] [action] in [environment]. [supporting visual and motion details]`.
3. **Structured or labelled fields:** camera shot / subject and action / depth of field / lighting and palette / motion / style. This lets you adjust one lever at a time.
4. **Timestep prompting:** each beat is a time range plus an action, e.g. `0.0–1.5s — locked wide of a still harbor at dawn`. Keep "two or three for a 5-second clip", and "Mark a hard cut where the angle changes."
5. **Six-element schema** (one format among several, most useful for multi-shot work):

| Element | Content |
|---|---|
| Core summary | One line for the whole sequence. |
| Scene | Per shot: setting, light quality, depth of field. |
| Subject description | Fixed text **kept identical** across shots for identity. For architecture this holds the building and material "identity block" (INFERRED use). |
| Dynamic narrative | Per shot, timed: camera move and action. |
| Audio | Soundscape. |
| Style & colour | Global look. |

- **Multi-shot syntax (VERIFIED example):** `SHOT ONE: wide aerial of a desert highway at dawn, a single red car speeding through. HARD CUT.` Stating a shared sound bed once is INFERRED practice.
- The 4 Aug blog lists "multiple shots within a single video" as a supported capability.

### 3.3 Image-to-video, first+last and keyframes (VERIFIED, BFL image-to-video guide)
- **Start frame:** "your image sets the opening frame and the prompt drives the motion." Describe the movement rather than re-describing the image. The docs observe that the source frame is preserved exactly at t = 0, which they give as the reason start-frame is the most literal mode.
- **Start + end frame:**
  - Keep the two frames related so "the interpolation has a plausible path between them". The wider the gap, the more freedom and unpredictability.
  - Describe the transition. BFL's city example: "daylight fades through dusk to dark", with lights "switching on across the towers".
  - Best for reveals that must land on a set composition, before-and-after transformations and loops (INFERRED summary).
- **Keyframes:**
  - "Order matters: the frames are read as a timeline from first to last."
  - Space pins so "each transition is achievable", and keep the look consistent so the clip reads as one take.
  - Describe the progression in order. BFL's example: "from grey choppy swells to a towering cresting wave".
  - "Timestamped and 3+ keyframe requests need an explicit `duration`."
- **Practitioner reinforcement (REPORTED, eachlabs, 20 Oct 2026):**
  - Generate one base keyframe and edit it into the others. Render every keyframe at the final aspect ratio.
  - "Three well-chosen ones usually beat eight that fight over the same two seconds."
  - Pins placed too close together make motion snap.
  - Don't re-describe keyframes ("The model can already see them"); spend the prompt on motion, camera, pacing, sound and what must stay stable.
- **Restating the subject:** sources disagree. Scenario advises restating the subject's design in image-to-video and extend prompts to hold identity; eachlabs says not to re-describe keyframes. **INFERRED resolution for the skill:** spend most of the prompt on motion. Add one compact *stability clause* that names the materials and geometry that must persist ("the board-marked concrete and bronze fins remain crisp and unchanged throughout").

### 3.4 Continuation (`v2v`)
- VERIFIED (overview): "The original sets the motion, subjects, and look"; the prompt guides how the shot keeps unfolding.
- Write the prompt from the clip's final beat and restate the light and lens (REPORTED, fal). The continuation runs without a cut.
- Duration is 5–15 s or `auto`.

### 3.5 Audio (VERIFIED, BFL audio guide)
- **Layers:** speech (dialogue or voiceover), ambience, effects and music, each on its own line. "You do not need all four." For a busy mix: "Keep the one or two layers the scene needs and remove the rest."
- "Specific sources usually work better than broad mood words." BFL's example is "Distant traffic and rain ticking against a metal awning" rather than "moody ambience".
- "quiet room tone" may collapse into static or dead air. Name a source instead, e.g. "rain against the window" or "a soft piano bed".
- "An off-screen voice needs a clear `voiceover` or `narration` cue." A visible speaker gives the model "a face to lip-sync".
- BFL's own examples end with "No music, no on-screen text, no subtitles". Under the skill's positive-only rule, use these instead:
  - (a) set `generate_audio: false` when the soundtrack will be added in edit, or
  - (b) list the exact sounds wanted, e.g. "Ambience: wind moving across the gravel roof, distant swifts, a single door closing far inside", and frame any spoken line as "voiceover narration".
- **Architecture default (INFERRED):** competition films are usually scored in post, so default to `generate_audio: false`. When audio is on, use material-driven foley: footsteps on terrazzo, rain on a zinc roof, water across a stone weir.

### 3.6 Negative prompts: BFL agrees with the skill's rule (VERIFIED)
The FLUX 3 Image technical guide says: "FLUX 3 Image has no negative prompt field". It has no `negative_prompt` or `prompt_upsampling`. "The replacement strategy":
- Find the unwanted element, decide what would occupy that space, and describe that positively. INFERRED example: write "an empty promenade" rather than "no crowds".
- Swaps: "empty / deserted / solitary" for "no people", and "monochrome / black and white / grayscale" for "no colors".
- If the element persists, make the replacement more specific, put it early in the sentence and give it context [the escalation detail is unverified this pass].

FLUX 3 Video likewise has no negative field (VERIFIED, schema). The skill's rule is the vendor's own recommended practice.

---

## 4. FLUX image models as first-frame and keyframe generators

### 4.1 Which FLUX image model to use (VERIFIED unless marked)

| Model | Refs | Resolution | Control features | Notes for keyframes |
|---|---|---|---|---|
| **FLUX 3 Image** (`POST /v1/flux-3-image`) | 1–10 via `images` (URL or base64). Per-image size limits are not documented; "256² to 16 MP" is [unverified]. | `resolution`: `768sq`, `1k` (default), `1.5k`, `2k`, `4k`, `match_input` (edits). Or `width`/`height` together, 256–6256 px each, at most 16,822,272 px, or 4,194,304 px with references. `aspect_ratio`: `21:9`, `2:1`, `16:9`, `3:2`, `7:5`, `4:3`, `5:4`, `1:1`, `4:5`, `3:4`, `5:7`, `2:3`, `9:16`, `1:2`, `9:21`, `auto`. | Bounding boxes inside the prompt; edits that keep the rest of the image; `grounding` (web and image search, default `true`); `safety_tolerance` 0–7. | No seed or negative field documented. Guidance is not documented. "Changing the resolution makes a new generation, so the composition can differ from the draft", so draft small and re-render. "Ratios up to 8:1" is [unverified]. |
| **FLUX 3 Image Klein** (5.6B) | up to 10 | "native 4K" | Bounding boxes; prompt upsampling and pixel restoration in the BFL API | Open weights under the FLUX Kommunity License: free commercial use under $5M annual revenue. LoRA-trainable from day one (Diffusers, AI Toolkit), so a practice's house material language can be fine-tuned. API (distilled) from $0.009 per 1K image. |
| **FLUX.2 [pro]/[max]/[flex]** | up to 8 through the API, 10 in the Playground. [pro] caps input plus output at 9 MP. | up to about 4 MP [unverified this pass] | **JSON structured prompts** and **hex colours** (documented for FLUX.2) | Still the documented route for JSON and hex control. |
| **FLUX.2 [klein]** 4B/9B | up to 4 | about 4 MP [unverified] | Prose; "Style: … Mood: …" ending [unverified this pass] | Fast iteration. |
| FLUX.2 [dev] | 6 recommended, set by inference code | — | — | Open weights. |

**JSON and hex on FLUX 3:**
- BFL's JSON-prompting and hex-colour guides cover **FLUX.2** (VERIFIED in the earlier pass).
- The FLUX 3 Image docs use JSON only for bounding-box arrays and do not mention hex.
- **INFERRED:** both will probably still be read as text by FLUX 3, but this is undocumented. The skill should present hex and JSON as **FLUX.2-verified, FLUX 3-untested**, and check rendered colour against the target.

### 4.2 Prompt structure for architectural keyframes (VERIFIED order, INFERRED arch adaptation)
BFL's FLUX 3 Image basics (VERIFIED):
- Template: `[Subject], [location], [style], [camera settings], [lighting], [colors], [effect], [additional elements]`. Skip slots that do not apply.
- Use clear sentences for spatial relationships and short phrases for style, colour and lighting.
- Avoid "beautiful", "iconic" and "masterpiece".
- "Adjust one important detail at a time."
- A launch-caption ordering (medium and style first, then subjects and their positions) is [unverified this pass].

**Arch keyframe template (INFERRED):**
```
[Medium + camera body + lens + aperture], [shot size/angle] of [building: typology, massing, storeys] [in setting].
[Primary material with finish, module and joint detail]; [secondary material]; [tertiary/detail element].
[Position cues: "occupying the left two-thirds of the frame", "horizon on the lower third"].
[Light: source, direction, quality, time of day, what it does to the materials].
[Atmosphere/weather]. [Palette anchors, hex tied to named surfaces where using FLUX.2]. [Context/landscape/people scale].
```

Lens and aperture cues (VERIFIED, BFL prompting reference cheat sheet, which covers FLUX 3 Image, FLUX.2 and Kontext):
- Film stock or body cues, e.g. "shot on Kodak Portra 400". BFL's sample setup: "Shot on Hasselblad X2D, 80mm lens, f/2.8, natural lighting."
- "f/1.4 – f/2.8" gives background blur; **"f/8 – f/16" keeps the scene sharp**. That is the architectural default.
- 85 mm is "portrait-ideal, slight background compression"; 135 mm and longer gives strong compression.

Arch extension (INFERRED): "24 mm tilt-shift lens, perspective-corrected, perfectly plumb verticals, two-point perspective".

**Example FLUX 3 Image keyframe prompt (positive only):**
> Architectural photograph shot on a Fujifilm GFX 100 II with a 32 mm tilt-shift lens at f/11, eye-level two-point perspective with perfectly plumb verticals. A three-storey civic library on a sloping meadow, its long façade clad in vertical larch boards weathered silver-grey, set between deep board-marked concrete fins at 1.2 m centres. A continuous ribbon window of slim bronze-anodised frames runs beneath a thin, sharp roof edge. The building fills the left two-thirds of the frame; a gravel path leads in from the lower right. Low late-afternoon sun rakes across the façade from the left, pulling crisp shadow lines from every board joint and fin, warm light glowing from the reading room inside. Clear, cool air, a few high cirrus clouds, quiet Nordic summer evening. Natural, true-to-material colour, fine grain.

**Bounding-box variant (VERIFIED syntax):**
- Tag elements in the description with lowercase ids, e.g. `<bldg_1>`, then append a JSON array of rows to the end of `prompt`. There is no separate box parameter.
- Generation rows have `id`, `bbox` and `desc`. Boxes use `[top, left, bottom, right]`, integers 0–1000 measured from the top-left.
- Boxes guide placement and scale; they are not hard masks, and an element can extend slightly past its box.
- The grid stretches with the frame, so send the aspect ratio the boxes were designed for.

> …the library <bldg_1> beside a lone birch <tree_1>. [{"id":"bldg_1","bbox":[300,0,820,660],"desc":"three-storey library, silver larch boards between concrete fins"},{"id":"tree_1","bbox":[180,760,900,920],"desc":"a single mature silver birch in full leaf"}]

### 4.3 Multi-reference editing for arch keyframes
- **VERIFIED convention difference:**
  - The basics page calls the first entry in `images` "image 1". Example: "Turn Image 1 in the Style of Image 2."
  - The bounding-box page uses `ref_image_0`, `ref_image_1` (zero-based), referenced in the instruction as `<ref_image_0>`. Edit rows carry `id`, `desc`, `from`, `src_bbox` and `tgt_bbox`:
    - **Keep:** `from` set, `src_bbox` = `tgt_bbox`.
    - **Move:** a new `tgt_bbox`.
    - **New:** `from` and `src_bbox` are null.
    - **Remove:** `tgt_bbox` is null.
  - **Skill rule:** use one-based "image 1 / image 2" in plain prose. Use zero-based `ref_image_N` only inside bounding-box edit rows.
- **Recommended reference stack (INFERRED):**
  - image 1: clay or massing render, or a white-model screenshot. It is the geometry authority.
  - image 2: material sample photo or board.
  - image 3: lighting or mood reference.
  - image 4: site photo.
  - State each image's role explicitly. Example: "Render the building from image 1 with its exact massing, openings and roofline, clad in the hand-made brick and lime mortar from image 2, under the overcast coastal light of image 3, on the site from image 4."
  - With `aspect_ratio: auto`, the output keeps the first reference's framing, so put the geometry authority first (VERIFIED behaviour, INFERRED use).
- **Edits keep pixels:** "FLUX 3 Image keeps the rest of the image the same", and pixels outside edited boxes "usually stay identical", more reliably when unchanged elements are anchored with Keep rows (VERIFIED). That makes it ideal for building **last frames and intermediate keyframes from one base image**:
  - Time-of-day change: "Change the light to deep blue hour with warm 2700 K light glowing from every window; the building, camera position and materials stay identical."
  - Construction-sequence states: "The same view with the timber frame complete and the façade boards installed on the lower two floors only."
  - Season change. This works through general editing; there is no dedicated season feature.
- **Grounding (VERIFIED default, INFERRED caution):** `grounding` is on by default and may use web and image search. For an unbuilt competition design with a real-sounding name, set `grounding: false` so the model works only from the prompt and references. This is also faster.

### 4.4 JSON prompting (FLUX.2-verified schema) for arch keyframes
BFL base keys (VERIFIED earlier pass, FLUX.2 guide): `scene`, `subjects[]` (`description`, `position`, `action`, plus `pose` and `color_palette` in examples), `style`, `color_palette` (hex array), `lighting`, `mood`, `background`, `composition`, and `camera` (`angle`, `distance`, `focus`, `lens-mm`, `f-number`, `ISO`). Send it as a string in `prompt`, or flatten it to prose.
```json
{
  "scene": "Coastal sauna pavilion on black basalt rocks at the edge of a fjord, Arctic summer evening",
  "subjects": [
    {"description": "Low pavilion clad in charred shou-sugi-ban timber with a crisp folded zinc roof", "position": "Centre-left, sitting on the rock shelf, roof edge on the upper third", "color_palette": ["#1C1B1A charred timber", "#8E9396 pre-weathered zinc"]},
    {"description": "Full-height frameless glazing on the sea side, warm interior glow, cedar benches visible inside", "position": "Right half of the pavilion façade"}
  ],
  "style": "Ultra-realistic architectural photography, editorial, true-to-material",
  "color_palette": ["#1C1B1A", "#8E9396", "#C9A77A", "#2E4A5A", "#E9E4DA"],
  "lighting": "Low midnight sun from the right raking across the charred timber grain, long soft shadows, warm interior light balancing a cool sky",
  "mood": "Calm, elemental, solitary",
  "background": "Still fjord water mirroring granite peaks under thin pastel cloud",
  "composition": "Two-point perspective, horizon on lower third, generous sky",
  "camera": {"angle": "eye level", "distance": "wide shot", "focus": "Deep focus, timber texture sharp from foreground rock to peaks", "lens-mm": 35, "f-number": "f/11", "ISO": 100}
}
```
Hex rule (VERIFIED earlier pass, FLUX.2 guide):
- Codes work best when **tied to specific named objects or surfaces**, written as "the zinc roof in color #8E9396". Loose usage is unreliable.
- Gradients use the form "starting with color #… and finishing with color #…".

### 4.5 Handoff checklist: FLUX keyframe to Seedance, Kling or FLUX 3 Video (INFERRED unless marked)
1. **Match the aspect ratio before generating.** The box grid stretches with the frame (VERIFIED). Use 16:9 or 21:9 for films. FLUX 3 Video supports `21:9` and `2:1` natively; fal lacks `9:21`.
2. **Resolution:** render keyframes at least 2K on the long edge, or the target's maximum input. FLUX 3 Video generates at hd (1280 × 704 at 16:9), so finer detail comes from the upsampler. Generate the keyframe at final quality anyway.
3. **Leave room for the camera move.**
   - Push-in: the start frame is the wide.
   - Pull-back or reveal: the start frame is the detail, and the end frame shows the context.
   - Orbit or truck: keep the far side legible, or supply it as an end frame.
   - Keep orbits small; Wan's guide says "Keep the arc under 45 degrees — wider orbits risk spatial distortion" (VERIFIED).
4. **One lens family per sequence.** Derive all keyframes from one base image through edits, keeping focal length, horizon height and lighting logic (REPORTED, eachlabs and Scenario; consistent with BFL).
5. **Avoid very fine repeating patterns at frame scale** (perforated mesh, dense louvres). They tend to shimmer in motion, and BFL's upscaler explicitly targets gridded texture artifacts. Describe a legible module instead: "large-format panels with clearly read 10 mm shadow joints".
6. **Bake the lighting state into the frame.** BFL observes that frame 0 is preserved exactly (VERIFIED). The motion prompt should then describe how the light *changes*, not what it is.
7. For Seedance or Kling reference workflows (not keyframe workflows), export separate clean material and detail references alongside the hero frame. Detail references are close-ups of the brick bond, the mullion profile and the parapet. Those models' reference syntax is covered by their own research threads.

---

## 5. Choosing FLUX 3 Video for architectural work (INFERRED decision guide)

| Need | Best FLUX path | Note |
|---|---|---|
| Hero shot from an approved render | `i2v`, 1 keyframe, locked or slow camera | The most literal mode. |
| Day-to-night or construction transformation | `i2v` with 2 keyframes (start and end made by FLUX 3 Image edit from one base) | Prompt describes the transition. |
| Choreographed path through a building | `i2v` with timestamped keyframes `[[0,A],[4,B],[8,C]]` and an **explicit `duration`** | Three pins work better than many. |
| Materialise a clay or massing camera animation | **FLUX Video Edit** (≤15 s, output ≤720p) → **Video Upscale** with `creativity: 0` | The camera path is kept. |
| Extend an approved shot | `v2v` (5–15 s) | Prompt from the final beat; restate light and lens. |
| Cheap exploration | `draft: true` (hd only), then `draft_enhance` (`fhd` default, or `hd`, `qhd`, `uhd`) | Reproduces the approved take at full quality. |
| Reproducible takes with a seed | fal **FLUX 3 Max** (`seed`) | Partner variant, not native BFL. |
| Multi-reference identity (material board plus site plus building) in one generation | Not available on FLUX 3 Video ("Omni Reference… available soon"). Use Seedance or Kling reference modes, or bake the references into a FLUX 3 Image keyframe first. | Roadmap item. |
| 4K delivery | `resolution: "uhd"` (3840 × 2176 at 16:9; crop to 2160), or Video Upscale (`upscale_factor` up to 3, source ≤2560 × 1440, output ≤ about 14.4 MP) | |

### 5.1 Example FLUX 3 Video prompts (architecture, positive only)

**Text-to-video, one-liner format, `aspect_ratio: "21:9"`, `duration: 8`, `generate_audio: false`:**
> Slow, steady dolly forward along a cloister of a new monastery library at dawn: a rhythm of tall board-marked concrete piers casting long blue shadows across a honed limestone floor, warm low sun entering between each pier and climbing the inner wall as the camera advances. One continuous take, gimbal-smooth, eye level, 28 mm rectilinear lens, deep focus with every pier sharp and plumb. Rigid, perfectly stable architecture with constant proportions throughout. Quiet, monumental, true-to-material colour, fine film grain.

**Image-to-video, start frame (FLUX 3 Image keyframe from section 4.2), `duration: 10`:**
> The camera trucks slowly to the right on a level track, parallax opening between the concrete fins as the larch façade glides past; the low sun stays fixed in the sky and a light breeze stirs the meadow grass. Every board joint, fin edge and bronze window frame stays crisp, straight and unchanged as the camera moves. Heavy, steady, tripod-smooth motion; one continuous shot.

**First + last frame (end frame made by a FLUX 3 Image edit: same view, blue hour), `duration: 10`:**
> One locked-off frame on a tripod, the building and camera perfectly still while time passes: the warm afternoon sun sinks and the shadows of the fins stretch and soften, the sky deepens through amber into cobalt blue hour, and the reading-room lights switch on floor by floor until the ribbon window glows a steady warm gold. The façade geometry and materials remain identical from first frame to last.

**Timestamped keyframes, `i2v`, `keyframes: [[0,A],[5,B],[10,C]]`, `duration: 10`:**
> 0–5s — the camera glides through the entrance threshold from the gravel forecourt into the double-height foyer, the oak-slatted ceiling coming overhead. 5–10s — the camera continues forward and rises gently as the foyer opens to the full-height atrium, daylight pouring down from the north rooflights onto the terrazzo stair. Continuous single take, constant 24 mm lens, steady pace, consistent warm-neutral daylight throughout.

(INFERRED caution: a pin at exactly 10 s in a 10 s clip sits on the final frame. If the API rejects it, set the last pin slightly earlier, e.g. 9.5 s.)

**Multi-shot, BFL schema, `duration: 15`:**
> Core summary: a dawn-to-morning portrait of a timber concert hall on a lake shore.
> Subject description: a low concert hall clad in vertical charred-larch boards beneath a folded copper roof weathered to soft green, set on a pale granite plinth.
> Shot 1 [0–5s]: wide aerial establishing shot, drone moving slowly toward the hall over still, mist-covered water; the subject description above; first sun touching the copper ridge. HARD CUT.
> Shot 2 [5–10s]: low tracking shot along the granite plinth at walking height, the charred-larch grain sharp in raking light; the same subject description. HARD CUT.
> Shot 3 [10–15s]: static detail close-up of the copper roof edge meeting the timber fascia, dew beading on the patina, slow rack focus from the drip edge to the lake beyond.
> Style & colour: photoreal, naturalistic grade, palette of soft copper green, charcoal timber, granite grey and pale morning gold, fine grain.

**Video Edit, clay-to-materials (one change per pass, chained):**
> Pass 1: The grey massing blocks become a three-storey courtyard housing block clad in pale hand-made brick with recessed lime mortar joints, deep window reveals with oak frames, and a planted courtyard of birch and grasses; soft overcast daylight. Same camera path, same speed, same framing.
> Pass 2 (input = Pass 1 result): Warm low evening sun from the left now rakes across the brick, long soft shadows across the courtyard paving. Same camera path, same geometry, same materials.

---

## 6. Transferable lessons from other leading video models' official guides

### 6.1 Current versions (Nov 2026; verification labels noted)

| Vendor | Latest named in sources | Guide status |
|---|---|---|
| Google | **Veo 3.1** (4, 6 or 8 s; 720p or 1080p; 16:9 or 9:16; SynthID). The blog calls it both "generally available" and "in preview" in different places. **Gemini Omni Flash** is covered alongside Veo in the Vertex prompt guide. | VERIFIED: Google Cloud blog and Vertex guide. Omni launch details (I/O, May 2026) REPORTED. |
| OpenAI | **Sora 2 / Sora 2 Pro**. API `seconds` takes "4", "8", "12", "16" or "20" (default "4"). Sizes: sora-2 is 1280×720 or 720×1280; Pro adds 1792×1024, 1024×1792, 1920×1080 and 1080×1920. Up to 2 characters. Each extension adds up to 20 s, up to 6 extensions, 120 s total. | VERIFIED: OpenAI cookbook (marked archived; check the current API docs). |
| Runway | **Gen-4.5** generation; **Aleph** (video-to-video editing); Gen-4 References (up to 3 images) | REPORTED; official help pages returned 403 [unverified this pass]. |
| Luma | **Ray 3.2**, with Edit (up to 64 keyframes, `editStrength` presets) and Reframe. 5 or 10 s; 540p, 720p or 1080p; six aspect ratios from 9:16 to 21:9. The Ray3 FAQ names Ray3 as latest and says HDR/EXR downloads are 540p and 720p only (ACES2065-1). | Ray 3.2 REPORTED (Scenario); "16-bit" [unverified]. Ray3 FAQ VERIFIED. |
| Lightricks | **LTX-2.5** (open weights; native audio; start and optional end image; Pro: 6, 8, 10 s or auto, up to 1080p; Fast: 6–20 s in even steps, up to 2160p; `camera_motion` enum of 8 values including `dolly_in`, `jib_up`, `static`, `focus_shift`) | REPORTED (fal guide); official LTX guide returned 403. |
| Alibaba | **Wan 3.0, 2.7, 2.6** (also 2.5 Preview and 2.2) in the official Model Studio guide | VERIFIED: Alibaba Cloud guide. |
| MiniMax | **MiniMax-H3**: 9 images, 3 videos and 3 audio refs, 12 files total. Video and audio refs are 2–15 s each, ≤15 s combined. Output 4–15 s (integers), 768P or 2K. Prompts up to 7,000 characters. Inputs 256–5760 px, aspect 2:5–5:2. Bracket camera commands such as `[pan]`, `[zoom]`, `[static]`. **Hailuo 2.3** has a longer bracket command list. | H3 VERIFIED (MiniMax platform docs); Hailuo 2.3 REPORTED and not listed on the H3 page. |

### 6.2 Recommendations that recur across the guides
1. **Positive description only.** This is the most consistent cross-vendor finding.
   - **Runway (REPORTED, official article snippet):** Gen-4 is "designed to interpret prompts that describe what should happen… not what should be avoided"; negative phrasing "may produce unpredictable or even opposite results" [unverified this pass].
   - **Luma (REPORTED, help article):** recommends a positive-only approach [unverified this pass].
   - **Google Veo 3.1 blog (VERIFIED):** "Describe what you want instead of what you don't". The blog's example is "a desolate landscape with no buildings or roads" rather than "no man-made structures". That example still contains "no", so the skill goes further: "a desolate, untouched landscape of bare dunes to the horizon".
   - **Vertex guide (VERIFIED):** "using instructive language or words such as 'no' or 'don't'" is not recommended. In negative prompting, list the unwanted elements as plain nouns (e.g. "wall, frame").
   - **BFL (VERIFIED):** see section 3.6.
   - **Exceptions:** BFL's audio guide and fal's FLUX 3 guide end prompts with "No music, no on-screen text, no subtitles". Wan and LTX examples use similar audio exclusions (REPORTED). The skill overrides these with audio toggles, explicit sound lists and voiceover framing.
2. **Formula order varies by vendor.** Camera-first is common, but BFL also documents subject-first.
   - Veo 3.1 (VERIFIED): `[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]`.
   - Wan (VERIFIED): `Prompt = Entity (description) + Scene (description) + Motion (description) + Aesthetic control + Stylization`.
   - BFL (VERIFIED): one-liner `[camera] shot of [subject] [action] in [environment]`. The camera-terms FAQ says to start with subject and action.
   - Sora 2 (VERIFIED): prose scene description, then a Cinematography block (camera shot, mood), then an Actions list, then optional Dialogue.
3. **Image-to-video prompts describe motion.**
   - Wan (VERIFIED): `Prompt = Motion + Camera movement`; the image supplies entity, scene and style. Include a fixed-camera instruction to hold the camera still.
   - BFL (VERIFIED): the image sets the opening frame and the prompt drives motion.
   - Sora (VERIFIED): `input_reference` (JPEG, PNG or WebP) must match the target `size`.
   - Luma (REPORTED): "lead with motion".
4. **One camera move and one action per shot.**
   - Sora (VERIFIED): "one clear camera move and one clear subject action". It suggests that two 4 s clips joined in edit can beat one 8 s clip, because models follow shorter clips more reliably.
   - BFL (VERIFIED): one framing term plus one movement term plus one action.
   - MiniMax (REPORTED): at most 3 combined commands [unverified].
5. **Timestamped beats for sequences.**
   - Veo `[00:00-00:02]`, BFL `0.0–1.5s —`, Wan `Shot 1 [0–3 s]` (VERIFIED).
   - Wan 2.7 uses "Generate single shot." for a single take and no longer supports `shot_type` (VERIFIED).
   - Runway Gen-4.5 "sequential prompting" (REPORTED).
6. **Concrete, observable detail over adjectives.**
   - BFL (VERIFIED). Sora favours observable physical events. LTX says to write "emotion as something a lens can actually register" (REPORTED, fal).
   - **Architecture translation (INFERRED):** name the material, its finish, module, joint and edge condition, and what the light does to it.
7. **Consistency text repeated verbatim.**
   - BFL keeps the subject description identical across shots (VERIFIED). LTX: repeat the same descriptive words for a returning subject at each cut, since a pronoun doesn't carry identity across an edit (REPORTED, fal).
   - **Skill rule (INFERRED):** keep one canonical *Building Identity Block* and paste it unchanged into every shot.
8. **Keyframes come from one image and are kept related.**
   - BFL; eachlabs; Veo's first+last workflow, which generates both frames with Gemini 2.5 Flash Image and then prompts "a smooth 180-degree arc shot" between them (VERIFIED).
9. **Draft, then final.**
   - BFL `draft` → `draft_enhance` (VERIFIED).
   - Luma Draft Mode "runs up to [~5x] faster" (VERIFIED, Ray3 FAQ). The HiFi upgrade path is plan-gated on the website.
10. **Iterate one variable at a time.**
    - BFL ("Adjust one important detail at a time"), Sora ("Editing is for nudging, not gambling"), BFL Video Edit (one change per request) (all VERIFIED).
11. **Spatial-stability tips that matter for architecture.**
    - Wan (VERIFIED): keep the arc under 45°.
    - Wan 2.6 (REPORTED, InstaSD): without explicit camera direction the model "often invents motion that feels like scene warping" [unverified this pass]. Always state the camera, even when it is "fixed camera" or "locked-off tripod".
    - Luma Ray3 (VERIFIED FAQ): "strong spatial reasoning", maintaining "depth, perspective, and seamless motion". It recommends "clear 2-4 sentence prompts".
12. **Sound has a visible source.** BFL (VERIFIED) and LTX (REPORTED) agree.
13. **Container parameters are not prose.**
    - Sora (VERIFIED): API parameters are "the video's container", so writing "make it longer" in the prompt won't change duration, resolution or characters.
    - LTX's `camera_motion` enum can conflict with prose camera direction, so pick one (REPORTED, INFERRED).

### 6.3 Reference-workflow conventions across vendors
- **Ordinal names in prose:**
  - Wan 3.0/2.7: "Image 1", "Video 1", numbered separately (VERIFIED).
  - FLUX 3 Image: "image 1" in prose; `ref_image_0` in box rows (VERIFIED).
  - MiniMax-H3: "reference video 1", "reference images 1 and 2" in examples (VERIFIED).
  - Veo Ingredients: reference images for characters and settings across shots (VERIFIED). The exact example sentence is [unverified this pass].
  - **Skill rule (INFERRED):** name each reference *and state its role* in one clause ("image 2 provides the brick and mortar; image 3 provides the light").
- **Reference limits (for comparison):**

| Model | Reference limits |
|---|---|
| MiniMax-H3 (VERIFIED) | 9 images, 3 videos, 3 audio; 12 files total |
| Runway Gen-4 References (REPORTED) | 3 images |
| FLUX 3 Image (VERIFIED) | 10 images |
| FLUX 3 Image Klein (VERIFIED) | 10 images |
| FLUX.2 [pro]/[max]/[flex] (VERIFIED) | 8 via API, 10 in the Playground |
| FLUX 3 Video (VERIFIED) | 0 references; keyframes (1–10) only. Omni Reference is "available soon". |

### 6.4 Camera vocabulary that appears across guides (safe, widely recognised terms)

| Category | Terms (source) | Architectural usage example (positive) |
|---|---|---|
| Shot size | establishing shot, extreme full shot, wide, medium, close-up, extreme close-up (Wan, Veo) | "extreme close-up of the mitred bronze corner, every brushed grain line sharp" |
| Angle | eye-level, low-angle, high-angle, top-down, bird's-eye, aerial (Wan, Veo) | "low angle from the plinth, the cantilever crisp against a white sky" |
| Movement | static, pan, tilt, dolly in/out, truck, pedestal, zoom, crane, aerial/drone, handheld, whip pan, arc (Vertex, VERIFIED list); tracking, POV (Veo); push in / pull out / fixed camera / compound move (Wan) | "slow pedestal up the full height of the atrium, level and steady" |
| MiniMax brackets | H3 docs: `[pan]`, `[zoom]`, `[static]` (VERIFIED). Hailuo 2.3 (REPORTED): [Truck left/right] [Pan left/right] [Push in] [Pull out] [Pedestal up/down] [Tilt up/down] [Zoom in/out] [Tracking shot] [Static shot] [Shake] | MiniMax-specific syntax; use only for those models |
| LTX enum | `dolly_in`, `jib_up`, `static`, `focus_shift`, and 4 others (REPORTED) | Use either the enum or prose, not both |
| Lens | wide-angle, telephoto/long-focus, macro, fisheye, tilt-shift (Wan); "Anamorphic 2.0x lens" (Sora); shallow or deep focus, rack focus, dolly zoom (Veo) | "rectilinear 24 mm tilt-shift, corrected verticals, deep focus" |
| Light | daylight, overcast, practical, moonlight, firelight; soft/hard/side/rim/back/top light; high or low contrast; dawn/sunset/dusk/night (Wan) | "hard raking side light pulling every brick header into relief" |
| Temporal | slow motion, time-lapse, gradual evolution (Vertex); "Generate single shot." (Wan 2.7) | "time-lapse of cloud shadows sweeping across the terraced roof" |

---

## 7. Positive-phrasing conversion table for architectural failure modes (INFERRED, following BFL's replacement strategy)

| Instead of (avoid writing) | Write (positive target state) |
|---|---|
| no warping / no morphing | rigid, structurally stable architecture; straight, plumb verticals and level horizontals; proportions constant throughout the move |
| no flicker | steady, continuous light with even, consistent exposure from first frame to last |
| no camera shake | locked-off tripod / gimbal-smooth dolly on a level track / heavy, steady motion |
| no cuts | one continuous, unbroken take |
| no people | an empty, quiet plaza at first light; a solitary figure for scale (BFL: "empty / deserted / solitary") |
| no text / no signage | clean, unlettered façades; plain stone surfaces |
| no subtitles (spoken line) | the line delivered as off-screen voiceover narration |
| no lens distortion | rectilinear wide lens, perspective-corrected, two-point perspective |
| no texture swimming | the board-marked concrete grain stays crisp and fixed to the surface as the camera passes |
| no extra floors / changed design | the building keeps exactly the massing, openings and roofline of the first frame |
| no music | `generate_audio: false`, or "Ambience: wind across the gravel roof; Effects: footsteps on oak boards" |
| no overexposed sky | balanced exposure with a softly graded sky and full detail in the bright clouds |
| no CGI look | photographic realism, natural material imperfection, subtle weathering, fine film grain |
| no fast motion | slow, deliberate pace; the camera travels about two metres over the whole shot |

---

## 8. Open questions (state these plainly in the skill)
1. Whether FLUX 3 Image or FLUX 3 Video parse hex codes or JSON beyond bounding boxes is **undocumented**. Only FLUX.2 is documented.
2. FLUX 3 Video reference conditioning (images or videos as references rather than keyframes) is **not available**. The docs say "Omni Reference with images and videos will be available soon".
3. The `safety_tolerance` range is inconsistent: 0–4 on the FLUX 3 Video model page, fal and Video Edit; 0–7 in the FLUX 3 Video and FLUX 3 Image API references, subject to organisation approval.
4. Release status: the blog says "generally available", the docs say "preview".
5. Behaviour of `duration: auto` with timestamped keyframes. The guide requires an explicit duration, so always send one.
6. How native `aspect_ratio: auto` resolves when keyframes are supplied (fal Max follows the first image).
7. Native FLUX 3 Video prompt length limit (none stated), and Video Edit and Upscale prices (blank on the docs pages).
8. fal resolution tiers: the how-to lists 720p and 1080p; the text-to-video schema also lists 1440p and 2160p.
9. Runway Gen-4.5, Hailuo 2.3 and the Luma negative-prompting article could not be read on primary pages. Seedance and Kling specifics belong to their own research threads; BFL's own benchmark names "Seedance 2.0" and "Kling v3 Pro".

---

## Sources

**Black Forest Labs (primary)**
- BFL blog index: https://bfl.ai/blog
- FLUX 3 Real World Models (23 Jul 2026): https://bfl.ai/blog/flux-3
- FLUX 3 Video, Part 1: Generation (4 Aug 2026): https://bfl.ai/blog/flux-3-video
- FLUX Video Upscale: 2K and 4K (20 Aug 2026): https://bfl.ai/blog/flux-video-upscale
- FLUX 3 Image Klein (15 Oct 2026): https://bfl.ai/blog/flux-3-image-klein
- FLUX 3 overview: https://docs.bfl.ml/flux_3/flux3_overview.md
- FLUX 3 Video docs: https://docs.bfl.ai/flux_3/flux3_video
- FLUX 3 Video API reference: https://docs.bfl.ai/api-reference/utility/generate-a-video-with-flux-3
- Video prompting overview: https://docs.bfl.ai/guides/prompting_video_overview
- Text-to-video prompting: https://docs.bfl.ai/guides/prompting_video_text_to_video
- Image-to-video and keyframes prompting: https://docs.bfl.ai/guides/prompting_video_image_to_video
- Camera terms cheatsheet: https://docs.bfl.ai/guides/prompting_video_camera_terms
- Audio and speech: https://docs.bfl.ai/guides/prompting_video_audio
- Video editing prompting: https://docs.bfl.ai/guides/prompting_video_editing
- FLUX Video Edit: https://docs.bfl.ai/flux_tools/flux_video_edit
- FLUX Video Upscale docs: https://docs.bfl.ml/flux_tools/flux_video_upscale.md
- FLUX Video Upscale API reference: https://docs.bfl.ml/api-reference/models/upscale-a-video-with-flux-3.md
- Prompt basics (FLUX 3 Image): https://docs.bfl.ai/guides/prompting_unified_basics
- Technical parameters (no negative prompts): https://docs.bfl.ai/guides/prompting_unified_technical
- Prompt reference cheat sheet (FLUX 3 Image / FLUX.2 / Kontext): https://docs.bfl.ml/guides/prompting_unified_reference.md
- JSON structured prompting (FLUX.2): https://docs.bfl.ml/guides/usecases_t2i_json_prompting.md
- HEX colour prompting (FLUX.2): https://docs.bfl.ml/guides/usecases_t2i_hex_color_prompting.md
- FLUX 3 Image overview: https://docs.bfl.ml/flux_3/flux3_image_overview.md
- FLUX 3 Image API reference: https://docs.bfl.ml/api-reference/utility/generate-an-image-with-flux-3.md
- FLUX 3 Image bounding boxes: https://docs.bfl.ml/flux_3/flux3_image_bounding_boxes.md
- FLUX 3 Image Klein docs: https://docs.bfl.ml/flux_3/flux3_image_klein.md
- Docs index: https://docs.bfl.ai/llms.txt

**Platforms and practitioners (FLUX)**
- fal, How to use FLUX 3: https://fal.ai/learn/tools/how-to-use-flux-3
- fal, FLUX 3 text-to-video schema: https://fal.ai/models/blackforestlabs/flux-3/text-to-video/llms.txt
- fal, FLUX 3 Max keyframes-to-video: https://fal.ai/models/blackforestlabs/flux-3-max/keyframes-to-video
- fal, FLUX 3 Max keyframes-to-video schema: https://fal.ai/models/blackforestlabs/flux-3-max/keyframes-to-video/llms.txt
- fal, FLUX 3 Image text-to-image schema: https://fal.ai/models/blackforestlabs/flux-3/text-to-image/llms.txt
- Scenario, FLUX.3 Video essentials: https://help.scenario.com/articles/2415759054-flux-3-video-the-essentials
- eachlabs, FLUX 3 Video keyframes (20 Oct 2026): https://www.eachlabs.ai/blog/flux-3-video-keyframes-pin-frames-to-seconds
- Vercel AI Gateway, FLUX 3 Image (8 Oct 2026): https://vercel.com/changelog/flux-3-image-now-available-on-ai-gateway
- Morphic FLUX 3 overview: https://morphic.com/resources/models/flux-3 [not re-checked]
- invideo FLUX 3 explainer: https://invideo.io/blog/flux-3-ai-video-generator/ [not re-checked]
- TestingCatalog FLUX.2: https://www.testingcatalog.com/black-forest-labs-launches-flux-2-image-models [not re-checked]
- AlternativeTo FLUX.2: https://alternativeto.net/news/2025/11/black-forest-labs-releases-flux-2-image-models-with-open-weights-and-high-res-features [not re-checked]

**Other video models**
- Google Cloud, Ultimate prompting guide for Veo 3.1: https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1
- Vertex AI video prompt guide: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide
- DeepMind Veo prompt guide: https://deepmind.google/models/veo/prompt-guide/ [not re-checked]
- 9to5Google, Gemini Omni: https://9to5google.com/2026/05/11/gemini-omni-video-model-shows-up-with-some-early-demos/ [not re-checked]
- OpenAI Sora 2 prompting guide (archived): https://developers.openai.com/cookbook/examples/sora/sora2_prompting_guide
- Runway Gen-4 prompting guide (403): https://help.runwayml.com/hc/en-us/articles/39789879462419
- Runway Gen-4 help section: https://help.runwayml.com/hc/en-us/sections/39888423025683-Gen-4
- Luma Ray3 FAQ: https://lumalabs.ai/learning-hub/ray3-faqs
- Luma positive vs negative prompting: https://lumaai-help.freshdesk.com/support/solutions/articles/151000219614-understanding-prompting-for-dream-machine-positive-vs-negative [not re-checked]
- Scenario, Luma Ray 3.2 essentials: https://help.scenario.com/articles/1727809780-luma-ray-3-2-the-essentials
- fal, How to use LTX-2.5: https://fal.ai/learn/tools/how-to-use-ltx-2-5
- LTX-2 GitHub: https://github.com/lightricks/ltx-2 [not re-checked]
- Alibaba Cloud Model Studio, Wan prompt guide: https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt
- MiniMax platform video generation (H3): https://platform.minimax.io/docs/guides/video-generation
- Hailuo 2.3 camera commands (secondary): https://www.eachlabs.ai/blog/how-to-write-better-hailuo-2-3-prompts [not re-checked]
- Hailuo 2.3 I2V API (secondary): https://astraflow.ucloud.cn/en-us/docs/modelverse/modelverse/video_api/MiniMax-Hailuo-2.3-I2V [not re-checked]
- InstaSD, Wan 2.6: https://www.instasd.com/post/mastering-wan-2-6-for-cinematic-video-generation [not re-checked]