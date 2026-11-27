# Camera Language for Architectural AI Video

Use this file when choosing or writing the camera part of a video prompt: shot size, angle, lens, depth of field, movement, speed and easing, and what a move reveals about a building.
Also use it to diagnose camera failures (zoom where a dolly was asked for, converging verticals, jitter, drift) and to match camera phrasing to the workflow.
Model limits and parameters are canonical in `01_seedance.md`, `02_kling.md` and `03_flux_video.md`; this file covers camera behaviour and phrasing only.

Evidence labels: **[V]** verified primary source, **[R]** reported secondary/practitioner source, **[I]** inferred from optics or practice (test before relying on it).

---

## 1. The camera contract (apply to every prompt)

1. **One primary move per clip or per timecoded segment** [V/R]. BFL, Runway, Veo 3.1 practitioner guides, the docs-based Seedance 2.0 skill and Atlas Cloud agree that competing moves cause jitter; heyuan's Seedance guide names "jitter, drift, or an ugly split of the difference" [R]. The official Volcengine (Chinese) Seedance guide [V]: one move per shot; combining push, pull, pan and track adds instability.
2. **Write start state → one route → direction → restrained amplitude → end state** [R, Atlas Cloud]: "Orbit clockwise exactly 25 degrees... End at a stable three-quarter view."
3. **Direction is relative to the subject**: "toward the entrance", "parallel to the façade", "clockwise around the pavilion", "rising past the floor slabs".
4. **Name foreground, mid-ground and background anchors** [R]. A ledge, column, window frame or horizon makes a lateral or forward move legible; without anchors models substitute a zoom for a dolly.
5. **Default to intensity Level 2, gentle** (Section 7). The building is still; the camera and the light move.
6. **Trade camera motion against subject motion** [R]: moving camera, calm people/water/foliage; moving subject, still or slow camera.
7. **Always state the camera, with a verb** [R]. Models "need verbs to generate movement". Unprompted, Kling defaults to "relatively static or subtly drifting" [R] and FLUX 3 Video infers a shot [V]; Seedance 2.5 advertises "prompt-driven camera planning" [V], so the prompt is where its camera is set.
8. **Show height with pedestal or crane, held level**, not tilt: tilting converges verticals, a level rise keeps them parallel like a shift lens [I].
9. **State continuity**: "one continuous take from first frame to last", or write the cut ("cut to", "HARD CUT") (FLUX 3 [V], Seedance [R]).
10. **Positive phrasing only.** Veo's guide says to avoid instructive negatives [V]; Runway reports negatives "can yield unpredictable or opposite results" [R]; "no camera movement" can trigger movement while "the camera remains still" holds [R].
11. **End with a stability sentence**: rigid geometry, straight true verticals, level horizon, materials holding texture and scale.
12. **Check results by parallax** [R]. In a dolly or truck near objects move faster than far ones. If all layers move together the model made a pan or zoom: add foreground anchors and "physically travels".

---

## 2. Positive stability phrasing

Left column names the failure; only the right column goes into prompts.

| Failure to prevent | Positive phrasing to write |
|---|---|
| Warping geometry | "rigid, perfectly stable architecture; straight, true verticals; crisp, consistent edges and mullion lines throughout the shot" |
| Camera shake | "smooth, stabilised camera gliding on a dolly track at constant speed" |
| Unwanted cuts | "one continuous take from first frame to last" |
| Zoom substituted for travel | "the camera physically travels forward on a dolly; focal length stays fixed at 35mm; foreground columns pass the lens faster than the distant façade" |
| Pan or orbit creeping into a crane | "the camera rises vertically on a pedestal, its heading locked square to the façade, horizon level" |
| Converging verticals | "camera held perfectly level, two-point perspective, verticals parallel to the frame edges, shift-lens architectural framing" |
| Flicker, exposure pumping | "steady, constant exposure; consistent, even daylight across the whole clip" |
| Crowds, clutter | "a quiet, empty plaza; still air; a single figure at the far threshold for scale" |
| Text, watermarks | "a clean, pure photographic frame" |
| Melting materials | "materials hold their exact texture and scale: board-marked concrete with sharp tie-holes, brushed bronze with fine linear grain" |
| Sudden acceleration | "slow, constant velocity with a gentle ease-in and ease-out" |
| Chaotic motion | "calm, deliberate, leisurely motion; the building stays completely still and the only movement is the camera and the drifting light" |
| Motion-reference bleed | "@Video1 contributes camera motion only; every visible element comes from @Image1 and @Image2" |

Rewrite vendor examples too: BFL and Seedance docs include lines such as "No on-screen text" and "no cuts" [V/R]; write them as "a clean, uninterrupted image" and "one continuous take".

Negative-prompt fields: leave at platform default and steer positively. Older Kling exposes `negative_prompt` (fal default reported as "blur, distort, and low quality") [R]; FLUX 3 Video has no negative-prompt field [V]. Which Kling 4.0 endpoints carry `negative_prompt` or `cfg_scale` is canonical in `02_kling.md`.

---

## 3. Shot sizes

