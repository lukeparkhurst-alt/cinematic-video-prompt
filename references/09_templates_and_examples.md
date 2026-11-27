# Templates, Shot Library and Worked Examples

Use this file when assembling a finished prompt: field order for one shot, fill-in templates per workflow, the named architectural shot library, director-spirit examples, a complete worked competition sequence, settings lines, the output contract and the silent preflight.
Model limits, IDs, field names and tag syntax are canonical in `01_seedance.md`, `02_kling.md`, `03_flux_video.md`; camera in `04`, light in `05`, styles in `06`, materials in `07`, workflow choice and the full negative-to-positive table in `08`. This file points there and restates no limit tables.

Evidence: **[V]** verified primary · **[R]** reported · **[I]** skill synthesis · **[unverified]**. Snapshot 2 Nov 2026. Almost everything here is [I], built on the [V]/[R] facts in 01–08.

Every `text` block below: positive wording only; every sentence changes pixels or sound; the building is rigid and photoreal; materials written as systems; one camera move. Labels and settings sit outside the prompt.

---

## 1. The master video-prompt architecture

### 1.1 Field order for one shot [I: Volcengine formula + Runware "name the shot first" + Kling Omni structure + BFL checklist]

| # | Field | Write | Notes |
|---|---|---|---|
| 1 | **Mode and references with roles** | One role sentence per asset: "@Image1 is the building: hold its massing, openings and façade rhythm exactly." Frames in plain words ("the first frame") | Reference, first+last and keyframe modes only. Hero = `@Image1`. Host syntax §2.9 |
| 2 | **Shot size, angle, lens** | "Wide establishing shot, eye level at 1.6 m, 24 mm, deep focus" | One framing term (BFL) |
| 3 | **The ONE camera move** | Verb + subject-relative direction + speed/easing + start state + end state + amplitude: "dollies slowly forward along the axis toward the entrance, about 4 m, ending on a medium shot of the doors" | Must pass the one-move test (§7). Static: "locked-off tripod; the frame holds perfectly still" |
| 4 | **Identity anchors** | Building noun + 2–4 traits with counts: "the four-storey library, twelve bays, folded zinc roof" | Minimal in I2V. Same noun every shot |
| 5 | **Material systems** | 2–4 materials: material + finish + joint/module + light response + age (07 §7) | Lead with materials in close shots |
| 6 | **Light, atmosphere, time** | Source + direction + quality + colour/K + what it reveals + behaviour over time (05 §1) | One dominant key; any beam names its medium |
| 7 | **Environmental motion** | People as scale, water, foliage, cloud shadows, curtains, steam, snow | Slow camera, moving world |
| 8 | **Stability clause** | "Rigid, perfectly stable architecture; straight true verticals; mullion spacing constant through the whole shot; one continuous take." | Always; add counts that matter |
| 9 | **Style / grade / texture** | One fixed project grade line | Identical across a sequence |
| 10 | **Sound line** | "Audio:" (Seedance) / "Sound:" (Kling) / "Ambience: … Effects: …" (FLUX), named sources | Or switch the audio field off (§6) |

Trim order when long: keep references, camera, stability, light; cut style and environment first. In I2V trim identity and materials hardest (02 §8.2 uses the same priority).

### 1.2 Word counts per model and mode [I; Seedance from 01 §8, others from 08 §16]

| Mode | Seedance 2.0 / Fast / Mini / 2.5 | Kling VIDEO 4.0 / Flash | FLUX 3 Video / Max |
|---|---|---|---|
| T2V single shot | 70–140 | 90–160 (detail is followed "faithfully") | 60–120 (start short) |
| I2V | 40–100, motion-weighted | 50–110, describe the change | 40–90 |
| First + last | 40–90 | 40–90 | 40–80 |
| Multi-keyframe | Dreamina UI only | 25–50 per interval | 25–50 per beat |
| Multi-reference | role lines + 60–140 | role lines + 60–150 | n/a (no references yet) |
| Edit | camera-only edit 30–60 | 15–50 | 15–50 ("shortest prompt that names the change") |
| Multi-shot | 2.0: 120–200, ≤3 shots · 2.5: 180–300, 4–6 shots | each `multi_prompt` shot ≤512 chars (~70 words) | identity block + 40–60 per shot |
| Debug pass | below 100; keep geometry, camera, light | same | same |

---

## 2. Workflow templates

Slots in `{braces}`; delete unused slots, return no unresolved braces; swap tags per §2.9.

### 2.1 Text-to-video

```text
{Shot size}, {angle and height}, {lens}, {focus}. The camera {one move} {subject-relative direction} at {speed and easing}, starting on {start framing} and ending on {end framing}, one continuous take. {Building noun, 2–4 traits, counts}. {Material system 1}; {material system 2}. {Light source, direction, quality, colour, what it reveals}. {Environmental motion}. Rigid, perfectly stable architecture, straight true verticals, {module} constant through the whole shot. {Grade line}. Audio: {near}, {mid}, {far}.
```
FLUX one-liner form: `{camera} shot of {subject} {action} in {environment}. {details}` [V]. Kling accepts labelled lines (`Scene and texture: … Camera tone: … Sound: …`) [V].

### 2.2 First frame (I2V)

```text
{Anchor: the building with 2–4 preservation-critical features}. The camera {one move} {direction} at {speed}, past {anchor in frame}, ending on {end framing}. {Light as in the image, then any change}. {Environmental motion}. The architecture holds its exact geometry, proportions and materials from the first frame throughout; {material} texture and joints stay crisp and fixed. {Look line matching the image}. Audio: {sounds}.
```
Kling opener: "The first frame is the finished design: keep its architecture, materials and composition exactly as shown." [V principle]. FLUX: words on motion plus one compact stability clause [V/I]. Seedance Fast/Mini simple moves can run under 20 words [R].

### 2.3 First + last frame

```text
{Seedance/FLUX: One continuous shot from the first frame to the last. | Kling: Begin exactly on the first frame and arrive exactly on the last frame.} The camera {single named move} from the opening view to the closing view at a {slow, steady} pace, {path, amplitude}. The {building} holds identical geometry, materials and {light state} throughout; {the one world change, if any}. {Secondary motion}. The shot arrives precisely at the closing composition and holds still for the final second.
```
One variable only (camera OR world change); frames from one 3D rig, or B edited from A; pass §7 reachability. Unavailable on Kling 4.0 Flash [V]. Seedance honours the first frame more than the last, hence the hold [R].

