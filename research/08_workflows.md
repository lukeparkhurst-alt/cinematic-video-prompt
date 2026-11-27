# Research brief: reference, first-frame, keyframe and multi-reference workflows, and positive-only prompting for AI architectural video

Prepared 2026-11-02 for the SEEDANCE_PROMPT_EXPERT skill.

**Evidence labels**
- **[VERIFIED]**: a primary source, such as the vendor's own docs, API schema, research paper or the vendor's blog.
- **[REPORTED]**: a secondary source, such as an aggregator, a third-party API wrapper or a practitioner guide.
- **[INFERRED]**: my own synthesis or recommendation, not stated by any source.

---

## 0. Model status snapshot (as of Nov 2026)

| Model the user named | What actually exists | Key workflow facts |
|---|---|---|
| **Seedance 2.0** | ByteDance Seedance 2.0 and 2.0 Fast. Released in China in early February 2026 [VERIFIED, Seed paper page]. | **Inputs:** text, image, audio and video. **References:** up to 9 images, 3 videos and 3 audio clips. **Duration:** 4–15 s. **Resolution:** native 480p/720p [VERIFIED]. fal also offers 1080p and 4K, which is probably upscaled [REPORTED/INFERRED]. **API roles:** `first_frame`, `last_frame`, `reference_image`, `reference_video`, `reference_audio`. The input modes cannot be mixed [REPORTED, apiyi docs quoting the ModelArk error]. **Negative-prompt field:** none [VERIFIED on the fal schema]. |
| **Newer Seedance** | **Seedance 2.5**, launched around 31 July 2026 [REPORTED, TechNode]. | **Duration:** 4–30 s in one pass. **References:** up to 30 images, 10 videos and 10 audio clips per input [REPORTED]. **Frames:** `first_frame` and `last_frame` through `frame_images`. **Seed:** an integer parameter, with determinism not guaranteed. **Negative-prompt field:** none [REPORTED, OpenRouter schema]. |
| **"Kling 4"** | **Kling 4.0** is real. Launched 15 Oct 2026 after Kling 4.0 Flash early access from 28 Sep [REPORTED, from Kuaishou press coverage and Kling's own blog]. | **Duration:** 3–30 s. **Keyframes:** up to 10. **Omni Reference:** up to 15 assets in total (≤10 images, ≤5 videos totalling 30 s, ≤7 elements, voice). **Prompt:** up to 8,000 tokens [VERIFIED, Kling blog]. Omni can take wireframes, three-view sheets, **depth-map videos and white-model videos** [REPORTED, fal]. **API:** `negative_prompt` and `cfg_scale` are not supported for `kling-v4-0`, and Omni v4 does not accept start/end frames [REPORTED, useapi.net]. The official enterprise API was still described as "soon" [REPORTED]. |
| (Kling 3.0, still widely hosted) | Kling 3.0 Pro. | Takes `start_image_url`, `end_image_url`, `elements` (referenced as `@Element1`) and `multi_prompt` shots. Its `negative_prompt` field defaults to "blur, distort, and low quality", with `cfg_scale` 0.5 [VERIFIED, fal schema]. |
| **"FLUX 3 video"** | **FLUX 3 Video** from Black Forest Labs. Announced 23 Jul 2026, generally available on the BFL API 4 Aug 2026 [REPORTED]. The docs are live [VERIFIED]. | **Endpoint:** `POST /v1/flux-3-video`. **Modes:** `t2v`, `i2v` (keyframes), `v2v` (continuation) and `draft_enhance`. **Keyframes:** 1–10 images, or `[seconds, image]` pairs. **Duration:** 5–20 s (v2v 5–15 s). **Resolution:** hd/fhd/qhd/uhd. **Audio:** native. **Negative-prompt and seed fields:** none [VERIFIED, API reference]. **Related tools:** FLUX Video Edit is a separate tool. FLUX Video Upscale came out 19 Aug 2026 [REPORTED]. FLUX 3 Image (including Klein) has documentation pages [VERIFIED, llms.txt]. |
| Other references | Veo 3.1 (no confirmed Veo 4). Runway Gen-4.5 (no confirmed Gen-5). Runway Aleph 2.0 for editing. | Veo 3.1 takes up to 3 reference images ("ingredients") and first + `last_frame` [VERIFIED, Google Developers Blog]. Runway Gen-4.5 has image-to-video [REPORTED]. |

**Discrepancy to note in the skill [VERIFIED, two BFL pages].** The BFL cookbook ("Start a video from images") describes:
- `reference_images` (an "ir2v" mode);
- `frame_index` at 24 fps;
- a model ID of `flux-3-preview-high`.

The current API reference instead lists `keyframes` with `[seconds, image]` pairs and marks Omni Reference "coming soon". Treat the API reference as authoritative and the cookbook as preview-era.

---

## 1. Text-to-video vs image-to-video for architecture

**Rule of thumb [INFERRED, supported by the vendor statements below].** Architecture is a fidelity problem: a specific building with real geometry, materials and context. So:

| Use T2V when | Use I2V, first+last frame or references when |
|---|---|
| Mood studies, concept atmospherics, early competition "feeling" films | The design exists in Rhino, Revit, SketchUp, Blender or similar and must read correctly |
| Generic context shots: weather plates, landscape establishing shots, city texture, inserts (rain on a gutter, light across a generic concrete wall) | Facade rhythm, mullion spacing, structure, openings and massing must hold |
| Exploring camera language before committing to a design frame | Client, competition or planning deliverables, where a wrong window count is a failure |
| B-roll where no particular building has to appear | Material specificity matters: a named stone, timber species, panel joints |

- **What the vendors say about I2V.** BFL: "The source image sets the first frame; the prompt drives the motion" [VERIFIED]. With one keyframe, "the image appears pixel for pixel as the opening frame" [VERIFIED, cookbook].
- **How practitioners use AI video in arch-viz.** Seedance's own architecture guide positions it for atmosphere and mood. Precise technical communication stays with traditional renders [REPORTED].
- **Seedance strengths and restrictions.** RunDiffusion reports that Seedance 2.0 "is best suited to scenes and architecture." It also reports that realistic, identifiable human faces are blocked [REPORTED]. For architectural films, use distant or soft-focus figures, silhouettes, or crowds as texture.

---

## 2. First-frame (I2V) prompting

### 2.1 The rule: describe motion, camera and change over time

Every vendor that has written about this agrees:
- **Runway** (Gen-4/Gen-4.5 guides): effective image-to-video prompts "focus almost exclusively on motion". The guidance is to describe the motion of the scene rather than the elements already in the image [VERIFIED via search snippets of help.runwayml.com; the page itself returned 403].
- **BFL:** "Describe how the still should move, not what it looks like." With one keyframe, re-describing the image "invites the model to reimagine it" [VERIFIED, BFL overview and cookbook].
- **fal's Seedance 2.0 i2v schema:** the prompt is "describing the desired motion and action for the video" [VERIFIED].
- **Kling blog:** "Keyframes show the important moments. The prompt explains how the video moves between them" [VERIFIED].

### 2.2 How much to restate (identity and material anchoring)

Pure motion prompts work for simple scenes. In architecture the model may "improve" a facade during a camera move: it adds floors, smooths the panel rhythm or swaps materials. The workable middle ground [INFERRED, consistent with the Magic Hour and Emily2040 guides' "name what must stay unchanged" advice]:

1. **Anchor sentence (one, short).** Name the subject and its 2–4 defining, preservation-critical features in the words the image already supports. Example: *"The four-storey board-marked concrete gallery with its deep-set bronze window reveals"*. Do not re-describe composition, sky or the whole scene.
2. **Motion block (the bulk of the prompt).** Camera move, speed, path, and what changes in the world (light, weather, foliage, water, people, reflections).
3. **Constancy block (positive).** State what stays fixed as a desired state. Example: *"the building holds its exact geometry, proportions and material finishes throughout; verticals stay perfectly upright."*
4. **Look line (optional, brief).** Grade, lens character, film texture. Only add it if it matches the image. If it contradicts the image, the model either drifts or ignores it.

**Restate a feature when** it is likely to be re-rendered by parallax or newly revealed: a side elevation coming into view, roof edges, repeated modules. If the camera move reveals unseen faces of the building, supply another consistent view in a reference workflow. Magic Hour: "An orbit may reveal sides of a product that your photo doesn't show. Supply another consistent view" [REPORTED].

### 2.3 Aligning prompt to image (conflict avoidance)

[INFERRED from the Kling, BFL and Runway guidance plus the eachlabs failure analysis]
- **Light:** do not prompt "golden hour" over an overcast first frame unless the shot is a time-lapse transition. Describe the light the image has, then any change ("the overcast light slowly brightens as clouds thin").
- **Lens and framing:** a prompted "wide-angle" on a telephoto first frame forces a reinterpretation. Describe moves from the frame's actual framing, for example "slow push-in from this wide to a medium on the entrance".
- **Aspect ratio:** generate the still at the delivery aspect ratio. Cropping changes the implied camera path [REPORTED: Magic Hour, eachlabs]. Seedance and FLUX `aspect_ratio: auto` infer it from the image [VERIFIED].
- **Season and weather:** these must match the image or be described as a change.
- **Scale cues:** keep people, cars and trees in the prompt consistent with what is visible. New large objects tend to appear exactly where the prompt mentions them.

### 2.4 First-frame template

```
[Anchor] The {building/space} with {2–4 preservation-critical features}.
[Camera] The camera {one move} {direction} {speed}, {path detail}, ending {end framing}.
[World motion] {light change / weather / foliage / water / people as texture}.
[Constancy] The architecture stays rigid and true: straight verticals, crisp edges, consistent {material} texture and joint lines throughout.
[Look] {lens character, grade, film texture, matching the image}.
```

---

## 3. First + last frame (start and end keyframes)

### 3.1 Design principle: two frames of one take

Primary guidance:
- **BFL:** "Keep the two frames related — same subject, scene, or camera setup". "The wider the gap between start and end, the more freedom (and unpredictability) you hand the model" [VERIFIED]. For a start/end transition, "make the second still by editing the first, not by generating it independently. Otherwise the background and lighting drift" [VERIFIED, cookbook]. Two-keyframe pinning is "experimental", so "re-roll misses" [VERIFIED].
- **Kling:** do not overload one keyframe. Changing character, environment, product, angle, lighting and style at once "create[s] an unnecessarily difficult transition" [VERIFIED].

**Reachability checklist for architectural keyframe pairs** [INFERRED, built from the Magic Hour, eachlabs and BFL guidance]:

| Property | Requirement |
|---|---|
| Geometry | Identical model and identical design state. Render both frames from the same 3D file. |
| Lighting | Same sun position, sky and exposure. The exception is a deliberate time-of-day transition, and then the camera is locked. |
| Lens | Same focal length, or a change explained by one deliberate zoom. |
| Camera path | Describable as ONE move: dolly, truck, crane, orbit segment, push-in or pull-back. If you cannot name the move in five words, the pair is unreachable. |
| Parallax plausibility | The occlusions in the end frame must follow from the camera path. Foreground objects that block things in A must have moved logically in B. |
| Distance | Modest. Roughly ≤30–45° of orbit, or a dolly a few building-widths long, for 5–10 s [INFERRED]. Use longer durations for larger moves. |
| Aspect ratio | Both frames at the final delivery ratio [REPORTED]. |
| Only one variable | Camera motion **or** world change (light, season, construction stage). Not both. |

**Best practice for arch-viz: render both keyframes from the actual 3D camera animation.** Export frame 0 and frame N of a real camera path from Enscape, D5, Twinmotion, Unreal or Blender. The pair is then reachable by construction, because a real camera actually travelled between them. One arch-viz practitioner write-up recommends exporting frame 0 and a later frame (e.g. frame 300 for a 10 s move) at ≥1920×1080 [REPORTED, aifire]. If the stills are AI-enhanced (Section 5), enhance A first. Then produce B as an edit that carries A's materials and light forward, rather than enhancing B independently [VERIFIED as general BFL advice; INFERRED for arch-viz].

### 3.2 How the prompt should describe the transition

- Describe the **middle, not the endpoints**: motion path, pace, camera behaviour, light continuity and what stays constant [REPORTED: eachlabs, Emily2040, Magic Hour].
- **Name the move that the framing difference implies.** If the last frame is tighter, write "slow push-in". An orbit between two same-angle frames forces the model "to return to its start point… it will usually cheat" [REPORTED, eachlabs].
- **Close on the target.** Magic Hour suggests ending with "The shot ends at the supplied closing composition" [REPORTED]. When the end frame drifts, state that the last image is the final visual target [REPORTED, Emily2040].
- **Order stages chronologically.** "Name the stages in order and keep the camera still so the change is the only motion" [VERIFIED, BFL cookbook, for transformation pairs].
- **Use pacing language**, such as "slowly" or "in one unhurried continuous glide" [REPORTED].

**Template:**
```
@Image1 is the first frame; @Image2 is the final frame. One continuous shot.
The camera {single named move} from the opening view to the closing view at a {steady/slow} pace, {path detail}.
The {building} holds identical geometry, materials and daylight throughout; {light behaviour}.
{secondary world motion}. The shot settles precisely on the closing composition of @Image2.
```

### 3.3 Typical failure modes, each with a positive fix

| Failure | Cause | Positive design fix (prompt and assets) |
|---|---|---|
| Mid-clip morph or crossfade (the scene dissolves rather than travels) | Endpoints disagree on light, lens or layout | Rebuild B as an edit of A, or render both from 3D. Prompt: "one continuous physical camera move through real space" |
| Snap into the last frame (the clip lingers, then jumps) | Gap too large for the duration | Longer duration, closer endpoints, or split into A→mid and mid→B and cut them together [REPORTED] |
| Building "rebuilds itself" | Inconsistent geometry between frames | Repair the pair. Prompt the constancy block: "the building remains one rigid, solid structure" |
| Last frame drifts (common on Seedance 2.0: "the first frame is honoured and the last frame drifts") | Weaker end conditioning [REPORTED] | State the end target explicitly. Leave a hold: "…arriving at the closing view and holding still for the final second" |
| Wrong camera path (orbit instead of dolly) | Unnamed move | Name the move, its direction and the pivot point |
| Lighting pops | Different sun or exposure in B | Match the renders. Prompt: "consistent overcast daylight from start to finish" |

**Carrier technique** [REPORTED, Emily2040, labelled "field-observed, untested"]. Keep one persistent element stable in screen position or scale through the change, such as a column, roof edge or light source. It holds the eye and hides intermediate artifacts. This works well for **construction-sequence or day-night transitions on a locked camera**.

### 3.4 Multi-keyframe (3–10 frames)

- **FLUX 3:** keyframes are "read as a timeline from first to last". "Space them so each transition is achievable". Use `[seconds, image]` pairs, and three or more keyframes require an explicit `duration` [VERIFIED].
- **Kling 4.0:**
  - Place keyframes only where the visual state must change. "If nothing important changes, you probably do not need another keyframe."
  - Keep the prompt's timestamp order identical to the keyframe order.
  - Split the prompt by time ranges (0–5s, 5–12s…) [VERIFIED, Kling blog].
  - The API image2video-frames route takes `image`, `image_tail` and `keyframe_1…9`. The image count is ≤ duration + 1 [REPORTED, useapi].
- **Arch-viz use [INFERRED]:** construction-stage sequences (site → frame → envelope → complete), seasonal cycles, and day-to-dusk-to-night on a locked camera. Rendered from one 3D file, these are ideal multi-keyframe material.

---

## 4. Multi-reference workflows

### 4.1 Role-assignment principle (all platforms)

Give each reference one job, state it in the prompt, and state what it supplies **only**:
- "Image 1 for the product's appearance, Image 2 for lighting only, Video 1 for camera movement only" [REPORTED, Magic Hour].
- Kling: "Keyframes define when something should change… Omni Reference helps define what should stay consistent." Conflicting references force the model to choose a priority [VERIFIED].
- **Fewer, stronger references win.** "Two or three strong references usually hold consistency better than many mixed-quality ones" [REPORTED]. Do not fill every slot. If two images show different design versions, remove one [REPORTED].

**Architectural reference roles** [INFERRED taxonomy for the skill]:

| Role | Typical asset | Prompt phrasing (positive) |
|---|---|---|
| Geometry or identity | Hero render, multi-view elevation sheet, clay or white-model render | "the building from @Image1, with its exact massing, storey count and facade rhythm" |
| Material sample | Close-up photo of the actual stone, timber or metal sample, or a mood-board swatch | "cladding in the honed limestone of @Image2, matching its colour, veining and joint pattern" |
| Lighting or grade | A photograph or film still with the desired light | "the low winter light and soft blue-hour grade of @Image3, applied as lighting only" |
| Camera motion | Clay or white-model fly-through exported from 3D, or a filmed reference move | "the camera follows the exact path and speed of @Video1, as camera motion only" |
| Context or site | Site photo or drone still | "set within the hillside site of @Image4" |
| Style | A frame from a reference film or a photographer's image | "photographic style and tonal palette of @Image5" |
| Rhythm or sound | Music bed | "cuts land on the downbeats of @Audio1" |

**Phrasing tip [INFERRED].** Guides often write "do not copy the subject/background from @Video1" [REPORTED: Luma, Magic Hour]. The positive equivalent is *"@Video1 contributes camera motion only; every visible element comes from @Image1 and @Image2."*

### 4.2 Syntax by platform

| Platform | Reference syntax in prompt | Limits | Notes |
|---|---|---|---|
| Seedance 2.0 (fal) | `@Image1`, `@Image2`, `@Video1`, `@Audio1` [VERIFIED] | 9 images, 3 videos (2–15 s combined), 3 audio (≤15 s), ≤12 files; audio needs an image or video [VERIFIED] | No negative-prompt field |
| Seedance 2.0 (ModelArk/BytePlus API) | Roles in `content[]`; the prompt refers to items by type and order ("image 1", or `@image1` on some hosts) [REPORTED] | Same as above | **First/last-frame and reference modes are mutually exclusive.** Mixing them returns HTTP 400: "first/last frame content cannot be mixed with reference media content" [REPORTED]. Once a reference video or audio is present, every image must be `reference_image` |
| Seedance 2.0 (Jimeng/Dreamina UI) | Type @ in the prompt to tag uploads. Modes: "First and Last Frame" vs "All/Omni Reference" [REPORTED] | — | Extension: "Extend @video1 by 5 seconds", with output duration matched [REPORTED] |
| Seedance 2.5 | `input_references` plus `frame_images` (first_frame/last_frame) [REPORTED] | 30 images, 10 videos, 10 audio [REPORTED] | 4–30 s |
| Kling 4.0 Omni | `@image_1`, `@video_1`, `@voice_1`; elements as `@element_1` or `@object_1` in earlier Omni versions [REPORTED] | 10 images, 5 videos (30 s), 7 elements, 15 total [VERIFIED, Kling blog, total] | Omni v4 takes no start/end frames [REPORTED]. Supports white-model and depth-map videos [REPORTED] |
| Kling 3.0 | `@Element1…` with `elements[]` (frontal plus 1–3 angle images) [VERIFIED, fal] | — | Has a `negative_prompt` field. The skill leaves it at its default or empty and authors nothing there |
| FLUX 3 Video | No in-prompt tags. Keyframes are positional [VERIFIED] | 1–10 keyframes | Omni Reference "coming soon" [VERIFIED] |
| Veo 3.1 | `reference_images` (≤3, "ingredients"), plus image + `last_frame` [VERIFIED] | 3 references | — |
| Runway | Gen-4.5 i2v, Aleph 2.0 editing [REPORTED] | — | Official guide: "use positive phrasing only" [VERIFIED via snippet] |

### 4.3 Ordering [INFERRED, plus REPORTED asset-order advice]

- **Numbering.** It follows upload order within each media type and restarts per type (Image 1, Video 1) [REPORTED]. Re-check the order before submitting, because reordering silently re-targets the tags [REPORTED].
- **Put the identity reference first.** Write `@Image1` as the building. Assign roles at the top of the prompt, then the scene, then the motion. This matches the RunDiffusion order: reference assignment → scene → action → camera → timing → audio [REPORTED].
- **Use the same noun every time.** Refer to the building by the same name throughout ("the pavilion", never "the structure" later). The BFL, Kling and Mindstudio guides all advise this [VERIFIED/REPORTED].

### 4.4 Clay, white-model and depth references (high value for architecture)

- **Kling 4.0** explicitly lists **wireframes and white-model or depth-map videos** as Omni inputs that steer camera and motion [REPORTED, fal; no official format docs found].
- **Seedance 2.0:** a reference video can carry camera movement and pacing [REPORTED].
- **Workflow [INFERRED]:**
  1. Animate the real camera path in Rhino, Blender, Unreal or another tool, as a clay or white-model fly-through (2–15 s, 24–30 fps, ≥480p).
  2. Pass it as `@Video1` for camera only.
  3. Pass the photoreal hero render as `@Image1` for appearance and materials, and a material close-up as `@Image2`.
  4. Prompt the light and atmosphere.

  The result inherits the true camera path and parallax and borrows appearance from the stills.

---

## 5. Keyframe production pipelines

### 5.1 Sources of first frames

| Source | Strength | Prep notes |
|---|---|---|
| Final 3D render (Enscape, D5, Twinmotion, Lumion, Unreal, V-Ray, Corona, Blender Cycles) | Geometric truth | Render at delivery aspect ratio, ≥1080p, clean (no watermark or UI). Keep the camera file for keyframe B |
| Clay or white model, AI-enhanced | Fast photoreal from early design | Nano Banana Pro is recommended for sketch/clay-to-render with good structural fidelity. Mask the building and paste the original render back to keep the architecture accurate. Match the AI lighting to the 3D sun direction [REPORTED, recapio/ReRoom] |
| Depth or line render as a control | Geometry lock for the image model | Use depth or line ControlNet-style conditioning in the image stage, then animate the photoreal result [INFERRED; current video models take photoreal first frames best] |
| FLUX 3 Image / FLUX.2 / Nano Banana / Midjourney from text | Concept stage | Needs a continuity bible (below). The buildings are not your design |
| Chaos Veras (inside Enscape, V-Ray and Corona since May 2026) | Live-model to image and video, with Veo 3.1 inside [REPORTED, Chaos] | Good for in-BIM iteration |

**Do not animate a raw clay render directly** when the goal is a photoreal result [INFERRED]. Video models carry the first frame's look forward. Enhance first, or use the clay version as the camera-motion reference video only (4.4).

### 5.2 Continuity across a sequence

**Continuity bible [INFERRED].** Keep a per-project text file the skill reads and reuses verbatim:
- **Building noun phrase:** one canonical sentence.
- **Materials list:** palette with finishes, for example "honed Portland stone, dark bronze anodised aluminium, oiled larch soffits".
- **Light state:** sun azimuth and elevation, sky, time, season.
- **Lens package:** for example 24/35/50 mm full-frame equivalent.
- **Grade line:** one fixed sentence.
- **Atmosphere constants.**
- **Reference set:** the same images, in the same order, for every shot.

Other continuity tools:
- **Same reference set and order** across all shots in multi-reference mode [REPORTED: Kling and Seedance guides].
- **Seeds.** Seedance 2.5 on OpenRouter has a `seed` integer, with determinism not guaranteed [REPORTED]. Seedance 2.0 on fal returns a seed but takes none as input [VERIFIED]. FLUX 3 has no seed field; its draft → `draft_enhance` path locks the seed and conditioning [VERIFIED]. Treat seeds as a weak continuity tool and references as the strong one [INFERRED].
- **Chaining (last frame of A → first frame of B):** [INFERRED, plus vendor continuation features]
  - Export the final frame losslessly (PNG) from the highest-quality output.
  - Inspect it for softness. Optionally upscale or clean it with an image model that preserves composition.
  - Then use it as B's first frame.
  - Quality decays generationally. After 2–3 hops, re-anchor to an original render.
- **Native continuation:**
  - FLUX 3 `v2v`: `start_video`, continues from the final frames, 5–15 s [VERIFIED].
  - Seedance: "Extend @Video1 by N seconds" [REPORTED]. Seedance 2.5 offers multi-turn extension [REPORTED].
  - Kling 4.0: extension up to 2 min was "coming soon" [REPORTED].
- **Draft-first.** FLUX `draft: true` is a fast low-step preview at about a third of the cost. Judge event legibility, composition and continuity, not texture [VERIFIED, BFL skill and docs]. Apply the same discipline everywhere by prototyping at 480p/720p or Fast tiers [REPORTED].

---

## 6. Post-production

- **Upscaling** [REPORTED unless marked]:
  - Topaz Starlight 2.5/2.6 (realism-oriented diffusion upscaling aimed at AI footage).
  - Topaz Astra 2 (creative upscaler that invents detail, released around April 2026).
  - Magnific's video upscaler (built on Topaz Starlight, plus a non-generative "Precision" variant).
  - FLUX Video Upscale (1.5–3×, duration preserved).
  - FLUX 3 `fhd`/`qhd`/`uhd` options use a built-in video upsampler [VERIFIED].

  **Architecture caveat [INFERRED]:** generative upscalers can hallucinate joint lines, mullions and signage. Use faithful or precision modes on facades, and creative modes on landscape or atmosphere. Compare against the original render.
- **Frame interpolation [INFERRED].** Interpolate only for slow-motion or retiming. Topaz Apollo/Chronos-class tools, RIFE, Magnific's interpolation option [REPORTED] and DaVinci Resolve optical flow are common choices. Interpolating fast parallax on fine grids (louvres, brise-soleil) produces shimmer. Prefer generating at the needed duration.
- **Grading [INFERRED].**
  - Generate with a consistent grade line, then do the final grade in Resolve.
  - Match shots to the hero render's white balance.
  - Add a light, uniform film grain to unify AI and CG sources.
- **Editing rhythm [INFERRED; Villeneuve-style architectural pacing].**
  - Hold wide shots 6–10 s.
  - Cut to material inserts of 2–4 s.
  - Match-cut on shape (a column to a tree trunk, a roof edge to the horizon).
  - Cut on motion completion, not mid-move.
  - Set music beats so cuts land on downbeats (Seedance can sync to `@Audio1`) [REPORTED].
  - For true hard cuts, generate shots separately and cut in the edit [REPORTED, Mindstudio]. FLUX 3 and Kling also support labelled multi-shot or HARD CUT prompting [VERIFIED, BFL].

---

## 7. Positive-only prompting

### 7.1 Evidence

1. **The target models mostly have no negative field.** Seedance 2.0 and 2.5, FLUX 3 Video and Kling 4.0 have none [VERIFIED for Seedance-fal and FLUX; REPORTED for Kling 4.0 and Seedance 2.5]. Anything negative would have to go into the main prompt, where the text encoder reads it as content.
2. **BFL:** FLUX models "respond to what you describe, not what to avoid". Remove "not" clauses and describe the desired result [VERIFIED, BFL agent skill file].
3. **Runway:** "use positive phrasing only". Negative phrasing "is not supported and may produce unpredictable or even opposite results". "No camera movement" becomes "Locked camera" / "The locked-off camera remains perfectly still". When you name what to exclude, the model still has to interpret the concept and may include it [VERIFIED via help-centre snippets].
4. **Google Veo/Vertex:** do not use "instructive language or words such as 'no' or 'don't'" [VERIFIED]. Note that Veo's answer is a separate negative field ("wall, frame"), which is unavailable on the skill's target models.
5. **Research:**
   - *Vision-Language Models Do Not Understand Negation* (Alhamoud et al., CVPR 2025). CLIP-style models show "affirmation bias", often at chance level on negated captions [VERIFIED, paper].
   - Ban et al., ECCV 2024. Negative prompts act with a "delayed effect" and can make the excluded object appear in early denoising steps [VERIFIED, paper]. That study concerns true CFG negative prompts, so in-prompt negation is likely worse [INFERRED].
   - Modern DiT video models use LLM-class text encoders (for example T5 or VLM encoders), which parse negation better than CLIP but still weight every mentioned token as content [INFERRED].
6. **Distilled models.** Guidance-distilled models (FLUX dev/schnell, many fast tiers) run at effective CFG 1, where a negative prompt has no path at all [REPORTED, HF/Reddit].
7. **Where negatives still show up in vendor examples.** BFL's T2V guide has "No on-screen text, no subtitles". Some Seedance guides use "Do not change the environment" [VERIFIED/REPORTED]. These are exceptions; the skill replaces them with positive equivalents.

**Conclusion for the skill:** positive-only is supported by primary guidance (Runway, BFL, Google) and by research on negation. **Priming mechanism:** mentioning "warping" places the token *warping* in the conditioning. The model has learned to associate the token with the visual, and negation is weakly represented.

### 7.2 Hidden-negation traps (also banned) [INFERRED]

Avoid these:
- "-free" compounds: flicker-free, distortion-free, artifact-free, shake-free, blur-free.
- "Without", "avoid", "never", "minus", "un-" constructions built on an unwanted noun ("un-warped", "undistorted").
- "Instead of X" and "rather than X".
- "Less X" or "reduced X".
- "Prevent X", "eliminate X".
- "Not cartoonish".

Each still names X. Replace it with the property you want.

### 7.3 Conversion table: negative intent → positive phrasing

**Geometry and structure**

| Negative intent | Positive phrasing |
|---|---|
| no warping / no bending buildings | rigid, perfectly stable architecture; every wall, slab and column holds its exact form |
| no morphing | the building keeps one fixed identity and design from the first frame to the last |
| no deformed buildings | precise, architecturally correct geometry with true right angles and plumb walls |
| no distortion / no fisheye | rectilinear perspective, straight verticals, architectural two-point perspective, shift-lens look |
| no leaning walls | verticals stay perfectly upright and parallel, as with a tilt-shift architectural lens |
| no extra floors / changing windows | exactly four storeys and a constant, evenly spaced window rhythm throughout |
| no melting details | crisp, sharp edges and clean arrises on every corner and reveal |
| no wobbly lines | straight, continuous mullions, glazing bars and joint lines |
| no inconsistent materials | consistent material finishes throughout: identical {material} colour, grain and joint pattern in every frame |
| no new objects appearing | the scene holds only the elements of the first frame: {list} |
| no floating objects | every element sits firmly grounded, with contact shadows |

**Temporal stability**

| Negative intent | Positive phrasing |
|---|---|
| no flicker | steady, continuous illumination; stable exposure and uniform texture from frame to frame |
| no texture boiling or shimmer | locked, coherent surface texture; fine detail stays fixed to its surfaces as the camera moves |
| no jitter | smooth, fluid motion at a constant speed |
| no popping | gradual, continuous transitions |
| no jump cuts | one continuous, unbroken take |
| no crossfade or dissolve between frames | the camera physically travels through real space in one continuous move from the opening view to the closing view |
| no speed changes | constant, even camera speed with a gentle ease-in and ease-out |

**Camera**

| Negative intent | Positive phrasing |
|---|---|
| no camera shake | locked-off tripod shot / perfectly smooth gimbal-stabilised glide |
| no camera movement | locked-off camera, perfectly still; only the light and weather change |
| no zoom | fixed focal length; the camera itself dollies forward |
| no fast moves | slow, deliberate, unhurried camera movement |
| no handheld look | precise motion-controlled camera on a dolly track |
| no random angles | the camera keeps a steady eye-level height of 1.6 m throughout |
| no tilting horizon | level horizon throughout |

**Image quality**

| Negative intent | Positive phrasing |
|---|---|
| no blur | tack-sharp focus across the facade; deep depth of field at f/8 |
| no motion blur (when unwanted) | crisp frames with a fast-shutter, high-clarity look |
| no noise | clean, low-noise image with a fine, subtle film grain |
| no low resolution | high-resolution detail; fine material texture legible at full frame |
| no overexposed sky | balanced exposure with full detail in sky and shadow, wide dynamic range |
| no crushed blacks | rich, open shadows with visible detail |
| no compression artifacts | clean gradients in the sky and on smooth render surfaces |

**Style and realism**

| Negative intent | Positive phrasing |
|---|---|
| no cartoon look | photorealistic live-action cinematography, captured on a full-frame cinema camera |
| no CGI look / no render look | photographic realism: natural light falloff, subtle imperfections, weathering, real-world material response |
| no plastic materials | tactile, physically accurate materials: visible grain, pores, micro-roughness and patina |
| no oversaturated colours | natural, restrained colour palette; true-to-life material colours |
| no HDR look | natural tonal contrast, as in documentary architectural photography |
| no video-game look | filmic, cinematic image with natural optical character |
| no dreamy glow | clear, crisp air with defined light and shadow |

**Content and people**

| Negative intent | Positive phrasing |
|---|---|
| no extra people | the plaza is empty and quiet; only {N} figures walk in the distance |
| no people | an empty, quiet, unpopulated space at dawn |
| no faces (Seedance restriction) | small distant figures seen from behind, soft in focus, as scale and life |
| no cars | a pedestrianised street with clear paving |
| no text / no watermark / no subtitles | clean image; plain unmarked surfaces; signage blank or illegible at this distance |
| no logos | unbranded, neutral surfaces |
| no clutter | a minimal, tidy, composed scene |
| no animals | (simply leave them out of the prompt; the prompt lists everything that should appear) |

**Light**

| Negative intent | Positive phrasing |
|---|---|
| no changing lighting | constant, unchanging midday daylight; sun direction and shadow length stay fixed |
| no harsh shadows | soft, diffuse overcast light with gentle shadows |
| no flat lighting | directional low-angle sunlight raking across the facade, revealing texture |
| no colour shifts | consistent neutral white balance throughout |
| no lens flares | clean optics; the sun sits outside the frame |
| no sudden time change | the light holds at golden hour for the full shot |

**Reference control**

| Negative intent | Positive phrasing |
|---|---|
| don't copy the background from @Video1 | @Video1 supplies camera motion only; the setting comes entirely from @Image1 |
| don't change the building | the building from @Image1 appears exactly as designed, in every frame |
| don't use the people in @Image3 | @Image3 provides lighting and grade only |

### 7.4 Rewrite discipline (rules for the skill)

[INFERRED]
1. Draft the prompt.
2. Scan it for: no, not, without, avoid, don't, never, -free, un-, less, prevent, instead of, rather than, minus, exclude.
3. Replace each hit with the wanted state from the table.
4. Leave platform negative-prompt fields unauthored by the skill. On Kling 3.0 this means a blank field or the untouched platform default.
5. If something keeps appearing, **remove its mention entirely** and make the description of the wanted scene more complete. Example: list the exact contents of the plaza.

---

## 8. General prompt structure for video

### 8.1 Field order

Sources:
- **BFL checklist** [VERIFIED]: subject and action → camera direction → scene and atmosphere → motion qualities → continuity constraints. Lead with subject and action; use one framing term, one movement term and one clear action. "Low tracking shot" is clear, while "low aerial handheld orbit push-in" is not.
- **Runway** (as relayed): subject motion → scene → camera → style [REPORTED].
- **RunDiffusion/Seedance:** reference assignment → scene → action → camera → timing → audio [REPORTED].

**Recommended order for the skill** (architecture, all modes) [INFERRED synthesis]:
1. **References and roles** (multi-reference or first/last-frame only).
2. **Shot header.** Shot size, angle, lens: "Wide establishing shot, eye level, 24 mm".
3. **Subject anchor.** Building plus its 2–4 defining features (very short in I2V).
4. **Camera move.** One named move with direction, speed and end framing.
5. **World motion.** Light, weather, water, foliage, people as texture.
6. **Light and atmosphere.** Source, direction, quality, time, season.
7. **Materials in close shots.** Named materials and how light reveals them.
8. **Constancy.** The positive stability block.
9. **Look.** Lens character, grade, grain, film reference (one line, fixed per project).
10. **Audio** (optional): ambience, plus "no dialogue" restated as "ambient sound only: wind, distant birds, footsteps on gravel".

### 8.2 Length

- **BFL:** "Start short to explore an idea, then lengthen the prompt to lock in the details that matter". "Over-stuffing can make motion less coherent". "Length alone is not the goal" [VERIFIED].
- **Kling:** accepts up to 8,000 tokens and expands short prompts [VERIFIED/REPORTED].
- **Recommendation [INFERRED]:**
  - T2V: 60–150 words.
  - I2V: 40–100 words, motion-weighted.
  - First+last frame: 40–90 words.
  - Multi-reference: role lines plus 60–150 words.
  - Timestamped multi-beat: about 25–50 words per beat.

### 8.3 Temporal phrasing

- **Single shot:** "The shot begins on… / the camera then… / it ends on…". Use one verb chain in chronological order.
- **Beat budget.** BFL: "two or three [beats] for a 5-second clip" [VERIFIED]. Lumaai: a 4 s clip carries one subject, one action, one camera move and one mood [REPORTED].
- **Timestamps:** "0–3s:", "3–6s:"… or "[0s] [2s] [4s]". Keep one action and one camera instruction per beat. End with one global style line [REPORTED, Luma/Mindstudio]. Kling: timestamp order must equal keyframe order [VERIFIED].
- **Multi-shot.** FLUX 3: label each shot and mark "HARD CUT" [VERIFIED]. Kling: `multi_prompt` or `shot_N_prompt` fields [VERIFIED/REPORTED].

### 8.4 One move per shot

- **Sources:** BFL's beat limits and its single-term camera advice [VERIFIED]. Emily2040 and Magic Hour: replace multiple moves with a locked frame or one slow push-in [REPORTED].
- **Architecture rule [INFERRED]:** one camera move per generation. Compound moves (crane up plus orbit) are acceptable only when described as one physical path ("a rising arc"), on 10 s or longer clips. For maximum material fidelity, use a locked camera and let only light and weather move. This is reported as the safe mode for anything with logos or fine detail [REPORTED].

### 8.5 Architectural camera-move phrase bank (positive, precise)

- **Slow dolly-in:** "slow dolly-in along the central axis toward the entrance, constant speed, ending on a medium shot of the doors"
- **Lateral truck:** "lateral truck left along the facade at walking pace, revealing the repeating bays one by one"
- **Crane up / pedestal rise:** "slow pedestal rise from ground level to the roofline, verticals perfectly upright"
- **Orbit segment:** "a 30-degree orbit clockwise around the corner of the building at constant radius, pivoting on the corner column"
- **Pull-back reveal:** "slow pull-back from a close detail of the timber joint to reveal the full pavilion in its landscape"
- **Locked-off time-lapse:** "locked-off camera; the sun sweeps from morning to late afternoon and shadows rotate across the courtyard"
- **Drone establishing:** "high, slow forward drone glide toward the building at a steady altitude, gentle descent in the final seconds"
- **Interior walk:** "steadicam glide at eye level through the doorway into the double-height hall, smooth and continuous"
- **Rack focus (material insert):** "macro shot; focus pulls slowly from the foreground brick arris to the courtyard beyond"

---

## 9. Worked example prompts (positive-only, architecture)

**A. First-frame (Seedance 2.0 / Kling / FLUX i2v), exterior**
> The three-storey board-marked concrete gallery with deep bronze window reveals and a cantilevered entrance canopy. The camera performs a slow, steady dolly-in along the central axis toward the entrance, ending on a medium shot of the canopy soffit. Low autumn sunlight rakes across the facade, picking out the timber grain imprinted in the concrete; long shadows hold still on the gravel forecourt. Birch leaves drift gently across the foreground. The architecture stays rigid and true throughout: straight verticals, crisp arrises, constant board-mark texture and joint lines. Photorealistic, natural colour, subtle fine film grain, 35 mm full-frame look.

**B. First + last frame (rendered from one Enscape camera path)**
> @Image1 is the first frame; @Image2 is the final frame. One continuous shot. The camera trucks right along the timber-clad terrace at an even walking pace, the slatted larch screen sliding past in the foreground as the lake view opens beyond. The building keeps identical geometry, materials and soft overcast daylight from start to finish; the water surface ripples gently. The shot arrives precisely at the closing composition of @Image2 and holds still for the final second.

**C. Locked-camera day-to-dusk (FLUX 3 keyframes at [0,5,10] s, or a first+last pair)**
> Locked-off camera, perfectly still. A single continuous time-lapse on the glass-and-limestone library: warm late-afternoon sun fades through golden hour into deep blue dusk while the interior lights glow on floor by floor, from ground to top. The building's limestone cladding, mullion rhythm and roofline stay exactly constant; only light, sky and reflections change. Clean, calm, photographic realism.

**D. Multi-reference (Seedance 2.0 omni / Kling 4.0 Omni)**
> @Image1 is the building: its exact massing, five storeys and folded zinc roof. @Image2 is the cladding sample: dark pre-weathered zinc standing seams with a soft matte sheen. @Image3 provides lighting and grade only: low winter sun with cool blue shadows. @Video1 provides camera motion only: follow its exact path and speed. The camera glides around the north-east corner as low sun grazes the standing seams, each seam catching a thin line of light. Thin mist drifts across the river in the foreground. Rigid, precise architecture with straight verticals; one continuous take; photorealistic documentary cinematography.

**E. Timestamped material sequence (Seedance or Kling, 10 s)**
> 0–3s: Macro close-up of hand-made brick bond; focus pulls slowly from the lime-mortar joint to the brick face, soft morning side-light. 3–7s: Slow pull-back revealing the full brick arch and the shaded cloister beyond, constant speed. 7–10s: The camera settles on a wide view of the courtyard; dappled light moves gently through an olive tree. Consistent warm morning light throughout; crisp, stable geometry; natural colour with fine film grain.

---

## 10. Open questions and uncertainties to flag in the skill

- The official Seedance 2.0 prompt guide is on BytePlus, but its body did not render for fetching. The `@Image1` vs "image 1" convention varies by host [REPORTED]. Default to the host's own label, and use `@Image1` on fal.
- The availability and parameters of Kling 4.0's official API are unconfirmed [REPORTED]. The most solid spec sources are Kling's own blog and the useapi.net wrapper.
- Kling's white-model and depth-video reference formats are undocumented [REPORTED, fal only].
- The FLUX 3 cookbook and API reference disagree (`reference_images`/`frame_index` vs `keyframes`/`[seconds, image]`) [VERIFIED discrepancy].
- Seedance 2.0 output above 720p on hosts is probably upscaled; the native output is 480p/720p [VERIFIED/INFERRED].

---

## Sources

**Seedance**
- ByteDance Seed, Seedance 2.0 paper page: https://seed.bytedance.com/en/public_papers/seedance-2-0-advancing-video-generation-for-world-complexity
- fal, Seedance 2.0 reference-to-video API: https://fal.ai/models/bytedance/seedance-2.0/reference-to-video/api
- fal, Seedance 2.0 image-to-video API: https://fal.ai/models/bytedance/seedance-2.0/image-to-video/api
- BytePlus ModelArk Seedance docs (index): https://docs.byteplus.com/docs/ModelArk/2291680
- APIYI, Seedance first-frame / reference mixing FAQ: https://docs.apiyi.com/ko/faq/seedance-first-frame-mixed-with-reference.md
- Magic Hour, Seedance 2.0 reference guide: https://magichour.ai/blog/seedance-20-reference-guide
- Magic Hour, first/last-frame shot design: https://magichour.ai/blog/first-frame-last-frame-ai-video
- Emily2040, Seedance first/last-frame guide: https://github.com/Emily2040/seedance-2.0/blob/main/references/first-last-frame-guide.md
- RunDiffusion, Seedance 2.0 prompt guide: https://www.rundiffusion.com/seedance-2-0-prompt-guide
- Luma, Seedance 2.0 complete guide: https://lumalabs.ai/learning-center/articles/seedance-2.0-complete-guide
- MindStudio, timeline prompting: https://www.mindstudio.ai/blog/timeline-prompting-seedance-2-cinematic-ai-video-3
- TechNode, Seedance 2.5 launch: https://technode.com/2026/07/31/bytedance-launches-seedance-2-5-video-generation-model/
- OpenRouter, Seedance 2.5: https://openrouter.ai/bytedance/seedance-2.5

**Kling**
- Kling, multiple keyframes guide: https://kling.ai/blog/kling-4-multiple-keyframes-guide
- fal, What is Kling 4.0: https://fal.ai/learn/tools/what-is-kling-4-0
- useapi.net, Kling 4.0 API: https://useapi.net/docs/articles/kling-4-api
- useapi.net, Kling Omni videos: https://useapi.net/docs/api-kling-v1/post-kling-videos-omni
- Let's Data Science, Kling 4.0 rollout: https://letsdatascience.com/news/kling-ai-opens-kling-40-to-all-users-d9dc6422
- Bernama, Kling 4.0 press release: https://bernama.com/en/press/news.php?id=2622471
- fal, Kling 3.0 Pro image-to-video API: https://fal.ai/models/fal-ai/kling-video/v3/pro/image-to-video/api
- Seedance.tv, Kling 4.0 keyframes and Omni Reference: https://www.seedance.tv/blog/kling-4-0-keyframes-omni-reference

**FLUX (Black Forest Labs)**
- Video prompting overview: https://docs.bfl.ai/guides/prompting_video_overview.md
- FLUX 3 Video API reference: https://docs.bfl.ai/api-reference/utility/generate-a-video-with-flux-3.md
- FLUX 3 Video page: https://docs.bfl.ml/flux_3/flux3_video.md
- Image-to-video prompting guide: https://docs.bfl.ml/guides/prompting_video_image_to_video.md
- Cookbook, start a video from images: https://docs.bfl.ml/cookbook/video_start_from_images.md
- Text-to-video prompting guide: https://docs.bfl.ml/guides/prompting_video_text_to_video.md
- Camera terms cheatsheet: https://docs.bfl.ml/guides/prompting_video_camera_terms.md
- BFL agent skill file: https://docs.bfl.ai/.well-known/agent-skills/bfl/skill.md
- BFL skills repository: https://github.com/black-forest-labs/skills
- Documentation index: https://docs.bfl.ml/llms.txt
- OpenRouter, FLUX 3 Video: https://openrouter.ai/black-forest-labs/flux-3-video-20260804

**Google and Runway**
- Vertex AI video prompt guide: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide
- Google Developers Blog, Veo 3.1: https://developers.googleblog.com/en/introducing-veo-3-1-and-new-creative-capabilities-in-the-gemini-api/
- Runway, Gen-4 Video Prompting Guide: https://help.runwayml.com/hc/en-us/articles/39789879462419-Gen-4-Video-Prompting-Guide
- Runway, Image to Video Prompting Guide: https://help.runwayml.com/hc/en-us/articles/48324313115155-Image-to-Video-Prompting-Guide
- Runway, Introduction to Prompting: https://help.runwayml.com/hc/en-us/articles/47313698911891-Introduction-to-Prompting
- Runway release notes (via Releasebot): https://releasebot.io/updates/runwayai/runwayai
- eachlabs, Veo 3.1 first and last frame guide: https://www.eachlabs.ai/blog/veo-3-1-first-and-last-frame-guide

**Research on negation and negative prompts**
- Ban et al., Understanding the Impact of Negative Prompts (ECCV 2024): https://arxiv.org/abs/2406.02965v1
- Alhamoud et al., Vision-Language Models Do Not Understand Negation (CVPR 2025): https://cvpr.thecvf.com/virtual/2025/poster/34106 and https://ar5iv.labs.arxiv.org/html/2501.09425
- Hugging Face, FLUX schnell workflow note on CFG 1: https://huggingface.co/spaces/ginipick/StyleGen/raw/a250cb9a7c6fb726ae9e9ac0d25c2c3c25920a7b/web/templates/flux_schnell.json

**Architecture pipelines**
- Chaos, Veras now in Enscape, V-Ray and Corona: https://www.chaos.com/press/veras-ai-architecture-enscape-vray-corona
- AEC Magazine, Chaos image-to-video: https://aecmag.com/visualisation/chaos-launches-ai-image-to-video-generator/
- AI Fire, AI vs render farm arch-viz workflow: https://www.aifire.co/p/ai-vs-render-farm-professional-archviz-workflow-2026
- Recapio, 3D to final image AI workflow: https://recapio.com/digest/3d-to-final-image-2026-ai-workflow-by-arch-viz-artist
- ReRoom, clay model to realistic render: https://fr.reroom.ai/tutorial/how-to-turn-3d-clay-model-into-realistic-render
- Seedance.tv, AI video for architecture and interiors: https://www.seedance.tv/blog/ai-video-generator-architecture-interior-design-2026
- Visualizee, Seedance 2.0 multimodal generation: https://visualizee.ai/blog/seedance-2-0-multimodal-video-generation

**Post-production**
- Magnific, video upscaler (Topaz): https://docs.magnific.com/api-reference/video/video-upscaler-topaz/overview
- Build Fast with AI, Topaz Astra 2: https://www.buildfastwithai.com/blogs/topaz-astra-2-ai-video-upscaler-prompt-controls
- fal, video-to-video upscalers: https://fal.ai/learn/tools/video-to-video-upscalers
- OpenRouter, FLUX Video Upscale: https://openrouter.ai/black-forest-labs/flux-video-upscale-20260819