| Term | Definition | Effect / architectural use | Prompt phrasing |
|---|---|---|---|
| Extreme wide (EWS) | Subject tiny in vast environment | The sublime; building in landscape, site strategy, competition opener | "extreme wide shot: the pavilion sits small and luminous on the fjord shore beneath towering cliffs" |
| Establishing | Wide shot orienting to place | Calm orientation; first shot of a sequence | "wide establishing shot of the museum and its forecourt at blue hour" |
| Wide / full | Whole subject with margin | Objectivity; whole façade or room, massing, proportion | "wide shot of the full street elevation, camera level at 1.6 m eye height" |
| Medium wide | Part of building with context | Measured; façade bay, entrance and canopy | "medium-wide view of the entrance bay and cantilevered canopy" |
| Medium (MS) | Human-scale portion | Neutral; stair landing, niche, window seat | "medium shot of the oak window seat and its deep reveal" |
| Medium close-up | Element with some surroundings | Attention; handle with door leaf, joint with panels | "medium close-up of the bronze pull handle against the fluted timber door" |
| Close-up (CU) | One element fills frame | Importance; material sample, junction, detail drawing brought to life | "close-up of the corner where the limestone cladding meets the frameless glazing" |
| Extreme close-up | Fragment of an element | Tactility; grain, aggregate, weld bead, patina | "extreme close-up of exposed aggregate in polished terrazzo, each stone chip crisp" |
| Insert | Cutaway detail | Punctuation; ironmongery, a hand on a surface, a model | "insert shot: a hand slides across the honed travertine worktop" |
| Macro | Near 1:1, very thin focal plane | Revelation; end-grain, beading on cor-ten, concrete pores | "macro shot, 100mm macro lens, raking light across the end-grain of charred larch" |

Veo's guide lists ECU, CU, MS, full, wide/establishing [V]. Shot-size changes within a clip are a stated Kling 4.0 strength [R].

---

## 4. Camera angles and height

| Term | Definition | Effect / architectural use | Prompt phrasing |
|---|---|---|---|
| Eye level | Lens 1.5–1.7 m, level | Honest, human; "this is how you'll see it" | "eye-level view at 1.6 m, camera perfectly level" |
| Low angle | Below, looking up | Monumentality; towers, columns, cantilevers | "low-angle view from the plaza toward the 20 m cantilever, verticals held straight" |
| Worm's-eye | At ground, steeply up | Overwhelming scale; atria, soffits, gridshells | "worm's-eye view from the atrium floor up through the timber diagrid to the skylight" |
| High angle | Above, looking down | Overview; plazas, landscape, circulation | "high-angle view over the courtyard garden and its paving pattern" |
| Top-down / bird's-eye | 90° down | Plan-like order; roof geometry, shadow studies | "true top-down overhead view, the roof plan reading as a graphic composition, shadows sweeping across" |
| Frontal / elevation | Square to façade, level | Formal symmetry; rhythm of bays | "dead-centre frontal elevation, perfectly symmetrical, camera square to the façade" |
| Three-quarter | 30–45° to façade | Volume; two elevations, the classic hero angle | "three-quarter view from the south-west corner showing both elevations" |
| POV | Camera as a person's eyes | Immersion; walk-throughs, arrival | "first-person point of view walking slowly through the entrance hall at eye height" |
| Over the shoulder | Past a foreground person | Shared view; a figure facing a view | "over-the-shoulder view past a seated figure toward the panoramic window and the bay beyond" |
| Dutch / canted | Horizon tilted | Unease; deliberate tension only | "a slight canted angle, horizon tilted 10 degrees" |

**Verticals rule [I]:** tilt converges verticals; a level rise keeps them parallel. For height with true verticals write "pedestal up" or "crane up, held level"; reserve "tilt up" for deliberate drama. State heights in metres ("at 1.6 m", "at 60 m"); precise numbers stay Tier C, landing best on Kling 4.0 and Seedance 2.5 when backed by references (Section 9.2).

---

## 5. Lenses, focal length, aperture and depth of field

**Physics [R]:** "telephoto compression" comes from camera distance, not the lens; a long lens is used from farther away, flattening depth, and a wide lens used close exaggerates near-far scale. Naming a focal length steers the model to the associated look [I]; exact emulation is unreliable (Tier C).

| Term | Spatial effect | Architectural use | Prompt phrasing |
|---|---|---|---|
| Ultra-wide 14–18mm | Depth exaggeration; strong convergence if tilted | Tight interiors, atria, halls. Deakins went "as wide as 14mm" on *Blade Runner 2049* to enlarge sets [R] | "14mm ultra-wide lens, camera level, the vaulted hall stretching away" |
| Wide 20–24mm | Moderate distortion; TS-E 24mm is the classic architecture lens [R] | Interiors, full façades from close | "24mm wide lens, level, two-point perspective" |
| 28–35mm | Natural-wide, the honest walk-through look | Walk-throughs, gimbal moves | "35mm lens at eye height" |
| 50mm | Near human perspective | Medium views, people in space | "50mm lens, natural perspective" |
| 85mm | Mild flattening, isolation | Details at distance, furniture | "85mm lens, shallow depth of field on the brass inlay" |
| 135mm+ | Strong flattening, layers stack | Stacked façades, tower against mountains, colonnades | "long telephoto from across the river, layers of façades stacked and flattened" |
| Anamorphic | Oval bokeh, horizontal streak flares, 2.39:1 [R] | Competition films, night with practicals. Fraser: anamorphic for Caladan, spherical for Arrakis on *Dune* [R] | "anamorphic lens, 2.39:1 widescreen, oval bokeh, soft horizontal flare from the street lamps" |
| Spherical | Round bokeh, clean geometry | Arch-viz default, truest geometry | "clean spherical lens, crisp, true rectilinear geometry" |
| Shift | Reframes with camera level; verticals stay parallel [R] | Professional architectural-photography look | "shift-lens architectural photography look, verticals perfectly parallel, camera level" |
| Tilt (miniature) | Tilted focal plane, narrow sharp band [R] | Masterplans, model-like aerials | "tilt-shift miniature effect, a narrow band of focus across the town square" |
| Macro | 1:1, very thin DOF | Material close-ups | "100mm macro, focus plane on the weave of the woven-steel mesh" |
| Shallow DOF f/1.4–2.8 | Subject sharp, background melts | Detail isolation, hands on materials | "shallow depth of field, sharp on the joint, background softly dissolving" |
| Deep DOF f/8–16 | Sharp front to back | Most architectural wides | "deep depth of field, everything sharp from the foreground pavers to the distant ridge" |
| Rack focus | Focal plane shifts during shot | Foreground detail to room or view beyond | "rack focus from the rain-beaded glass in the foreground to the courtyard beyond" |
| Fisheye | Extreme barrel distortion | Style piece only; it bends architecture | "fisheye lens view" |