### 2.4 Multi-keyframe, timestamped

**Kling 4.0** (kling.ai Keyframes; fal `middle_image_urls`):
```text
{N} keyframes in order: {state 1} (first frame), {state 2} (keyframe 2), {state 3} (last frame). One continuous {gimbal/tripod} shot, {lens}, {height}, {pace}. 0–{a}s, keyframe 1 to 2: {one move or change}. {a}–{b}s, keyframe 2 to 3: {one move or change}, holding still for the final second. {Materials stay crisp and fixed to their surfaces}. Sound: {sounds}.
```
**FLUX 3 Video** (`keyframes` as `[seconds, image]`, explicit `duration`):
```text
0–{a}s — {camera and event}. {a}–{b}s — {camera and event}. Continuous single take, constant {lens}, {pace}, {consistent light}, {stability clause}.
```
Add a keyframe only where the visual state changes [V Kling]; three spaced pins beat many [R]; all keyframes from one base image or 3D file [R/V].

### 2.5 Multi-reference

**Seedance** (fal/Runware/Dreamina `@Image1`; Replicate `[Image1]`; Morphic `@Image 1`):
```text
@Image1 is the building: hold its {massing, openings, rhythm} exactly. @Image2 sets the materials: {systems in board order}. @Image3 sets the light and colour grade only. @Video1 provides the camera path, framing and timing only. {Shot size, lens}. {The one move in words}. {Environmental motion}. Rigid, exact architecture, {counts} constant from first frame to last. {Grade}. Audio: {sounds}.
```
**Kling 4.0 Omni Reference** (kling.ai/fal `@Image1 @Video1 @Element1 @Voice1`; Runware `<<<image_1>>>`):
```text
@Image1 defines the building; preserve its {massing, openings, roof}.
@Element1 defines {the façade module}; preserve its {profile, finish}.
@Video1 is a white-model flythrough: use it only for the camera path, pacing and massing.
Scene and texture: {setting, material systems}; visual style: {grade}; camera tone: {lens, height, stabilisation, one continuous take}.
0–{a}s: {beat}. {a}–{b}s: {beat}.
{Stability clause}.
Sound: {diegetic ambience}.
```
3–5 assets, one job each, same set and order across a sequence [V/R, 01 §5, §7]. Seedance reference mode excludes first/last frames (HTTP 400); kling.ai Omni excludes Keyframes [R/V].

### 2.6 Video edit

**Kling 4.0** (`kling/v4/video-to-video/edit`; Runware "Edit `<<<video_1>>>`"):
```text
Edit @Video1. {One change described physically}. Keep everything else unchanged: the camera movement, the building geometry, every material{, the people}.
```
**FLUX Video Edit [fast]** (one change per request; chain passes):
```text
{What each surface or block becomes: material, finish, joints, light}. Same camera path, same speed, same framing, same {outlines}.
```
**Seedance 2.5 camera-only edit** [V pattern] (Ark edit task, `duration: -1` only, 01 §4/§6):
```text
Adjust only the camera movement: the camera now {one move: start, route, end}. The building, materials and light stay exactly as in the source clip. {Stability clause}.
```

### 2.7 Extend / continue

```text
{Seedance/Dreamina opener: Extend @Video1 by {N} seconds. | FLUX v2v opener: The shot continues.} The camera continues its {move} at the same {speed, height, direction}, {then eases out and settles on {end framing}}. The same {light state} holds; {material} keeps its exact form and rhythm. {Grade}, matched to the source clip. Audio: {sounds}.
```
Seedance seams: trim 6 frames from the end of the earlier clip, 1 from the start of the next [V]; 2.5 allows up to two extension passes [R]. FLUX `v2v`: integer `duration` 5–15 s, source context up to 4 s; write from the final beat, restate light and lens [V/R, 03 §2.2, §6.4].

### 2.8 Multi-shot

**Seedance 2.0** (≤3 shots per 15 s, no timestamps) / **2.5** (declare count and cut type; coarse contiguous ranges such as `[0-6s]`):
```text
A {duration} architectural film in {N} shots, hard cuts, one consistent {light}. The building: {identity block}. Shot 1: {size, lens, one move, event}. Cut to Shot 2: {…}. Cut to Shot 3: {…}. The {building} keeps identical form, cladding rhythm and window positions in every shot. Audio: {sounds}.
```
**Kling 4.0** fal `multi_prompt` (entries ≤512 chars, durations sum to the total, light and weather text repeated in each):
```text
Shot {n} ({d}s): {size}. {Identity sentence}. {Same light sentence}. {One move, lens, stability}.
```
**FLUX 3 Video** six-element schema (identity block verbatim in every shot):
```text
Core summary: {one line}. Subject description: {identity block}. SHOT ONE [0–{a}s]: {size, lens, move}; {identity block}; {event}. HARD CUT. SHOT TWO [{a}–{b}s]: … Audio: Ambience: {…}. Effects: {…}. Style & colour: {grade line}.
```

### 2.9 Tag syntax quick map (details 01 §7, 02 §6)

| Host | Image | Video | Audio / element / voice | Frames |
|---|---|---|---|---|
| Seedance on fal, Runware, Dreamina | `@Image1` | `@Video1` | `@Audio1` | fal `image_url`, `end_image_url` |
| Seedance on Replicate / Morphic | `[Image1]` / `@Image 1` | `[Video1]` / `@Video 1` | `[Audio1]` / `@Audio 1` | — |
| Seedance on Ark / Volcengine | `content[]` roles; prompt "image 1" / `图片1` | `视频1` | `音频1` | roles `first_frame`, `last_frame` |
| Kling 4.0 kling.ai, fal | `@Image1` | `@Video1` (edit source = `@Video1`) | `@Element1`, `@Voice1` | plain words |
| Kling 4.0 Runware | `<<<image_1>>>` | `<<<video_1>>>` | `elements.voices` | `frameImages` |
| FLUX 3 Video | none (positional) | `start_video` | — | `keyframes` |

---

## 3. Architectural shot library

Edit length = time in the cut; generate 1–3 s longer and trim the cleanest section [I]. Each prompt label gives the best route; check durations in 01–03.

