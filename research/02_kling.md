# Kling (Kuaishou): research brief for the SEEDANCE_PROMPT_EXPERT skill (fact-checked)

## Verification notes

**How this was checked (2 Nov 2026).** Web search was unavailable: the session's search budget was already used up. Every check was therefore a direct fetch of a primary page:

- Kling 4.0 User Guide (read in full)
- kling.ai blogs: Inside Kling 4.0, 4.0 vs 3.0, Multiple Keyframes, Prompt Guide, Camera Control, AI Camera guide, V3 vs O3, Drift guide
- the GlobeNewswire release, read through its Yahoo Finance syndication (GlobeNewswire itself returned 403)
- fal OpenAPI schemas for v4, v3, o3, v2.6 and v2.5-turbo, downloaded and parsed
- fal llms.txt pages and the fal Kling 4 page
- Runware model page and two Runware guides
- Higgsfield blog
- Krea prompt guide
- ComfyUI node docs
- Atlas Cloud and Wikipedia

Practitioner sources (AI Fire, Rebusfarm, RunDiffusion, Renderfire, Dzine, Barchart) were not re-opened and keep their [R] tags.

**Corrections made**

1. **Omni Reference and Keyframes are not universally exclusive.** The kling.ai 4.0 User Guide (26 Oct) says the two entry points cannot be combined in one task. Kling's own Multiple Keyframes blog (30 Sep) says "Keyframes can work alongside Omni Reference". The API schemas allow both at once:
   - fal `kling/v4/reference-to-video` accepts `start_image_url`, `middle_image_urls` (≤8) and `end_image_url` next to `image_urls`, `video_urls` and `elements`. Frame images count toward the 10-image cap.
   - Runware accepts `frameImages` and `referenceImages` in one request, sharing a 10-image cap.

   §2.1, §3, §8 and §11 now treat this as a kling.ai UI rule, not a model rule.
2. **Keyframe positioning.** The brief said middle frames can go "at any position". Not verified. On Runware only the first and last frames can be pinned, and three or more images are "spread evenly". On fal, middle frames are just an ordered list. Timing comes from the prompt's timeline.
3. **Flash.** The User Guide says only that Flash does not support start+last frames or multiple keyframes. "First frame only" is an inference, and whether Flash supports Omni Reference is not published. Both are now tagged. Wikipedia reports that Flash early access went to top-tier annual subscribers [R].
4. **fal edit endpoint.** The brief called its elements "image-only" and said output length "matches source". Both were wrong.
   - The endpoint accepts full `KlingV4Element`s, including 3–8 s video elements.
   - It also takes `video_urls` (≤4 extra references, @Video2…) and `voice_ids` (≤3).
   - `duration` can be set from 3 to 30 s and only defaults to the source length.
5. **fal input limits.** Missing limits added:
   - reference videos: ≥700 px, 23.9–60.05 fps, ≤30 MB each
   - element videos: 3–8 s, ≤300 MB
   - edit source: 700–4553 px, ≤300 MB

   The 23.9–60.05 fps bound applies to reference-to-video as well as edit.
6. **MCP/CLI.** The brief cited the press release, but the release does not mention MCP, CLI, agents or Canvas. Now [unverified].
7. **Press release on 21:9 and extension.** The release says 21:9 and 10-bit HDR are coming soon. It describes extension to 2 minutes as a feature without a "soon" qualifier. The User Guide marks HDR and extension as coming soon, and fal says 4K and HDR are coming soon on fal. 21:9 is live per the User Guide, the Inside 4.0 blog, fal and Runware.
8. **Release date.** The 16 Oct press release is confirmed. The "15 Oct, kling.ai news" date could not be confirmed and is now [unverified]. Inside Kling 4.0 says only "coming in October 2026". The press release says a Kling 4.0 Preview entered beta in September.
9. **Naming V3 and O3.** The brief cited Kling's V3-vs-O3 blog for this, but that blog never uses "V3" or "O3". It says "Kling VIDEO 3.0" and "Kling VIDEO 3.0 Omni". "v3" and "o3" are fal endpoint names. The citation is fixed.
10. **Legacy schemas.**
    - 2.6 Pro **text-to-video** does expose `cfg_scale` (default 0.5). Only 2.6 Pro I2V lacks it.
    - fal `negative_prompt` cap is 2,500 chars [V schema]. The ComfyUI cap is 500 [V].
    - fal 2.6 voice tokens are `<<<voice_1>>>`.
    - fal V3 has no resolution field and allows only 16:9, 9:16 and 1:1.
    - fal O3 ref2v: images plus elements ≤4, `generate_audio` default false, prompt ≤2,500 chars.
11. **Legacy camera_control.** ComfyUI says it supports only **kling-v1-5, Pro, 5 s**, not "v1/v1-5". The axis names are `horizontal_movement`, `vertical_movement`, `pan` (default 0.5), `tilt`, `roll` and `zoom`.
12. **Kling general prompt framework.** The order is Subject, Action, **Scene**, Camera, Lighting, Mood. Kling's label is "Scene", not "Setting".
13. **Camera rules.** "Tilt shots need strong vertical structure" and "a pull-back needs a clear starting subject and a clear revealed environment" are Kling's own words, so they move from [I] to [V]. Several vocabulary items were not found in the pages read: whip pan, rack focus, overhead, macro, locked camera, dolly-in tracking shot. They are now [unverified as Kling-documented]. They remain usable plain-English film terms.
14. **Edit types.** Kling lists add element, replace characters and scenes, replace multiple characters, remove element, and change style. Its intro also mentions "camera angles and movements… backgrounds". Time-of-day and material swaps are not named, so they are [I], meaning they are achievable through style or scene replacement.
15. **Runware.** Added from its model page:
    - AIR `klingai:kling-video@4.0`
    - `positivePrompt` of 1–26,000 chars, with a non-ASCII budget: E/26000 + N/11000 ≤ 1
    - `duration` default **10**
    - aspect set by width/height pairs, including ~21:9 at 2200×940 (1080p) and 1460×624 (720p)
    - no `negativePrompt` or `CFGScale`
    - no audio parameter
    - up to 15 files in total
16. **Higgsfield.** Its page documents neither a negative-prompt field nor a reference syntax. Both are [unverified].
17. **Prompt token syntax for frame images.** fal `image-to-video` passes frames as fields (`start_image_url` and so on), not as `image_urls`. Whether `@Image1` resolves to the start frame on that endpoint is [unverified]. The examples now use plain "the first frame / the last frame" wording, which works on every host. Runware's keyframes guide does tokenise frame images as `<<<image_N>>>` in array order.

