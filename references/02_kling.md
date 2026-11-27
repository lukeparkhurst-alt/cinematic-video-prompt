# Kling (Kuaishou) model reference: Kling VIDEO 4.0, 4.0 Flash and legacy versions

Use this file when the target model is any Kling version, when choosing between kling.ai entry points (Omni Reference, Keyframes, Edit) or API hosts (fal, Runware, Higgsfield, Krea), or when you need a Kling limit, field name or token syntax.
This file is CANONICAL for Kling limits and parameters; other references point here. Facts are as of 2 Nov 2026.
Evidence labels: [V] verified from Kling's own site, docs or press release, or a host's published API schema; [R] reported by a secondary source; [I] inferred, needs testing; [unverified] could not be confirmed.

## 1. Operating defaults

- Target **Kling VIDEO 4.0**; **4.0 Flash** for 720p drafts; 3.0 / 3.0 Omni / 2.6 / 2.5 Turbo only for budget or legacy requests.
- Write the fully detailed prompt: Kling expands short prompts with its own storyline, blocking and camera, and follows detailed ones "faithfully without adding its own interpretation" [V].
- Default to one continuous take: Smart Storyboard / multi-shot is ON by default in 4.0 [V]. Multi-shot rules in §7; quick rules in §13.

## 2. Version map

"Kling 4" is real. Flagship is **Kling VIDEO 4.0**, press release 16 Oct 2026 [V] (a 15 Oct kling.ai date is [unverified]); a 4.0 Preview was in beta in September [V]. **Kling 4.0 Flash** entered limited early access on 28 Sep 2026 [V], reportedly for top-tier annual subscribers [R]. No 4.1 / 4.5 found [unverified; web search was unavailable].

| Version | Release | Key facts | Use in the skill |
|---|---|---|---|
| 1.0 (beta) | Jun 2024 [R] | First T2V/I2V | Legacy |
| 1.5 | ~Sep 2024 [R] | Motion Brush, Camera Movement (Pro mode) | Legacy; API `camera_control` lives here (§9.4) |
| 1.6 | Dec 2024 [R] | Elements: multi-image reference, ≤4 images | Legacy |
| 2.0 / 2.1 | Apr / May 2025 [R] | 2.1 added quality modes | Legacy, still on APIs |
| 2.5 Turbo | ~late Sep 2025 [R] | Fast/cheap; 5 or 10 s; no audio field; `negative_prompt` ≤2,500 chars; `cfg_scale` 0–1, default 0.5 [V fal] | Budget, silent |
| 2.6 | ~Dec 2025 [R] | Native audio `generate_audio` (default true); start/end frame; 5 or 10 s; voice tokens `<<<voice_1>>>`; Motion Control [V fal schema; R dates] | Budget with audio |
| O1 ("Omni One") | ~Dec 2025 [R] | Unified generation + editing | Superseded |
| 3.0 ("V3" on fal) | Early 2026; fal guide 5 Feb 2026 [V/R] | 3–15 s; 720p/1080p/4K on kling.ai; single-channel audio; up to 6 shots [V; R for 6 shots] | Previous gen |
| 3.0 Omni ("O3" on fal) | Feb 2026 [R] | Reference sibling: multi-image, element, video-element reference; ≤15 s [V] | Previous gen |
| 3.0 Turbo + Omni edit upgrade | 17 Jun 2026 [R, Atlas only] | Turbo ≤1080p, ~¥0.8 / ¥1.0 per s, better lip sync; Omni edit 3–15 s and 4K [R] | Budget |
| **4.0 Flash** | Early access 28 Sep 2026 [V] | ≤20 s, max 720p, faster/cheaper; no start+last frames, no multiple keyframes [V]; first-frame I2V presumed [I]; Omni Reference support/caps unpublished [unverified]; on fal "in early access" as of 21 Oct [V] | Drafts, timing tests |
| **4.0** | Oct 2026 (PR 16 Oct) [V] | 3–30 s single pass; ≤10 keyframes; Omni Reference ≤15 assets; Edit ≤5 clips; stereo audio; 21:9 live; 8,000-token prompt [V] | **Primary target** |

Naming: "V3" and "O3" are fal endpoint names (`fal-ai/kling-video/v3/...`, `.../o3/...`); Kling's own blog says "Kling VIDEO 3.0" and "Kling VIDEO 3.0 Omni" [V]. In 4.0, kling.ai exposes one model through two entry points, Omni Reference and Keyframes [V].

Announced, not available: 10-bit HDR at 1080p/4K [V]; extension to 2 minutes (User Guide: "coming soon"; PR states it without qualifier) [V]; 4K on fal [V]. The PR still calls 21:9 upcoming, but 21:9 is live per the User Guide, Inside 4.0 blog, fal and Runware [V].

## 3. kling.ai entry points (Kling 4.0) [V: 4.0 User Guide, 26 Oct 2026]

| Entry point | Use when | Inputs and caps |
|---|---|---|
| **Omni Reference** (default) | Text-only, reference-driven, or holding a building / material / person consistent | Images ≤10 (≤30 MB, ratio 2:5–5:2). Videos ≤5 (3–30 s each, ≤30 s combined, ≤300 MB each). Voice profiles ≤3 (5–30 s audio, ≤50 MB). Elements ≤7, of which ≤3 video elements (3–8 s source). ≤15 assets total. Reference, edit and element videos share ONE 5-clip / 30 s quota |
| **Keyframes** | Key compositions already exist (stills from Blender, Enscape, D5, V-Ray) | Images only, ≤10. "Reference assets are not supported." Middle-keyframe timestamp placement undocumented [unverified]: plan timing in the prompt. Aspect follows the first keyframe |
| **Video editing** (inside Omni Reference) | Changing an existing clip | ≤5 clips (1 primary), each 3–30 s, ≤30 s total. Prompt MUST contain "Edit @Video1" |