| ID | Shot | Purpose | Camera spec | Edit |
|---|---|---|---|---|
| S01 | Dawn aerial establishing | Site, climate, scale | High drone glide forward, horizon level, 24 mm, gentle descent as a subordinate clause | 6–10 s |
| S02 | Approach along landscape axis | Arrival | Eye-level dolly forward at 1.6 m, 35 mm | 5–8 s |
| S03 | Threshold push-through | Compression | Push through a doorway, focal length fixed | 4–6 s |
| S04 | Compression–release reveal | Hero interior | Low passage into tall volume, 2 s hold | 6–10 s |
| S05 | Stair ascent | Vertical sequence | Gimbal rise up the stair, walking pace | 5–8 s |
| S06 | Structural soffit tilt | Span, tectonics | Slow tilt from column to soffit | 4–6 s |
| S07 | Light-shaft interior | Light as subject | Locked-off; beam through steam or haze | 6–10 s |
| S08 | Material macro, raking light | Material truth | Macro slider 10–30 cm, 100 mm | 2–5 s |
| S09 | Rain on surface macro | Weather on material | Locked-off macro | 3–5 s |
| S10 | Joint / junction insert | Construction detail | Hand's-width slide, focus held on the joint, 90 mm (for a focus pull use S23: camera static) | 3–5 s |
| S11 | Orbit hero | Volume, two elevations | 30° orbit, constant radius, 35 mm | 6–8 s |
| S12 | Dusk glow lights-on | Climax, poster frame | Locked-off; interiors warm on | 8–12 s |
| S13 | Cloud-shadow façade time-lapse | Light over form | Locked-off | 6–10 s |
| S14 | Top-down plan reveal | Plan order | Overhead drone rising, heading held | 6–8 s |
| S15 | Water reflection | Symmetry | Locked-off at pool height | 5–8 s |
| S16 | People-as-scale stillness | Scale, life | Locked-off wide, one distant figure | 6–10 s |
| S17 | Model-to-reality | Design to place | Clay clip materialised by edit | 6–10 s |
| S18 | Snow / fog weather | Season, atmosphere | Slow lateral track | 6–10 s |
| S19 | Night interior from outside | Lantern, programme | Micro-drift forward at eye level (a few cm) | 6–10 s |
| S20 | Façade rhythm truck | Module, structure | Lateral truck parallel to bays, 50 mm | 5–8 s |
| S21 | Pull-back context reveal | Detail to context | Crane back and up from a medium shot (first+last: start no tighter than medium so the pair stays reachable) | 6–10 s |
| S22 | Pedestal rise held level | Height, true verticals | Vertical rise, heading square | 6–10 s |
| S23 | Rack-focus detail to context | Near to far | Static; focus pull | 3–5 s |
| S24 | Construction sequence | Making | Locked-off; staged keyframes | 8–12 s |

**S01** · Seedance 2.5 · R2V (`@Image1` hero, `@Image2` materials, `@Video1` clay drone path) · 10 s · 21:9
```text
@Image1 is the building: hold its massing, roof and openings exactly. @Image2 sets the materials: vertical larch boards weathered silver-grey and a charcoal standing-seam zinc roof. @Video1 provides the camera path and timing only. High aerial shot, 24mm, one slow forward glide toward the long low hall on the wooded headland, horizon level, descending gently as it nears. Dawn mist lifts off the lake; low first sun from the east slides down the larch boards and warms them to pale gold, each seam a fine shadow line. Rigid, exact architecture, board rhythm constant. Audio: wind over water, distant birdsong.
```

**S02** · Kling 4.0 · first + last frame (frames 0 and N of one Enscape path) · 8 s · aspect from start image
```text
Begin exactly on the first frame and arrive exactly on the last frame. The camera dollies slowly forward at 1.6 m eye height along the raked gravel axis toward the entrance, about six metres, 35 mm, constant speed. Feather reed grass sways at the path edges; low morning sun from frame left draws long shadows across the gravel. The pavilion of pale buff brick in stretcher bond, flush lime joints catching the low sun, keeps its exact five-bay front. Sound: gravel underfoot, a blackbird.
```

**S03** · Seedance 2.0 · I2V first frame · 6 s · ratio auto
```text
The fumed-oak pivot door of the limestone gallery stands open. The camera glides forward on a dolly through the doorway at slow constant speed, the jambs passing faster than the far wall, ending in the centre of the hall, where soft north light from the long rooflight washes the pale limestone walls and the honed floor in its 600 mm grid. Focal length fixed at 35mm, straight true verticals, the architecture identical to the first frame. Audio: footsteps on stone.
```

**S04** · FLUX 3 Video · `i2v` pins `[[0,A],[4,B],[7.5,C]]` · `duration: 8` · 16:9
```text
0–4s — the camera glides at walking height along a low, dim passage lined in dark oiled oak toward a bright opening. 4–8s — the space rises into a double-height lime-plaster hall under a long north clerestory, cool even daylight washing the upper walls; the camera eases out and holds on the far window. Constant 24mm lens, steady pace, every joint and plaster edge straight. Ambience: room tone opening into a larger hall.
```

**S05** · Kling 4.0 · first + last frame · 8 s · aspect from start image
```text
Begin exactly on the first frame and arrive exactly on the last frame. A smooth gimbal move climbs the white-oiled oak stair at slow walking pace, 24 mm at eye height, toward the bright landing. The stair keeps exactly sixteen treads with brass nosings; a slot window lays a long bar of afternoon sun across the upper steps. Treads, handrail and wall edges stay straight and fixed. Sound: soft footsteps on oak.
```

**S06** · Seedance 2.0 · I2V first frame · 6 s · ratio auto
```text
From the base of a glulam column in the timber market hall, the camera tilts slowly upward to the roof, ending on a worm's-eye view of a steel node where four beams meet with crisp bolt patterns. Fine lamination lines run along every member; soft daylight from the ridge rooflight grades down the timber. Every member holds its exact curve and spacing. Audio: quiet hall murmur, wings far above.
```

**S07** · Seedance 2.0 · I2V first frame · 10 s · ratio auto
```text
Locked-off tripod shot; the frame holds perfectly still. A crisp-edged shaft of low winter sun from the high slot window cuts through drifting steam and lands as a bright bar on the honed granite floor beside the still pool, creeping a few centimetres across the stone. The board-marked concrete walls fall into soft shadow that holds their timber grain. Granite joints and bench slats stay crisp and fixed. Audio: water lapping, a slow echoing drip.
```