**Still uncertain**
- Whether a 4.0.x or 4.5 exists. No evidence was found in the pages read, and search was unavailable.
- Kling Open Platform 4.0 API status, which Kling describes as "soon".
- Whether the fal v4 API is generally available. Schemas and `fal.run` endpoints exist, but the 21 Oct page said "API access coming soon".
- Output fps.
- Flash caps.
- Whether the kling.ai web UI has a negative or creativity field for 4.0.
- The dates of the 2.x and O1 releases.

---

*Compiled 2026-11-02; fact-checked the same day. Tags:*
- *[V]: verified from a primary source, meaning Kling's own site, docs or press release, or an API schema published by the host (fal, Runware).*
- *[R]: reported by a secondary source.*
- *[I]: inferred, still needs testing.*
- *[unverified]: could not be confirmed.*

---

## 1. Version map: what "Kling 4" actually is

**Bottom line:** "Kling 4" is real. The current flagship is **Kling VIDEO 4.0**, globally launched in October 2026. The press release is dated **16 Oct 2026** [V]. A 15 Oct kling.ai date is [unverified]. A Kling 4.0 Preview was in beta in September [V: press release]. Its faster sibling, **Kling 4.0 Flash**, went into limited early access on **28 Sep 2026** [V: Kling 4-vs-3 and Multiple Keyframes blogs]. Wikipedia reports this early access was for top-tier annual subscribers [R]. No "4.1" or "4.5" appears in any source read [unverified; web search unavailable].

| Version | Release | Key additions | Status for the skill |
|---|---|---|---|
| Kling 1.0 (beta) | Jun 2024 | First T2V/I2V model [R: Wikipedia] | Legacy |
| 1.5 | ~Sep 2024 | Motion Brush and Camera Movement in Pro mode [R: Barchart PR] | Legacy |
| 1.6 | Dec 2024 | **Elements** multi-image reference, up to 4 images [R] | Legacy |
| 2.0 / 2.1 | Apr / May 2025 | 2.1 introduced quality modes [R: Wikipedia] | Legacy, still on APIs |
| 2.5 Turbo | ~late Sep 2025 [R] | Faster and cheaper. No audio field. 5 or 10 s. `negative_prompt` (≤2,500 chars) and `cfg_scale` 0–1 (default 0.5) [V: fal schema] | Budget option |
| 2.6 | ~Dec 2025 [R] | Native audio (`generate_audio`, default true). Start/end frame. 5 or 10 s. Voice tokens `<<<voice_1>>>`. Motion Control [V: fal schema; R: dates, "first with audio", Motion Control] | Budget option with audio |
| **O1 ("Omni One")** | ~Dec 2025 [R] | Unified generation and editing model [R] | Superseded |
| **3.0 ("V3" on fal)** | Early 2026. fal's 3.0 guide is dated 5 Feb 2026 [V/R] | 3–15 s. 720p/1080p/4K on kling.ai. Single-channel audio. Up to 6 shots [V: Kling 4-vs-3; R: fal guide on 6 shots] | Previous generation |
| **3.0 Omni ("O3" on fal)** | Feb 2026 [R: Atlas] | Reference-driven sibling: multi-image, element and video-element reference. Up to 15 s [V: Kling V3-vs-O3 blog] | Previous generation |
| 3.0 Turbo + Omni edit upgrade | 17 Jun 2026 [R: Atlas only] | Turbo capped at 1080p, ~¥0.8 / ¥1.0 per s, better lip sync. Omni edit now 3–15 s and 4K [R] | Budget option |
| **4.0 Flash** | Early access 28 Sep 2026 [V] | Up to 20 s, max 720p. No start+last frames, no multiple keyframes [V: User Guide]. First-frame and Omni Reference support not stated [unverified] | Drafts and iteration |
| **4.0** | **Oct 2026** (press release 16 Oct) [V] | 3–30 s single pass. ≤10 keyframes. Omni Reference ≤15 assets. Edit ≤5 clips. Stereo audio. 21:9. 8,000-token prompt [V] | **Primary target** |

**Announced but not yet available:**
- 10-bit HDR at 1080p and 4K [V: User Guide, press release, Inside 4.0 blog, fal]
- extension to 2 minutes [V: User Guide marks it "coming soon"; the press release describes it without a qualifier]
- on fal specifically, 4K [V: fal Kling 4 page]

The skill should not present any of these as usable today.

**Naming.** "V3" and "O3" are fal endpoint names (`fal-ai/kling-video/v3/...` and `.../o3/...`) for Kling VIDEO 3.0 and Kling VIDEO 3.0 Omni [V: fal endpoints]. Kling's own blog uses only the long names. In 4.0, kling.ai exposes one model through two entry points, **Omni Reference** and **Keyframes** [V].

---

## 2. Kling 4.0 in detail

### 2.1 Entry points (kling.ai) [V: Kling 4.0 User Guide, 26 Oct 2026]

| Entry point | Use it when | Inputs |
|---|---|---|
| **Omni Reference** (default) | Text-only, reference-driven, or keeping a building, material or person consistent | Images ≤10 (≤30 MB, ratio 2:5–5:2). Videos ≤5 (3–30 s each, ≤30 s combined, ≤300 MB each). Voice profiles ≤3 (5–30 s audio, ≤50 MB). Elements ≤7, of which ≤3 are video elements (3–8 s source). ≤15 assets total. Reference, edit and element videos share one 5-clip / 30 s quota |
| **Keyframes** | Key compositions already exist, for example stills from Blender, Enscape, D5 or V-Ray | Images only, ≤10. "Reference assets are not supported." Exact timestamp placement of middle keyframes is not documented [unverified]. Plan timing in the prompt |
| **Video editing** (inside Omni Reference) | Changing an existing clip | ≤5 clips (1 primary), each 3–30 s, ≤30 s total. The prompt must contain "Edit @Video1" |

**Combining references and keyframes.**
- **On kling.ai:** the 26 Oct User Guide says Omni Reference and Keyframes cannot be combined in one task [V]. Kling's earlier 30 Sep keyframes blog said "Keyframes can work alongside Omni Reference" [V], so the product has changed or the docs disagree. Follow the newer guide for kling.ai.
- **On API hosts:** fal `reference-to-video` accepts `start_image_url`, `middle_image_urls` and `end_image_url` with references, all counting toward the 10-image cap [V schema]. Runware accepts `frameImages` and `referenceImages` in the same request [V].
- **Untested:** whether the combined call honours both [I].
- **Fallback on kling.ai:** bake the material into the keyframe stills.

### 2.2 Core limits

