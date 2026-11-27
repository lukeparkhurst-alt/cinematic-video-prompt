# Workflows, Keyframes and Positive Prompting for Architectural Video

Use this file when choosing between text-to-video, first frame, first+last frame, multi-keyframe, multi-reference, extension or multi-shot; when preparing keyframes from 3D software or image models; when keeping a sequence continuous; and whenever you write or audit a prompt for negation. Model limits, IDs and field caps are canonical in `01_seedance.md`, `02_kling.md` and `03_flux_video.md`; this file points there and does not restate numbers.

## 1. Evidence labels and authority

- **[V]** verified on a primary source (vendor docs, API schema, vendor blog, paper).
- **[R]** reported by a secondary source (aggregator, wrapper API, practitioner guide).
- **[I]** inferred: the skill's own synthesis or recommendation.
- **[unverified]** stated somewhere but unconfirmed.
- On any conflict about a limit, parameter or date, the model file wins. Research snapshot: 2 Nov 2026.

## 2. Choose the workflow: T2V vs I2V vs references

Architecture is a fidelity problem: a specific building with real geometry, materials and context. Default to an image-conditioned workflow whenever a real design exists [I].

| Use text-to-video when | Use first frame, first+last frame or references when |
|---|---|
| Mood studies, concept atmospherics, early competition "feeling" films | The design exists in Rhino, Revit, SketchUp, Blender etc. and must read correctly |
| Generic context: weather plates, landscape establishers, city texture, inserts (rain on a gutter, light across a generic concrete wall) | Façade rhythm, mullion spacing, structure, openings and massing must hold |
| Exploring camera language before committing to a design frame | Client, competition or planning deliverables, where a wrong window count is a failure |
| B-roll where no particular building appears | Material specificity matters: a named stone, timber species, panel joints |

Decision rules:
1. **Design exists, one view, one move** → first frame (I2V).
2. **Design exists, defined start and end views** → first+last frame, both rendered from the same 3D file (Section 5).
3. **State changes over time on a locked camera** (construction stages, day to night, seasons) → multi-keyframe (Section 6).
4. **Unseen faces of the building will be revealed, or camera path must be exact** → multi-reference with extra views and/or a clay fly-through video (Sections 7, 10).
5. **Longer than one generation** → chain or extend (Section 11).
6. **Mood only, no specific building** → T2V.

Facts that shape the choice:
- BFL: "The source image sets the first frame; the prompt drives the motion" [V]. With one keyframe the image "appears pixel for pixel as the opening frame" [V, cookbook].
- Practitioner positioning: AI video in arch-viz serves atmosphere and mood; precise technical communication stays with conventional renders [R, Seedance architecture guide].
- Seedance 2.0 is reported "best suited to scenes and architecture"; realistic identifiable human faces are blocked [R, RunDiffusion]. Populate Seedance shots with distant or soft-focus figures, silhouettes, or crowds as texture.

## 3. Workflow availability by model (pointers only)

| Workflow | Seedance (see 01) | Kling (see 02) | FLUX 3 Video (see 03) |
|---|---|---|---|
| T2V | Yes | Yes | `t2v` mode [V] |
| First frame | fal `image_url`; ModelArk role `first_frame` [V] | Yes; 4.0 Flash has no start+last and no multi-keyframe [V], first frame presumed [I] (see 02) | `i2v` with one keyframe [V] |
| First+last | fal `end_image_url`; ModelArk `first_frame` + `last_frame` [V]; OpenRouter 2.5 `frame_images` [R] | `image` + `image_tail` [R] / fal `start_image_url` + `end_image_url` [V] | `i2v` with two keyframes; "experimental", re-roll misses [V] |
| Multi-keyframe | Dreamina multiframe mode [R] | Keyframes mode; API `keyframe_1…9` [R]; fal `middle_image_urls` [V] | `keyframes` as `[seconds, image]` pairs; 3+ keyframes need explicit `duration` [V] |
| Multi-reference | `reference_image` / `reference_video` / `reference_audio` [V] | Omni Reference (images, videos, elements, voices) [V] | Omni Reference "coming soon" [V] |
| Extend / continue | "Extend @Video1 by N seconds" (Dreamina) [R]; 2.5 multi-turn extension [R] | Extension to 2 min "coming soon" [V, User Guide] | `v2v` with `start_video` [V] |
| Negative field | None on any 2.0 / 2.5 schema [V, 01 §6] | None on 4.0 fal / Runware [V]; kling.ai UI undocumented; legacy 2.5 Turbo / 2.6 / 3.0 on fal have `negative_prompt` [V] (02 §10) | None [V] |

Mode-mixing rules (decision-critical):
- **Seedance 2.0 on ModelArk:** first/last-frame content and reference media are mutually exclusive; mixing returns HTTP 400 "first/last frame content cannot be mixed with reference media content". Once a reference video or audio is present, every image must be `reference_image` [R, APIYI quoting ModelArk]. Inside Omni Reference, "@Image1 as the first frame" is a strong instruction, not a pixel lock [I, from 01].
- **Kling 4.0:** the kling.ai UI says Omni Reference and Keyframes cannot be combined in one task [V, User Guide 26 Oct]; Kling's older keyframes blog (30 Sep) says they "can work alongside" [V]; on kling.ai follow the newer guide. fal and Runware schemas accept frames plus references together, sharing the image cap [V; behaviour untested]. useapi.net reports Omni v4 takes no start/end frames [R]. Treat exclusivity as a host rule; check the host. Fallback on kling.ai: bake the material into the keyframe stills.
- **Krea (Kling):** an end frame requires a start frame and cannot be combined with references [V, from 02].
- **FLUX 3 docs discrepancy [V, two BFL pages]:** the cookbook describes `reference_images` ("ir2v"), `frame_index` at 24 fps and model ID `flux-3-preview-high`; the API reference lists `keyframes` with `[seconds, image]` pairs and marks Omni Reference "coming soon". Treat the API reference as authoritative and the cookbook as preview-era.

## 4. First-frame (I2V) prompting

### 4.1 Rule: describe motion, camera and change over time
Every vendor agrees: Runway (I2V prompts "focus almost exclusively on motion") [V]; BFL ("Describe how the still should move, not what it looks like"; re-describing the image "invites the model to reimagine it") [V]; fal Seedance 2.0 i2v schema ("the desired motion and action") [V]; Kling ("Keyframes show the important moments. The prompt explains how the video moves between them") [V].