**S08** · FLUX 3 Max (fal) · t2v · `seed` fixed · 5 s · 16:9
```text
Macro slider shot on a 100mm macro lens, moving left about twenty centimetres across board-formed concrete: Douglas fir grain in 120 mm horizontal planks, a crisp tie hole and a sharp pour line pass through frame. Low golden sun rakes the relief from frame right, each air pocket holding a pin-point shadow. Shallow depth of field, plank lines perfectly parallel, fine grain.
```

**S09** · Seedance 2.0 Fast · t2v · 5 s · 16:9
```text
Locked-off macro frame on a 100mm lens at a mid-grey pre-weathered zinc standing-seam roof edge in steady rain. Droplets gather along each 25 mm seam and run down in bright beads; the matte surface darkens to a soft sheen and a thin stream spills onto dark slate below. Seams stay straight and evenly spaced. Cool overcast light. Audio: close rain on metal, drips onto stone.
```

**S10** · Kling 4.0 · I2V first frame · 5 s · aspect from start image
```text
The first frame is the finished detail; keep it exactly as shown. The camera slides right by a hand's width at a slow constant speed, focus held on the brushed bronze mullion meeting the honed limestone sill, a precise 5 mm shadow gap between them; the walled garden beyond stays a soft green blur where birch leaves tremble. Warm late sun from frame left grazes the stone grain and draws a thin highlight down the bronze edge. 90 mm lens, every edge crisp and straight. Sound: garden birdsong.
```

**S11** · Kling 4.0 · first + last frame · 8 s · aspect from start image
```text
Begin exactly on the first frame and arrive exactly on the last frame. The camera orbits clockwise 30 degrees around the corner of the copper-clad chapel at constant radius and eye height, 35 mm, ending on a three-quarter view of the side elevation and slot window. Birch trunks in the foreground pass faster than the chapel. Soft diffuse morning light through mist from frame left sheens the pre-patinated standing-seam copper, chocolate brown with pale verdigris streaks below each drip edge. Level horizon, chapel rigid. Sound: forest hush.
```

**S12** · FLUX 3 Video · `i2v` two keyframes (B = FLUX 3 Image edit of A) · `duration: 10` · 16:9 · `generate_audio: false`
```text
One locked-off frame on a tripod, building and camera perfectly still while time passes: the late sun sinks and fin shadows soften across the larch boards, the sky deepens through amber into cobalt blue hour, and the reading-room lights warm on floor by floor until the ribbon window glows a steady 2,700 K gold. Façade geometry, board rhythm and bronze frames remain identical from first frame to last.
```

**S13** · Seedance 2.0 · I2V first frame · 10 s · ratio auto
```text
Locked-off tripod shot of the civic hall in tooled red sandstone ashlar; the frame holds perfectly still. Large cloud shadows drift steadily across the square and climb the façade, the building alternating between bright sun from frame left and soft shade, the deep window reveals darkening and lightening in turn. The seven arched openings, string courses and cornice stay fixed and exact. Audio: square ambience, a distant bell.
```

**S14** · FLUX 3 Video · t2v · 8 s · 1:1
```text
Top-down drone shot directly overhead, rising slowly with heading held, the courtyard housing block growing into a complete plan: four wings of blue-grey slate roofs edged by pale brick parapets around a planted garden, crossing paths, long morning shadows falling west across the lawn. Every roof edge straight, every corner square, the plan a centred graphic composition. Natural colour, crisp detail.
```

**S15** · Seedance 2.0 · I2V first frame · 8 s · ratio auto
```text
Locked-off frame at pool height. Soft even overcast light. The still black reflecting pool doubles the honed travertine colonnade, its pores and pale cream veining crisp, in perfect symmetry; a falling birch leaf touches the surface and a slow ring of ripples crosses the reflection and fades. High clouds drift across the mirrored sky. Twelve columns and the cornice line stay exact in building and reflection. Audio: light breeze, one drop on water.
```

**S16** · Kling 4.0 · I2V first frame · 8 s · aspect from start image
```text
The first frame is the finished design; keep it exactly as shown. Static camera on a tripod, perfectly still frame. A single figure in a dark coat walks slowly left to right along the base of the board-formed concrete wall, small in frame, seen from behind, giving the wall its twelve-metre scale. Late sun warms the timber-grain imprint; the tie-hole grid stays rigid. Sound: slow footsteps, dry wind.
```

**S17** · FLUX Video Edit [fast] · pass 1 on a 10 s clay turntable clip · then Video Upscale `creativity: 0`
```text
The grey massing blocks become a three-storey courtyard housing block in pale hand-made brick, Flemish bond with recessed lime mortar joints, deep reveals with oak window frames, a planted courtyard of birch and grasses under soft overcast daylight. Same camera path, same speed, same framing, same block outlines.
```

**S18** · Seedance 2.0 · I2V first frame · 10 s · ratio auto
```text
A slow lateral track at eye height parallel to the timber house, 35mm. Light snow falls through still air; fresh snow rests on every ledge and along the zinc eave, and morning fog turns the pine forest behind into pale grey layers. The silver larch boards stay crisp and evenly spaced, the building sharp against the fog, verticals true. Audio: muffled winter hush, a distant crow.
```

**S19** · Kling 4.0 · I2V first frame · 10 s · aspect from start image
```text
The first frame is the finished design; keep it exactly as shown. The camera drifts forward a few centimetres at eye level, slow and steady, one continuous take. Inside the glazed library, warm 2,700 K pendants pool light on long oak tables where two readers turn pages. Outside, deep blue night; wet paving mirrors the windows in long gold streaks. Slim bronze mullions stay straight and evenly spaced. Sound: soft rain on stone.
```

**S20** · Kling 4.0 · I2V first frame · 6 s · aspect from start image
```text
The first frame is the finished design; keep it exactly as shown. The camera trucks left in one straight path parallel to the façade at walking pace, 50 mm, foreground glulam fins sliding past faster than the glazing behind. Fin spacing holds constant at 1.2 m; cloud reflections glide across each pane in step with the move. Late-afternoon sun from frame right rakes the oiled fins, each laying a crisp shadow stripe across the glass. Sound: street hush, footsteps on granite.
```