**Wording models read:** Veo lists wide-angle, telephoto, shallow/deep DOF, rack focus, fisheye, dolly zoom, lens flare [V]; BFL writes "Telephoto lens, shallow depth of field" [V]; fal's Seedance guide: "on a long lens" [R].

**Lens–move pairing [I]:** walk-throughs 24–35mm; orbits and trucks 35–50mm; detail sliders 85–100mm macro; scale reveals 14–24mm held level; stacked context 135mm+. During a dolly, state that focal length stays fixed.

---

## 6. Camera movement master vocabulary

Function tags: **SCALE / SEQUENCE / THRESHOLD / MATERIAL / STRUCTURE / LIGHT**. Phrasing column is paste-ready, positive, one move.

| Term | Definition | Effect | Architectural use | Prompt phrasing |
|---|---|---|---|---|
| Static / locked-off | Tripod; only light, weather, people move | Gravitas; camera "acts as an observer" [R] | MATERIAL, STRUCTURE, LIGHT; many architectural filmmakers prefer it to gimbal tricks [R] | "locked-off tripod shot; the camera remains perfectly still; afternoon shadows slide slowly across the board-marked concrete wall" |
| Micro-drift | Creep of a few centimetres | Breathing still | All; adds depth (Pedro Kok's "very slight camera moves" [R]) | "a barely perceptible slow drift forward, a few centimetres over the whole shot" |
| Pan | Horizontal rotation, no parallax | Survey | SEQUENCE: long façade or view; less depth than a truck | "slow pan right across the full length of the riverside elevation, camera level" |
| Tilt | Vertical rotation; verticals converge | Aspiration / grounding | SCALE with drama | "slow tilt up from the stone plinth to the crown of the tower against the evening sky" |
| Dolly in / push-in | Physical travel toward subject | Rising importance | THRESHOLD, MATERIAL | "slow dolly push-in toward the recessed timber entrance, starting wide and ending on the bronze door handle" |
| Dolly out / pull-back | Physical travel away | Release, context | SCALE: detail out to whole building | "slow dolly pull-back from the brick corbel detail, revealing the full warehouse façade" |
| Pull-back reveal | Pull-back whose end state surprises | Scale shock | SCALE | "starting on a close-up of a single weathered cor-ten panel, the camera pulls back steadily to reveal the panel is one of thousands forming the sweeping museum roof" |
| Truck / track | Lateral slide parallel to subject; strong parallax | Procession, rhythm | STRUCTURE: columns, mullions, fins, bays | "camera trucks left in one straight horizontal path parallel to the colonnade, foreground columns sliding faster than the façade behind" |
| Tracking / follow | Moves with a moving subject | Momentum | SEQUENCE: figure on a promenade or ramp | "tracking shot at shoulder height, following a figure walking along the cantilevered ramp" |
| Pedestal | Vertical rise or drop, held level | Measured elevation | SCALE with straight verticals | "camera pedestals straight up, held level and square to the façade, rising past each floor slab" |
| Crane / jib | Sweeping vertical or arcing arm move | Grandeur, arrival | SCALE: over a wall to reveal a courtyard | "crane shot rising smoothly from behind the garden wall to reveal the full courtyard and pavilion" |
| Arc / orbit | Circle at constant distance; keep partial (full 360° is risky in 5–10 s; under ~8 s is Tier C) | Sculptural inspection | STRUCTURE: pavilions, stairs, corners | "the camera orbits clockwise 30 degrees around the pavilion at constant distance and eye height, ending on a three-quarter view"; for a showroom read, "a slow 90-degree arc around the corner of the tower" |
| Dolly zoom | Dolly one way, zoom the other; subject holds size | Vertigo | SCALE drama: stair void, atrium. Once per film | "dolly zoom on the spiral stair void, the stair holding its size while the depth of the shaft stretches away" |
| Zoom | Focal-length change, no travel, no parallax [V] | '70s documentary | Flattens space; rarely ideal | "slow optical zoom in toward the clock face" |
| Steadicam / gimbal | Stabilised camera carried through space | Fluid presence | SEQUENCE: canonical walk-through | "smooth Steadicam walk-through at eye height, gliding forward from the vestibule into the double-height living room" |
| Handheld | Organic micro-motion | Documentary urgency | Construction sites, lived-in vignettes | "gentle handheld documentary camera, subtle natural sway" |
| Drone ascend / descend | Vertical aerial rise or drop | Liberation / arrival | SCALE, site; sequence openers | Ascend: "drone rises vertically from the entrance plaza, revealing the roofscape and the city grid beyond". Descend: "drone descends slowly toward the green roof, settling over the courtyard" |
| Drone flyover | Forward flight over subject | Overview | Site, masterplan, landscape | "smooth aerial flyover at 60 m, flying forward over the terraced housing toward the coastline" |
| Drone top-down | 90° overhead aerial | Graphic abstraction | Roof plans, landscape pattern | "top-down drone shot directly overhead, slowly rotating as the roof's radial pattern turns beneath" |
| Drone orbit | Aerial circle | Monumental inspection | Towers, stadiums | "aerial orbit at high altitude, circling the stadium 45 degrees, horizon level" |
| Aerial fly-through | Flight through an opening | Exhilaration | THRESHOLD at macro scale | "aerial shot flying forward through the monumental arch and out over the river" |
| FPV | Banking first-person drone | Kinetic thrill | Social clips, large complexes | "FPV drone shot weaving smoothly between the columns of the hall, banking gently" |
| Motion control | Repeatable programmed move | Technical elegance | Day-to-night, construction, before/after | "precise motion-control move, perfectly linear, constant slow speed" |
| Slider | Linear move under ~1 m; needs foreground to read [R] | Editorial refinement | MATERIAL details | "short slider move left across the joinery detail, the brass hinge in the foreground passing the lens" |
| Parallax slide | Slide past near layers against far background | Layered depth | THRESHOLD, STRUCTURE | "slow parallax slide right past a concrete column in the foreground, revealing the reading room behind" |
| Rack focus (as move) | Focus shift, camera static | Redirection | MATERIAL to space | "camera static; focus racks from the frosted glass in the foreground to the garden beyond" |
| Whip pan | Very fast blurred pan | Transition energy | Between spaces | "fast whip pan from the kitchen to the dining terrace" |
| Hyperlapse | Travel while time compresses | Time passing | City around building; day to night | "hyperlapse moving slowly toward the tower as clouds race and the day turns to night" |
| Timelapse | Static camera, compressed time | Cycles of light | LIGHT: shadow studies, solar path | "timelapse from a locked-off camera, the sun sweeping across the atrium floor from morning to dusk" |
| Push-through | Push-in through an aperture | Invitation | THRESHOLD: door, window, gate | "the camera glides forward through the open pivot door and into the sunlit hall" |
| Reveal from behind | Starts occluded, slides to disclose | Anticipation | THRESHOLD | "starting behind a board-formed concrete wall, the camera slides right to reveal the stair" |

---

## 7. Speed, easing and motion intensity

| Term | Meaning | Prompt phrasing |
|---|---|---|
| Ultra-slow | Barely moving | "ultra-slow, barely perceptible movement" |
| Slow and deliberate | ~5–8 s per movement (Kling blog) [R] | "slow, deliberate, leisurely camera" |
| Moderate | ~3–5 s per movement [R] | "steady, moderate pace" |
| Quick / snap | ~1–2 s [R] | "a quick, decisive move" |
| Constant velocity | Linear, motion-control feel | "smooth constant speed throughout" |
| Ease-in / ease-out | Gentle start and end | "a gentle ease-in at the start and a soft ease-out as it settles on the final frame" |
| Settle / land | Ends in a hold | "the camera settles and holds on the final composition for the last second" |
| Timed | Explicit duration; Kling supports "3-second pan reveal"-style phrasing [R] | "a 6-second slow push-in" |
| Physical rate | Distance or angle per time [I] | "travels 4 m over the shot", "2 cm per second", "30 degrees over eight seconds" |

**Intensity ladder.** No target model has a motion-strength slider. Kling's `cfg_scale` controls adherence, not motion [R]. Seedance 1.x `camera_fixed` is ignored or errors on 2.x, so write static cameras into the prompt [R].

| Level | Use for | Words |
|---|---|---|
| 0 Still | Material studies, light sweeps | "locked-off tripod, the camera remains perfectly still" |
| 1 Micro | Living stills, details | "barely perceptible drift", "a few centimetres" |
| 2 Gentle (default) | Most arch-viz | "slow, constant speed, gentle ease-in and ease-out" |
| 3 Moderate | Walk-throughs, flyovers | "steady, measured pace", "smooth gliding" |
| 4 Dynamic | Social, promo | "sweeping", "swooping", "FPV banking" |
| 5 Kinetic | Transitions only | "fast whip pan", "rapid" |

Pair Level 0–1 with environmental motion (light, cloud, rain, water, foliage, figures for scale) so the clip lives.

---

## 8. What each move reveals architecturally

| Function | Best moves | Why | Exemplar phrasing |
|---|---|---|---|
| **SCALE** | Pedestal/crane up held level, pull-back reveal, drone ascend, worm's-eye static, EWS with a figure | Height is revealed by changing height, not magnification; Atlas Cloud reads a crane rise as correct when "the roof is revealed by the change in height" [R]. Fraser sets people beside giant objects; Deakins uses ultra-wides [R] | "a lone figure crosses the vast plaza at the foot of the tower; the camera rises steadily on a crane, held level, until the full 200 m façade fills the frame" |
| **SEQUENCE** (procession, compression and release) | Steadicam walk-through, tracking, push-through | Mimics bodily movement; shifting layers "build a sense of three-dimensional space" [R] | "smooth Steadicam glide at eye height from the compressed low entrance into the soaring double-height hall" |
| **THRESHOLD** | Push-through, parallax past a jamb or column, reveal from behind a wall | Frame within a frame, then disclosure | "framed by the deep reveal of the doorway, the camera dollies forward through the opening into the bright courtyard" |
| **MATERIAL** | Locked-off with moving light, macro slider, slow push-in on ECU, rack focus | Light does the moving; raking light shows texture; short moves keep texture stable | "macro slider move, 2 cm per second, low raking sunlight grazing the bush-hammered granite, every crystal sparkling" |
| **STRUCTURE** (rhythm, tectonics, joints) | Truck parallel to bays, orbit around a node, top-down, frontal static | Parallax and rhythm read as the grid; an orbit reveals joints in 3D | "camera trucks slowly along the glulam portal frames, each frame passing in steady rhythm, the structural grid reading clearly" |
| **LIGHT / TIME** | Locked-off timelapse, hyperlapse, motion control | The building is still, so light becomes protagonist | "locked-off camera; over the clip the light shifts from cool dawn to warm low sun, shadows of the brise-soleil lengthening across the floor" |

**Director camera habits [R]:** Villeneuve/Deakins/Fraser: stillness and slow deliberate moves, tiny figures in vast frames, ultra-wides, camera motion keyed to character (handheld for nervousness, still for composure), a format shift (anamorphic to spherical/IMAX ratio) to mark a new world. Nolan/van Hoytema: IMAX at 50mm/80mm, custom 40mm for close-ups. Cameron: scaled virtual-camera moves (3 ft physical to a 15 ft virtual crane), the model for exporting 3D camera paths as reference videos (11.5). Full treatment in `06_directors_and_styles.md`.

---

## 9. How AI video models read camera language

### 9.1 Recognised vocabulary

- **Google Veo guide [V]:** angles eye-level, low, high, bird's-eye/top-down, worm's-eye, Dutch, OTS, POV; motion static, pan, tilt, dolly in/out, truck, pedestal, zoom, crane, aerial/drone, handheld, whip pan, arc; lens terms in Section 5. Warns "advanced" angles and lenses are not officially supported.
- **BFL FLUX 3 Video [V]:** camera language goes in the per-shot, timecoded "dynamic narrative". Start with "one framing term, one movement term, and one clear subject action": "low tracking shot" is clear, "low aerial handheld orbit push-in" is not. Camera language is optional; the model infers a shot.
- **ByteDance Seedance 2.5 [V]:** examples use push in, pull back, circular pan, whip-pan, top-down view, "One-take handheld gimbal tracking shot", timecodes ("0–5s"). Seed blog: "prompt-driven camera planning", "combinations of camera movements", camera transfer from reference video.
- **Seedance 2.0 [R]** (fal; docs-based skill): dolly, pan, tilt, crane, push-in/slow push, pull back, track/follow, orbit, rack focus, locked-off, one-take/oner, Hitchcock zoom, fisheye, low/high angle, bird's eye, first-person POV, whip pan. Warns against "static camera" plus "orbit shot" in one segment.
- **Kling blog [R]:** static, pan, tilt, zoom, dolly, tracking, orbit, crane, roll, push-in/pull-back, "steady Steadicam movement", "drone-like aerial viewpoint"; "pan right while tilting up" possible but "harder to control". **Kling 4.0 (fal) [R]:** more natural push-ins, pans, orbits and shot-size changes; stable tracking and orbits.
- **Runway [R]:** the standard set plus "boom-and-track", FPV, drone ascending, SnorriCam.

### 9.2 Reliability tiers [I]

| Tier | Moves | Handling |
|---|---|---|
| **A** very reliable | Static, slow push-in, pull-back, pan, tilt, truck, crane up, drone flyover/ascend, partial orbit, tracking a subject, top-down | Use plainly with start and end states |
| **B** phrase carefully | Pedestal (models substitute tilt: add "held level"), rack focus, dolly zoom, Steadicam walk-through, parallax slide, hyperlapse/timelapse, FPV | Add anchors and mechanics ("physically travels", "focal length fixed") |
| **C** unreliable | Precise degrees/distances (better on Kling 4.0 and Seedance 2.5, especially with references), roll, 360° orbit under 8 s, three-axis compounds, exact focal-length emulation, tilt-shift optics, repeatability across clips | Use keyframes, first+last frames or a clay/white-model reference video |

### 9.3 Camera control route by model (limits in canonical files)

| Model | Route | Notes |
|---|---|---|
| Seedance 2.0 / 2.0 Fast / Mini | Prompt text, timecoded segments, `@Video1` camera transfer | Camera lives in the prompt on 2.x [R]; describe camera and environment motion in separate clauses [R]. `01_seedance.md` |
| Seedance 2.5 | As 2.0 plus **clay-render references** (untextured 3D models setting spatial structure, motion paths, camera angles and consistent lighting), timestamp editing, "adjust only the camera movement" edits [V] | `01_seedance.md` |
| Kling 4.0 / 4.0 Flash | Prompt, keyframes incl. first and last, Omni Reference incl. **depth-map and white-model videos steering camera** [R] | kling.ai runs Omni Reference and Keyframes as separate tasks; fal and Runware accept frame fields plus references in one call (behaviour untested) [V, `02_kling.md` §3] |
| Older Kling | Prompt, start/end frames; 3–6 s clips hold motion best [R] | `02_kling.md` |
| FLUX 3 Video (BFL; fal FLUX 3 Max) | Timecoded narrative; positional `keyframes` incl. `[seconds, image]` in `i2v`; `v2v` continuation | Reference images undocumented ("coming soon"); steer with keyframes. `03_flux_video.md` |

---

## 10. Move discipline: phrasing patterns

**Single-move template:**

```text
[Start framing: shot size, angle, lens, height]. The camera [one verb: dollies / trucks / orbits / pedestals / rises] [direction relative to subject] at [speed + easing], [amplitude in metres or degrees], passing [foreground anchor] against [background anchor], ending on [end framing]. [Stability sentence]. One continuous take.
```

**Compounds [I]:** natural pairs are dolly in + slight rise (crane-in), truck + counter-pan holding the subject centred, push-in + slight tilt up, drone ascend + tilt down to top-down, pull-back + rise (crane-out). Write one primary move plus one subordinate clause: "slow dolly forward toward the entrance while rising gently to eye level with the canopy". Sequential moves become segments ("0–4s: locked-off wide... 4–8s: slow push-in toward..."): coarse `[0-4s]` ranges on Seedance 2.5, timestep beats on FLUX 3, time-ranged beats or keyframes on Kling 4.0; on Seedance 2.0 write the sequence as one chronological sentence, because exact timings are unstable there (`01_seedance.md` §8). Never put contradictory states (static plus orbit) in one segment [R].

| Bare direction | Subject-relative direction to write |
|---|---|
| left / right | "parallel to the colonnade, travelling toward the north end" |
| forward | "toward the glazed entrance at the centre of the frame" |
| up | "rising past each floor slab to the parapet" |
| around | "clockwise around the chapel, from the west elevation to the south-west corner" |
| down | "descending toward the courtyard pool" |

**Length:** shorter clips stay tighter; on Kling longer clips drift more [R]. At 10 s or longer use timecoded segments or keyframes, one move each [V/R]; on Seedance 2.0 use sequential sentences or `Shot 1: … Shot 2: …` in place of timestamps (`01_seedance.md` §10).

---

## 11. Workflow-specific camera guidance

**11.1 Text-to-video.** The prompt defines the whole world. Order: **[shot size + angle + lens]** of **[architecture, materials as systems]**, **[light / time / weather]**. **[One move + subject-relative direction + speed/easing]**, starting **[framing]**, ending **[framing]**. **[Stability sentence]**. **[Atmospheric motion]**. **[Style / grade]**. Non-negotiables first: geometry, camera move, light.

**11.2 First frame (I2V).** The image supplies appearance; the prompt directs motion and keeps re-description brief [R]. Match the move to the frame's implied lens and height (a 24mm eye-level render takes a walk-through or push-in) [I]. Use objects in the frame as anchors: "past the column at frame left", "toward the glazed door at centre" [I]. Aspect generally follows the start image; see canonical files.

**11.3 First + last frame.** Frames fix states; the prompt describes the movement between them; frame order sets sequence, not precise timing (Kling) [R]. Match lens feel, height, light and scale across both frames or interpolation breaks [R]. Best practice [I]: export frame 0 and frame N of one 3D camera path (Enscape, D5, Twinmotion, Unreal, Blender), then describe that single move: "the camera dollies forward 4 m from the first view to the last, held level".

| Model / host | Fields | Label |
|---|---|---|
| Seedance 2.0 / 2.5 | fal `image_url` + `end_image_url`; Ark roles `first_frame` + `last_frame` (`01_seedance.md` §4) | [V] |
| FLUX 3 Video | `keyframes`: one image = start, two = start and end, `[seconds, image]` pairs pin exact times; fal `start_image_url` + `end_image_url` (`03_flux_video.md` §2–3) | [V] |
| Kling 4.0 | fal `start_image_url` + `end_image_url` (+ `middle_image_urls`); Runware `frameImages`; aspect follows the start image (`02_kling.md` §5) | [V] |
| Veo 3.1 (comparison) | `image` + `lastFrame` | [R] |

**11.4 Multi-keyframe.** Add a keyframe only where the visual state must change, spaced so each transition is achievable [V, BFL]. Write one move per interval: "between the first and second views the camera trucks right along the bays; between the second and third it pedestals up to the parapet". Always send an explicit `duration` with FLUX 3 timestamped pins or 3+ keyframes (BFL) and on fal's first-last and keyframes endpoints [V]; `auto` is safe for text, a single start frame and extend (`03_flux_video.md` §2.2, §3.1).

**11.5 Multi-reference (@Image / @Video / @Audio / @Element).** Give every reference one job; an unassigned reference leaks its lighting and framing [R]. Strongest arch-viz camera workflow [I]: an untextured massing, clay or white-model camera animation from Rhino, Revit, Blender or Unreal as the camera reference, plus material and lighting stills, with the prompt about materials, light and atmosphere. Tags: Seedance `@Image1`, `@Video1`, `@Audio1`; Seedance 2.5 clay references (`@Clay Render 1` in ByteDance examples) [V] (`01_seedance.md` §7); Kling 4.0 on kling.ai and fal `@Image1`, `@Video1`, `@Element1`, `@Voice1` [V], Runware `<<<image_1>>>` (`02_kling.md` §6); FLUX 3 has no in-prompt tags and Omni Reference is "coming soon" [V]. Phrase: "@Video1 provides the camera path, framing and timing only; follow its exact path and speed." Exact path reconstruction is not guaranteed [R].

**11.6 Edit and extend.** Seedance 2.5 camera-only edits [V]: describe the new move fully (start, route, end) and state that everything else matches the source. Extend (Seedance "Extend @Video1 by N seconds" [R]; FLUX 3 `v2v` continuation [V]): continue the same move in the same direction and speed, or settle into a hold; restate the source's end framing as the new start. Land one move ("the camera settles") before starting another.

**11.7 Multi-shot.** Each shot gets its own size, angle, lens and one move, separated by "HARD CUT" or "cut to" with shot labels [V FLUX / R Seedance]. Progress shot sizes (wide → medium → close), keep light and time constant unless the change is the point, keep screen direction consistent, and alternate moving with static shots so the building reads as permanent [I].

---

## 12. Example prompts

All positive and paste-ready. Check duration, aspect and input limits in the canonical model files before sending.

**12.1 Material study, locked-off** (FLUX 3 Video, `t2v`, 8 s, 16:9)

```text
Close-up of a board-marked concrete wall with crisp tie-holes and fine timber grain imprinted in the surface, 85mm lens, deep focus across the wall plane. Locked-off tripod shot; the camera remains perfectly still. Low late-afternoon sun rakes across the wall, and a slow band of warm light travels from left to right, deepening every ridge of the formwork texture. Rigid, stable surface, steady exposure, photoreal. A soft outdoor hush and a distant blackbird.
```

**12.2 Threshold push-through** (Seedance 2.0, T2V, 6 s, 16:9)

```text
Eye-level 35mm view through the tall fumed-oak pivot door of a limestone gallery, the door standing open. The camera glides forward on a dolly at slow constant speed, passing through the doorway and ending in the centre of the top-lit hall, soft skylight falling on the honed limestone floor and its fine 600 mm joint grid. The door jambs pass the lens faster than the far wall. Straight true verticals, level horizon, focal length fixed at 35mm, one continuous take.
```

**12.3 Scale reveal, straight verticals** (Kling 4.0, T2V, 8 s, 9:16)

```text
A lone figure walks across the granite plaza at the foot of a slender tower clad in glazed terracotta fins, 24mm lens at eye height. The camera rises vertically on a crane, held perfectly level and square to the façade, climbing past the rhythmic fins until the full height of the tower fills the frame against a pale blue dusk, with a slow ease-in and a soft settle at the top. Verticals parallel to the frame edges, two-point perspective, rigid architecture, fin spacing constant through the whole shot.
```

**12.4 Structural rhythm truck** (Seedance 2.0 Fast, T2V, 6 s, 16:9)

```text
Medium-wide view along a colonnade of exposed glulam portal frames at 4.5 m centres, 50mm lens at 1.6 m. The camera trucks left in one straight horizontal path parallel to the frames at a slow, steady pace; the foreground frames slide past faster than the vertical larch cladding behind, revealing the structural rhythm bay by bay. Soft overcast daylight, crisp timber grain and galvanised steel shoe connections, perfectly stable geometry, frame spacing constant through the whole shot.
```

**12.5 Partial orbit from a first frame** (Kling 4.0, I2V, 8 s, aspect from start image)

```text
Starting on the frontal view of the cor-ten chapel in the birch forest, the camera orbits clockwise exactly 30 degrees around the chapel at constant distance and eye height, ending on a stable three-quarter view of the side elevation and the slot window. The birch trunks in the foreground pass across the frame faster than the chapel. Misty morning light, weathered rust patina with fine orange bloom in sharp detail, level horizon, the chapel rigid and exact throughout.
```

**12.6 First + last frame route** (FLUX 3 Video, `i2v`, two keyframes, 10 s, 16:9)

```text
The camera travels forward smoothly and continuously from the first view to the last, held level at 1.6 m eye height, moving through the compressed low entry into the double-height living room, focal length constant, gentle ease-in and ease-out. Light brightens subtly as the north rooflight comes into view and falls across the polished concrete floor. Oak joinery and lime-plaster walls hold their exact texture; the architecture stays rigid throughout. Footsteps soften from stone to timber.
```

**12.7 Clay-render camera path** (Seedance 2.5, multi-reference, 12 s, 21:9)

```text
Follow the camera path, framing and timing of @Clay Render 1 exactly as one continuous move, every opening and roof line exactly as modelled. Apply the materials of @Image1: warm honed travertine walls in 900 mm courses with fine open pores, and slim bronze window frames with a soft satin patina. Apply the golden-hour light of @Image2: sun entering from the west, long shadows across the floor consistent with the geometry. Photoreal architectural film, deep focus, straight verticals, rigid stable architecture.
```

**12.8 White-model camera reference** (Kling 4.0 Omni Reference on kling.ai or fal `reference-to-video`, 10 s, 21:9; on Runware write `<<<video_1>>>`, `<<<image_1>>>`, `<<<image_2>>>`)

```text
@Video1 provides the camera path and speed only: a slow glide along the riverside elevation, rising gently to roof level at the end. @Image1 is the finished building, with its exact five-storey massing and folded zinc roof. @Image2 sets the cladding: dark pre-weathered zinc standing seams at 430 mm centres with a soft matte sheen, each seam catching a thin line of low winter sun. Thin mist drifts across the river in the foreground. Rigid, precise architecture with straight verticals; one continuous take; photoreal documentary cinematography.
```

**12.9 Timecoded two-beat clip** (Kling 4.0, T2V, 10 s, 16:9; on Seedance 2.5 write the ranges as `[0-4s]` / `[4-10s]`; on Seedance 2.0 drop the ranges and write the two beats as one chronological sentence)

```text
0–4s: locked-off wide shot of the lakeside pavilion at blue hour, 35mm lens at eye height, the water mirror-still, the interior glowing warm behind floor-to-ceiling glass. 4–10s: the camera begins a slow dolly push-in across the silvered oak deck toward the glazed corner, ending on a medium shot of the mitred glass junction holding reflections of the lake. One continuous take, calm and leisurely, rigid architecture, crisp mullion lines throughout. Gentle lapping water and evening birdsong.
```

**12.10 Macro material slider** (Kling 4.0 Flash, T2V, 5 s, 16:9)

```text
Macro shot on a 100mm macro lens, focus plane on the end-grain of charred larch cladding, each growth ring crisp and the alligator-cracked char glinting. A short slider move left at 2 cm per second, a raindrop on the board edge in the foreground passing the lens. Low raking morning sun picks out silver highlights on the char. Steady exposure, stable texture, shallow depth of field softening into warm darkness behind.
```

**12.11 Three-shot competition sequence** (Seedance 2.5 or FLUX 3 Video, T2V multi-shot, 15 s, 21:9)

```text
Shot 1 (0–5s): extreme wide shot on a 24mm lens, the low timber bathhouse small on a granite shore beneath steep snow-dusted mountains under a pale Arctic sky; the camera remains perfectly still while sea mist drifts across the bay. HARD CUT. Shot 2 (5–10s): medium-wide three-quarter view of the entrance, vertical spruce boards silvered by weather beneath a deep cantilevered canopy; the camera dollies slowly toward the doorway, held level, the canopy edge passing above the lens. HARD CUT. Shot 3 (10–15s): close-up on an 85mm lens of steam rising from a cedar plunge pool against the dark window; locked-off, steam curling through a shaft of low sunlight. Rigid architecture and straight verticals in every shot, consistent cold afternoon light. Wind, distant surf, then the soft hiss of water.
```

**12.12 Extend, continuing the move** (Seedance extend: Dreamina/Jimeng phrasing [R], or a 2.5 extend task; +5 s, aspect matches source; `01_seedance.md` §4, §14)

```text
Extend @Video1 by 5 seconds. The camera continues its slow dolly forward along the gallery at the same constant speed and eye height, passing the last brushed-steel column, then eases out and settles on a centred view of the full-height window and the garden beyond. The same soft north light, rigid architecture, straight verticals, one continuous take.
```

**12.13 Camera-only edit** (Seedance 2.5, video edit, source duration)

```text
Adjust only the camera movement: the camera now pedestals straight up from the reflecting pool, held level and square to the brick façade, rising past each stone string course and settling at the parapet. The building, materials and light stay exactly as in the source clip. Straight true verticals, smooth constant speed, gentle ease-out.
```

---

## 13. Pre-flight checklist

- [ ] One primary move per clip or segment, with start framing, subject-relative direction, amplitude and end framing.
- [ ] Speed and easing stated; Level 2 or slower by default.
- [ ] Foreground, mid-ground and background anchors named.
- [ ] Lens and camera height stated, consistent with any input frame.
- [ ] Stability sentence present; height shown by pedestal/crane held level.
- [ ] Every prompt sentence positive and changing visible pixels or audible sound.
- [ ] Workflow matched (11.1–11.7); every reference tag has a job.
- [ ] Capability and duration checked in `01_seedance.md`, `02_kling.md`, `03_flux_video.md` (FLUX 3 Video: keyframes only, reference conditioning "coming soon"; kling.ai: Omni Reference and Keyframes are separate tasks; Seedance: first-frame, first+last and reference modes are mutually exclusive per request).
- [ ] 10 s or longer: timecoded segments or keyframes (Seedance 2.0: sequential sentences, no timestamps). Cuts written, or "one continuous take" stated.

---

## Sources

Model makers [V]
- https://seed.bytedance.com/en/blog/one-take-creation-flexible-referencing-introducing-seedance-2-5
- https://docs.byteplus.com/docs/ModelArk/2291680
- https://docs.bfl.ml/flux_3/flux3_video.md
- https://docs.bfl.ai/guides/prompting_video_text_to_video
- https://docs.bfl.ml/guides/prompting_video_camera_terms.md
- https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide
- https://www.globenewswire.com/news-release/2026/10/16/3382484/0/en/kling-ai-launches-kling-4-0-globally-with-professional-grade-output-stable-motion-and-multimodal-control.html
- https://kling.ai/blog/ai-camera-control-movement-prompts-guide
- https://runway.com/resources/ai-video-prompting-guide
- https://help.runwayml.com/hc/en-us/articles/39789879462419 (403 to fetcher)

Platforms
- https://docs.together.ai/docs/seedance2.0-quickstart
- https://fal.ai/learn/tools/what-is-kling-4-0
- https://fal.ai/learn/tools/how-to-use-kling-3-0-pro
- https://fal.ai/learn/tools/seedance-2-0-prompting-guide
- https://wavespeed.ai/docs/docs-api/bytedance/bytedance-seedance-v1.5-pro-image-to-video (`camera_fixed`)

Practitioner and news [R]
- https://www.cined.com/bytedance-seedance-2-5-api-goes-live-30-second-single-shot-clips-50-reference-inputs-and-3d-camera-blockouts/
- https://en.wikipedia.org/wiki/Seedance_2.0
- https://the-decoder.com/black-forest-labs-makes-flux-3-video-generally-available-and-claims-it-beats-seedance-2-0/
- https://cellcog.ai/blog/kling-4-0/
- https://www.atlascloud.ai/de/blog/tips/kling-4-controlled-camera-movement
- https://www.promptzone.com/flaqai/between-the-frames-motion-prompts-for-the-kling-40-api-5eaf.md
- https://pixverse.ai/en/blog/kling-ai-4-0-prompt-guide
- https://github.com/dexhunter/seedance2-skill
- https://www.heyuan110.com/posts/ai/2026-07-11-seedance-2-prompt-guide/
- https://www.cometapi.com/how-to-use-veo-3-1-api/

Cinematography and architecture
- https://filmmakermagazine.com/?p=103272
- https://theasc.com/articles/uncanny-valley-blade-runner-2049
- https://theasc.com/articles/dune-fear-is-the-mind-killer
- https://www.inverse.com/entertainment/dune-2-greig-fraser-interview
- https://ymcinema.com/2023/08/01/oppenheimers-contribution-to-imax-cinematography/
- https://www.cined.com/emotional-close-ups-of-oppenheimer-conversation-with-cinematographer-hoyte-van-hoytema/
- https://britishcinematographer.co.uk/russell-carpenter-asc-avatar-the-way-of-water/
- https://www.postmagazine.com/Publications/Post-Magazine/2010/January-1-2010/DIRECTORS-CHAIR-JAMES-CAMERON-AVATAR.aspx
- https://apalmanac.com/interviews/pictures-that-move-an-in-depth-look-at-making-films-about-architecture-11709
- https://www.manfrotto.com/global-en/stories/6-slider-shots-every-filmmaker-should-know/
- https://www.adorama.com/alc/effective-gimbal-and-slider-moves/
- https://amateurphotographer.com/technique/camera_skills/beat-converging-verticals-and-leaning-in-lines
- https://phillipreeve.net/blog/working-with-tilt-shift-lenses/
- https://petapixel.com/2015/04/06/a-quick-introduction-to-shooting-with-a-tilt-shift-lens/
- https://petapixel.com/2018/05/23/perspective-distortion-or-why-lens-compression-doesnt-exist
- https://www.red.com/red-101/anamorphic-lenses
- https://cookeoptics.com/news-and-events/spherical-vs-anamorphic-lenses/