### 4.2 Restate identity anchors, positively
In architecture a pure motion prompt lets the model "improve" the façade mid-move: extra floors, smoothed panel rhythm, swapped materials. Use the middle ground [I, consistent with Magic Hour / Emily2040 "name what must stay unchanged"]:
1. **Anchor sentence (one, short).** Name the subject and its 2–4 preservation-critical features in words the image supports: *"The four-storey board-marked concrete gallery with its deep-set bronze window reveals."* Leave composition, sky and the rest of the scene to the image.
2. **Motion block (the bulk).** Camera move, speed, path, end framing; what changes in the world (light, weather, foliage, water, people, reflections).
3. **Constancy block.** The fixed state, written as a wanted state: *"the building holds its exact geometry, proportions and material finishes throughout; verticals stay perfectly upright."*
4. **Look line (optional).** Grade, lens character, grain, only if it matches the image; a contradicting look line causes drift or is ignored.

Restate a feature when parallax will re-render it or the move will reveal it: a side elevation coming into view, roof edges, repeated modules. When the move reveals faces the image does not show, supply another consistent view through a reference workflow: "An orbit may reveal sides… your photo doesn't show. Supply another consistent view" [R, Magic Hour].

### 4.3 Align prompt to image [I, from Kling/BFL/Runway guidance and eachlabs failure analysis]
| Property | Rule |
|---|---|
| Light | Describe the light the image has, then any change ("the overcast light slowly brightens as clouds thin"). Prompt golden hour over an overcast frame only as an explicit time-lapse transition |
| Lens and framing | Describe moves from the frame's actual framing: "slow push-in from this wide to a medium on the entrance". Calling a telephoto frame "wide-angle" forces reinterpretation |
| Aspect ratio | Generate the still at the delivery ratio; cropping changes the implied camera path [R]. Seedance and FLUX `aspect_ratio: auto` infer from the image [V] |
| Season and weather | Match the image, or describe the change |
| Scale cues | Keep people, cars and trees consistent with what is visible; new large objects appear exactly where the prompt mentions them |

### 4.4 First-frame template
```text
[Anchor] The {building/space} with {2–4 preservation-critical features}.
[Camera] The camera {one move} {direction} {speed}, {path detail}, ending {end framing}.
[World motion] {light change / weather / foliage / water / people as texture}.
[Constancy] The architecture stays rigid and true: straight verticals, crisp edges, consistent {material} texture and joint lines throughout.
[Look] {lens character, grade, film texture, matching the image}.
```

## 5. First + last frame design

### 5.1 Principle: two frames of one take
- BFL: "Keep the two frames related — same subject, scene, or camera setup"; "the wider the gap… the more freedom (and unpredictability)" [V]. Make the second still "by editing the first, not by generating it independently", or background and lighting drift [V, cookbook]. Two-keyframe pinning is experimental: re-roll misses [V].
- Kling: changing character, environment, product, angle, lighting and style at once creates "an unnecessarily difficult transition" [V].

### 5.2 Reachability checklist [I, from Magic Hour, eachlabs, BFL]
| Property | Requirement |
|---|---|
| Geometry | Identical model and design state; render both frames from the same 3D file |
| Lighting | Same sun position, sky and exposure. Exception: a deliberate time-of-day transition on a locked camera |
| Lens | Same focal length, or a change explained by one deliberate zoom |
| Camera path | Nameable as ONE move (dolly, truck, crane, orbit segment, push-in, pull-back). If the move cannot be named in five words, the pair is unreachable |
| Parallax | End-frame occlusions follow from the path; foreground objects shift logically |
| Distance | Modest: roughly ≤30–45° of orbit, or a dolly of a few building-widths, for 5–10 s. Longer duration for larger moves |
| Aspect ratio | Both frames at the delivery ratio [R] |
| One variable | Camera motion OR world change (light, season, construction stage), never both |

**Best practice: export both keyframes from a real 3D camera animation.** Frame 0 and frame N of an Enscape, D5, Twinmotion, Unreal or Blender camera path are reachable by construction, because a camera actually travelled between them. One practitioner write-up uses frame 0 and frame 300 for a 10 s move at ≥1920×1080 [R, AI Fire]. If the stills are AI-enhanced, enhance A first, then make B as an edit that carries A's materials and light forward [V as BFL general advice; I for arch-viz].

### 5.3 How the prompt describes the transition
- Describe the **middle, not the endpoints**: path, pace, camera behaviour, light continuity, what stays constant [R].
- **Name the move the framing difference implies** (tighter end frame → "slow push-in"). An orbit between same-angle frames forces the model "to return to its start point… it will usually cheat" [R, eachlabs].
- **Close on the target:** "The shot ends at the supplied closing composition" [R, Magic Hour]; on drift, state the last image is the final visual target [R].
- **Transformation pairs:** stages in chronological order, camera still, change as the only motion [V, BFL cookbook].
- **Pacing language:** "slowly", "in one steady continuous glide" [R].

```text
One continuous shot from the first frame to the last frame.
The camera {single named move} from the opening view to the closing view at a {steady/slow} pace, {path detail}.
The {building} holds identical geometry, materials and daylight throughout; {light behaviour}.
{secondary world motion}. The shot settles precisely on the closing composition of the last frame and holds still for the final second.
```
Frames travel in frame fields (Seedance fal `image_url` / `end_image_url`, Ark `first_frame` / `last_frame`; Kling fal `start_image_url` / `end_image_url`; FLUX `keyframes`), so name them in plain words. `@Image` tags belong to reference mode, which Seedance cannot mix with frame modes in one request (01 §4) [V/I].

### 5.4 Failure modes and positive fixes
| Failure | Cause | Fix (assets and prompt) |
|---|---|---|
| Mid-clip morph or crossfade; scene dissolves rather than travels | Endpoints disagree on light, lens or layout | Rebuild B as an edit of A, or render both from 3D. Prompt: "one continuous physical camera move through real space" |
| Clip lingers then snaps into the last frame | Gap too large for duration | Longer duration, closer endpoints, or split A→mid and mid→B and cut [R] |
| Building rebuilds itself | Inconsistent geometry between frames | Repair the pair; constancy line: "the building remains one rigid, solid structure" |
| Last frame drifts (common on Seedance 2.0: "the first frame is honoured and the last frame drifts") | Weaker end conditioning [R] | State the end target; leave a hold: "arriving at the closing view and holding still for the final second" |
| Wrong path (orbit for dolly) | Move left unnamed | Name the move, its direction and pivot point |
| Lighting pop | Different sun or exposure in B | Match the renders; "consistent overcast daylight from start to finish" |