**S21** · Kling 4.0 · first + last frame · 10 s · aspect from start image
```text
Begin exactly on the first frame and arrive exactly on the last frame. The camera pulls back and rises in one smooth crane move from a medium shot of the entrance corner to reveal the whole visitor centre on the moor, horizon level, constant gentle speed. Riveted Corten plates in 1.5 m panels carry a velvety orange-brown rust patina, darker run-off streaks below each seam, glowing in low evening sun from frame right; cotton grass stirs. The folded roof and three openings stay exact. Sound: moorland wind, a curlew.
```

**S22** · Kling 4.0 · T2V · 10 s · 9:16
```text
Vertical frame, 24 mm, camera held level and square to the façade. A slow steady pedestal rise from the granite plinth, where two figures cross in morning shade, up a tower of glazed green terracotta fins to its crown against a pale sky. A line of early sun descends the fins; reflections slide with the rise. Verticals parallel to the frame edges, fin spacing constant, one continuous take. Sound: footsteps, rising wind.
```

**S23** · Seedance 2.0 · I2V first frame · 5 s · ratio auto
```text
Camera static. Focus racks slowly from rain beads on the low-iron glass in the foreground to the lit courtyard and its single maple beyond; the droplets soften into bright discs as the paving and timber screens sharpen. Glazing edge and screen battens stay straight and exact. Cool overcast light, warm courtyard lamps. Audio: soft rain on glass.
```

**S24** · Kling 4.0 · Keyframes (4 stills from one 3D file) · 12 s · aspect from first keyframe
```text
Locked-off camera, perfectly still, one continuous construction time-lapse. 0–3s: the cleared site, poured concrete plinth and survey pegs. 3–6s: the glulam frame rises column by column. 6–9s: CLT floors and charred larch cladding close the envelope to the eaves. 9–12s: the pavilion stands complete, glazed, the landscape seeded green. Column grid, plinth edge and hillside stay fixed in every frame. Soft overcast daylight. Sound: machinery fading to birdsong.
```

---

## 4. Director-spirit worked examples

Observable choices only; names stay in prose (06 §1). Style lives in lens, light, atmosphere, palette, pacing and sound; the building stays rigid.

**Villeneuve — monumental minimalism**

**DV1** · Kling 4.0 · T2V · 12 s · 21:9
```text
Extreme wide shot on a clean spherical 28mm lens at low eye level, one locked-off composition held for the whole shot. A vast underground cistern of board-formed concrete: forty square columns in a strict grid rising twelve metres to a coffered roof above black still water. One roof slot sends a hard crisp-edged bar of pale daylight down through fine haze onto the water. A single tiny figure stands on a far walkway. Ash-grey palette, deep soft blacks. Column spacing constant through the whole shot. Sound: low resonant drone, one echoing drop.
```

**DV2** · Seedance 2.5 · I2V first frame (Ark `ratio: adaptive`) · 10 s
```text
The solid, monolithic stone archive on the high plateau with its single tall warm slot. A very slow, weighted push-in at a creeping speed, about two metres over the shot. Dense snow haze turns each receding plane paler; the sun is a soft white disc behind the building. A lone silhouetted figure walks toward the slot. Blue-white palette with one amber accent. The dressed grey stone, 1.5 m courses and sharp arrises hold exact form. Audio: low wind, snow hissing on stone, a distant sub-bass tone.
```

**Nolan — immersive large format**

**CN1** · FLUX 3 Video · t2v · 10 s · 2:1 · `generate_audio: true`
```text
Tracking shot from a camera rigidly mounted to a vehicle moving along the crest of a long curved concrete sea wall, horizon steady, the wall streaming past in the foreground. Large-format 65mm film look: fine organic grain, rich dense blacks, true natural colour. Precast units show bush-hammered aggregate and crisp 15 mm joints; grey swell breaks on the stepped revetment and spray rises in slow sheets. Real overcast daylight from the sea. Every joint crisp and exact. Ambience: heavy surf, wind. Effects: a rising ticking pulse.
```

**CN2** · Kling 4.0 · I2V first frame · 10 s · aspect from start image
```text
The first frame is the finished design; keep its architecture exactly as shown. A stately helicopter aerial rises steadily in one continuous forward climb from just above a glacier lagoon of floating ice to reveal the long field station of weathered steel plate on the moraine ridge. High-contrast silver black-and-white, luminous ice, inky water, fine grain. Darker streaks run below each steel seam; the twelve bays hold exact spacing. Level horizon. Sound: rotor thrum fading into wind and creaking ice.
```

**Cameron — engineered worldbuilding**

**JC1** · Seedance 2.0 · R2V (`@Image1` sea bath, `@Image2` materials) · 10 s · 16:9
```text
@Image1 is the sea bath: hold its deck, changing huts and pile grid exactly. @Image2 sets the materials: tarred black timber piles and silver oak decking with stainless bolted cleats. The camera begins just below the clear green water among the piles and rises slowly through the surface in one continuous upward move, ending at deck height looking across the pool. Rippling caustics cross the piles and deck soffit; particles drift near the lens, a misty headland behind. Rigid, exact structure. Audio: underwater hush breaking into splashes and gulls.
```

**JC2** · FLUX 3 Video · t2v · 10 s · 21:9
```text
A smooth floating tracking shot glides at knee height through a converted ship-repair hall at night. Layered depth: steam in the near foreground, a suspended steel-and-timber gallery in the midground, vast riveted roof trusses behind. Hard white backlight through the steam rims every truss; wet brushed steel floor plates mirror amber lamps. Engineered detail on every surface: rivet rows, cable trays, gasketed glazing, bolted timber shoes. Steel-blue and amber palette, crystal-clear motion, every truss holding its line. Ambience: deep hall hum, dripping water.
```

---

## 5. Complete worked sequence: Lofoten bathhouse competition film

A ~60 s competition film for a timber-and-stone bathhouse on the Arctic shoreline of Lofoten (~68°N), late February: the sun is back but low, about 13° above the southern horizon at noon (05 §3) [I].

### 5.1 Continuity bible

**Immutable (paste verbatim):**