| Parameter | kling.ai (native) | fal.ai `kling/v4/*` | Runware `klingai:kling-video@4.0` | Higgsfield | Krea |
|---|---|---|---|---|---|
| Duration | 3–30 s in 1 s steps, default 10 [V] | 3–30 s, default 5 [V schema] | 3–30 s, default 10 [V] | 3–30 s [V] | 3–30 s, default 5 [V] |
| Resolution | 720p / 1080p / 4K [V]. HDR coming soon | 720p / 1080p, default 1080p. 4K "coming soon" on fal [V] | 720p / 1080p, or width/height pairs [V] | 720p / 1080p [V] | 720p / 1080p. "4K not on Krea" [V] |
| Aspect | 21:9, 16:9, 1:1, 9:16, Auto (default Auto). With keyframe images, the ratio follows the first keyframe [V] | T2V: 16:9 (default), 9:16, 1:1, 21:9. Ref2V adds `auto`. I2V has no aspect field and follows the start image [V] | 16:9, 1:1, 9:16, ~21:9 via width/height (2200×940 / 1460×624). Otherwise follows the input media [V] | Auto, 21:9, 16:9, 9:16, 1:1 [V] | 16:9, 9:16, 1:1, 21:9 [V] |
| Prompt | ≤8,000 tokens [V] | `prompt` ≤26,000 chars. Each `multi_prompt` shot is 1–512 chars, duration 1–30 s (default 5) [V OpenAPI] | `positivePrompt` 1–26,000 chars. Non-ASCII counts more: E/26000 + N/11000 ≤ 1 [V] | ≤8,000 tokens [V] | Cites Kling's 8,000 tokens [V] |
| Image inputs | ≤30 MB, ratio 2:5–5:2 [V] | ≥300×300 px, ≤30 MB, ratio 0.40–2.50 [V] | ≤10 across frame and reference images [V] | 10 images [V] | ≤9 images [V] |
| Video inputs | ≤5, 3–30 s each, ≤30 s total, ≤300 MB [V] | Ref videos: 3–30 s, ≥700 px, 23.9–60.05 fps, ≤30 MB each. Element video 3–8 s, ≤300 MB. Edit source ≤300 MB, 700–4553 px [V] | ≤5, ≤30 s total [V] | 5 videos, ≤30 s [V] | ≤5, ≤30 s [V] |
| Audio | 2-channel stereo. Audio input is voice profiles only [V] | No `generate_audio` field in v4 schemas [V] | No audio parameter. Voices attach through `elements.voices` [V] | Stereo [V] | — |
| Output fps | Not published [V] | Not published. 23.9–60.05 fps is the **input** video bound [V] | Not specified [V] | — | — |

21:9 is live per the User Guide, the Inside 4.0 blog and the host schemas [V]. The press release still calls it upcoming.

**4K is only on kling.ai.** Every third-party host checked caps 4.0 at 1080p [V]. For 4K delivery through an API, plan an upscale [R/I].

### 2.3 Kling 4.0 Flash [V: User Guide; fal Kling 4 page]

- Up to 20 s, max 720p, faster and cheaper.
- "Does not currently support start-and-last frames or multiple keyframes." So image-to-video, if offered, is presumably first frame only [I].
- Omni Reference support and caps are not published [unverified].
- On fal it was "in early access" as of 21 Oct.
- Use it to test camera moves and timing cheaply, then render the final on full 4.0.

### 2.4 fal.ai v4 schema (OpenAPI, downloaded 2 Nov 2026) [V]

**`kling/v4/image-to-video`**
- Required: `start_image_url`.
- Optional: `end_image_url`; `middle_image_urls` (≤8, ordered); `duration` 3–30 (default 5); `resolution` 720p or 1080p (default 1080p).
- Prompt: `prompt` (≤26,000 chars) **or** `multi_prompt` (list of `{prompt 1–512 chars, duration 1–30}`). With `multi_prompt`, the total duration is the sum of the shots.
- **No `negative_prompt`, `cfg_scale`, `generate_audio` or `aspect_ratio` fields.**

**`kling/v4/reference-to-video`**
- Reference inputs:
  - `image_urls` (≤10, @Image1…)
  - `video_urls` (≤5, @Video1…)
  - `elements` (≤7; each has a frontal image plus 1–3 extra views, or a 3–8 s video, plus an optional voice; ≤3 video elements and ≤3 with a voice; @Element1…)
  - `voice_ids` (≤3, @Voice1…)
- Frame fields: optional `start_image_url`, `middle_image_urls` (≤8) and `end_image_url`, all counting toward the image cap.
- `aspect_ratio`: `auto`, 16:9 (default), 9:16, 1:1 or 21:9.
- No negative or CFG fields.

**`kling/v4/video-to-video/edit`**
- Required: `video_url` (3–30 s, referenced as @Video1) and `prompt`.
- Optional: `image_urls` (@Image1…), `video_urls` (≤4, @Video2…), `elements` (≤7, video elements allowed), `voice_ids` (≤3).
- `duration` 3–30, defaulting to the source length. `resolution` 720p or 1080p.
- Source, reference and element videos together must total ≤30 s.

**Pricing on fal** [V]
- Standard: $0.157/s at 720p, $0.235/s at 1080p.
- Runs with video input (ref2v with video references or video elements, and edit): $0.094/s at 720p, $0.141/s at 1080p, billed on input plus output with a minimum of 2× the output.

**Availability.** The fal Kling 4 page, last updated 21 Oct, says v4 is "now on fal in the playground and fal Agent, with API access coming soon" [V]. The llms.txt pages do list `https://fal.run/kling/v4/...` endpoints. Whether the API is generally available on 2 Nov is [unverified]; test a call before scripting a pipeline.

---

## 3. Access routes

| Route | Kling 4.0 status (2 Nov 2026) | Notes |
|---|---|---|
| **kling.ai** | Live: "fully available now on the Kling AI website" [V: press release] | Only route with 4K. Omni Reference, Keyframes and Edit [V]. Canvas and Agent tools [unverified]. Old klingai.com redirect [unverified] |
| Kling Open Platform API | "Made available soon to enterprise customers and developers through API access" [V: press release] | Docs render client-side and could not be read. Legacy endpoints expose `negative_prompt`, `cfg_scale` and `camera_control` [V: ComfyUI docs] |
| Kling MCP / CLI | [unverified]: not in the press release | — |
| **fal.ai** | Playground and Agent live. API "coming soon" as of 21 Oct, though endpoint schemas are published [V] | `kling/v4/{text-to-video, image-to-video, reference-to-video, video-to-video/edit}`. Syntax `@Image1`, `@Video1`, `@Element1`, `@Voice1` [V] |
| **Higgsfield** | Live; blog dated 20 Oct 2026 [V] | T2V, I2V, first/last, multi-keyframe, Omni Reference, edit. 720p/1080p. Credit pricing contradicts itself (table vs FAQ) [V]. Reference syntax not documented [unverified] |
| **Runware** | Live, AIR `klingai:kling-video@4.0` [V] | Syntax `<<<image_1>>>` / `<<<video_1>>>` in array order. Edit with "Edit `<<<video_1>>>`". Only the first and last frames can be pinned; middle images are ordered and spread evenly. Output MP4, WEBM or MOV [V] |
| **Krea** | Live [V] | ≤9 images, ≤5 videos (≤30 s). An end frame requires a start frame and cannot be combined with references. Max 1080p [V] |
| Adobe Firefly | Kling models, including 4.0 and 4.0 Flash, "coming soon" [V: press release quoting Adobe] | — |