**Carrier technique** [R, Emily2040, "field-observed, untested"]: keep one persistent element fixed in screen position and scale through the change (a column, roof edge, light source). It holds the eye and hides intermediate artefacts. Best for construction-sequence and day-to-night transitions on a locked camera.

## 6. Multi-keyframe (3–10 frames)

- **FLUX 3:** keyframes are "read as a timeline from first to last"; "space them so each transition is achievable"; `[seconds, image]` pairs; 3+ keyframes require explicit `duration` [V]. Caps in 03.
- **Kling 4.0** [V, Kling blog]: place keyframes only where the visual state must change ("If nothing important changes, you probably do not need another keyframe"); prompt timestamp order identical to keyframe order; split the prompt by time ranges (0–5s, 5–12s…). API image2video-frames: `image`, `image_tail`, `keyframe_1…9`, image count ≤ duration + 1 [R, useapi]. Runware pins only first and last, spreading middle images evenly; fal treats middles as an ordered list, with timing from the prompt [V, from 02].
- **Arch-viz use [I]:** construction stages (site → frame → envelope → complete), seasonal cycles, day → dusk → night, all on a locked camera and rendered from one 3D file. For AI-made intermediate states, edit one base image (FLUX 3 Image edits keep pixels outside the edit, more reliably with Keep rows [V, from 03]; Nano Banana edits likewise) so camera and geometry stay identical.
- One keyframe = one state change. Write one timestamped beat per keyframe interval, in the same order.

## 7. Multi-reference role assignment

### 7.1 Principles (all platforms)
- Give each reference one job, state it in the prompt, and state that it supplies that job only: "Image 1 for the product's appearance, Image 2 for lighting only, Video 1 for camera movement only" [R, Magic Hour].
- Kling: "Keyframes define when something should change… Omni Reference helps define what should stay consistent"; conflicting references force the model to pick a priority [V].
- **Fewer, stronger references win:** "Two or three strong references usually hold consistency better than many mixed-quality ones" [R]. Leave slots empty. If two images show different design versions, drop one [R].
- **Identity first:** `@Image1` is the building. Runware: "The lowest-index references hold identity most consistently" [V, from 01].
- **Prompt order:** role assignments → scene → action → camera → timing → audio [R, RunDiffusion].
- **One noun per subject:** call the building by one name throughout ("the pavilion" every time) [V/R: BFL, Kling, MindStudio].
- **Numbering** follows upload order within each media type and restarts per type (Image 1, Video 1); reordering uploads silently re-targets tags, so re-check before submitting [R].

### 7.2 Architectural role taxonomy [I]
| Role | Typical asset | Prompt phrasing |
|---|---|---|
| Geometry / identity | Hero render, multi-view elevation sheet, clay or white-model render | "the building from @Image1, with its exact massing, storey count and façade rhythm" |
| Material sample | Close-up of the actual stone, timber or metal sample, or a swatch | "cladding in the honed limestone of @Image2, matching its colour, veining and joint pattern" |
| Lighting / grade | Photograph or film still with the wanted light | "the low winter light and soft blue-hour grade of @Image3, applied as lighting only" |
| Camera motion | Clay or white-model fly-through from 3D, or a filmed move | "the camera follows the exact path and speed of @Video1, as camera motion only" |
| Context / site | Site photo or drone still | "set within the hillside site of @Image4" |
| Style | Frame from a reference film or photographer | "photographic style and tonal palette of @Image5" |
| Rhythm / sound | Music bed | "cuts land on the downbeats of @Audio1" |

Exclusion by role: write *"@Video1 contributes camera motion only; every visible element comes from @Image1 and @Image2."*

## 8. Reference syntax by host

Emit tokens in the target host's syntax; ask which host, or default to `@Image1` style [I]. Limits per host are in the model files.

| Model / host | In-prompt syntax | Workflow notes |
|---|---|---|
| Seedance 2.0 / 2.5 on fal, Runware, Dreamina | `@Image1`, `@Video1`, `@Audio1` (2.5 up to `@Image30`) [V] | Audio needs an image or video alongside [V]. Dreamina: type @ to tag uploads; modes "First and Last Frame" vs "All/Omni Reference" (plus Multiframe) [R] |
| Seedance on Morphic | `@Image 1` (with a space) [V] | — |
| Seedance on Replicate | `[Image1]`, `[Video1]` [from 01] | — |
| Seedance 2.0 on ModelArk / BytePlus | Roles in `content[]`; prompt refers by type and order ("image 1"; `@image1` on some hosts) [R] | Frame/reference mixing → HTTP 400 (Section 3) |
| Seedance 2.5 on OpenRouter | `input_references` plus `frame_images` (`first_frame` / `last_frame`) [R] | — |
| Kling 4.0 on kling.ai and fal | `@Image1`, `@Video1`, `@Element1`, `@Voice1` [V, from 02] | Supports wireframes, three-view sheets, depth-map and white-model videos as Omni inputs [R, fal] |
| Kling 4.0 on useapi.net | `@image_1`, `@video_1`, `@voice_1` style; elements as `@element_1` or `@object_1` in earlier Omni versions [R] | Reports no start/end frames in Omni v4 [R] |
| Kling 4.0 on Runware | `<<<image_1>>>`, `<<<video_1>>>` in array order; "Edit `<<<video_1>>>`" [V] | First and last frames pinned only |
| Kling 3.0 (widely hosted) | `@Element1…` with `elements[]` (frontal plus 1–3 angle images) [V, fal] | Has `negative_prompt` (default "blur, distort, and low quality") and `cfg_scale` 0.5 [V]. Leave that field at its default or blank; author nothing there |
| FLUX 3 Video | No tags; keyframes are positional [V] | Omni Reference "coming soon" [V] |
| Comparison only: Veo 3.1 | `reference_images` (≤3 "ingredients") plus image + `last_frame` [V] | Runway's guide: "use positive phrasing only" [V] |

Refer to first and last frames in plain words ("the first frame", "the last frame") unless the host documents a token [I, from 02].

## 9. Keyframe production pipelines