| Field | Text |
|---|---|
| Building noun | "the bathhouse" (every shot) |
| Identity block | "the bathhouse: three low stepped volumes on a granite shore shelf, a heavy base of dry-laid grey granite, an upper body of vertical heart-pine boards weathered silver-grey, one long mono-pitch roof of charcoal zinc, one long sea window of five bronze-framed panes, a black steel sauna flue at the north end, and a granite stair of nine steps into a rock-edged sea pool" |
| Materials | granite "dry-laid split-face grey granite in long courses 300–450 mm high, tight dark joints, frost in the joints, lichen on north faces" · pine "vertical heart-pine boards 145 mm wide with 10 mm open joints, silver-grey on the weather face, honey-warm under the eave, stainless screws in neat lines" · bronze "slim bronze frames, dark statuary patina" · zinc "charcoal pre-weathered zinc standing seams at 500 mm centres" |
| Sun logic | One low sun in the south, rose-gold; long blue shadows on snow; north faces in cool sky light |
| Lens package | 24 mm wides, 35 mm eye level at 1.6 m, 100 mm macro |
| Grade line | "Photoreal architectural film, natural cold colour, rose-gold low sun against blue snow shadow, gentle filmic contrast, fine grain." |
| Reference set | `@Image1` hero exterior (21:9) · `@Image2` material board (granite, pine, bronze, zinc, in that order) · `@Image3` light reference (low Arctic sun on snow) · `@Video1` clay drone path (L1 only) |
| Keyframes | Every first/last/keyframe still rendered from one Blender/Enscape file, one sun, at 21:9 |

**Mutable (planned per shot):** light state along one arc (morning low sun → midday low sun → afterglow → blue hour); swell; steam density; figures (≤2, small, from behind); snowfall (L8 only).

### 5.2 Shot list

| Shot | Content | Model / workflow | Gen / edit | Inputs |
|---|---|---|---|---|
| L1 | Establishing aerial over the shore | Seedance 2.5 · R2V on Ark · draft 480p → final 1080p | 10 / 9 s | `@Image1–3`, `@Video1` |
| L2 | Approach along the snow path | Kling 4.0 · first + last (fal `kling/v4/image-to-video`) | 8 / 7 s | F2a, F2b (frames 0, N of one path) |
| L3 | Entrance → granite passage → pool hall | FLUX 3 Video · `i2v` pins `[[0,F3a],[4,F3b],[7.5,F3c]]` | 8 / 8 s | F3a–c |
| L4 | Pool-hall light shaft through steam | Seedance 2.0 · I2V (fal `image_url` = F3c) | 10 / 8 s | F3c |
| L5 | Granite–pine junction macro, hoarfrost | Kling 4.0 · Omni Reference (fal `reference-to-video`) | 6 / 4 s | `@Image1` = material board |
| L6 | Sea stair, one bather | Kling 4.0 · I2V first frame | 8 / 7 s | F6 |
| L7 | Afterglow → blue hour, lights on | FLUX 3 Video · `i2v` two keyframes (F7b = FLUX 3 Image edit of F7a) | 10 / 10 s | F7a, F7b |
| L8 | Resting frame, snow begins | FLUX 3 Video · `v2v` from L7 | 6 / 7 s incl. title | L7 output |

### 5.3 Prompts

**L1** · Seedance 2.5 · R2V · 10 s · 21:9
```text
@Image1 is the bathhouse: hold its three stepped volumes, long sea window and roof exactly. @Image2 sets the materials in board order: grey granite, heart pine, bronze, zinc. @Image3 sets the light and colour grade only. @Video1 provides the camera path and timing only. High aerial establishing shot, 24mm, one slow forward glide along the snowy Lofoten shore toward the bathhouse, horizon level, steep white peaks behind, descending gently as it nears. Low morning sun from the south throws long blue shadows across the snow and warms the silver pine to rose-gold; sea smoke drifts over dark water. Rigid, exact architecture, horizon level. Photoreal architectural film, natural cold colour, rose-gold low sun against blue snow shadow, gentle filmic contrast, fine grain. Audio: wind over water, slow swell on rock.
```

**L2** · Kling 4.0 · first + last frame · 8 s · aspect from 21:9 start image
```text
Begin exactly on the first frame and arrive exactly on the last frame. The camera dollies slowly forward at 1.6 m eye height along the trodden snow path toward the bathhouse entrance, about five metres, constant speed, 35 mm, verticals true. Low sun from the south rakes the split-face granite base, frost glinting in its tight dark joints, and lights the heart-pine boards silver-grey with honey tones under the eave. Fine snow lifts off the drifts. The bathhouse keeps its three stepped volumes, five bronze-framed panes and black flue exactly. Sound: snow crunching, wind, distant surf.
```

**L3** · FLUX 3 Video · `i2v` timestamped keyframes · `duration: 8` · 21:9 · draft `hd` → `draft_enhance` `resolution: fhd`
```text
0–4s — the camera glides at walking height through the heavy pine door into a narrow dim passage of dry-laid granite, warm light ahead, stone courses passing close on either side. 4–8s — the passage opens into the tall pool hall; low sun pours through the five-pane sea window across still water and honed granite, and the camera eases out and holds on the window and the sea beyond. Constant 24mm lens, steady pace, every course and board joint straight and true, one continuous take. Ambience: footsteps on stone fading into soft lapping water.
```

**L4** · Seedance 2.0 · I2V first frame · 10 s · `aspect_ratio: auto`
```text
Locked-off tripod shot inside the bathhouse pool hall; the frame holds perfectly still. A crisp-edged shaft of low southern sun enters the high slot window, cuts diagonally through rising steam and lands as a rose-gold bar on the honed granite beside the still pool. Steam curls through the beam; caustic ripples shimmer across the pine-lined ceiling. The walls fall into soft shadow that holds every granite course. Bench slats, stone joints and bronze frames stay crisp and fixed. Natural cold colour, gentle filmic contrast, fine grain. Audio: water lapping, a slow drip echoing in the hall.
```

**L5** · Kling 4.0 · Omni Reference · 6 s · 21:9
```text
@Image1 defines the granite, heart pine and bronze; preserve their colour, module and joint pattern.
Scene and texture: the bathhouse's north corner where vertical heart-pine boards meet the dry-laid grey granite base over a crisp bronze drip flashing, hoarfrost feathering every board edge, lichen speckling the stone; visual style: photoreal, natural cold colour, fine grain; camera tone: 100 mm macro, a slow slide upward of about twenty centimetres, one continuous take.
0–6s: low sun grazes the frost so it glitters, each 10 mm open joint a clean shadow line, the split stone face catching tiny highlights.
Boards stay perfectly straight and evenly spaced; textures stay fixed to their surfaces.
Sound: faint wind, frost ticking in the cold.
```