**Skill rule [I]:** emit reference tokens in the target platform's syntax.
- `@Image1` / `@Video1` / `@Element1` / `@Voice1` for kling.ai and fal.
- Assume the same for Higgsfield [unverified].
- `<<<image_1>>>` / `<<<video_1>>>` for Runware.
- Refer to first and last frames in plain words ("the first frame", "the last frame") unless the host documents a token for them.
- Ask which platform, or default to `@` syntax.

---

## 4. Negative prompts, CFG, and how to stay fully positive

### 4.1 Which versions have the fields

| Model | `negative_prompt` field | `cfg_scale` (prompt adherence) |
|---|---|---|
| ComfyUI / Kling API (legacy) | Yes, ≤500 chars [V: ComfyUI] | Yes, 0–1, default 0.75; "Higher values make the output more closely follow the prompt" [V] |
| 2.5 Turbo Pro (fal) | Yes, ≤2,500 chars, default `"blur, distort, and low quality"` [V] | Yes, 0–1, default 0.5 [V] |
| 2.6 Pro (fal) | Yes, same default, T2V and I2V [V] | T2V: yes, default 0.5. I2V: not exposed [V] |
| 3.0 / V3 Pro (fal) | Yes, T2V and I2V, same default [V] | Yes, default 0.5 [V] |
| 3.0 Omni / O3 ref2v (fal) | Not in schema [V] | Not in schema [V] |
| **4.0 (fal, Runware)** | **No field** [V] | **No field** [V] |
| 4.0 (Higgsfield, kling.ai UI) | Not documented [unverified] | Not documented [unverified] |

Kling's negative-prompts blog page could not be read; it rendered only navigation. Earlier claims about its contents ("extended to I2V in 3.0", suggested terms "text, watermark, low resolution") are [unverified].

### 4.2 Kling's official stance supports a positive-only rule [V: User Guide]

The User Guide says to "Use descriptive language and minimize abstract terms and negative instructions" and that "Negative prompts can increase the likelihood of errors." Its stated exceptions: "Only two types of negative instructions are truly necessary: no subtitles and no background music." Its rewrite example is "Don't show the element's face while they're on the phone" → "The element is shown in profile while talking on the phone", under the rule "Describe what you want to see directly." Krea's summary of Kling's 14 Oct guide repeats this [V]. Kling also says to replace abstract terms such as "cinematic feel" with concrete lighting, materials and composition [V].

Kling's own 4.0 example prompts still contain many "No…" and "Do not…" lines, for example:
- "No cuts, fades, dissolves, speed ramps…"
- "No text overlays, subtitles, or music."
- "No mechanical, rail-mounted camera movement."
- "Do not add any new sounds."

[V] The skill converts these patterns into positive phrasing. On v4 there is no negative field to fall back on.

**Skill policy [I]:**
- Never write negatives.
- On legacy fal endpoints (2.5 Turbo, 2.6, 3.0 V3), `negative_prompt` has a server-side default. The skill leaves the field unauthored and tells the user the host fills in `"blur, distort, and low quality"` unless they send an empty string.
- On legacy `cfg_scale`, suggest **0.6–0.75** for architecture, since stronger adherence should keep geometry closer to the description [I]. Kling does not state this, and ComfyUI's default is already 0.75. Test it.
- Kling's two named exceptions, subtitles and music, are handled positively. Use a sound line with diegetic ambience only, and a "clean image showing only architecture" line, plus UI toggles where available [I].

### 4.3 Translation table: architectural failure modes into positive phrasing [I, grounded in Kling's vocabulary]