### 9.1 First-frame sources
| Source | Strength | Preparation |
|---|---|---|
| Final 3D render (Enscape, D5, Twinmotion, Lumion, Unreal, V-Ray, Corona, Blender Cycles) | Geometric truth | Delivery aspect ratio, ≥1080p, clean frame (watermark and UI removed). Save the camera for keyframe B |
| Clay / white model, AI-enhanced | Fast photoreal from early design | Nano Banana Pro recommended for sketch/clay-to-render with good structural fidelity; mask the building and paste the original render back to keep the architecture accurate; match AI lighting to the 3D sun direction [R, Recapio/ReRoom] |
| Depth or line render as image-stage control | Geometry lock for the image model | Depth or line ControlNet-style conditioning in the image stage, then animate the photoreal result [I] |
| FLUX 3 Image / FLUX.2 / Nano Banana / Midjourney from text | Concept stage | Needs a continuity bible (Section 11); the building shown is a stand-in, not the design |
| Chaos Veras (inside Enscape, V-Ray, Corona since May 2026) | Live model to image and video, with Veo 3.1 inside [R, Chaos] | In-BIM iteration |

**Animate photoreal frames only** when the target is photoreal: video models carry the first frame's look forward. Enhance the clay render first, or use the clay version solely as a camera-motion reference video (Section 10) [I].

### 9.2 Per-tool export notes [I]
| Tool | First / last / keyframe export | Clay, depth, camera-path asset |
|---|---|---|
| Rhino | Named Views for A and B with identical lens; render or view-capture at delivery ratio | Arctic / clay display mode capture; animate a camera path for a fly-through |
| Revit | Saved 3D camera views; walkthrough for a path | Export path frames via Enscape/Twinmotion link; consistent sun settings across views |
| Enscape / D5 / Twinmotion | Keyframed camera path in the video editor or sequencer; export frame 0 and frame N | White/clay mode render of the same path as `@Video1` |
| Unreal | Sequencer camera; Movie Render Queue stills at chosen frames | Same sequence with a clay material override; scene-depth pass |
| Blender | Camera animation; render frame 0 and N in Cycles/EEVEE | Workbench or clay override fly-through; Z / Mist pass for depth |
| Houdini | Animated camera; Karma stills at keyframe times | Clay-shaded flipbook or Karma depth AOV as a depth-map video |

Rules: one 3D file, one sun, one lens package for every keyframe in a shot; render at the delivery aspect ratio; name files in time order; keep a lossless master of every keyframe.

### 9.3 AI-made end frames and intermediate states
- Edit, never regenerate: make B (or each intermediate) as an edit of A [V, BFL]. FLUX 3 Image edits keep pixels outside edited boxes "usually identical", more so with Keep rows [V, from 03]. Example edit intents: blue hour with warm window glow and identical building and camera; the same view with the timber frame complete and façade boards on the lower two floors.
- For FLUX 3 Image with real-sounding unbuilt project names, set `grounding: false` [I, from 03].

## 10. Clay, white-model and depth references

- Kling 4.0 lists wireframes and white-model or depth-map videos as Omni inputs that steer camera and motion [R, fal; format undocumented].
- Seedance 2.0 reference video can carry camera movement and pacing [R].
- **Workflow [I]:**
  1. Animate the real camera path in Rhino, Blender, Unreal, Houdini etc. as a clay or white-model fly-through. Duration, fps and resolution within the host's reference-video limits (01, 02).
  2. Pass it as `@Video1`, camera motion only (plus massing where the host binds geometry from it).
  3. Pass the photoreal hero render as `@Image1` (appearance and materials) and a material close-up as `@Image2`.
  4. Prompt light and atmosphere.
  Result: true camera path and parallax, appearance borrowed from the stills.

## 11. Sequence continuity

### 11.1 Continuity bible [I]
Keep a per-project text block and reuse it verbatim in every prompt:
| Field | Example |
|---|---|
| Building noun phrase | "the Larchfield pavilion, a low two-storey timber-framed hall with a folded zinc roof" |
| Materials list with finishes | "honed Portland stone, dark bronze anodised aluminium, oiled larch soffits" |
| Light state | sun azimuth and elevation, sky, time, season |
| Lens package | 24 / 35 / 50 mm full-frame equivalent |
| Grade line | one fixed sentence |
| Atmosphere constants | haze level, wind, wetness |
| Reference set | same images, same order, every shot [R: Kling, Seedance guides] |

### 11.2 Seeds (weak tool)
- Seedance 2.5 on OpenRouter: `seed` integer, determinism not guaranteed [R].
- Seedance 2.0 on fal returns a seed; whether it accepts one as input conflicts between sources, so confirm on the live form (01 §6). Ark schema: `seed` −1 to 4294967295; the same seed gives similar, not identical, output [V].
- FLUX 3 native: no seed; the draft → `draft_enhance` path locks seed and conditioning [V]. fal FLUX 3 Max has an optional `seed` [V, from 03].
- Treat seeds as weak continuity and references as strong [I].

### 11.3 Chaining (last frame of A → first frame of B) [I]
1. Export A's final frame losslessly (PNG) from the highest-quality output.
2. Inspect for softness; optionally upscale or clean with a composition-preserving image model.
3. Use it as B's first frame; restate the bible's anchor and constancy lines.
4. Quality decays per hop: after 2–3 hops, re-anchor to an original render.
5. Cut on motion completion so the join reads.

### 11.4 Native extension
- FLUX 3 `v2v`: `start_video`, continues from the final frames [V]; duration range in 03.
- Seedance: "Extend @Video1 by N seconds" (Dreamina), output duration matched [R]; Dreamina "Extend by 3s" tool for 2.0 Mini [R]; 2.5 multi-turn extension [R].
- Kling 4.0: extension up to 2 min "coming soon" [V, User Guide; the press release omits the qualifier].

### 11.5 Draft first
FLUX `draft: true` is a fast low-step preview at about a third of the cost; judge event legibility, composition and continuity, not texture [V]. Apply the same discipline elsewhere by prototyping on 480p/720p or Fast/Flash/Mini tiers [R], then rerun the approved prompt on the full tier.

## 12. Post-production