**L6** · Kling 4.0 · I2V first frame · 8 s · aspect from 21:9 start image
```text
The first frame is the finished design; keep its architecture and composition exactly as shown. Static camera on a tripod, 35 mm, perfectly still frame. A single bather in a white robe, small and seen from behind, walks slowly down the nine granite steps into the rock-edged sea pool, steam rising from their shoulders into the cold air. Low southern sun lights the steam and draws long blue shadows across the snow. Slow swell lifts and settles against the rocks. The bathhouse and its stair stay rigid and exact. Sound: lapping sea, a soft splash, wind.
```

**L7** · FLUX 3 Video · `i2v` two keyframes · `duration: 10` · 21:9 · `generate_audio: false`
```text
One locked-off frame on a tripod, building and camera perfectly still while time passes over the shore: the rose afterglow behind the peaks fades through violet into deep blue hour, the snow cools from pink to cobalt, and the five-pane sea window and the sauna glow a warm 2,700 K amber until the bathhouse reads as a lantern on the dark water, mirrored in the calm sea pool. Granite base, silver pine boards, zinc roof and black flue remain identical from first frame to last.
```

**L8** · FLUX 3 Video · `v2v` (`start_video` = L7) · `duration: 6` · 21:9 · `generate_audio: false`
```text
The locked-off frame holds perfectly still on the lantern-lit bathhouse at blue hour. Light snow begins to fall, flakes catching the warm window glow, and a thin plume of steam rises from the black flue into the still air. The sea pool mirrors the amber light. The bathhouse keeps its exact form, window rhythm and roofline. Same lens, same blue-hour light, matched to the source clip.
```

### 5.4 Chaining plan

1. **Render keyframes first** from one 3D file: F2a/F2b (frames 0 and N of the approach path), F3a–c, F6, F7a. Build F7b as a FLUX 3 Image edit of F7a, `grounding: false` for the unbuilt design [V/I].
2. **L3 → L4:** F3c, L3's closing pin, is L4's first frame, so passage-to-light-shaft is a hold-and-cut on one composition.
3. **L7 → L8:** FLUX `v2v` continues from L7's final frames (no Seedance-style seam trim needed).
4. **Locks:** L1 Ark `draft: true` → approve → final with `draft_task` (ID valid 7 days); FLUX L3, L7, L8 `draft: true` (hd) → `draft_enhance` at `fhd`; L4 seed fixed across passes only if the live fal 2.0 form accepts a seed input (conflicting, 01 §6) — a weak lock either way; the first frame is the strong lock.
5. **One variable per pass:** camera, then light, then material, then audio. Every shot starts from an original render or the reference set; no shot is more than one hop from a render.

### 5.5 Edit, grade and sound

- **Cut:** L1 9 s · L2 7 · L3 8 · L4 8 · L5 4 · L6 7 · L7 10 · L8 7 (title over the last 3 s) ≈ 60 s. Plain cuts; match L5 (frost on the board edge) to L6 (steam on the bather) on shape and value.
- **Resolution:** L4 (Seedance 2.0) is 720p; Kling on fal ≤1080p; FLUX `fhd`. Finish architectural shots with FLUX Video Upscale `creativity: 0` to one master; creative mode only for sky-and-sea passages.
- **Grade:** match every shot to the hero render's white balance in Resolve; one uniform fine grain; hold the rose-gold/blue split.
- **Sound:** sparse piano or strings cut on 4- or 8-bar phrases, laid in the edit; under it, clean model ambience stems (wind, swell, steam hiss, snow crunch, footsteps on granite). FLUX shots render silent by setting; Kling 4.0 on fal has no audio switch, so keep or strip its ambience in the edit.

---

## 6. Settings-line formats and the output contract

### 6.1 Settings lines

One line after the prompt, pipe-separated, host field names verbatim; allowed values in 01–03.

| Route | Format |
|---|---|
| Seedance · fal | `Settings: Seedance 2.0 \| fal bytedance/seedance-2.0/image-to-video \| image_url=F1 \| duration 8 \| aspect_ratio auto \| resolution 720p \| generate_audio true` |
| Seedance · Ark / BytePlus | `Settings: Seedance 2.5 \| Ark dreamina-seedance-2-5-260628 \| content: first_frame=F1 \| ratio adaptive \| resolution 1080p \| duration 10 \| seed 4127 \| generate_audio true \| return_last_frame true \| output_format mov` |
| Seedance 2.5 draft | `… \| draft true \| resolution 480p`, then `… \| content: draft_task=<id>` |
| Seedance · Runware / Replicate | `Settings: Seedance 2.5 \| Runware \| positivePrompt \| 720p \| 10 s \| @Image1–@Image3` · `Settings: Seedance 2.0 \| Replicate bytedance/seedance-2.0 \| [Image1] [Video1] \| ratio adaptive` |
| Kling · kling.ai | `Settings: Kling VIDEO 4.0 \| kling.ai Keyframes \| 2 frames \| 10 s \| 1080p \| aspect from first keyframe` (or `Omni Reference \| 3 images + 1 video`) |
| Kling · fal | `Settings: Kling 4.0 \| fal kling/v4/image-to-video \| start_image_url=F1 \| end_image_url=F2 \| duration 8 \| resolution 1080p` · `… kling/v4/reference-to-video \| image_urls [R1,R2] \| video_urls [V1] \| aspect_ratio 21:9` · `… multi_prompt durations [6,4,5]` |
| Kling · Runware | `Settings: Kling 4.0 \| Runware klingai:kling-video@4.0 \| positivePrompt \| frameImages [F1,F2] \| <<<image_1>>>` |
| FLUX 3 · BFL native | `Settings: FLUX 3 Video \| BFL /v1/flux-3-video \| mode i2v \| keyframes [[0,F1],[4,F2],[7.5,F3]] \| duration 8 \| aspect_ratio 21:9 \| generate_audio false \| draft true (renders hd; any other resolution is rejected)` → `Settings: mode draft_enhance \| draft_cache=<bundle> \| resolution fhd` |
| FLUX 3 · fal | `Settings: FLUX 3 Video \| fal blackforestlabs/flux-3/keyframes-to-video \| frame_index 0/96/180 \| duration 8 \| resolution 1080p` (frame_index = seconds × 24) |
| FLUX 3 Max · fal | `Settings: FLUX 3 Max \| fal blackforestlabs/flux-3-max/text-to-video \| seed 4127 \| reasoning_level low \| duration 6 \| 1080p` |
| FLUX Edit / Upscale | `Settings: FLUX Video Edit [fast] \| /v1/flux-tools/video-edit-v1 \| video=V1 \| prompt only` → `Settings: FLUX Video Upscale \| creativity 0 \| upscale_factor 2` |