Combining references with keyframes:
- **kling.ai:** cannot combine Omni Reference and Keyframes in one task (26 Oct User Guide) [V]. The older 30 Sep keyframes blog said "Keyframes can work alongside Omni Reference" [V]; follow the newer guide. Fallback: bake the material into the keyframe stills.
- **fal / Runware:** the schemas accept frame images and references in one call, sharing the 10-image cap [V schema]. Whether the model honours both is untested [I].

## 4. Limits table (Kling 4.0, canonical)

| Parameter | kling.ai | fal `kling/v4/*` | Runware `klingai:kling-video@4.0` | Higgsfield | Krea |
|---|---|---|---|---|---|
| Duration | 3–30 s, 1 s steps, default 10 [V] | 3–30 s, default 5 [V] | 3–30 s, default 10 [V] | 3–30 s [V] | 3–30 s, default 5 [V] |
| Resolution | 720p / 1080p / 4K; HDR coming [V] | 720p / 1080p, default 1080p; 4K "coming soon" [V] | 720p / 1080p or width×height [V] | 720p / 1080p [V] | 720p / 1080p; "4K not on Krea" [V] |
| Aspect | 21:9, 16:9, 1:1, 9:16, Auto (default); with keyframes, follows first keyframe [V] | T2V: 16:9 (default), 9:16, 1:1, 21:9. Ref2V adds `auto`. I2V: no field, follows start image [V] | 16:9, 1:1, 9:16; ~21:9 via 2200×940 (1080p) / 1460×624 (720p); else follows input [V] | Auto, 21:9, 16:9, 9:16, 1:1 [V] | 16:9, 9:16, 1:1, 21:9 [V] |
| Prompt | ≤8,000 tokens [V] | `prompt` ≤26,000 chars; `multi_prompt` shot 1–512 chars, 1–30 s (default 5) [V] | `positivePrompt` 1–26,000 chars; non-ASCII budget E/26000 + N/11000 ≤ 1 [V] | ≤8,000 tokens [V] | cites 8,000 tokens [V] |
| Images | ≤10, ≤30 MB, ratio 2:5–5:2 [V] | ≥300×300 px, ≤30 MB, ratio 0.40–2.50; ≤10 incl. frame images [V] | ≤10 across frame + reference images; ≤15 files total [V] | 10 [V] | ≤9 [V] |
| Videos | ≤5, 3–30 s each, ≤30 s total, ≤300 MB [V] | Ref video 3–30 s, ≥700 px, 23.9–60.05 fps, ≤30 MB each; element video 3–8 s, ≤300 MB; edit source 700–4553 px, ≤300 MB [V] | ≤5, ≤30 s total [V] | 5, ≤30 s [V] | ≤5, ≤30 s [V] |
| Audio | 2-channel stereo; audio INPUT is voice profiles only [V] | no `generate_audio` field in v4 [V] | no audio parameter; voices via `elements.voices` [V] | stereo [V] | — |
| Negative / CFG | not documented in UI [unverified] | none [V] | none [V] | not documented [unverified] | — |
| Output fps | unpublished | unpublished (23.9–60.05 is the INPUT bound) | unspecified | — | — |
| Output format | — | — | MP4, WEBM, MOV [V] | — | — |

Rules from the table:
- 4K exists only on kling.ai. Every third-party host checked caps 4.0 at 1080p [V]; plan an upscale for 4K API delivery [R/I].
- On fal I2V, set aspect by cropping the start image; there is no aspect field.

## 5. Host schemas and access routes

### 5.1 Access status (2 Nov 2026)

| Route | Status | Notes |
|---|---|---|
| **kling.ai** | Live, "fully available now" [V PR] | Only route with 4K. Omni Reference, Keyframes, Edit [V]. Canvas/Agent tools and old klingai.com redirect [unverified] |
| Kling Open Platform API | 4.0 "available soon to enterprise customers and developers" [V PR] | Docs client-rendered, unread. Legacy endpoints expose `negative_prompt`, `cfg_scale`, `camera_control` [V ComfyUI] |
| Kling MCP / CLI | [unverified] (absent from PR) | — |
| **fal.ai** | Playground + fal Agent live; API "coming soon" as of 21 Oct, though `https://fal.run/kling/v4/...` schemas are published [V]; GA on 2 Nov [unverified] | Test a call before scripting a pipeline |
| **Higgsfield** | Live, blog 20 Oct 2026 [V] | T2V, I2V, first/last, multi-keyframe, Omni Reference, edit; 720p/1080p. Credit pricing self-contradicts (table vs FAQ) [V]. Reference syntax undocumented [unverified] |
| **Runware** | Live, AIR `klingai:kling-video@4.0` [V] | Tokens `<<<image_1>>>` / `<<<video_1>>>` in array order; only first and last frames can be pinned, middle images spread evenly [V] |
| **Krea** | Live [V] | ≤9 images, ≤5 videos (≤30 s). End frame requires a start frame and cannot be combined with references. Max 1080p [V] |
| Adobe Firefly | 4.0 and 4.0 Flash "coming soon" [V PR quoting Adobe] | — |

### 5.2 fal v4 endpoints (OpenAPI downloaded 2 Nov 2026) [V]

Endpoints: `kling/v4/text-to-video`, `kling/v4/image-to-video`, `kling/v4/reference-to-video`, `kling/v4/video-to-video/edit`. None has `negative_prompt` or `cfg_scale`; none has `generate_audio`.

**`kling/v4/image-to-video`**
- Required `start_image_url`. Optional `end_image_url`, `middle_image_urls` (≤8, ordered list), `duration` 3–30 (default 5), `resolution` 720p | 1080p (default 1080p).
- `prompt` (≤26,000 chars) OR `multi_prompt` (list of `{prompt 1–512 chars, duration 1–30}`; total duration = sum of shots).
- No `aspect_ratio`: follows the start image.