**Upscaling** [R unless marked]: Topaz Starlight 2.5/2.6 (realism diffusion upscaling for AI footage); Topaz Astra 2 (creative, invents detail, ~April 2026); Magnific video upscaler (built on Topaz Starlight, plus a non-generative "Precision" variant); FLUX Video Upscale (1.5–3×, duration preserved, blog 20 Aug 2026; limits in 03 §4.2); FLUX 3 `fhd`/`qhd`/`uhd` use a built-in upsampler [V].
- Architecture caveat [I]: generative upscalers hallucinate joint lines, mullions and signage. Use faithful/precision modes on façades, creative modes on landscape and atmosphere; compare against the original render.

**Frame interpolation [I]:** only for slow motion or retiming (Topaz Apollo/Chronos class, RIFE, Magnific interpolation [R], DaVinci Resolve optical flow). Interpolating fast parallax across fine grids (louvres, brise-soleil) shimmers; generate at the needed duration where possible.

**Grade [I]:** generate with the bible's fixed grade line; final grade in Resolve; match every shot to the hero render's white balance; add a light uniform film grain to unify AI and CG sources.

**Edit rhythm [I, Villeneuve-style architectural pacing]:**
- Hold wides 6–10 s; material inserts 2–4 s.
- Match-cut on shape (column → tree trunk, roof edge → horizon).
- Cut on motion completion.
- Land cuts on downbeats; Seedance can sync to `@Audio1` [R].
- For true hard cuts, generate shots separately and cut in the edit [R, MindStudio]; FLUX 3 and Kling also support labelled multi-shot / HARD CUT prompting [V, BFL].

## 13. Positive-only prompting: the evidence