| Unwanted outcome | Positive replacement for Kling |
|---|---|
| Warping or morphing building | "the building stays rigid and dimensionally constant, every mullion, floor slab and column holding its exact position and proportion for the full shot" |
| Bent verticals | "architectural camera with perfectly vertical verticals, two-point perspective held level, horizon dead flat" |
| Camera shake or drift | "slow, steady, stabilised camera on a single smooth path, constant speed". Kling's own words: "slow, smooth, steady, stable, natural speed" [V] |
| Extra cuts or dissolves | "one continuous unbroken take from first frame to last". Kling frames 30 s as "native 30-second generation for long takes" [V] |
| Background music | "Sound: natural diegetic ambience only, consisting of wind across the roof edge, distant gulls, soft footsteps on limestone" |
| Subtitles, text, watermark | "a clean photographic image showing only architecture, landscape and people"; turn subtitles off in the UI if needed |
| Melting glass or wobbling reflections | "flat, planar glazing; reflections slide smoothly and coherently across each pane as the camera moves, true to the sky and surrounding trees" |
| Crowds morphing or swarming | "two figures walk calmly and steadily from left to right at the base of the façade, giving human scale" |
| Texture swimming or boiling | "materials stay crisp and fixed to their surfaces: board-marked concrete grain, oiled oak, brushed bronze, each texture locked in place as light moves across it" |
| Re-drawn start image (I2V) | "The first frame is the finished design; keep its architecture, materials and composition exactly as shown." Then describe only the change. Re-describing the still "can make it drift" [V: Krea citing Kling; fal 3.0 guide] |
| Things changing in an edit | "Keep everything else unchanged" (Kling's edit phrase) [V] |
| Unwanted elements carried over from a reference video | "Reference only the camera path and pacing of @Video1" (Runware's example, which uses `<<<video_1>>>`) [V] |
| Morphing in long clips | Shorter clips, or more keyframes, plus "continuous, physically plausible motion". Kling: errors in longer sequences "grow into total chaos later" [V: drift guide] |

---

## 5. Official prompt guidance and formula

### 5.1 Kling's formulas

- **General (Kling Prompt Guide, 7 Aug 2026) [V]:** *Subject → Action → Scene → Camera → Lighting → Mood*. Kling says "Treat this as a writing framework for clearer scene direction" and that strong prompts come "from clear scene direction rather than secret formulas". It adds: "Camera direction works best when it names what the viewer will see."
- **Inside Kling 4.0 [V]:** *Subject + Action + Setting + Camera + Lighting + Pacing + Sound*, under the heading "Write the Prompt Like Shot Direction".
- **4.0 Omni Reference structure (User Guide) [V]:**
  1. Asset Roles: "@Image1 defines ___; preserve its ___."
  2. Overall Settings: "Scene and texture: ___; visual style: ___; camera tone: ___."
  3. Sequence of Events: "0–X s: ___ (visuals + action + emotion)".
  4. Audio: dialogue or voice-over, ambient sounds, music, sound effects.
- **Prompt depth [V]:**
  - Simple prompts are expanded: "the model will automatically expand simple prompts by filling in the storyline, scene blocking, and camera movements."
  - Detailed prompts are followed: "the model follows it faithfully without adding its own interpretation."
  - *For architecture, always write the detailed version* [I].
- **Image-to-video [V: fal 3.0 guide; Krea]:** "treat the input image as an anchor". Identity, layout and text carry over, so describe only what changes.
- **Keyframes [V: Kling Multiple Keyframes blog, 30 Sep 2026]:**
  - "Keyframes show the important moments. The prompt explains how the video moves between them."
  - Write the prompt around timeline segments, for example 0–5 s, 5–12 s, 12–20 s.
  - Make changes "deliberate and easy to understand".
  - "If nothing important changes, you probably do not need another keyframe."
- **Large state changes such as day to night [V: Krea citing Kling]:** make two clips, or keep the end keyframe close in time.
- **Last frame production [V: Runware]:** "Make the last frame an edit of the first." This keeps framing and lighting consistent. For arch-viz, render both frames from the same scene file and camera rig [I].

### 5.2 Recommended architectural template for Kling 4.0 [I, derived from the above]

```
[ASSET ROLES]  The first frame is the finished design; preserve its architecture, materials and composition exactly.
               @Image2 defines the timber cladding and glazing detail.   (Omni Reference / API hosts that accept both)
[SETTING]      Place, building type, key materials (3–5 concrete nouns + finish), season, time, weather.
[CAMERA TONE]  Lens feel, height, stabilisation, one primary move, speed, continuous take.
[TIMELINE]     0–Xs: … ; X–Ys: … ; final beat / hold.
[LIGHT]        Source, direction, colour temperature, quality (hard/soft), what it reveals in the material.
[STABILITY]    Rigid geometry, true verticals, fixed textures, coherent reflections.
[SOUND]        Diegetic ambience layers only.
```

---

## 6. How Kling reads camera vocabulary

### 6.1 Documented terms

- **Kling Camera Control blog (13 Aug 2026) [V]:** push in, pull back, pan left/right, tilt up/down, track forward, orbit slowly, static camera.
- **Kling Prompt Guide [V]:** close-up, wide shot, low angle, slow push-in, pan, tilt, tracking shot.
- **Kling AI Camera guide (26 Jun 2026) [V]:**
  - moves: pan, tilt, zoom, dolly, roll; orbital shot, crane movement, tracking shot, Steadicam, drone-like aerial viewpoint, handheld documentary style; push-in, pull-back, 360-degree spins
  - framing: extreme close-up, medium close-up, full body shot, establishing wide shot
- **4.0 User Guide examples [V]:** handheld shoulder rig, gimbal.
- **Press release [V]:** "long takes".
- **Not found in Kling pages read [unverified as Kling-documented, still standard film language]:** whip pan, rack focus, overhead camera, macro, locked camera, dolly-in tracking shot, rule of thirds or centred composition terms.

### 6.2 Rules Kling states

- **One main move per shot:** "one main move per shot is usually better" [V].
- **No contradictions:** "Static camera with fast push-in and orbit movement" sends mixed signals [V].
- **Push-in pattern:** "Camera slowly pushes in on [subject] to emphasize [detail or emotion]." Stability pattern: "Slow, stable pan left across [scene]…" [V].
- **Pull-backs and tilts:** "A pull-back needs a clear starting subject and a clear revealed environment." "Tilt shots need strong vertical structure." [V] Façades and atria fit both naturally [I].
- **Push-ins on still subjects:** "A push-in on a still subject is easier than a push-in on a fast-moving subject" [V]. Static buildings are therefore ideal [I].
- **Speed words:** slow, slowly, smooth, steady, stable, natural speed [V]. Kling's pacing table [V, vendor guidance]:
  - ultra-slow motion: 2–3 s per movement
  - slow and deliberate: 5–8 s
  - moderate: 3–5 s
  - quick snap: 1–2 s
- **4.0 camera claims:** better tracking and orbiting that "can better preserve subject structure, spatial relationships, and motion continuity" [V vendor claim, untested independently].
- **Handheld examples:** the 4.0 guide's handheld examples ask for movement that is not "mechanical, rail-mounted" or "mechanically perfect" [V]. For architecture, ask positively for the opposite: "smooth gimbal / dolly / slider / drone move" [I].
- **Master Shots presets:** Kling's AI Camera guide calls the built-in presets, for example "Move Forward and Zoom Up", "more stable than manual prompts" [V vendor claim, no data]. The Aug 2026 camera blog lists no 3.0 presets. In 4.0, camera control is prompt-led plus reference video ("pacing, shot composition, and camera movement") [V].

### 6.3 Legacy camera_control parameter (API, 1.x era) [V: ComfyUI docs]

- Presets (`camera_control_type`): `simple` (custom), `down_back`, `forward_up`, `right_turn_forward`, `left_turn_forward`.
- Custom axes: `horizontal_movement`, `vertical_movement`, `pan` (default 0.5), `tilt`, `roll`, `zoom`. At least one must be non-zero.
- "Currently only supported in pro mode with the kling-v1-5 model at 5-second duration."
- **It is not a 4.0 feature.** Mention it only for legacy work.

### 6.4 Vocabulary table for architecture on Kling [I, built on Kling's terms]

| Architectural intent | Kling-friendly phrasing |
|---|---|
| Hero approach | "slow, steady dolly push-in at eye level toward the entrance, constant speed, single continuous take" |
| Reveal of context | "camera pulls back slowly from the bronze door handle to reveal the full façade and the plaza" |
| Façade height | "smooth tilt up from the plinth to the parapet, verticals held perfectly straight" |
| Massing study | "slow 90-degree orbit around the building at a constant 30 m radius, drone-like aerial viewpoint, horizon level" |
| Rising establishing | "crane rise from ground level up over the boundary wall, revealing the courtyard" |
| Lateral façade read | "lateral tracking shot gliding parallel to the façade at walking pace, bays passing evenly" |
| Interior walkthrough | "smooth gimbal move forward through the corridor at a slow walking pace, camera at 1.6 m eye height" |
| Locked plate (time-lapse feel) | "static camera on a tripod, perfectly still frame; only light, shadows and clouds move" |
| Detail | "extreme close-up, slow slide across the board-marked concrete, shallow depth of field" |
| Rack focus | "rack focus from the rain-beaded glazing in the foreground to the lit interior behind" [unverified as Kling-documented] |

---

## 7. Multi-shot and storyboard features

- **3.0 / O3:**
  - Up to 6 shots per output [R: fal 3.0 guide].
  - On fal, `multi_prompt[]` is `{prompt, duration 1–15}` and `shot_type` is `customize` (default) or `intelligent` [V schema]. The prompt and `multi_prompt` cannot both be sent [V].
  - Kling's camera blog describes Omni multi-shot controls for shot duration, shot size, perspective, narrative content and camera movement [V]. "Automatic/Custom" UI labels are [unverified].
- **4.0:**
  - Smart Storyboard and multi-shot are **on by default** [V: User Guide].
  - The fal `multi_prompt` shot is `{prompt 1–512 chars, duration 1–30}`, and the total duration is the sum of the shots [V].
  - Use explicit timed beats to control it.
- **Continuity across shots:** define the setting first, label shots, and repeat lighting, environment and subject descriptions at each shot change [R: was attributed to Kling; not re-located in pages read].
- **Architecture implication [I]:**
  - For a *single continuous* move, state "one continuous unbroken take from 0 s to N s". Otherwise the storyboard default may insert cuts.
  - For competition films, multi-shot suits *establishing wide → material detail → human-scale moment*, with identical light and weather text in each shot. Each shot text must stay ≤512 chars on fal.

---

## 8. Architectural workflows on Kling 4.0

### 8.1 Text-to-video
Best for mood, context and concept films. The design will not match the drawings, so write fully detailed prompts, which Kling says it follows "faithfully" [V/I].

### 8.2 First frame (I2V)
- Supply a high-quality render. Describe **only motion and change**, and state preservation positively [V principle].
- Practitioners suggest one camera move per shot, letting the image carry the design [R: RunDiffusion].
- Use 5–10 s for drafts [R → I]. 4.0 allows 30 s, but drift compounds with length [V: Kling drift guide].
- On fal I2V, aspect follows the start image; there is no aspect field [V].

### 8.3 First + last frame (the arch-viz workhorse)
- Render frame 0 and frame N from the same scene and camera rig, with matched lighting. Kling interpolates "a smooth path between them" [V: drift guide]. Practitioners report the most stable geometry this way [R: AI Fire, Rebusfarm; not re-checked].
- Uses [R/I]:
  - empty → furnished staging with a locked camera
  - day → blue hour
  - a short move between two render positions
  - construction reveals
- Keep the two frames close in time and camera position. Kling recommends two clips for big jumps [V: Krea citing Kling].
- Not available on Flash [V]. On Krea, an end frame needs a start frame and excludes references [V].

### 8.4 Multi-keyframe (4.0 only, ≤10 images)
- Use it for walkthroughs along a known camera path. Runware's example is corridor → bright room → sunset balcony: 3 stills, 12 s, segments 0–4/4–8/8–12 s, "One continuous gimbal shot" [V].
- Timing is set by the prompt timeline, not by the API:
  - On Runware only the ends can be pinned, and middle images are ordered and spread evenly [V].
  - On fal, `middle_image_urls` is an ordered list of up to 8 [V].
- Add keyframes only where the visual state must change [V].

### 8.5 Omni Reference with a white-model or depth camera path (high value for architecture)
Kling 4.0 officially accepts **white-model and depth-map videos** as references, which guide "camera movement, and pacing" [V: press release, Inside 4.0, fal]. fal's example opens: "Preserve the movement and camera timing of the supplied white-model video, replacing the unfinished surfaces with the appearance established by the images" [V].

**Workflow [I]:**
1. Export a grey-box or depth-pass flythrough along the exact camera path, 3–30 s. On fal: ≥700 px on each side, 24–60 fps, ≤30 MB.
2. Pass it as @Video1.
3. Pass hero renders or material boards as @Image1–@Image4.
4. Prompt: "Use @Video1 only for camera path, pacing and building massing; take materials, light and finish from @Image1–@Image3."

On fal, video input changes the price to $0.094 or $0.141 per second, billed on input plus output with a minimum of 2× the output [V].

**Restriction:** on kling.ai this cannot be combined with Keyframes in one task [V]. On fal and Runware a start frame can be added to the same call [V schema; behaviour untested].

### 8.6 Video editing
- Prompt pattern: "Edit @Video1. [change]. Keep everything else unchanged." The word *Edit* is required; "Reference @Video1" may trigger reference-based generation instead [V].
- Kling lists five edit types: add element, replace characters and scenes, replace multiple characters, remove element, change style. It also mentions changing "camera angles and movements… backgrounds" [V].
- Re-lighting to dusk or swapping cladding finishes is not explicitly listed. Expect it to work through style or scene replacement [I].
- On fal, output duration can be set from 3 to 30 s (default is the source length), extra reference videos are @Video2 onward, and the source plus all reference and element videos must total ≤30 s [V].

---

## 9. Strengths and weaknesses for architecture

| Topic | Assessment |
|---|---|
| Rigid geometry and straight lines | 4.0 claims better preservation of "subject structure, spatial relationships" [V claim]. No independent measured test was found. Most reliable with first+last frames or keyframes plus slow single moves [R] |
| Slow camera moves | Push-in, pan and slow tracking work well. Spirals and acrobatic paths fail [R: AI Fire]. Use one move per shot [V] |
| Drone shots | Work best one move at a time with a strong start image [R]. Kling's arch-viz showcase advertises "elegant drone movements across coastal residences", shown with Video 3.0 [V] |
| Glass and reflections | Reflections are emergent. Specify planar, coherent reflections and slow moves [R/I] |
| Materials and texture close-ups | Practitioners still use rendering for extreme close-ups and dimension-critical shots [R]. Kling advises concrete material and lighting description [V] |
| People as scale | Keep them simple and secondary, with calm single-direction walks [R/I] |
| Long durations | 30 s is native, but early errors compound [V]. Use keyframes, or stitch 5–10 s segments sharing end and start frames [I] |
| Resolution | 4K only on kling.ai, HDR coming soon. API hosts reach 1080p [V] |
| Audio | Native stereo. Music and SFX are generated from the visuals; audio input is voice profiles only [V]. Suits wind, rain, room tone and footsteps [I] |
| Overall fitness | Concept, competition and mood films. Traditional rendering is still needed for dimension-critical work [R] |

---

## 10. Example prompts (Kling 4.0, positive-only, paste-ready)

*Frame images are named in plain words ("the first frame", "the last frame"), which works whether the host passes them as fields (fal I2V) or as keyframe slots. `@Image`/`@Video` tokens are used only for Omni Reference assets. On Runware, use `<<<image_1>>>` / `<<<video_1>>>`.*

### A. First frame: hero push-in on a cultural building (I2V, 10 s, aspect from start image)
```
The first frame is the finished design: keep its architecture, materials and composition exactly as shown.
Setting: a low concert hall of board-marked white concrete and full-height bronze-framed glazing on a wet granite plaza at blue hour, interior foyer glowing 2700K warm through the glass.
Camera: architectural camera at 1.6 m eye height, verticals perfectly straight, one slow, steady dolly push-in toward the main entrance at constant speed, a single continuous take for the full 10 seconds.
0–6s: the camera glides forward across the plaza; reflections of the deep-blue sky slide smoothly and coherently across each flat glass pane.
6–10s: the push-in eases to a gentle stop on the entrance canopy; two figures in dark coats walk calmly into the foyer, giving human scale.
Light: cool 7000K ambient dusk sky, warm interior spill pooling on the wet granite, crisp concrete grain picked out by the soft skylight.
The building stays rigid and dimensionally constant; every mullion and slab edge holds its position.
Sound: light rain on stone, distant traffic hush, footsteps on wet granite.
```

### B. First + last frame: drone reveal of a coastal house (I2V, 8 s)
```
Begin exactly on the first frame and arrive exactly on the last frame.
The camera rises smoothly as a stabilised drone, moving up and back from the cedar-clad gable to reveal the whole house sitting on the granite headland above a calm grey-green sea, horizon held dead level, one continuous path at constant gentle speed.
Late-afternoon sun from camera left rakes across the vertical cedar boards and the zinc roof seam lines, long soft shadows stretching across the heather.
The house remains perfectly rigid, its roof pitch, window openings and chimney fixed in exact proportion throughout.
Sound: steady sea wind, waves breaking softly below, a single gull.
```

### C. Multi-keyframe interior walkthrough (Keyframes, 20 s, 4 stills)
```
Four keyframes in order: entrance gallery (first frame), living-space threshold, double-height living space, garden glazing (last frame).
One continuous unbroken gimbal shot at 1.6 m eye height, smooth walking pace, verticals true.
0–6s, keyframe 1 to 2: the camera moves forward along the oak-lined entrance gallery, morning light through the clerestory striping the terrazzo floor.
6–13s, keyframe 2 to 3: the camera turns gently right into the double-height living space; the lime-plaster wall glows with soft bounced daylight.
13–20s, keyframe 3 to 4: the camera glides toward the floor-to-ceiling glazing and settles on the view of the birch garden, the frame holding still for the final second.
Oak grain, plaster texture and brass fittings stay crisp and fixed to their surfaces as the light moves across them.
Sound: quiet room tone, soft footsteps on terrazzo, birdsong through the open window.
```

### D. Omni Reference: white-model camera path, finished look from renders (Ref2V, 15 s, 21:9)
```
@Video1 is a white-model flythrough: use it only for the camera path, pacing and building massing.
@Image1 defines the finished façade: charred-timber (shou sugi ban) cladding with brushed-steel window reveals.
@Image2 defines the landscape and light: autumn larch forest, low golden sun at 4pm, light mist in the valley.
Preserve the movement and camera timing of @Video1 exactly, replacing its unfinished surfaces with the materials of @Image1, set in the landscape and light of @Image2.
Ultrawide architectural cinematography, horizon level, verticals straight, one continuous take.
The charred timber shows deep alligator-crack texture catching the low sun; the steel reveals hold thin crisp highlights.
Sound: forest wind, distant stream, dry leaves underfoot.
```

### E. Multi-shot competition-film sequence (`multi_prompt`, 3 shots, 15 s; each shot ≤512 chars)
```
Shot 1 (6s): Establishing wide shot. A timber library pavilion of cross-laminated spruce and a pleated copper roof sits in a city park at golden hour, low sun from the west, long tree shadows. Static camera on a tripod, perfectly still frame, verticals straight; only the clouds and leaves move.
Shot 2 (4s): Extreme close-up on the copper roof edge and spruce soffit, same golden-hour light. A slow lateral slide reveals the patina gradient and crisp CLT grain, shallow depth of field.
Shot 3 (5s): Medium-wide eye-level shot inside the reading room, same golden light streaming through the vertical timber fins. A slow push-in as a reader turns a page at a long oak table; dust drifting in the sunbeams.
```
*(Each shot repeats the light and material description for continuity [I/R].)*

### F. Locked-camera day-to-dusk (first + last frame, 10 s)
```
Begin exactly on the first frame and arrive exactly on the last frame. Static camera on a tripod, the frame perfectly still for the full shot.
Over ten seconds the overcast afternoon deepens smoothly into blue hour: the sky shifts from pale grey to deep cobalt, interior pendant lights warm up one by one to a 2700K glow, and the brick façade's mortar joints soften into silhouette.
The brick, window frames and roofline remain exactly in place throughout.
Sound: city ambience settling into evening, a tram passing in the distance.
```
*(For a large lighting jump, Kling recommends two clips; split at the overcast-to-dusk midpoint if this one drifts [V].)*

### G. Video edit: re-light a finished clip
```
Edit @Video1. Change the lighting to a clear winter morning: low 3500K sun from the east, long cool-blue shadows on fresh snow covering the terraces and roofs, crisp air with faint breath-like mist.
Keep everything else unchanged: the camera movement, the building geometry, every material and the people.
```

### H. Text-to-video landscape (no image, 12 s)
```
Aerial drone shot, slow and steady, flying forward at 40 m above a terraced vineyard toward a rammed-earth winery built into the hillside: horizontal earth strata in ochre and rust, a thin cantilevered steel roof, a long reflecting pool.
One continuous path at constant gentle speed, horizon level, verticals true.
Early-morning sidelight from the right picks out every compacted layer of the earth walls; mist lifts from the valley floor below.
The building stays rigid and crisply defined as it grows in frame.
Sound: morning breeze, distant birds, faint water trickle from the pool.
```

### I. Legacy budget option (Kling 2.6 Pro / 3.0 V3 on fal)

| Item | 2.6 Pro (fal) | 3.0 V3 (fal) |
|---|---|---|
| Duration | 5 or 10 s | 3–15 s |
| Prompt length | ≤2,500 chars | ≤2,500 chars |
| Aspect (T2V) | 16:9, 9:16, 1:1 | 16:9, 9:16, 1:1 |
| `cfg_scale` | T2V only. Suggest ~0.6–0.7 [I] | Yes. Suggest ~0.6–0.7 [I] |

On both, leave `negative_prompt` unauthored. Tell the user the host default `"blur, distort, and low quality"` applies unless they send an empty string [V].

---

## 11. Quick rules for the skill (summary)

1. Default target is **Kling 4.0**. Use **4.0 Flash** for 720p drafts of ≤20 s, with no start+last frames or multi-keyframes. Use 3.0, O3 or 2.6 only for budget or legacy work.
2. Ask, or infer, the workflow: T2V, first frame, first+last, multi-keyframe, Omni Reference, or Edit.
   - On kling.ai, Keyframes and Omni Reference cannot be combined.
   - On fal and Runware, frame fields and references can share a call. This is untested; frames count toward the 10-image cap.
3. Give every @asset an explicit role, and use "only" to limit what a video carries over.
4. In I2V, describe the change, not the image, and state preservation positively.
5. Use one main camera move per shot, with slow, steady, stable speed words and a named subject. State "one continuous take" unless cuts are wanted, because Smart Storyboard is on by default.
6. Write time-ranged beats for clips over 5 s, matching keyframe order. Keep each fal `multi_prompt` shot ≤512 chars.
7. Describe concrete materials and light: material, finish, colour temperature, direction. Avoid abstract adjectives.
8. Add a stability sentence: rigid geometry, straight verticals, fixed textures, coherent reflections.
9. Write the sound line as diegetic ambience only.
10. Use positive phrasing only. v4 on fal and Runware has no negative or CFG field, and Kling says negative prompts "can increase the likelihood of errors".
11. Do not offer 4K through API hosts, or HDR and 2-minute extension anywhere, as current features.

---

## Sources

**Primary (Kling and official host schemas), all re-read on 2 Nov 2026 except where noted**
- Kling 4.0 User Guide (26 Oct 2026): https://kling.ai/quickstart/kling-4-model-user-guide
- Kling 4.0 Multiple Keyframes guide (30 Sep 2026): https://kling.ai/blog/kling-4-multiple-keyframes-guide
- Inside Kling 4.0: https://kling.ai/blog/kling-4-ai-video-model
- Kling 4.0 vs 3.0: https://kling.ai/blog/kling-4-vs-3
- Press release, 16 Oct 2026. GlobeNewswire returned 403; read via Yahoo Finance: https://finance.yahoo.com/technology/ai/articles/kling-ai-launches-kling-4-105300062.html · original: https://www.globenewswire.com/news-release/2026/10/16/3382768/0/en/kling-ai-officially-launches-next-generation-kling-4-0-raising-the-bar-for-professional-grade-video-models.html
- Kling AI Prompt Guide (7 Aug 2026): https://kling.ai/blog/kling-ai-prompt-guide
- Kling Camera Control Guide (13 Aug 2026): https://kling.ai/blog/kling-ai-camera-control-video-guide
- Kling AI Camera Control: Angles & Movements (26 Jun 2026): https://kling.ai/blog/ai-camera-control-movement-prompts-guide
- Kling Drift and Consistency guide (3 Jul 2026): https://kling.ai/blog/fix-ai-video-drift-consistency-guide
- Kling VIDEO 3.0 vs Omni 3.0 (3 Jul 2026): https://kling.ai/blog/kling-v3-vs-o3-comparison-guide
- Kling Negative Prompts blog (body did not render): https://kling.ai/blog/kling-ai-negative-prompts-fix-video-distortion
- Kling Release History (client-rendered, empty): https://kling.ai/release-note/release-history
- Kling arch-viz showcase: https://kling.ai/explore/architectural_visualisation
- Kling Photorealistic Video Guide (not re-read): https://kling.ai/blog/kling-ai-3-photorealistic-video-guide
- fal Kling 4.0 llms.txt pages: https://fal.ai/models/kling/v4/image-to-video/llms.txt · https://fal.ai/models/kling/v4/reference-to-video/llms.txt · https://fal.ai/models/kling/v4/video-to-video/edit/llms.txt · https://fal.ai/models/kling/v4/text-to-video/llms.txt
- fal OpenAPI schemas (downloaded and parsed): https://fal.ai/api/openapi/queue/openapi.json?endpoint_id=kling/v4/image-to-video (also `kling/v4/reference-to-video`, `kling/v4/text-to-video`, `kling/v4/video-to-video/edit`, `fal-ai/kling-video/v3/pro/image-to-video`, `fal-ai/kling-video/v3/pro/text-to-video`, `fal-ai/kling-video/o3/pro/reference-to-video`, `fal-ai/kling-video/v2.6/pro/image-to-video`, `fal-ai/kling-video/v2.6/pro/text-to-video`, `fal-ai/kling-video/v2.5-turbo/pro/image-to-video`)
- fal Kling 4 page (updated 21 Oct 2026): https://fal.ai/kling-4
- Runware Kling 4.0 model page: https://runware.ai/docs/models/klingai-video-4-0 · guides: https://runware.ai/docs/models/klingai-video-4-0/guides/keyframes · https://runware.ai/docs/models/klingai-video-4-0/guides/reference-videos
- Higgsfield, Kling 4.0 on Higgsfield (20 Oct 2026): https://higgsfield.ai/blog/kling-4-0-on-higgsfield
- ComfyUI Kling nodes: https://docs.comfy.org/built-in-nodes/KlingCameraControlI2VNode · https://docs.comfy.org/built-in-nodes/partner-node/video/kwai_vgi/kling-camera-controls.md

**Secondary**
- fal Kling 4 prompting guide: https://fal.ai/learn/devs/kling-4-prompting-guide · fal Kling 3.0 prompting guide (5 Feb 2026): https://blog.fal.ai/kling-3-0-prompting-guide/
- Not re-read: https://fal.ai/learn/tools/what-is-kling-4-0 · https://fal.ai/learn/tools/how-to-use-kling-4-0
- Krea Kling 4.0 prompt guide: https://www.krea.ai/de/models/kling-4/prompt-guide
- Wikipedia, Kling AI: https://en.wikipedia.org/wiki/Kling_AI
- Atlas Cloud, Kling 3.0 Turbo and Omni (17 Jun 2026): https://www.atlascloud.ai/pl/blog/guides/kling-3.0-turbo-kling-omni
- Not re-read: https://www.atlascloud.ai/blog/guides/kling-ai-motion-control
- Practitioner sources, not re-read: AI Fire: https://www.aifire.co/p/ai-vs-render-farm-professional-archviz-workflow-2026 · Rebusfarm/Nuno Silva: https://rebusfarm.net/news/nuno-silva-insane-ways-to-use-nano-banana-pro-and-kling-for-interior-animations · RunDiffusion: https://www.rundiffusion.com/drone-flyovers · Renderfire (low confidence): https://renderfire.com/blog/kling-2-6-technical-overview
- Version history, not re-read: Barchart (1.5): https://www.barchart.com/story/news/29812569/kling-ai-launches-game-changing-motion-brush-and-camera-movements-features-in-kling-15-model · Dzine (1.6 Elements): https://www.dzine.ai/tools/kling1.6/ · O1: https://www.barchart.com/story/news/36401393/kling-ai-launches-o1-the-industry-s-first-unified-multimodal-video-model-revolutionizing-content-creation-and-editing · https://www.hedra.com/models/video/kling/o1