**`kling/v4/reference-to-video`**
- `image_urls` ≤10 (@Image1…), `video_urls` ≤5 (@Video1…), `voice_ids` ≤3 (@Voice1…).
- `elements` ≤7 (@Element1…): each = frontal image + 1–3 extra views, OR a 3–8 s video; optional voice; ≤3 video elements, ≤3 with a voice.
- Optional frame fields `start_image_url`, `middle_image_urls` (≤8), `end_image_url`, all counting toward the 10-image cap.
- `aspect_ratio`: `auto`, `16:9` (default), `9:16`, `1:1`, `21:9`.

**`kling/v4/video-to-video/edit`**
- Required `video_url` (3–30 s, = @Video1) and `prompt`.
- Optional `image_urls` (@Image1…), `video_urls` ≤4 (@Video2…), `elements` ≤7 (video elements allowed), `voice_ids` ≤3.
- `duration` 3–30, defaults to source length; `resolution` 720p | 1080p.
- Source + reference + element videos together ≤30 s.

**fal pricing [V]:** standard $0.157/s (720p), $0.235/s (1080p). Runs with video input (ref2v with video refs or video elements, and edit): $0.094/s (720p), $0.141/s (1080p), billed on input + output, minimum 2× output.

### 5.3 Runware [V]
Limits in §4. `frameImages` and `referenceImages` can share one request (10-image cap). No `negativePrompt`, `CFGScale` or audio parameter. Keyframes guide tokenises frame images as `<<<image_N>>>` in array order. Edit pattern: "Edit `<<<video_1>>>`".

### 5.4 Legacy fal schemas [V]

| Item | 2.5 Turbo Pro | 2.6 Pro | 3.0 V3 Pro | 3.0 Omni O3 ref2v |
|---|---|---|---|---|
| Duration | 5 or 10 s | 5 or 10 s | 3–15 s | ≤15 s |
| Prompt | ≤2,500 chars | ≤2,500 chars | ≤2,500 chars | ≤2,500 chars |
| Aspect (T2V) | — | 16:9, 9:16, 1:1 | 16:9, 9:16, 1:1; no resolution field | — |
| Audio | no field | `generate_audio` default true | single-channel | `generate_audio` default false |
| `negative_prompt` | ≤2,500, default `"blur, distort, and low quality"` | same default, T2V + I2V | same default, T2V + I2V | absent |
| `cfg_scale` | 0–1, default 0.5 | T2V default 0.5; I2V absent | default 0.5 | absent |
| Multi-shot | — | — | `multi_prompt[]` `{prompt, duration 1–15}`; `shot_type` `customize` (default) / `intelligent`; prompt and multi_prompt mutually exclusive | — |
| Other | — | voice tokens `<<<voice_1>>>`; start/end frame | up to 6 shots [R] | images + elements ≤4 |

ComfyUI / Kling API legacy nodes: `negative_prompt` ≤500 chars; `cfg_scale` 0–1, default 0.75, "Higher values make the output more closely follow the prompt" [V].

## 6. Reference syntax

| Token | Meaning | Hosts |
|---|---|---|
| `@Image1…@Image10` | Reference images in upload / `image_urls` order | kling.ai, fal [V]; Higgsfield assumed [unverified] |
| `@Video1…@Video5` | Reference videos; in edit, `@Video1` = the source clip, extras start at `@Video2` | kling.ai, fal [V] |
| `@Element1…@Element7` | Saved/defined elements (multi-view image set or 3–8 s video, optional voice) | kling.ai, fal [V] |
| `@Voice1…@Voice3` | Voice profiles | kling.ai, fal [V] |
| `<<<image_1>>>`, `<<<video_1>>>` | Same roles, array order | Runware [V] |
| `<<<voice_1>>>` | Voice token | fal 2.6 [V] |
| "the first frame", "the last frame", "keyframe 2" | Frame images passed as fields | All hosts (plain words) [I] |