Hard rule: every prompt describes only the wanted state. Evidence:
1. **No negative field on the targets:** Seedance 2.0/2.5, FLUX 3 Video, Kling 4.0 [V: Seedance fal / Replicate / Ark / Runware schemas, Kling 4.0 fal / Runware schemas, BFL FLUX 3 schema; 01 §6, 02 §10, 03 §2.3]. A negative can only sit in the main prompt, where the encoder reads it as content.
2. **BFL:** FLUX "respond[s] to what you describe, not what to avoid" [V, agent skill file].
3. **Runway:** "use positive phrasing only"; negatives "may produce unpredictable or even opposite results"; "No camera movement" → "The locked-off camera remains perfectly still"; a named exclusion still has to be interpreted as a concept and may be included [V].
4. **Google Vertex/Veo:** avoid "words such as 'no' or 'don't'" [V]; Veo uses a separate negative field the targets lack.
5. **Research:** CLIP-style encoders show "affirmation bias", often at chance on negated captions (Alhamoud et al., CVPR 2025) [V]. True CFG negatives have a "delayed effect" and can make the excluded object appear in early denoising (Ban et al., ECCV 2024) [V]; in-prompt negation is likely worse [I]. LLM-class encoders parse negation better but still weight every mentioned token as content [I].
6. **Distilled models** (FLUX dev/schnell, many fast tiers) run at effective CFG 1: a negative prompt has no path [R].
7. **Vendor slips** ("No on-screen text, no subtitles" in BFL's T2V guide; "Do not change the environment" in Seedance guides) [V/R]: rewrite them positively.

**Mechanism:** writing "warping" puts *warping* into the conditioning. Naming the failure primes the failure.

## 14. Hidden-negation traps and rewrite discipline

Banned inside prompt text (each still names the unwanted X):
- "no", "not", "without", "avoid", "never", "don't", "nothing", "zero X", "lacking", "minus", "free of".
- "-free" compounds: flicker-free, distortion-free, artefact-free, shake-free, blur-free.
- "un-" built on an unwanted noun: un-warped, undistorted.
- "instead of X", "rather than X", "less X", "reduced X", "prevent X", "eliminate X", "exclude X", "not cartoonish".

Rewrite discipline [I]:
1. Draft the prompt.
2. Scan it for every term above (whole words and compounds).
3. Replace each hit with the wanted state from Section 15.
4. Leave platform negative fields unauthored (Kling 3.0: blank or untouched default).
5. If something keeps appearing, delete its mention entirely and make the description of the wanted scene more complete (list the plaza's exact contents).
6. Exclusions by reference: assign roles ("@Image3 provides lighting and grade only").
7. Audio exclusions: list the sounds wanted ("ambient sound only: wind, distant birds, footsteps on gravel").

## 15. Negative-to-positive conversion table

Left column = intent or failure (explanatory only). Right column = text that may go into a prompt.

**Geometry and structure**
| Intent / failure | Positive phrasing |
|---|---|
| no warping / bending buildings | rigid, perfectly stable architecture; every wall, slab and column holds its exact form |
| no morphing | the building keeps one fixed identity and design from the first frame to the last |
| no deformed buildings | precise, architecturally correct geometry with true right angles and plumb walls |
| no distortion / fisheye | rectilinear perspective, straight verticals, two-point architectural perspective, shift-lens look |
| no leaning walls | verticals stay perfectly upright and parallel, as with a tilt-shift architectural lens |
| no extra floors / changing windows | exactly four storeys and a constant, evenly spaced window rhythm throughout |
| no melting details | crisp, sharp edges and clean arrises on every corner and reveal |
| no wobbly lines | straight, continuous mullions, glazing bars and joint lines |
| no inconsistent materials | identical {material} colour, grain and joint pattern in every frame |
| no new objects appearing | the scene holds only the elements of the first frame: {list} |
| no floating objects | every element sits firmly grounded, with soft contact shadows |
| no changing roofline | the roofline and parapet stay one clean, continuous line |
| no panel joints drifting | panel joints stay locked on a constant 1200 mm module across the whole elevation |
| no stairs or doors mutating | the stair keeps its exact riser count and the doors keep their exact positions |

**Temporal stability**
| Intent / failure | Positive phrasing |
|---|---|
| no flicker | steady, continuous illumination; stable exposure and uniform texture from frame to frame |
| no texture boiling / shimmer | locked, coherent surface texture; fine detail stays fixed to its surfaces as the camera moves |
| no moiré on louvres or mesh | louvres and mesh read as clean, evenly spaced lines throughout the move |
| no sky boiling | a calm sky with slow, gently drifting clouds |
| no jitter | smooth, fluid motion at a constant speed |
| no popping | gradual, continuous transitions |
| no jump cuts | one continuous single take |
| no crossfade between keyframes | the camera physically travels through real space in one continuous move from the opening view to the closing view |
| no speed changes | constant, even camera speed with a gentle ease-in and ease-out |

**Camera**
| Intent / failure | Positive phrasing |
|---|---|
| no camera shake | locked-off tripod shot / perfectly smooth gimbal-stabilised glide |
| no camera movement | locked-off camera, perfectly still; only the light and weather change |
| no zoom | fixed focal length; the camera itself dollies forward |
| no fast moves | slow, deliberate, steady camera movement |
| no handheld look | precise motion-controlled camera on a dolly track |
| no random angles | the camera keeps a steady eye-level height of 1.6 m throughout |
| no tilting horizon / Dutch angle | level horizon throughout |
| no focus breathing | focus holds steadily on the façade plane |

**Image quality**
| Intent / failure | Positive phrasing |
|---|---|
| no blur | tack-sharp focus across the façade; deep depth of field at f/8 |
| no motion blur (when unwanted) | crisp frames with a fast-shutter, high-clarity look |
| no noise | clean, low-noise image with a fine, subtle film grain |
| no low resolution | high-resolution detail; fine material texture legible at full frame |
| no blown sky | balanced exposure with full detail in sky and shadow, wide dynamic range |
| no crushed blacks | rich, open shadows with visible detail |
| no compression artefacts / banding | clean, smooth gradients in the sky and on plain surfaces |

**Style and realism**
| Intent / failure | Positive phrasing |
|---|---|
| no cartoon look | photorealistic live-action cinematography on a full-frame cinema camera |
| no CGI / render look | photographic realism: natural light falloff, subtle imperfections, weathering, real material response |
| no plastic materials | tactile, physically accurate materials: visible grain, pores, micro-roughness and patina |
| no oversaturation | natural, restrained palette; true-to-life material colours |
| no HDR look | natural tonal contrast, as in documentary architectural photography |
| no video-game look | filmic image with natural optical character |
| no dreamy glow | clear, crisp air with defined light and shadow |
| no "too perfect" newness | lightly weathered surfaces: rain streaking below sills, soft patina on the zinc |

**Content and people**
| Intent / failure | Positive phrasing |
|---|---|
| no extra people | the plaza is quiet; only {N} figures walk in the distance |
| no people | an empty, quiet space at dawn |
| no faces (Seedance restriction) | small distant figures seen from behind, soft in focus, as scale and life |
| no people walking through walls | figures walk along the paved path and enter through the open main doors |
| no cars | a pedestrianised street with clear paving |
| no text / watermark / subtitles | pure picture; plain surfaces; signage panels in a plain matte finish (watermark via `watermark: false` on Seedance) |
| no logos | plain neutral surfaces |
| no clutter | a minimal, tidy, composed scene |
| no animals | *(instruction, not prompt text: leave animals unmentioned and list everything that should appear)* |

**Light**
| Intent / failure | Positive phrasing |
|---|---|
| no changing lighting | constant midday daylight; sun direction and shadow length stay fixed |
| no harsh shadows | soft, diffuse overcast light with gentle shadows |
| no flat lighting | directional low-angle sunlight raking across the façade, revealing texture |
| no colour shifts | consistent neutral white balance throughout |
| no lens flares | clean optics; the sun sits outside the frame |
| no sudden time change | the light holds at golden hour for the full shot |
| no reflections jumping on glass | glazing reflects the same sky and trees steadily as the camera moves |

**Reference control and audio**
| Intent / failure | Positive phrasing |
|---|---|
| don't copy the background from @Video1 | @Video1 supplies camera motion only; the setting comes entirely from @Image1 |
| don't change the building | the building from @Image1 appears exactly as designed in every frame |
| don't use the people in @Image3 | @Image3 provides lighting and grade only |
| no music | ambient sound only: {wind, rain on zinc, distant traffic} |
| no dialogue / voiceover | natural ambience only: {footsteps on gravel, birdsong, water} |

## 16. General video prompt structure

BFL order: subject and action → camera → scene and atmosphere → motion qualities → continuity; one framing term, one movement term, one clear action ("low tracking shot" reads; "low aerial handheld orbit push-in" does not) [V]. Runway (as relayed): subject motion → scene → camera → style [R]. RunDiffusion/Seedance: references → scene → action → camera → timing → audio [R].

**Skill order (architecture, all modes) [I]:**
1. References and roles (multi-reference or first/last only).
2. Shot header: size, angle, lens ("Wide establishing shot, eye level, 24 mm").
3. Subject anchor: building plus 2–4 defining features (very short in I2V).
4. Camera move: one named move, direction, speed, end framing.
5. World motion: light, weather, water, foliage, people as texture.
6. Light and atmosphere: source, direction, quality, time, season.
7. Materials in close shots: material systems (material, finish, joints, module, weathering, light response).
8. Constancy block (positive).
9. Look: lens character, grade, grain (one fixed line per project).
10. Audio (optional): named ambience.

**Length.** BFL: "Start short to explore an idea, then lengthen the prompt to lock in the details that matter"; "Over-stuffing can make motion less coherent" [V]. Kling accepts long prompts and expands short ones [V/R; cap in 02]. Working targets [I]:
| Mode | Words |
|---|---|
| T2V | 60–150 |
| I2V | 40–100, motion-weighted |
| First+last frame | 40–90 |
| Multi-reference | role lines + 60–150 |
| Timestamped multi-beat | ~25–50 per beat |

## 17. Temporal phrasing and beat budgets

- **Single shot:** "The shot begins on… / the camera then… / it ends on…" — one verb chain, chronological.
- **Beat budget:** BFL: "two or three [beats] for a 5-second clip" [V]. Luma: a 4 s clip carries one subject, one action, one camera move, one mood [R].
- **Timestamps:** "0–3s:", "3–6s:" or "[0s] [2s] [4s]"; one action and one camera instruction per beat; end with one global style line [R, Luma/MindStudio]. Kling: timestamp order equals keyframe order [V].
- **Multi-shot:** FLUX 3: label each shot and mark "HARD CUT" [V]. Kling: `multi_prompt` / `shot_N_prompt` fields [V/R].
- **One move per shot [I]**, from BFL's beat limits and single-term camera advice [V] and Emily2040 / Magic Hour (replace multiple moves with a locked frame or one slow push-in) [R]: compound moves only as one physical path ("a rising arc") on clips of about 10 s or longer. For maximum material fidelity, lock the camera and let only light and weather move; reported as the safe mode for fine detail and logos [R].

## 18. Architectural camera-move phrase bank

Full camera vocabulary lives in the camera reference file; these are the workflow-safe defaults (each one nameable as one move, so it also passes the Section 5.2 reachability test):
- **Dolly-in:** slow dolly-in along the central axis toward the entrance, constant speed, ending on a medium shot of the doors
- **Truck:** lateral truck left along the façade at walking pace, revealing the repeating bays one by one
- **Pedestal:** slow pedestal rise from ground level to the roofline, verticals perfectly upright
- **Orbit segment:** a 30-degree orbit clockwise around the corner at constant radius, pivoting on the corner column
- **Pull-back:** slow pull-back from a close detail of the timber joint to reveal the full pavilion in its landscape
- **Locked time-lapse:** locked-off camera; the sun sweeps from morning to late afternoon and shadows rotate across the courtyard
- **Drone establishing:** high, slow forward drone glide toward the building at a steady altitude, gentle descent in the final seconds
- **Interior walk:** steadicam glide at eye level through the doorway into the double-height hall, smooth and continuous
- **Rack focus:** macro shot; focus pulls slowly from the foreground brick arris to the courtyard beyond

## 19. Example prompts

Every example is positive-only. Swap tokens to the host's syntax (Section 8).

**A. Seedance 2.0 — first frame (I2V) — 8 s, 16:9**
```text
The three-storey board-marked concrete gallery with deep-set bronze window reveals and a cantilevered entrance canopy. The camera performs a slow, steady dolly-in along the central axis toward the entrance, ending on a medium shot of the canopy soffit. Low autumn sunlight rakes across the façade, picking out the timber grain imprinted in the concrete and the regular grid of tie holes; long shadows hold still on the gravel forecourt. Birch leaves drift gently across the foreground. The architecture stays rigid and true throughout: straight verticals, crisp arrises, constant board-mark texture and joint lines. Natural colour, fine film grain, 35 mm full-frame look. Audio: soft wind, a few distant birds, gravel crunching faintly underfoot.
```

**B. Kling 4.0 — first + last frame from one Enscape camera path — 10 s, 16:9**
```text
One continuous shot from the first frame to the last frame. The camera trucks right along the timber-clad terrace at an even walking pace, the vertical larch slat screen sliding past in the foreground as the lake view opens beyond. The building keeps identical geometry, materials and soft overcast daylight from start to finish; the slats stay evenly spaced and perfectly vertical. The lake surface ripples gently and reeds sway at the water's edge. The shot arrives precisely at the closing composition of the last frame and holds still for the final second. Audio: light wind, water lapping against the jetty.
```

**C. FLUX 3 Video — `i2v`, keyframes at [0, 5, 10] s, `duration` 10 — 16:9, locked camera day to dusk**
```text
Locked-off camera, perfectly still. A single continuous time-lapse on the glass-and-limestone library: warm late-afternoon sun fades through golden hour into deep blue dusk while the interior lights glow on floor by floor, from ground to top. The honed limestone cladding, slim bronze mullion rhythm and flat roofline stay exactly constant; only light, sky and reflections change. Clouds drift slowly across the sky and the reflections in the glazing deepen to cobalt. Clean, calm photographic realism with natural colour. Audio: a quiet evening square, distant footsteps, a soft breeze.
```

**D. Seedance 2.0 reference-to-video (fal) — clay fly-through + stills — 10 s, 16:9**
```text
@Image1 is the building: its exact massing, five storeys and folded zinc roof. @Image2 is the cladding sample: dark pre-weathered zinc standing seams at a 430 mm module with a soft matte sheen. @Image3 provides lighting and grade only: low winter sun with cool blue shadows. @Video1 provides camera motion only: follow its exact path and speed. The camera glides around the north-east corner as low sun grazes the standing seams, each seam catching a thin line of light. Thin mist drifts across the river in the foreground. Rigid, precise architecture with straight verticals; one continuous take; photorealistic documentary cinematography. Audio: river current, a gull far off, wind across the roof edge.
```

**E. Kling 4.0 Omni — material element + light reference — 6 s, 1:1 detail insert (Kling aspects in 02 §4)**
```text
@Image1 is the brick pavilion: its exact arch rhythm and Flemish bond. @Element1 is the hand-made brick: warm red-brown faces with soft creased surfaces and recessed lime-mortar joints. @Image2 provides lighting only: low raking morning sun. Macro close-up on the brick arch springing; the camera drifts slowly upward along the arch at constant speed. Raking light catches every crease in the brick faces and the shadowed recess of each mortar joint. Dust motes float in the sunbeam. Brick courses stay perfectly level and evenly spaced throughout. Natural warm colour, fine grain, shallow depth of field at f/2.8. Audio: morning birdsong, a soft breeze.
```

**F. Kling 4.0 — Keyframes mode, 4 keyframes, construction sequence — 12 s, 16:9, locked camera**
```text
Locked-off camera, perfectly still, one continuous construction time-lapse on the hillside site. 0–3s: the cleared site with the poured concrete plinth, survey pegs and a parked excavator. 3–6s: the glulam timber frame rises column by column across the plinth, the crane swinging steadily overhead. 6–9s: cross-laminated timber floor panels and the charred larch cladding close the envelope from ground to eaves. 9–12s: the finished pavilion stands complete, glazing installed, the landscape seeded green and the site clear. The column grid, plinth edge and hillside stay in exactly the same place in every frame. Soft overcast daylight throughout; natural documentary colour. Audio: distant machinery fading to birdsong and wind.
```

**G. Seedance 2.5 — first frame chained from the last frame of the previous shot — 8 s, 16:9, interior**
```text
The double-height oak-lined reading hall with its exposed glulam roof beams and tall north-facing clerestory. The camera continues a steady steadicam glide at eye level along the central aisle, ending on a medium shot of the long oak reading table. Cool north light falls evenly from the clerestory, revealing the straight vertical grain of the oak panelling and the shadow gaps between panels. A reader turns a page in soft focus at the far end of the table. Beams, panel joints and the clerestory mullions stay perfectly straight and evenly spaced throughout. Calm, restrained grade with natural colour and fine grain. Audio: the soft room tone of a quiet library, a page turning.
```

**H. Seedance (Dreamina) — extension — +5 s, matched to source**
```text
Extend @Video1 by 5 seconds. The camera continues its slow drone glide over the estuary at the same altitude and speed, the timber boathouse holding the centre of frame. The low sun keeps the same warm angle across its cedar-shingle roof and tarred black weatherboarding, each board edge catching a thin highlight, and the tide channels glitter gently. The boathouse keeps its exact form, board rhythm and roof pitch. Natural colour, fine grain, matched to the source clip. Audio: wading birds calling, wind over the water.
```

**I. FLUX 3 Video — T2V multi-shot competition mood film — 15 s, 16:9**
```text
Shot 1, 0–6s: Wide establishing shot, eye level, 24 mm. A low sauna pavilion of charred timber sits on black basalt rocks at the edge of a fjord; the camera dollies slowly forward across wet rock as sea mist drifts past the full-height glazing. HARD CUT. Shot 2, 6–10s: Close-up, 50 mm. Fine rain beads on the charred timber boards, each alligator-cracked surface glinting under soft grey light; the camera holds still. HARD CUT. Shot 3, 10–15s: Medium shot from inside, 35 mm. Warm 2700 K light glows on cedar benches as the fjord fades into blue dusk beyond the glass. Rigid, precise architecture with straight verticals in every shot; photoreal documentary cinematography, restrained cool grade, fine grain. Audio: waves on rock, rain on timber, a stove crackling softly.
```

## 20. Open uncertainties

- Seedance 2.0 BytePlus prompt guide body unreadable; tag convention varies by host [R]. Default to the host's label (`@Image1` on fal).
- Kling 4.0 official API status unconfirmed [R]; launch date conflicts (see 02). White-model/depth-video formats undocumented [R].
- FLUX 3 cookbook vs API reference keyframe fields disagree [V]; follow the API reference.
- Seedance 2.0 above 720p on hosts is probably upscaled (see 01).

## Sources

**Seedance**
- https://seed.bytedance.com/en/public_papers/seedance-2-0-advancing-video-generation-for-world-complexity
- https://fal.ai/models/bytedance/seedance-2.0/reference-to-video/api
- https://fal.ai/models/bytedance/seedance-2.0/image-to-video/api
- https://docs.byteplus.com/docs/ModelArk/2291680
- https://docs.apiyi.com/ko/faq/seedance-first-frame-mixed-with-reference.md
- https://magichour.ai/blog/seedance-20-reference-guide
- https://magichour.ai/blog/first-frame-last-frame-ai-video
- https://github.com/Emily2040/seedance-2.0/blob/main/references/first-last-frame-guide.md
- https://www.rundiffusion.com/seedance-2-0-prompt-guide
- https://lumalabs.ai/learning-center/articles/seedance-2.0-complete-guide
- https://www.mindstudio.ai/blog/timeline-prompting-seedance-2-cinematic-ai-video-3
- https://technode.com/2026/07/31/bytedance-launches-seedance-2-5-video-generation-model/
- https://openrouter.ai/bytedance/seedance-2.5

**Kling**
- https://kling.ai/blog/kling-4-multiple-keyframes-guide
- https://fal.ai/learn/tools/what-is-kling-4-0
- https://useapi.net/docs/articles/kling-4-api
- https://useapi.net/docs/api-kling-v1/post-kling-videos-omni
- https://letsdatascience.com/news/kling-ai-opens-kling-40-to-all-users-d9dc6422
- https://bernama.com/en/press/news.php?id=2622471
- https://fal.ai/models/fal-ai/kling-video/v3/pro/image-to-video/api
- https://www.seedance.tv/blog/kling-4-0-keyframes-omni-reference

**FLUX (Black Forest Labs)**
- https://docs.bfl.ai/guides/prompting_video_overview.md
- https://docs.bfl.ai/api-reference/utility/generate-a-video-with-flux-3.md
- https://docs.bfl.ml/flux_3/flux3_video.md
- https://docs.bfl.ml/guides/prompting_video_image_to_video.md
- https://docs.bfl.ml/cookbook/video_start_from_images.md
- https://docs.bfl.ml/guides/prompting_video_text_to_video.md
- https://docs.bfl.ml/guides/prompting_video_camera_terms.md
- https://docs.bfl.ai/.well-known/agent-skills/bfl/skill.md
- https://github.com/black-forest-labs/skills
- https://docs.bfl.ml/llms.txt
- https://openrouter.ai/black-forest-labs/flux-3-video-20260804

**Google and Runway**
- https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide
- https://developers.googleblog.com/en/introducing-veo-3-1-and-new-creative-capabilities-in-the-gemini-api/
- https://help.runwayml.com/hc/en-us/articles/39789879462419-Gen-4-Video-Prompting-Guide
- https://help.runwayml.com/hc/en-us/articles/48324313115155-Image-to-Video-Prompting-Guide
- https://help.runwayml.com/hc/en-us/articles/47313698911891-Introduction-to-Prompting
- https://releasebot.io/updates/runwayai/runwayai
- https://www.eachlabs.ai/blog/veo-3-1-first-and-last-frame-guide

**Negation research**
- https://arxiv.org/abs/2406.02965v1 (Ban et al., ECCV 2024)
- https://cvpr.thecvf.com/virtual/2025/poster/34106 and https://ar5iv.labs.arxiv.org/html/2501.09425 (Alhamoud et al., CVPR 2025)
- https://huggingface.co/spaces/ginipick/StyleGen/raw/a250cb9a7c6fb726ae9e9ac0d25c2c3c25920a7b/web/templates/flux_schnell.json

**Architecture pipelines**
- https://www.chaos.com/press/veras-ai-architecture-enscape-vray-corona
- https://aecmag.com/visualisation/chaos-launches-ai-image-to-video-generator/
- https://www.aifire.co/p/ai-vs-render-farm-professional-archviz-workflow-2026
- https://recapio.com/digest/3d-to-final-image-2026-ai-workflow-by-arch-viz-artist
- https://fr.reroom.ai/tutorial/how-to-turn-3d-clay-model-into-realistic-render
- https://www.seedance.tv/blog/ai-video-generator-architecture-interior-design-2026
- https://visualizee.ai/blog/seedance-2-0-multimodal-video-generation

**Post-production**
- https://docs.magnific.com/api-reference/video/video-upscaler-topaz/overview
- https://www.buildfastwithai.com/blogs/topaz-astra-2-ai-video-upscaler-prompt-controls
- https://fal.ai/learn/tools/video-to-video-upscalers
- https://openrouter.ai/black-forest-labs/flux-video-upscale-20260819