Decision-critical gotchas: Seedance 2.5 first-frame and first+last on Ark take only `ratio: adaptive` (01 §6); Seedance image modes are mutually exclusive per request (01 §4); fal Kling I2V has no aspect field (02 §5.2); FLUX schemas reject unknown fields and need explicit `duration` with pins or 3+ keyframes (03 §2); leave any legacy negative field unauthored (02 §10).

### 6.2 Output contract

Per shot, return:
1. **Shot ID and name** (`L4 — Pool-hall light shaft`).
2. **Prompt:** one paste-ready fenced block, no unresolved slots.
3. **Settings:** one §6.1 line for the stated host.
4. **References with roles** (only when assets are used): `@Image1 = hero_ext_21x9.png — building identity`, one line each, in upload order.
5. **Assumptions** only when material (host guessed, duration chosen, light invented).

For sequences: continuity bible (5.1 form) → shot list table → shots in order → chaining plan and edit notes in a few lines. Add **Recommended model** only when none was named or another route is clearly better. One strongest prompt per shot; variants only on request. No JSON unless asked (then the API body, settings as fields). Never expose the preflight.

---

## 7. Silent preflight checklist

Run on every prompt; fix, then return; never print the list.

1. **Positive-only scan** of the prompt text, whole words and compounds: no, not, without, avoid, never, don't, nothing, zero, lacking, minus, free of, -free (flicker-free, artefact-free), instead of, rather than, less, reduced, prevent, eliminate, exclude, un- on an unwanted state (undistorted, unwarped, unbroken). Replace each with the wanted state (08 §15). "Only" is allowed for roles; Kling's documented edit phrase "Keep everything else unchanged" is allowed.
2. **One-move test:** one camera verb, nameable in five words or fewer ("slow dolly forward to door"); compounds only as one physical path with a subordinate clause; static shots state the lock; one move per timed beat.
3. **Reachability test** (first+last, keyframes): same 3D file or B edited from A; same lens, sun and exposure unless light is the one change; path nameable as one move; modest distance (≈≤30–45° orbit or a few building-widths per 5–10 s); delivery aspect on every frame; camera motion OR world change (08 §5.2).
4. **Stability clause present**, with counts or module where they matter (bays, storeys, treads, mullion spacing).
5. **Material system present:** material + finish + joint/module + light response + age, with at least two light-response axes (07 §7).
6. **Light direction present:** source, direction, quality, colour, what it reveals; one dominant key; beams name their medium.
7. **Word count** inside the §1.2 band.
8. **References:** one job each, hero `@Image1`, 3–5 assets, host syntax, upload order identical across shots.
9. **Mode and limits:** mode exists on that model and host (Flash lacks first+last; FLUX 3 Video takes no references); duration, aspect, resolution inside 01–03.
10. **Audio decided:** named-source sound line, or the audio field off.
11. **Every sentence changes pixels or sound;** no director, studio or film names; settings outside the prose.

---

## Sources

- Volcengine Seedance 2.0 prompt guide: https://docs.volcengine.com/docs/82379/2222480
- fal Seedance 2.0 I2V / R2V: https://fal.ai/docs/model-api-reference/video-generation-api/bytedance-seedance-2.0-image-to-video.md · https://fal.ai/docs/model-api-reference/video-generation-api/bytedance-seedance-2.0-reference-to-video.md
- Comfy Router mirror, Seedance 2.5 Ark schema: https://docs.comfy.org/ja/development/comfy-router/models/byteplus/dreamina-seedance-2-5-260628/code
- Runware Seedance 2.5 prompting: https://runware.ai/docs/models/bytedance-seedance-2-5/guides/prompting
- APIYI mode-mixing FAQ: https://docs.apiyi.com/ko/faq/seedance-first-frame-mixed-with-reference.md
- Kling 4.0 User Guide: https://kling.ai/quickstart/kling-4-model-user-guide
- Kling 4.0 Multiple Keyframes: https://kling.ai/blog/kling-4-multiple-keyframes-guide
- Kling Prompt Guide: https://kling.ai/blog/kling-ai-prompt-guide
- fal Kling v4: https://fal.ai/models/kling/v4/image-to-video/llms.txt · https://fal.ai/models/kling/v4/reference-to-video/llms.txt · https://fal.ai/models/kling/v4/video-to-video/edit/llms.txt
- Runware Kling 4.0: https://runware.ai/docs/models/klingai-video-4-0
- BFL FLUX 3 Video API: https://docs.bfl.ai/api-reference/utility/generate-a-video-with-flux-3
- BFL video prompting: https://docs.bfl.ai/guides/prompting_video_text_to_video · https://docs.bfl.ai/guides/prompting_video_image_to_video · https://docs.bfl.ai/guides/prompting_video_editing
- BFL Video Edit / Upscale: https://docs.bfl.ai/flux_tools/flux_video_edit · https://docs.bfl.ml/flux_tools/flux_video_upscale.md
- fal FLUX 3 and FLUX 3 Max: https://fal.ai/learn/tools/how-to-use-flux-3 · https://fal.ai/models/blackforestlabs/flux-3-max/keyframes-to-video/llms.txt
- eachlabs FLUX 3 keyframes: https://www.eachlabs.ai/blog/flux-3-video-keyframes-pin-frames-to-seconds
- Studio Matrx, storytelling in motion: https://www.studiomatrx.org/students/architectural-visualization-rendering/storytelling-in-motion
- Magic Hour, first/last frame: https://magichour.ai/blog/first-frame-last-frame-ai-video