Rules:
- Give every token an explicit role on its own line: "@Image1 defines ___; preserve its ___." [V structure].
- Use "only" to limit what a reference video carries: "use @Video1 only for the camera path, pacing and massing" (Runware's documented pattern: reference only the camera path and pacing) [V].
- Name frame images in plain words ("the first frame", "the last frame") unless the host documents a token for them. Whether `@Image1` resolves to the start frame on fal I2V is [unverified]; the plain-word form works everywhere.
- Ask which host the prompt is for; if unknown, default to `@` syntax [I].
- Edit prompts start with "Edit @Video1." The word *Edit* is required; "Reference @Video1" may trigger reference-based generation instead [V].

## 7. Multi-shot: Smart Storyboard and multi_prompt

- **4.0:** Smart Storyboard / multi-shot is ON by default [V]. Control it with explicit timed beats. fal `multi_prompt` shot = `{prompt 1–512 chars, duration 1–30}`, total = sum [V].
- **3.0 / O3:** ≤6 shots per output [R]; fal `multi_prompt[]` `{prompt, duration 1–15}`, `shot_type` `customize` | `intelligent`; `prompt` and `multi_prompt` cannot both be sent [V]. Kling's camera blog describes Omni multi-shot control of shot duration, shot size, perspective, narrative content and camera movement [V]; "Automatic/Custom" UI labels [unverified].
- **Continuity:** define the setting first, label shots, and repeat lighting, environment and subject descriptions at each shot change [R: once attributed to Kling, not re-located]. For architecture, repeat the weather and material text too [I].
- **Single move:** write "one continuous take from 0 s to N s" so the storyboard default does not insert cuts [I].
- **Competition film pattern:** establishing wide → material detail → human-scale moment, with identical light and weather text in each shot; keep each fal shot ≤512 chars (count them) [I].

## 8. Official prompt formula and architectural template

### 8.1 Kling's own formulas [V]
- **Prompt Guide (7 Aug 2026):** Subject → Action → Scene → Camera → Lighting → Mood. "Treat this as a writing framework for clearer scene direction." "Camera direction works best when it names what the viewer will see."
- **Inside Kling 4.0:** Subject + Action + Setting + Camera + Lighting + Pacing + Sound, under "Write the Prompt Like Shot Direction".
- **4.0 Omni Reference structure (User Guide):**
  1. Asset Roles: "@Image1 defines ___; preserve its ___."
  2. Overall Settings: "Scene and texture: ___; visual style: ___; camera tone: ___."
  3. Sequence of Events: "0–X s: ___ (visuals + action + emotion)".
  4. Audio: dialogue/voice-over, ambient, music, SFX.
- **Language:** "Use descriptive language and minimize abstract terms and negative instructions." Replace abstract terms ("cinematic feel") with concrete lighting, materials and composition.
- **I2V:** treat the input image as an anchor; identity, layout and text carry over, so describe only what changes. Re-describing the still can make it drift [V Krea citing Kling; fal 3.0 guide].
- **Keyframes (30 Sep 2026):** "Keyframes show the important moments. The prompt explains how the video moves between them." Write timeline segments (e.g. 0–5 s, 5–12 s, 12–20 s); make changes "deliberate and easy to understand"; "If nothing important changes, you probably do not need another keyframe."
- **Large state changes (day → night):** two clips, or keep the end keyframe close in time [V Krea citing Kling].
- **Last frame production:** "Make the last frame an edit of the first" [V Runware]. For arch-viz, render both from the same scene file and camera rig [I].

### 8.2 Architectural template for Kling 4.0 [I]

```text
[ASSET ROLES]  The first frame is the finished design; preserve its architecture, materials and composition exactly.
               @Image2 defines the timber cladding and glazing detail.   (Omni Reference / hosts that accept both)
[SETTING]      Place, building type, 3–5 materials as systems (material, finish, joint, module, weathering), season, time, weather.
[CAMERA TONE]  Lens feel, height, stabilisation, ONE primary move, speed word, continuous take.
[TIMELINE]     0–Xs: … ; X–Ys: … ; final beat / hold.
[LIGHT]        Source, direction, colour temperature, quality, what it reveals in the material.
[STABILITY]    Rigid geometry, true verticals, textures fixed to surfaces, coherent reflections.
[SOUND]        Diegetic ambience layers only.
```

Order of priority when trimming: asset roles > camera > timeline > stability > light > setting > sound. In I2V, trim SETTING hardest (the image already carries it).

## 9. How Kling reads camera vocabulary

### 9.1 Kling-documented terms [V]
- Moves: push in / push-in, pull back / pull-back, pan left/right, tilt up/down, track forward, tracking shot, orbit slowly, orbital shot, static camera, zoom, dolly, roll, crane movement, Steadicam, gimbal, drone-like aerial viewpoint, handheld documentary style, handheld shoulder rig, 360-degree spins, long takes.
- Framing: extreme close-up, close-up, medium close-up, full body shot, wide shot, establishing wide shot, low angle.
- Sources: Camera Control blog (13 Aug 2026), Prompt Guide, AI Camera guide (26 Jun 2026), 4.0 User Guide, press release.
- Usable film terms not found in Kling pages [unverified as Kling-documented]: whip pan, rack focus, overhead, macro, locked camera, dolly-in tracking shot, rule of thirds / centred composition.

### 9.2 Rules Kling states [V]
- "One main move per shot is usually better."
- Contradictions send mixed signals ("Static camera with fast push-in and orbit movement").
- Push-in pattern: "Camera slowly pushes in on [subject] to emphasize [detail or emotion]." Stability pattern: "Slow, stable pan left across [scene]…"
- "A pull-back needs a clear starting subject and a clear revealed environment." "Tilt shots need strong vertical structure." Façades and atria satisfy both [I].
- "A push-in on a still subject is easier than a push-in on a fast-moving subject." Buildings are ideal subjects [I].
- Speed words: slow, slowly, smooth, steady, stable, natural speed. Pacing table (vendor guidance): ultra-slow 2–3 s per movement; slow and deliberate 5–8 s; moderate 3–5 s; quick snap 1–2 s.
- 4.0 claims tracking and orbiting that "better preserve subject structure, spatial relationships, and motion continuity" (vendor claim, untested).
- In 4.0, camera control is prompt-led plus reference video ("pacing, shot composition, and camera movement"). Master Shots presets (e.g. "Move Forward and Zoom Up") are called "more stable than manual prompts" (vendor claim); the Aug 2026 camera blog lists no 3.0 presets.
- The 4.0 handheld examples ask for movement unlike "mechanical, rail-mounted" or "mechanically perfect" rigs [V]. For architecture, request the opposite positively: smooth gimbal, dolly, slider or stabilised drone [I].

### 9.3 Architectural phrasing for Kling [I, built on Kling's terms]

| Intent | Kling-friendly phrasing |
|---|---|
| Hero approach | "slow, steady dolly push-in at eye level toward the entrance, constant speed, single continuous take" |
| Context reveal | "camera pulls back slowly from the bronze door pull to reveal the full façade and the plaza" |
| Façade height | "smooth tilt up from the plinth to the parapet, verticals held perfectly straight" |
| Massing study | "slow 90-degree orbit around the building at a constant 30 m radius, drone-like aerial viewpoint, horizon level" |
| Rising establishing | "crane rise from ground level up over the boundary wall, revealing the courtyard" |
| Lateral façade read | "lateral tracking shot gliding parallel to the façade at walking pace, bays passing evenly" |
| Interior walkthrough | "smooth gimbal move forward through the corridor at slow walking pace, camera at 1.6 m eye height" |
| Locked plate | "static camera on a tripod, perfectly still frame; only light, shadows and clouds move" |
| Detail | "extreme close-up, slow slide across the board-marked concrete, shallow depth of field" |
| Rack focus [unverified] | "rack focus from the rain-beaded glazing in the foreground to the lit interior behind" |

### 9.4 Legacy `camera_control` (API, 1.x) [V ComfyUI]
- `camera_control_type`: `simple` (custom), `down_back`, `forward_up`, `right_turn_forward`, `left_turn_forward`.
- Custom axes: `horizontal_movement`, `vertical_movement`, `pan` (default 0.5), `tilt`, `roll`, `zoom`; at least one non-zero.
- "Only supported in pro mode with the kling-v1-5 model at 5-second duration." It is NOT a 4.0 feature; mention only for legacy work.

## 10. Negative prompts, CFG and positive equivalents

### 10.1 Field availability

Legacy fields (ComfyUI / Kling API ≤500 chars and `cfg_scale` default 0.75; fal 2.5 Turbo, 2.6, V3 with default `"blur, distort, and low quality"`; O3 absent): see §5.4 [V].

| Model / host | `negative_prompt` | `cfg_scale` |
|---|---|---|
| **4.0 (fal, Runware)** | **absent** [V] | **absent** [V] |
| 4.0 (kling.ai UI, Higgsfield) | undocumented [unverified] | undocumented [unverified] |

Kling's negative-prompts blog body did not render; claims about its contents are [unverified].

### 10.2 Policy
- Kling: "Negative prompts can increase the likelihood of errors"; "Describe what you want to see directly" [V]. Its own rewrite: a face-hiding instruction becomes "The element is shown in profile while talking on the phone" [V].
- Kling names two "truly necessary" negatives: subtitles and background music [V]. Handle both positively: a sound line of diegetic ambience only, plus "a clean photographic image showing only architecture, landscape and people"; use UI toggles where they exist [I].
- Kling's own 4.0 example prompts are full of "No cuts…", "No text overlays…", "Do not add any new sounds" lines [V]. Convert every such pattern to the positive target; do not copy them.
- Legacy fal endpoints (2.5, 2.6, V3): leave `negative_prompt` unauthored and tell the user the host default `"blur, distort, and low quality"` applies unless they send an empty string [V].
- Legacy `cfg_scale`: suggest 0.6–0.75 for architecture (tighter adherence to described geometry) [I]. Kling does not state this, and ComfyUI's default is already 0.75; test it.
- Krea's summary of Kling's 14 Oct guide repeats the positive-description stance [V].

### 10.3 Failure → positive conversion table

| Intent / failure | Positive phrasing for Kling |
|---|---|
| Building warps or morphs | "the building stays rigid and dimensionally constant, every mullion, floor slab and column holding its exact position and proportion for the full shot" |
| Bent verticals | "architectural camera with perfectly vertical verticals, two-point perspective held level, horizon dead flat" |
| Shake or drift | "slow, steady, stabilised camera on a single smooth path at constant speed" |
| Unwanted cuts / dissolves (Smart Storyboard) | "one continuous take from the first frame to the last" ("native 30-second generation for long takes" [V]) |
| Background music | "Sound: natural diegetic ambience only: wind across the roof edge, distant gulls, soft footsteps on limestone" |
| Subtitles, text, watermark | "a clean photographic image showing only architecture, landscape and people" |
| Melting glass, wobbling reflections | "flat, planar glazing; reflections slide smoothly and coherently across each pane as the camera moves, true to the sky and surrounding trees" |
| Crowds morphing | "two figures walk calmly and steadily from left to right at the base of the façade, giving human scale" |
| Texture swimming / boiling | "materials stay crisp and fixed to their surfaces: board-marked concrete grain, oiled oak, brushed bronze, each texture locked in place as light moves across it" |
| I2V re-draws the start image | "The first frame is the finished design; keep its architecture, materials and composition exactly as shown." Then describe only the change [V principle] |
| Edit changes too much | "Keep everything else unchanged" (Kling's edit phrase) [V] |
| Reference video leaks content | "Use @Video1 only for the camera path and pacing" [V pattern] |
| Long-clip collapse | Shorter clips or more keyframes + "continuous, physically plausible motion"; Kling: early errors "grow into total chaos later" [V drift guide] |

## 11. Architectural workflows on Kling 4.0

| Workflow | Entry point / endpoint | When | Key rules |
|---|---|---|---|
| Text-to-video | Omni Reference (text only) / `text-to-video` | Mood, context, concept films; design need not match drawings | Fully detailed prompt (followed "faithfully") [V/I] |
| First frame (I2V) | Keyframes (1 image) [I] / `image-to-video` | Animate an approved render | Describe only motion and change; state preservation positively; one move; 5–10 s drafts (30 s allowed, drift compounds) [V/R]; fal aspect follows image |
| First + last frame | Keyframes (2) / `image-to-video` + `end_image_url` | Arch-viz workhorse: short moves between two render positions, empty → furnished, day → blue hour, construction reveals | Render both from the same scene and rig with matched light; Kling interpolates "a smooth path between them" [V]; keep frames close in time/position; split big jumps into two clips [V]. Not on Flash [V]. Krea: excludes references |
| Multi-keyframe | Keyframes (≤10) / `middle_image_urls` ≤8 | Walkthroughs along a known camera path | 4.0 full only. Timing comes from the prompt timeline; Runware pins only ends and spreads middles evenly [V]. Add a keyframe only where the visual state must change [V]. Runware example: corridor → bright room → sunset balcony, 3 stills, 12 s, 0–4/4–8/8–12 s, "One continuous gimbal shot" [V] |
| Omni Reference: white-model / depth path | Omni Reference / `reference-to-video` | Exact camera path from the 3D model, finish from renders | Kling 4.0 officially accepts white-model and depth-map videos to guide "camera movement, and pacing" [V: PR, Inside 4.0, fal]; fal's example opens "Preserve the movement and camera timing of the supplied white-model video…" [V]. Export a 3–30 s grey-box or depth flythrough (fal: ≥700 px each side, 23.9–60.05 fps, ≤30 MB) as @Video1; hero renders / material boards as @Image1–@Image4; state "use @Video1 only for camera path, pacing and massing; take materials, light and finish from @Image1–@Image3" [I]. fal video-input pricing applies. kling.ai: cannot add Keyframes [V]; fal / Runware: a start frame can join the same call [V schema; behaviour untested] |
| Elements | Omni Reference / `elements` | A building, façade module, furniture piece or figure recurring across clips | Build from multi-view renders of the same object: frontal image + 1–3 views, or a 3–8 s video; ≤7, ≤3 video elements |
| Edit | Omni Reference edit / `video-to-video/edit` | Re-light, re-style, add/remove elements in a finished clip | "Edit @Video1. [change]. Keep everything else unchanged." [V]. Listed types: add element, replace characters and scenes, replace multiple characters, remove element, change style; also "camera angles and movements… backgrounds" [V]. Relighting and cladding swaps not listed: expect them via style/scene replacement [I]. fal: duration 3–30 s (default source length), source + refs ≤30 s |
| Multi-shot | Smart Storyboard / `multi_prompt` | Competition-film sequences | §7 |
| Draft → final | 4.0 Flash → 4.0 | Test camera and timing cheaply | Flash ≤20 s, 720p, first frame / text only [I] |
| Long films | Stitched segments | Long sequences where drift compounds | Stitch 5–10 s segments sharing end/start frames, or use keyframes [I] |

## 12. Strengths and weaknesses for architecture

| Topic | Assessment |
|---|---|
| Rigid geometry | 4.0 claims better "subject structure, spatial relationships" [V claim]; no independent test. Most reliable with first+last or keyframes plus slow single moves [R] |
| Slow camera | Push-in, pan, slow tracking work well; spirals and acrobatic paths fail [R]. One move per shot [V] |
| Drone | Best one move at a time with a strong start image [R]; Kling's arch-viz showcase advertises "elegant drone movements across coastal residences" (Video 3.0) [V] |
| Glass and reflections | Emergent; specify planar, coherent reflections and slow moves [R/I] |
| Material close-ups | Practitioners still render extreme close-ups and dimension-critical shots [R]; describe material and light concretely [V] |
| People as scale | Simple, secondary, calm single-direction walks [R/I] |
| Long durations | 30 s native, but early errors compound [V]; keyframes or stitched segments [I] |
| Resolution | 4K only on kling.ai; API 1080p; HDR coming [V] |
| Audio | Native stereo; music/SFX generated from visuals; audio input = voice profiles only [V]. Suits wind, rain, room tone, footsteps [I] |
| Overall fit | Concept, competition and mood films; traditional rendering for dimension-critical work [R] |

## 13. Quick rules

1. Target 4.0; Flash for ≤20 s 720p drafts (no start+last, no multi-keyframe); legacy only on request.
2. Identify the workflow first: T2V, first frame, first+last, multi-keyframe, Omni Reference, Edit, multi-shot. On kling.ai, Keyframes and Omni Reference are separate tasks; on fal / Runware, frame fields and references can share a call (untested, all count toward the 10-image cap).
3. Emit tokens in the host's syntax: `@Image1` (kling.ai, fal), `<<<image_1>>>` (Runware); name frames in plain words.
4. Open Omni Reference prompts with an asset-role line per token; limit reference videos with "only".
5. In I2V, describe change and motion, then a positive preservation line; leave the image's content to the image.
6. One main camera move per shot, with a named subject, a speed word and "one continuous take" (Smart Storyboard is on by default).
7. Write time-ranged beats for any clip over 5 s, matching keyframe order; keep each fal `multi_prompt` shot ≤512 chars and the shot durations summing to the total.
8. Describe materials as systems (material, finish, joint, module, weathering, light response) and light as source + direction + colour temperature + quality.
9. End with a stability line (rigid geometry, true verticals, fixed textures, coherent reflections) and a diegetic-only sound line.
10. Positive phrasing only; 4.0 has no negative or CFG field. On legacy fal, leave `negative_prompt` unauthored and flag the server default.
11. Edit prompts start "Edit @Video1." and end "Keep everything else unchanged."
12. Keep first+last frames close in time and camera position; split day-to-night into two clips.
13. Never offer 4K via APIs, HDR, 2-minute extension or Firefly as current.

## 14. Example prompts (Kling 4.0, positive-only, paste-ready)

Frame images are named in plain words; `@` tokens are used only for Omni Reference assets. On Runware, swap to `<<<image_1>>>` / `<<<video_1>>>`.

### 14.1 Text-to-video: landscape winery approach
Kling 4.0 · T2V · 12 s · 16:9 · 1080p

```text
Aerial drone shot flying slowly and steadily forward at 40 m above a terraced vineyard toward a rammed-earth winery built into the hillside.
Scene and texture: the winery walls are rammed earth in 150 mm horizontal lifts of ochre, rust and pale sand, each compaction line crisp, the arrises slightly rounded and weathered; a thin cantilevered roof of dark weathering steel floats above a 40 m reflecting pool of still black water.
Camera tone: stabilised drone with a 24 mm wide lens, one continuous forward path at constant gentle speed, horizon level, verticals true.
0–6s: the camera glides over the vine rows, the winery small and centred in frame, mist lifting off the valley floor below.
6–12s: the building grows in frame; the reflecting pool mirrors the steel roof edge and the pale morning sky.
Light: low early-morning sidelight from frame right at 4000K, raking across the earth wall so every compacted layer casts a fine shadow line; the steel roof soffit stays in cool shade.
The building stays rigid and crisply defined, every lift line and roof edge holding its exact position as it grows in frame.
A clean photographic image showing only landscape and architecture.
Sound: morning breeze through the vines, distant birdsong, a faint trickle of water at the pool edge.
```

### 14.2 First frame: hero push-in on a concert hall
Kling 4.0 · I2V (first frame) · 10 s · aspect from start image · 1080p

```text
The first frame is the finished design: keep its architecture, materials and composition exactly as shown.
Camera tone: architectural camera with a 35 mm lens at 1.6 m eye height, verticals perfectly straight, one slow, steady dolly push-in toward the main entrance at constant speed, one continuous take for the full 10 seconds.
0–6s: the camera glides forward across the wet granite plaza; reflections of the deep-blue sky slide smoothly and coherently across each flat glass pane between the bronze mullions.
6–10s: the push-in eases to a gentle stop under the entrance canopy; two figures in dark coats walk calmly into the warm foyer, giving human scale.
Light: cool 7000K blue-hour sky, warm 2700K foyer light spilling through the glazing and pooling on the wet granite, the soft skylight picking out the board-marked grain and tie-hole grid of the white concrete.
The building stays rigid and dimensionally constant; every mullion, slab edge and concrete board line holds its position.
Sound: light rain on stone, a distant traffic hush, footsteps on wet granite.
```

### 14.3 First + last frame: drone reveal of a coastal house
Kling 4.0 · I2V (first + last frame) · 8 s · aspect from start image · 1080p

```text
Begin exactly on the first frame and arrive exactly on the last frame.
The camera rises smoothly as a stabilised drone with a 24 mm wide lens, moving up and back from the cedar-clad gable to reveal the whole house on the granite headland above a calm grey-green sea, horizon held dead level, one continuous path at constant gentle speed.
Late-afternoon sun from camera left rakes across the vertical cedar boards, silvered to soft grey on the weather side, and across the standing seams of the zinc roof at 500 mm centres; long soft shadows stretch over the heather.
The house remains perfectly rigid, its roof pitch, window openings and chimney fixed in exact proportion throughout.
Sound: steady sea wind, waves breaking softly below, a single gull.
```

### 14.4 Multi-keyframe: interior walkthrough
Kling 4.0 · Keyframes (4 stills) · 20 s · aspect from first keyframe · 1080p

```text
Four keyframes in order: entrance gallery (first frame), living-space threshold (keyframe 2), double-height living space (keyframe 3), garden glazing (last frame).
One continuous gimbal shot with a 24 mm lens at 1.6 m eye height, smooth slow walking pace, verticals true.
0–6s, keyframe 1 to 2: the camera moves forward along the entrance gallery lined in vertical oiled-oak boards with shadow-gap joints; morning light through the clerestory stripes the polished terrazzo floor.
6–13s, keyframe 2 to 3: the camera turns gently right into the double-height living space; the hand-trowelled lime-plaster wall glows with soft bounced daylight, its subtle cloudy texture visible.
13–20s, keyframe 3 to 4: the camera glides toward the floor-to-ceiling glazing and settles on the view of the birch garden, the frame holding still for the final second.
Oak grain, plaster texture and satin-brass fittings stay crisp and fixed to their surfaces as the light moves across them.
Sound: quiet room tone, soft footsteps on terrazzo, birdsong through an open window.
```

### 14.5 Omni Reference: white-model camera path, finish from renders
Kling 4.0 · Omni Reference / fal `reference-to-video` · 15 s · 21:9 · 1080p

```text
@Video1 is a white-model flythrough: use it only for the camera path, pacing and building massing.
@Image1 defines the finished façade: charred-timber cladding in 125 mm vertical boards with brushed-steel window reveals; preserve its board rhythm and reveal depth.
@Image2 defines the landscape and light: autumn larch forest, low golden sun at 4pm, light mist in the valley.
Preserve the movement and camera timing of @Video1 exactly, re-surfacing its plain white geometry with the materials of @Image1, set in the landscape and light of @Image2.
Camera tone: ultrawide 18 mm architectural cinematography, horizon level, verticals straight, one continuous take.
0–8s: the camera follows the @Video1 path along the forest edge; the charred boards show deep alligator-crack texture catching the low sun.
8–15s: the camera settles facing the long elevation; the steel reveals hold thin crisp highlights and the glazing reflects the golden larches.
The building holds the exact massing of @Video1 throughout, every board and reveal fixed in place.
Sound: forest wind, a distant stream, dry leaves underfoot.
```

### 14.6 Multi-shot competition sequence
Kling 4.0 · fal `multi_prompt` (3 shots, each ≤512 chars) · 6 + 4 + 5 = 15 s · 16:9 · 1080p

```text
Shot 1 (6s): Establishing wide shot. A library pavilion of cross-laminated spruce panels and a pleated copper roof sits in a city park at golden hour, low sun from the west, long tree shadows. Static camera on a tripod, 24 mm lens, perfectly still frame, verticals straight; only clouds and leaves move.

Shot 2 (4s): Extreme close-up on the copper roof edge and spruce soffit, same low golden west sun. A slow lateral slide reveals the patina gradient from bright copper to soft brown along each folded seam, and the crisp CLT grain, 100 mm macro lens, shallow depth of field.

Shot 3 (5s): Medium-wide eye-level shot inside the reading room, same golden west light streaming through vertical spruce fins at 300 mm centres. A slow 35 mm push-in as a reader turns a page at a long oak table; dust drifts in the sunbeams.
```

Paste each shot into its own `multi_prompt` entry with the stated duration; the repeated light text holds continuity [I/R].

### 14.7 First + last frame: locked-camera day to dusk
Kling 4.0 · I2V (first + last frame) · 10 s · aspect from start image · 1080p

```text
Begin exactly on the first frame and arrive exactly on the last frame. Static camera on a tripod with a 40 mm lens, verticals straight, the frame perfectly still for the full shot.
Over ten seconds the overcast afternoon deepens smoothly into blue hour: the sky shifts from pale grey to deep cobalt, the interior pendant lights warm up one by one to a 2700K glow, and the soft-red Flemish-bond brickwork with recessed lime mortar joints darkens gently toward silhouette.
The brickwork, steel window frames and roofline remain exactly in place throughout.
Sound: city ambience settling into evening, a tram passing in the distance.
```

If this drifts, split at the overcast-to-dusk midpoint into two clips (Kling's advice for large lighting jumps) [V].

### 14.8 Video edit: re-light a finished clip
Kling 4.0 · Omni Reference edit / fal `video-to-video/edit` · duration = source · 1080p

```text
Edit @Video1. Change the lighting to a clear winter morning: low 3500K sun from the east, long cool-blue shadows across fresh snow lying on the terraces and roofs, crisp air with a faint low mist over the ground.
Keep everything else unchanged: the camera movement, the building geometry, every material and the people.
```

## Sources

Primary (re-read 2 Nov 2026 unless noted)
- Kling 4.0 User Guide (26 Oct 2026): https://kling.ai/quickstart/kling-4-model-user-guide
- Kling 4.0 Multiple Keyframes guide (30 Sep 2026): https://kling.ai/blog/kling-4-multiple-keyframes-guide
- Inside Kling 4.0: https://kling.ai/blog/kling-4-ai-video-model
- Kling 4.0 vs 3.0: https://kling.ai/blog/kling-4-vs-3
- Press release 16 Oct 2026: https://www.globenewswire.com/news-release/2026/10/16/3382768/0/en/kling-ai-officially-launches-next-generation-kling-4-0-raising-the-bar-for-professional-grade-video-models.html (read via https://finance.yahoo.com/technology/ai/articles/kling-ai-launches-kling-4-105300062.html)
- Kling AI Prompt Guide (7 Aug 2026): https://kling.ai/blog/kling-ai-prompt-guide
- Kling Camera Control Guide (13 Aug 2026): https://kling.ai/blog/kling-ai-camera-control-video-guide
- Kling AI Camera: Angles & Movements (26 Jun 2026): https://kling.ai/blog/ai-camera-control-movement-prompts-guide
- Kling Drift and Consistency guide (3 Jul 2026): https://kling.ai/blog/fix-ai-video-drift-consistency-guide
- Kling VIDEO 3.0 vs Omni 3.0 (3 Jul 2026): https://kling.ai/blog/kling-v3-vs-o3-comparison-guide
- Kling Negative Prompts blog (body did not render): https://kling.ai/blog/kling-ai-negative-prompts-fix-video-distortion
- Kling Release History (client-rendered, empty): https://kling.ai/release-note/release-history
- Kling arch-viz showcase: https://kling.ai/explore/architectural_visualisation
- fal v4 llms.txt: https://fal.ai/models/kling/v4/image-to-video/llms.txt · https://fal.ai/models/kling/v4/reference-to-video/llms.txt · https://fal.ai/models/kling/v4/video-to-video/edit/llms.txt · https://fal.ai/models/kling/v4/text-to-video/llms.txt
- fal OpenAPI schemas: https://fal.ai/api/openapi/queue/openapi.json?endpoint_id=kling/v4/image-to-video (also v4 reference-to-video, text-to-video, video-to-video/edit; `fal-ai/kling-video/v3/pro/*`, `o3/pro/reference-to-video`, `v2.6/pro/*`, `v2.5-turbo/pro/image-to-video`)
- fal Kling 4 page (21 Oct 2026): https://fal.ai/kling-4
- Runware Kling 4.0: https://runware.ai/docs/models/klingai-video-4-0 · keyframes guide: https://runware.ai/docs/models/klingai-video-4-0/guides/keyframes · reference videos guide: https://runware.ai/docs/models/klingai-video-4-0/guides/reference-videos
- Higgsfield (20 Oct 2026): https://higgsfield.ai/blog/kling-4-0-on-higgsfield
- ComfyUI Kling nodes: https://docs.comfy.org/built-in-nodes/KlingCameraControlI2VNode · https://docs.comfy.org/built-in-nodes/partner-node/video/kwai_vgi/kling-camera-controls.md

Secondary
- fal Kling 4 prompting guide: https://fal.ai/learn/devs/kling-4-prompting-guide · fal Kling 3.0 prompting guide (5 Feb 2026): https://blog.fal.ai/kling-3-0-prompting-guide/
- Krea Kling 4.0 prompt guide: https://www.krea.ai/de/models/kling-4/prompt-guide
- Wikipedia, Kling AI: https://en.wikipedia.org/wiki/Kling_AI
- Atlas Cloud, Kling 3.0 Turbo and Omni (17 Jun 2026): https://www.atlascloud.ai/pl/blog/guides/kling-3.0-turbo-kling-omni
- Practitioners (not re-read): https://www.aifire.co/p/ai-vs-render-farm-professional-archviz-workflow-2026 · https://rebusfarm.net/news/nuno-silva-insane-ways-to-use-nano-banana-pro-and-kling-for-interior-animations · https://www.rundiffusion.com/drone-flyovers
- Version history [R, not re-read]: Barchart 1.5: https://www.barchart.com/story/news/29812569/kling-ai-launches-game-changing-motion-brush-and-camera-movements-features-in-kling-15-model · Dzine 1.6: https://www.dzine.ai/tools/kling1.6/ · O1: https://www.barchart.com/story/news/36401393/kling-ai-launches-o1-the-industry-s-first-unified-multimodal-video-model-revolutionizing-content-creation-and-editing
