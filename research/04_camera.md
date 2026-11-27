# SEEDANCE_PROMPT_EXPERT: camera angles, shot sizes and camera movement for architectural AI video

Research brief, compiled 2026-11-02. Evidence labels:
- **[V] VERIFIED**: taken from a primary source (official docs, model maker's blog or API docs).
- **[R] REPORTED**: taken from a secondary or practitioner source.
- **[I] INFERRED**: the author's synthesis from optics, geometry or practice. Test it before treating it as fact.

---

## 0. Model reality check: what the user's names map to

| User said | What actually exists (as of 2026-11-02) | Status |
|---|---|---|
| "Seedance 2.0" | **Seedance 2.0** (released Feb 2026; API IDs `dreamina-seedance-2-0-260128` and `dreamina-seedance-2-0-fast-260128`). It does text-to-video, first-frame image-to-video, first+last-frame image-to-video and multimodal reference-to-video. | [V] BytePlus ModelArk listing |
| "any newer Seedance" | **Seedance 2.5**, officially released 2026-07-31. Up to 30 s in one pass. Up to 30 images, 10 video clips and 10 audio clips as references. **Clay-render references** (untextured 3D models that set spatial structure, motion paths and camera angles). Timestamp editing. "Adjust only the camera movement" edits. | [V] ByteDance Seed blog |
| "Kling 4" | **Kling 4.0** (Kuaishou). Kling 4.0 Flash went to early access on 2026-09-28. The full model went out globally on about 2026-10-15 (press release dated 2026-10-16), with API access reported from 2026-10-28. Reported specs: 3–30 s clips, up to 10 keyframes including first and last, up to 15 references (including depth-map and "white-model" videos that steer the camera), prompts up to 8,000 tokens, 720p/1080p/4K. The previous generation is Kling 3.0 (Feb 2026). | [V] release exists (GlobeNewswire headline); [R] the specs (fal, cellcog, unifically) |
| "FLUX 3 video" | **FLUX 3 Video**, Black Forest Labs' first video model. Early access 2026-07-23, general API 2026-08-04. Endpoint `/v1/flux-3-video`. Modes `t2v`, `i2v` (keyframes) and `v2v` (continuation). Duration 5–20 s or `auto`. Resolution hd/fhd/qhd/uhd. Native audio is on by default. The docs do not mention reference-image conditioning; reference inputs are on BFL's stated roadmap. | [V] docs.bfl.ml |
| (comparison) Veo | **Veo 3.1** (and 3.1 Lite) supports first+last frame and up to 3 reference images. | [R] |
| (comparison) Runway | Gen-4 / Gen-4.5. Runway's own guidance says negative phrasing can give unpredictable or opposite results. | [R] (official page cited, but it returned 403 to the fetcher) |

**Implication for the skill:** the default targets are Seedance 2.0 and 2.5, Kling 4.0 (with Kling 3.0 as fallback) and FLUX 3 Video. The skill should not describe features that are absent. For example, FLUX 3 Video has no documented reference-image mode, and Seedance 2.5 on Together.ai is listed at 480p/720p only.

---

## 1. Why every prompt is positive: the evidence base

- **Google Vertex AI (Veo) prompt guide [V]:** avoid instructive negatives such as "no walls" or "don't show walls". Its alternative is a separate negative-prompt field, which this skill will not use.
- **Runway [R, citing the official Gen-4 help article]:** negative phrasing "can yield unpredictable or opposite results". Runway's resources page swaps "No camera shake" for "Smooth, stable camera movement".
- **Practitioner consensus [R]:** a still-camera instruction written as "the camera remains still" behaves better than "no camera movement", which can actually trigger movement.
- **Kling API [R]:** Kling exposes a `negative_prompt` field. On fal its reported default is "blur, distort, and low quality". The skill leaves that field at the platform default and does all control through positive description.
- **BFL and Seedance docs [V/R]:** both include examples that use "No on-screen text" or "no cuts". The skill rewrites these positively, for example as "a clean, uninterrupted image" or "one continuous take".

### Positive-rewrite table (the core reflex)

| Unwanted outcome | Positive phrasing to use |
|---|---|
| Warping or wobbling geometry | "rigid, perfectly stable architecture; straight, true verticals; crisp, consistent edges and mullion lines throughout the shot" |
| Camera shake | "smooth, stabilised camera gliding on a dolly track at constant speed" |
| Unwanted cuts | "one continuous, uninterrupted take from first frame to last" |
| Zoom instead of travel | "the camera physically travels forward on a dolly; focal length stays fixed at 35mm; foreground columns pass the lens faster than the distant façade" |
| Unwanted pan or orbit during a crane | "the camera rises vertically on a pedestal, its heading locked square to the façade, horizon level" |
| Converging verticals | "camera held perfectly level, two-point perspective, verticals parallel to the frame edges, shift-lens architectural framing" |
| Flicker or exposure pumping | "steady, constant exposure; consistent, even daylight across the whole clip" |
| Crowds or clutter | "a quiet, empty plaza; still air; a single figure at the far threshold for scale" |
| Text or watermarks | "a clean, pure photographic frame" |
| Melting materials | "materials hold their exact texture and scale: board-marked concrete with sharp tie-holes, brushed bronze with fine linear grain" |
| Sudden acceleration | "slow, constant velocity with a gentle ease-in and ease-out" |
| Fast, chaotic motion | "calm, deliberate, unhurried motion; the building is completely still and the only movement is the camera and the drifting light" |

---

## 2. Shot sizes

The definitions are standard cinematography terms. The AI recognition notes are [V] where Google, BFL or Seedance list the term.

| Term | Definition | Emotional effect | Architectural use | Recommended prompt phrasing |
|---|---|---|---|---|
| Extreme wide shot (EWS) / extreme long shot | The subject is tiny within a vast environment. | Awe, isolation, the sublime | Building in landscape, urban context, site strategy, competition hero opener | "extreme wide shot: the pavilion sits small and luminous on the fjord shore beneath towering cliffs" |
| Establishing shot | A wide shot that orients the viewer to place. | Orientation, calm | The first shot of a sequence: site, approach, context | "wide establishing shot of the museum and its forecourt at blue hour" |
| Wide shot (WS) / long shot / full shot | The whole subject fills the frame with some margin. | Clarity, objectivity | The whole façade or whole room; reads massing and proportion | "wide shot of the full street elevation, camera level at 1.6 m eye height" |
| Medium wide / medium long | Part of a building or room, with its context. | Engaged but measured | A bay of the façade, an entrance and its canopy, a room corner | "medium-wide view of the entrance bay and cantilevered canopy" |
| Medium shot (MS) | A human-scale portion of the subject. | Neutral, conversational | A stair landing, a seating niche, a window seat | "medium shot of the oak window seat and its deep reveal" |
| Medium close-up (MCU) | A tighter element with some surroundings. | Attention, intimacy | A door handle with the door leaf, a joint with the adjacent panels | "medium close-up of the bronze pull handle against the fluted timber door" |
| Close-up (CU) | A single element fills the frame. | Intimacy, importance | Material sample, junction, detail drawing brought to life | "close-up of the corner where the limestone cladding meets the frameless glazing" |
| Extreme close-up (ECU) | A fragment of the element. | Tactility, obsession | Grain, aggregate, weld bead, stitching, patina | "extreme close-up of exposed aggregate in polished terrazzo, each stone chip crisp" |
| Insert | A cutaway to a detail that supports the main action. | Emphasis, punctuation | Light switch, ironmongery, a hand touching a surface, a model or drawing | "insert shot: a hand slides across the honed travertine worktop" |
| Macro | Near 1:1 magnification with a very shallow focal plane. | Wonder, revelation of the unseen | Timber end-grain, water beading on cor-ten, concrete pores, glass edge | "macro shot, 100mm macro lens, raking light across the end-grain of charred larch" |

---

## 3. Camera angles

| Term | Definition | Emotional effect | Architectural use | Recommended prompt phrasing |
|---|---|---|---|---|
| Eye level | Lens at about 1.5–1.7 m, level. | Neutral, human, honest | The experiential view: "this is how you'll see it" | "eye-level view at 1.6 m, camera perfectly level" |
| Low angle | Camera below the subject, looking up. | Power, monumentality, heroism | Towers, columns, cantilevers, entrance canopies | "low-angle view from the plaza, looking up at the 20 m cantilever, verticals held straight" |
| Worm's-eye | Camera at or near the ground, looking steeply up. | Overwhelming scale, drama | Atria, structural soffits, courtyards open to the sky, timber gridshells | "worm's-eye view from the floor of the atrium up through the timber diagrid to the skylight" |
| High angle | Camera above the subject, looking down. | Overview, vulnerability of figures | Plazas, landscaping, roofscapes, circulation patterns | "high-angle view over the courtyard garden and its paving pattern" |
| Bird's-eye / top-down / overhead | Camera at 90° down. | Abstraction, plan-like order, graphic clarity | Plan reading, roof geometry, landscape pattern, shadow studies | "true top-down overhead view, the roof plan reading as a graphic composition, shadows sweeping across" |
| Dutch / canted angle | Horizon tilted. | Unease, instability | Rarely suited to architecture, which usually wants level horizons. Use only for deliberate tension. | "a slight canted angle, horizon tilted 10 degrees" (use sparingly) |
| POV (point of view) | Camera as a person's eyes. | Immersion, first person | Walk-throughs, arrival sequence, "you enter here" | "first-person point of view walking slowly through the entrance hall at eye height" |
| OTS (over the shoulder) | Framed past a foreground person. | Shared view, narrative | A figure looking out at a view; a client meeting in the space | "over-the-shoulder view past a seated figure toward the panoramic window and the bay beyond" |
| Frontal / elevation view | Camera square-on to the façade, level. | Order, formality, Wes Anderson-style symmetry | Elevations, symmetrical compositions, rhythm of bays | "dead-centre frontal elevation, perfectly symmetrical, camera square to the façade" |
| Three-quarter / oblique | About 30–45° to the façade. | Depth, volume, dynamism | Shows two façades and massing, the classic hero render angle | "three-quarter view from the south-west corner showing both elevations" |

**Key architectural rule [I]:** a camera that tilts up makes vertical lines converge. A camera that is held level and rises (pedestal or crane) keeps verticals parallel, as a shift lens does. To show height while keeping verticals straight, prefer "pedestal up" or "crane up" over "tilt up". Use "tilt up" only for deliberate drama.

---

## 4. Lenses, focal length, aperture and depth of field

**Physics note [R]:** apparent "telephoto compression" really comes from camera distance, not from the lens itself. A long lens is used from farther away, which flattens depth. A wide lens used close up exaggerates depth and near-far scale differences. In practice, a prompt that names a focal length steers the model towards the look photographers associate with that focal length. [I]

| Term | Spatial effect | Emotional effect | Architectural use | Prompt phrasing |
|---|---|---|---|---|
| Ultra-wide 14–18mm | Strong depth exaggeration. Strong convergence if the camera tilts. | Expansive, heroic, slightly unreal | Tight interiors, atria, big sets. Deakins went "as wide as 14mm" on *Blade Runner 2049* to exaggerate the scale of the sets [R]. | "14mm ultra-wide lens, camera level, the vaulted hall stretching away" |
| Wide 20–24mm | Generous coverage with moderate distortion. The TS-E 24mm is the classic architecture lens [R]. | Spacious, documentary | Interiors, full façades from close, streetscapes | "24mm wide lens, level, two-point perspective" |
| 28–35mm | Natural-wide; the most "honest" walk-through look. | Present, immersive | Walk-throughs, gimbal moves, rooms at human scale | "35mm lens at eye height" |
| 50mm | Close to human perspective. | Calm, neutral | Medium views, vignettes, people in space | "50mm lens, natural perspective" |
| 85mm | Mild flattening, subject isolation. | Intimate, refined | Details at a distance, material close-ups, furniture | "85mm lens, shallow depth of field on the brass inlay" |
| 135mm+ / telephoto | Strong flattening; layers stack. | Observational, graphic, monumental from afar | Stacked façades, a tower against mountains, rhythmic colonnades, distant context | "long telephoto from across the river, layers of façades stacked and flattened" |
| Anamorphic | Cylindrical elements, oval bokeh, horizontal streak flares, wide 2.39:1 frame [R] | Epic, cinematic, romantic | Competition films, mood pieces, night scenes with practicals. Fraser used anamorphic for Caladan and spherical for Arrakis on *Dune* [R]. | "anamorphic lens, 2.39:1 widescreen, oval bokeh, soft horizontal flare from the street lamps" |
| Spherical | Round bokeh, clean geometry, minimal distortion | Clear, precise, modern | Default for arch-viz; best for true geometry | "clean spherical lens, crisp, distortion-free geometry" |
| Tilt-shift / perspective control (shift) | The shift movement keeps the camera level while reframing, so verticals stay parallel [R]. The tilt movement moves the focal plane (miniature effect or extended DOF) [R]. | Precision, editorial authority | The professional architectural look | "shift-lens architectural photography look, verticals perfectly parallel, camera level" |
| Tilt-shift "miniature" | A tilted focal plane gives a narrow sharp band. | Toy-like, playful | Urban masterplans, model-like aerials | "tilt-shift miniature effect, a narrow band of focus across the town square" |
| Macro | 1:1 magnification, very thin DOF | Tactile wonder | Material close-ups | "100mm macro, focus plane on the weave of the woven-steel mesh" |
| Shallow DOF (f/1.4–2.8) | The subject is sharp and the background melts. | Intimacy, selection | Detail isolation, furniture, hands on materials | "shallow depth of field, sharp on the joint, background softly dissolving" |
| Deep DOF (f/8–f/16) | Sharp from front to back. | Clarity, truth, architecture as a whole | Most architectural wides | "deep depth of field, everything sharp from the foreground pavers to the distant ridge" |
| Rack focus / focus pull | The focal plane shifts between planes during the shot. | Redirected attention, revelation | From a foreground detail to the room beyond, or from the frame to the view | "rack focus from the rain-beaded glass in the foreground to the courtyard beyond" |
| Fisheye | Extreme barrel distortion | Playful, skate-video | Generally avoid for architecture; it is a style piece only | "fisheye lens view" |

**Lens wording for models [V/R]:** the Google guide lists wide-angle, telephoto, shallow/deep DOF, rack focus, fisheye, dolly zoom and lens flare. BFL's examples use phrasing such as "Telephoto lens, shallow depth of field" and "Depth of field: shallow (sharp on subject, blurred background)". The fal Seedance guide says models read "on a long lens".

---

## 5. Camera movement master vocabulary

This is the big table. The "Architectural use" column marks which of five functions a move serves: **SCALE / SEQUENCE / THRESHOLD / MATERIAL / STRUCTURE**.

| Term | Definition | Emotional effect | Architectural use | Recommended prompt phrasing (positive, one move) |
|---|---|---|---|---|
| Static / locked-off | Camera fixed on a tripod. Only the light, weather or people move. | Contemplation, stillness, gravitas. The camera "acts as an observer" [R]. | MATERIAL and STRUCTURE. Light studies, shadow sweeps, weather. Many architectural filmmakers prefer it over gimbal "gimmicks" [R]. | "locked-off tripod shot; the camera remains perfectly still; afternoon shadows slide slowly across the board-marked concrete wall" |
| Micro-drift | Barely perceptible creep of a few centimetres | Life without distraction; "breathing" stills | All functions. Adds three-dimensionality to a still view. Pedro Kok uses "very slight camera moves" [R]. | "a barely perceptible slow drift forward, a few centimetres over the whole shot" |
| Pan (left/right) | The camera rotates horizontally on a fixed point. | Scanning, survey, following | SEQUENCE (panorama of a long façade or a view). It has no parallax, so it shows less depth than a truck. | "slow pan right across the full length of the riverside elevation, camera level" |
| Tilt (up/down) | The camera rotates vertically on a fixed point. | Discovery, aspiration (up); grounding (down) | SCALE (a tower's height). Verticals converge, so phrase for drama. | "slow tilt up from the stone plinth to the crown of the tower against the evening sky" |
| Dolly in / push-in | The camera physically moves toward the subject. | Intimacy, focus, rising importance | THRESHOLD and MATERIAL. Approaching an entrance, pushing into a detail. | "slow dolly push-in toward the recessed timber entrance, starting wide and ending on the bronze door handle" |
| Dolly out / pull-back | The camera physically moves away. | Release, context, isolation | SCALE and context. From a detail out to the whole building. | "slow dolly pull-back from the brick corbel detail, revealing the full warehouse façade" |
| Pull-back reveal | A dolly out (or crane out) whose end state discloses something unexpected. | Surprise, scale shock | SCALE. A small detail turns out to sit within a vast structure. | "starting on a close-up of a single weathered cor-ten panel, the camera pulls back steadily to reveal the panel is one of thousands forming the sweeping museum roof" |
| Truck / track (left/right) | The camera slides laterally, parallel to the subject. | Procession, rhythm, flow | STRUCTURE. The rhythm of columns, mullions, fins and bays, with strong parallax. | "camera trucks left in one straight horizontal path parallel to the colonnade, the columns passing in steady rhythm, foreground columns sliding faster than the façade behind" |
| Tracking / follow | The camera moves with a moving subject. | Companionship, momentum | SEQUENCE. Follow a figure along a promenade or ramp. | "tracking shot at shoulder height, following a figure walking along the cantilevered ramp" |
| Pedestal (up/down) | The camera rises or lowers vertically, kept level. | Elevation, reveal, measured | SCALE with straight verticals; floor-by-floor reveal | "camera pedestals straight up, held level and square to the façade, rising past each floor slab" |
| Crane / jib | A sweeping vertical or arcing move on an arm | Grandeur, the "God's-eye" arrival | SCALE and context. Rising over a wall to reveal a courtyard or site. | "crane shot rising smoothly from behind the garden wall to reveal the full courtyard and pavilion" |
| Arc / orbit | The camera circles the subject at a constant distance. | Sculptural appreciation, inspection | STRUCTURE and volume. Freestanding pavilions, stairs, sculptures, corners. | "the camera orbits clockwise 30 degrees around the pavilion at constant distance and eye height, ending on a three-quarter view" |
| 360° orbit | Full revolution | Display, showroom | A product-like reading of an object building. Risky in 5–10 s, so use a partial arc. | "a slow 90-degree arc around the corner of the tower" (preferred to a full 360°) |
| Dolly zoom / vertigo / Hitchcock zoom | Dolly one way while zooming the other. The subject stays the same size and the background stretches. | Disorientation, revelation, vertigo | SCALE drama: a stairwell void, an atrium, a cliff-edge house. Use once per film. | "dolly zoom (vertigo effect) on the spiral stair void, the stair holding size while the depth of the shaft stretches away" |
| Zoom (in/out) | Change of focal length with no physical movement and no parallax [V] | Observational, '70s documentary | Rarely ideal: it flattens rather than reveals space. | "slow optical zoom in toward the clock face" |
| Steadicam / gimbal walk-through | A stabilised camera carried through space | Fluid presence, immersion | SEQUENCE. The canonical arch-viz walk-through: entrance, hall, room. | "smooth Steadicam walk-through at eye height, gliding forward from the vestibule into the double-height living room" |
| Handheld | Organic micro-motion | Urgency, documentary, human presence | Rare for architecture. Use for construction-site or "lived-in" vignettes. | "gentle handheld documentary camera, subtle natural sway" |
| Drone ascend | Vertical rise from low to high | Liberation, context | SCALE and site. From the entrance up to the roofscape and city. | "drone rises vertically from the entrance plaza, revealing the roofscape and the city grid beyond" |
| Drone descend | Vertical drop | Arrival, landing, focus | SEQUENCE start. From the city down to the building. | "drone descends slowly toward the green roof, settling over the courtyard" |
| Drone flyover | Forward flight over the subject | Sweep, overview | Site, masterplans, landscape | "smooth aerial flyover at 60 m, flying forward over the terraced housing toward the coastline" |
| Drone top-down | 90° overhead aerial, static or moving | Graphic abstraction | Roof plans, landscape patterns | "top-down drone shot directly overhead, slowly rotating as the roof's radial pattern turns beneath" |
| Drone orbit | Aerial circle around the subject | Monumental inspection | Towers, stadiums, object buildings | "aerial orbit at high altitude, circling the stadium 45 degrees, horizon level" |
| Aerial reveal / fly-through | Flying through an opening | Exhilaration | THRESHOLD at macro scale: through a portal, a canyon or between towers | "aerial shot flying forward through the monumental arch and out over the river" |
| FPV | First-person drone: fast, banking, close passes | Kinetic thrill, youth | Energetic social clips, large complexes. Rarely contemplative. | "FPV drone shot weaving smoothly between the columns of the hall, banking gently" |
| Motion control | Precisely repeatable programmed move | Precision, technical elegance | Day-to-night transitions, construction sequences, before and after | "precise motion-control move, perfectly linear and repeatable, constant slow speed" |
| Slider | A short linear move (under about 1 m) | Refined, tactile, editorial | MATERIAL. Detail shots that need foreground for visible motion [R]. | "short slider move left across the joinery detail, the brass hinge in the foreground passing the lens" |
| Parallax slide | A slider or truck past near foreground layers against a far background | Depth, dimension, layered space | THRESHOLD (passing a column to reveal a room) and STRUCTURE | "slow parallax slide right past a concrete column in the foreground, revealing the reading room behind" |
| Rack focus (as a "move") | Focus shift without camera travel | Re-direction | MATERIAL to space, foreground to view | "camera static; focus racks from the frosted glass in the foreground to the garden beyond" |
| Whip pan | Very fast pan with motion blur | Energy, transition | Transitions between spaces in edits; rare in contemplative work | "fast whip pan from the kitchen to the dining terrace" |
| Hyperlapse | Moving timelapse; the camera travels while time compresses | Urban energy, time passing | A city around the building; a day-to-night move | "hyperlapse moving slowly toward the tower as clouds race and the day turns to night" |
| Timelapse | Static camera, compressed time | Duration, cycles of light | MATERIAL and light. Shadow studies, solar path, seasons. | "timelapse from a locked-off camera, the sun sweeping across the atrium floor from morning to dusk" |
| Push-through (threshold move) | A push-in that passes through an aperture | Entry, transition, invitation | THRESHOLD. Through a doorway, window or gate. | "the camera glides forward through the open pivot door and into the sunlit hall" |
| Reveal from behind foreground | The move starts occluded by a wall or column and slides to disclose | Anticipation, disclosure | THRESHOLD | "starting behind a board-formed concrete wall, the camera slides right to reveal the stair" |

### Speed and easing vocabulary

| Term | Meaning | Prompt phrasing |
|---|---|---|
| Ultra-slow | Barely moving; for contemplative material shots | "ultra-slow, barely perceptible movement" |
| Slow and deliberate | Kling's own blog maps this to roughly 5–8 s per movement [R] | "slow, deliberate, unhurried camera" |
| Moderate | About 3–5 s per movement [R] | "steady, moderate pace" |
| Quick or snap | About 1–2 s [R] | "a quick, decisive move" |
| Constant velocity | Linear, with no acceleration (the motion-control feel) | "smooth constant speed throughout" |
| Ease-in / ease-out | Starts and ends gently | "a gentle ease-in at the start and a soft ease-out as it settles on the final frame" |
| Settle / land | The move ends in a still hold | "the camera settles and holds on the final composition for the last second" |
| Timed | An explicit duration | "a 6-second slow push-in" (Kling blog supports "3-second pan reveal"-style phrasing [R]) |

---

## 6. Moves that reveal architecture: function by function [I, grounded in practice]

| Function | Best moves | Why | Exemplar phrasing |
|---|---|---|---|
| **SCALE** | Pedestal/crane up, pull-back reveal, drone ascend, worm's-eye static, extreme wide with a human figure | Height is revealed by changing height, not by magnification. A test from Atlas Cloud reads a crane rise as correct when "the roof is revealed by the change in height, not by magnification" [R]. Fraser builds scale through people next to giant machines [R]. Deakins uses ultra-wide lenses [R]. | "a lone figure crosses the vast plaza at the foot of the tower; the camera rises steadily on a crane, held level, until the full 200 m façade fills the frame" |
| **SEQUENCE** (procession, promenade) | Steadicam walk-through, tracking, push-through | Mimics bodily movement. Foreground, mid-ground and background shift, which "builds a sense of three-dimensional space" [R]. | "smooth Steadicam glide at eye height from the compressed low entrance into the soaring double-height hall" |
| **THRESHOLD** | Push-through, parallax reveal past a jamb or column, slider reveal from behind a wall | The frame within a frame, then disclosure | "framed by the deep reveal of the doorway, the camera dollies forward through the opening into the bright courtyard" |
| **MATERIAL** | Locked-off with moving light, macro slider, slow push-in on ECU, rack focus | The light does the moving. Raking light shows texture. Short moves keep the texture stable. | "macro slider move, 2 cm per second, low raking sunlight grazing the bush-hammered granite, every crystal sparkling" |
| **STRUCTURE** (rhythm, tectonics) | Truck parallel to bays, orbit around a corner or node, top-down, frontal static | Parallax and rhythm read as a structural grid, and an orbit reveals 3D joints | "camera trucks slowly along the glulam portal frames, each frame passing in steady rhythm, the structural grid reading clearly" |
| **LIGHT/TIME** | Locked-off timelapse, hyperlapse, motion control | Architecture is still, so time and light become the protagonist | "locked-off camera; over the clip the light shifts from cool dawn to warm low sun, shadows of the brise-soleil lengthening across the floor" |

**Director camera-language takeaways [R]:**
- **Villeneuve / Deakins / Fraser:** stillness and slow, deliberate moves. Tiny figures in vast frames. Ultra-wide lenses to enlarge space. Camera motion keyed to character: handheld for nervousness, still for composure. A format shift (anamorphic to spherical/IMAX ratio) marks entering a new world.
- **Nolan / van Hoytema:** IMAX large format. Practical, tactile realism. Usual IMAX lenses 50mm and 80mm, with a custom 40mm for intimate close-ups. Handheld IMAX close-ups.
- **Cameron:** virtual camera and Simulcam with scaled moves (for example, a 3 ft physical move becomes a 15 ft virtual crane move). Fluid, operated, depth-staged moves through fully designed 3D worlds. This maps directly to arch-viz camera paths in Unreal or Blender.

---

## 7. How AI video models interpret camera language

### 7.1 Terms the models reliably recognise

- **[V] Google Vertex (Veo) guide.**
  - Angles: eye-level, low-angle, high-angle, bird's-eye/top-down, worm's-eye, Dutch, OTS, POV.
  - Shot sizes: ECU, CU, MS, full, wide/establishing.
  - Motion: static, pan, tilt, dolly in/out, truck, pedestal, zoom, crane, aerial/drone, handheld, whip pan, arc.
  - Lens: wide, telephoto, shallow/deep DOF, lens flare, rack focus, fisheye, dolly zoom.
  - Google warns that "advanced" angles and lenses are not officially supported.
- **[V] BFL FLUX 3 Video.** Camera language goes in the per-shot, timecoded "dynamic narrative". Start with "one framing term, one movement term, and one clear subject action". "Low tracking shot" is clear, whereas "low aerial handheld orbit push-in" is not. Camera language is optional: when it is missing, the model infers a shot.
- **[R] fal (Seedance 2.0).** Reads cleanly: "Dolly, pan, tilt, crane, push-in, rack focus, locked-off".
- **[R] Seedance 2.0 skill, based on official ByteDance docs.** Push in/slow push, pull back, pan, tilt, track/follow, orbit, one-take/oner, Hitchcock zoom, fisheye, low/high angle, bird's eye, first-person POV, whip pan, crane.
- **[V] ByteDance Seedance 2.5 examples.** Push in, pull back, circular pan, whip-pan, top-down view, "One-take handheld gimbal tracking shot", timecodes ("0–5s").
- **[R] Kling blog.** Static, pan, tilt, zoom, dolly, tracking, orbit, crane, roll, push-in/pull-back, "steady Steadicam movement", "drone-like aerial viewpoint".
- **[R] Kling 4.0 (fal).** Promises more natural push-ins, pans, orbits and shot-size changes, with stable tracking and orbit shots.
- **[R] Runway resources.** Locked tripod, dolly forward/back, tracking, crane, pans, tilts, whip pans, orbit, dolly zoom, "boom-and-track", FPV, drone ascending, SnorriCam.

**Reliability tiers [I, synthesised]:**

- **Tier A (very reliable):** static/locked-off, slow push-in/dolly in, pull-back/dolly out, pan, tilt, truck/track, crane up, aerial/drone flyover, drone ascend, orbit/arc (partial), tracking a subject, top-down.
- **Tier B (usually works; phrase carefully):** pedestal (models often substitute a tilt, so add "held level"), rack focus, dolly zoom, Steadicam walk-through, parallax slide, hyperlapse/timelapse, FPV.
- **Tier C (unreliable or variable):** precise degrees and distances (better on Kling 4.0 and Seedance 2.5 with references), roll, 360° orbit in under 8 s, compound three-axis moves, exact focal-length emulation, tilt-shift optics, motion-control repeatability across clips (use first+last frames instead).

### 7.2 Clean-execution rules for 5–10 second clips

1. **One primary move per clip [V/R].** BFL, Runway, the Veo 3.1 practitioner guides, the Seedance 2.0 skill (which warns against "static camera" plus "orbit shot" in one segment) and Atlas Cloud all agree. Moves that compete with each other cause jitter.
2. **Describe the start state, the route and the end state [R].** Atlas Cloud's camera-path block is: start → one route → direction → restrained amplitude → end framing. For example: "Orbit clockwise exactly 25 degrees… End at a stable three-quarter view."
3. **Give direction relative to the subject.** Use "toward the entrance", "parallel to the façade", "clockwise around the pavilion" or "rising past the floor slabs" rather than bare "left" or "up".
4. **Name spatial anchors in foreground, mid-ground and background [R].** A ledge, a window frame or a horizon "make a lateral or forward move legible". Without anchors, models tend to substitute a zoom for a dolly.
5. **Restrain amplitude.** Use "slowly", "a few metres", "30 degrees" and "gentle". For architecture, keep the building still and let the camera and the light move.
6. **Lower subject motion when the camera moves, and lower camera motion when the subject moves [R].**
7. **Use verbs [R].** Models "need verbs to generate movement". With no camera instruction, Kling defaults to "relatively static or subtly drifting".
8. **Shorter clips stay tighter.** On Kling, 3–6 s clips hold motion consistency better and longer clips drift more [R]. For 10 s and longer, use timecoded segments (Seedance 2.x, FLUX 3) [V/R].
9. **Spell out cuts.** If a second angle is needed, write "cut to" or "HARD CUT" (FLUX 3 [V], Seedance [R]). Otherwise state "one continuous take".
10. **Check results by parallax [R].** In a dolly or truck, near objects move faster than far ones. If every layer moves together, the model made a pan or zoom, so add foreground anchors and the words "physically travels".

### 7.3 Motion intensity ladder

None of the target models exposes a "motion strength" slider. Kling's `cfg_scale` (default 0.5 on Kling 3.0/fal) controls prompt adherence, not motion. Older Seedance 1.x had a `camera_fixed` boolean. Intensity is set in language [R/I]:

| Level | Use for | Words |
|---|---|---|
| 0 Still | Material studies, light sweeps | "locked-off tripod, the camera remains perfectly still" |
| 1 Micro | Living stills, details | "barely perceptible drift", "a few centimetres", "breathing" |
| 2 Gentle (architecture default) | Most arch-viz | "slow, unhurried, constant speed, gentle ease-in and ease-out" |
| 3 Moderate | Walk-throughs, flyovers | "steady, measured pace", "smooth gliding" |
| 4 Dynamic | Social and promo energy | "sweeping", "swooping", "confident", "FPV banking" |
| 5 Kinetic | Transitions only | "fast whip pan", "rapid" |

### 7.4 Combining moves safely

- **Natural compounds [I]:** dolly in + slight pedestal up (a "crane-in"); truck + counter-pan to hold the subject centred; push-in + slight tilt up; drone ascend + tilt down to top-down; pull-back + rise (crane out).
- **Phrase the compound as one primary move and one subordinate clause:** "slow dolly forward toward the entrance while rising gently to eye level with the canopy". Kling's blog gives "pan right while tilting up" as possible but "harder to control" [R].
- **Make sequential moves explicit segments:** "0–4s: locked-off wide… 4–8s: slow push-in toward…". Use this on Seedance 2.x and FLUX 3; on Kling 4.0, use keyframes.

---

## 8. Workflow-specific camera guidance

### Text-to-video
The prompt must define the whole world: lens, height, light, materials and move. The skill template:

> **[Shot size + angle + lens]** of **[architecture with materials]**, **[light/time/weather]**. **[One camera move + direction relative to subject + speed/easing]**, starting **[start framing]** and ending **[end framing]**. **[Stability description: rigid geometry, level horizon, straight verticals]**. **[Atmosphere/motion of light, water, foliage]**. **[Style/grade]**.

### First-frame (image-to-video)
- **[R]** The image already supplies appearance, so the prompt should direct motion rather than re-describe the image (Scenario, PixVerse, Nemo).
- **[I]** The move must be consistent with the frame's implied lens and height. Do not call a 24mm eye-level render "telephoto aerial".
- **[I]** Name objects visible in the frame as anchors: "past the column at frame left", "toward the glazed door at centre".

### First + last frame
- **[R]** Use the frames to fix visual states and the prompt to describe the movement between them. Frame order sets the sequence, not the precise timing (Kling).
- **[R]** Match lens feel, camera height, light and subject scale across the two frames, or the interpolation breaks.
- **[I]** For arch-viz, render both frames from the same 3D scene with two camera positions on one path. The model then only has to interpolate one physical move, so describe that move: "the camera dollies forward 4 m from the first view to the last, held level".
- API shapes:
  - Seedance 2.0 on Together: a `media` list with frame `first`/`last`. An unlabeled pair is read as first then last [R].
  - FLUX 3 Video: `keyframes`. One image sets the start, two pin start and end, and `[seconds, image]` pairs pin exact times (up to 10) [V].
  - Kling 4.0: `image_url`, `image_end_url` and `key_frames`, with up to 10 images in total; the model determines intermediate timing [R].
  - Veo 3.1: `image` plus `lastFrame` [R].

### Multi-reference
- **Seedance 2.0 [R]:** up to 9 images, 3 videos and 3 audio files (12 in total), 4–15 s output. Tag references inline as @Image1, @Video1 and so on, and give each reference a stated job, for example "@Video1 = camera movement only". A reference with no stated job leaks its lighting and framing into the shot.
- **Seedance 2.5 [V]:** 30 images, 10 videos and 10 audio clips. **Clay-render references** (@Clay Render 1) define spatial structure, motion paths and camera angles, and drive physically consistent lighting.
- **Kling 4.0 [R]:** up to 15 references; **depth-map and white-model videos steer camera and performance**.
- **[I] This is the strongest arch-viz workflow.** Export an untextured massing or clay camera animation from Rhino, Revit, Blender or Unreal as the camera-path reference. Then supply material and lighting stills as image references, and write the prompt about materials, light and atmosphere. Example: "Follow the camera path of @Video1 exactly; apply the board-marked concrete and oak of @Image1 and the low winter sun of @Image2."

---

## 9. Paste-ready example prompts (all positive)

1. **Material, locked-off (any model, 8 s):**
   > Close-up of a board-marked concrete wall with crisp tie-holes and fine timber grain imprinted in the surface. Locked-off tripod shot; the camera remains perfectly still. Low late-afternoon sun rakes across the wall, and a slow band of warm light travels from left to right, deepening every ridge of the formwork texture. Rigid, stable surface, consistent exposure, 85mm lens, deep focus across the wall plane. Quiet, contemplative, photoreal.

2. **Threshold push-through (Seedance/Kling, 6 s):**
   > Eye-level 35mm view through the tall oak pivot door of a stone gallery, the door standing open. The camera glides forward on a dolly at slow constant speed, passing through the doorway and ending in the centre of the top-lit hall, with the skylight's soft light falling on the limestone floor. Door jambs pass the lens faster than the far wall. Straight true verticals, level horizon, one continuous take.

3. **Scale reveal with straight verticals (8 s):**
   > A lone figure walks across the granite plaza at the foot of a slender terracotta-clad tower. The camera rises vertically on a crane, held perfectly level and square to the façade, climbing past the rhythmic terracotta fins until the full height of the tower fills the frame against a pale blue dusk. Verticals parallel to the frame edges, two-point perspective, rigid and stable architecture, slow ease-in and soft settle at the top.

4. **Structure truck (6 s):**
   > Medium-wide view along a colonnade of exposed glulam portal frames. The camera trucks left in one straight horizontal path parallel to the frames at a slow, steady pace; the frames in the foreground slide past faster than the timber-clad wall behind, revealing the structural rhythm bay by bay. Soft overcast daylight, crisp timber grain, perfectly stable geometry.

5. **Partial orbit of an object building (Kling 4.0, 8 s):**
   > Start on a frontal view of a small cor-ten chapel in a birch forest. The camera orbits clockwise exactly 30 degrees around the chapel at constant distance and eye height, ending on a stable three-quarter view that shows the side elevation and the slot window. The birch trunks in the foreground pass across the frame. Misty morning light, weathered rust patina in sharp detail, level horizon.

6. **First+last frame (FLUX 3 Video `i2v`, two keyframes, 10 s):**
   > The camera travels forward smoothly and continuously from the first view to the last, held level at eye height, moving through the compressed low entry into the double-height living room. Constant focal length, gentle ease-in and ease-out. Light shifts subtly as the skylight comes into view. The architecture remains rigid and exact, with materials holding their texture throughout.

7. **Clay-render camera path (Seedance 2.5):**
   > Follow the camera path and framing of @Clay Render 1 exactly as one continuous move. Apply the materials of @Image1, warm honed travertine walls and bronze window frames, and the golden-hour lighting of @Image2. Sunlight enters from the west, casting long shadows across the floor consistent with the geometry. Photoreal architectural film, deep focus, straight verticals.

8. **Timecoded sequence (Seedance 2.x / FLUX 3, 10 s):**
   > 0–4s: locked-off wide shot of the lakeside pavilion at blue hour, water perfectly still, interior glowing warm. 4–10s: the camera begins a slow dolly push-in across the timber deck toward the glazed corner, ending on a medium shot of the mitred glass junction with reflections of the lake. One continuous take, calm and unhurried.

---

## 10. Skill-author checklist

- [ ] One primary move, phrased with start and end framing and a direction relative to the subject.
- [ ] Speed and easing are stated, at "gentle" or slower by default for architecture.
- [ ] Spatial anchors are named (foreground, mid-ground, background).
- [ ] A stability sentence is included: rigid geometry, straight verticals, level horizon. Use pedestal or crane rather than tilt for height.
- [ ] Every sentence is positive; no "no / avoid / without / don't".
- [ ] The workflow is matched: in T2V describe everything; in I2V describe motion and use anchors from the frame; for first+last describe the route; for references give every tag a job.
- [ ] Model capability is checked: FLUX 3 has no documented reference images; Seedance 2.0 runs 4–15 s; Seedance 2.5 and Kling 4.0 run up to 30 s; FLUX 3 runs 5–20 s.
- [ ] Clips of 10 s or longer use timecoded segments or keyframes.

---

## Sources

**Model makers' own docs and blogs [V]**
- ByteDance Seed, "Introducing Seedance 2.5": https://seed.bytedance.com/en/blog/one-take-creation-flexible-referencing-introducing-seedance-2-5
- BytePlus ModelArk, Seedance 2.0 series (model listing and prompt-guide index): https://docs.byteplus.com/docs/ModelArk/2291680
- BFL FLUX 3 Video docs: https://docs.bfl.ml/flux_3/flux3_video.md
- BFL text-to-video prompting guide: https://docs.bfl.ai/guides/prompting_video_text_to_video
- BFL camera terms page: https://docs.bfl.ml/guides/prompting_video_camera_terms.md
- Google Vertex AI video prompt guide: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide
- Kling 4.0 global launch press release (GlobeNewswire): https://www.globenewswire.com/news-release/2026/10/16/3382484/0/en/kling-ai-launches-kling-4-0-globally-with-professional-grade-output-stable-motion-and-multimodal-control.html
- Kling blog on camera control: https://kling.ai/blog/ai-camera-control-movement-prompts-guide
- Runway resources, AI video prompting guide: https://runway.com/resources/ai-video-prompting-guide
- Runway Gen-4 help article (returned 403 when fetched): https://help.runwayml.com/hc/en-us/articles/39789879462419

**API platforms**
- Together.ai Seedance quickstart: https://docs.together.ai/docs/seedance2.0-quickstart
- fal, "What is Kling 4.0": https://fal.ai/learn/tools/what-is-kling-4-0
- fal, Kling 3.0 Pro how-to: https://fal.ai/learn/tools/how-to-use-kling-3-0-pro
- fal, Seedance 2.0 prompting guide: https://fal.ai/learn/tools/seedance-2-0-prompting-guide
- WaveSpeed, Seedance V1.5 Pro image-to-video (`camera_fixed` parameter): https://wavespeed.ai/docs/docs-api/bytedance/bytedance-seedance-v1.5-pro-image-to-video

**Model news and practitioner guides [R]**
- CineD on the Seedance 2.5 API: https://www.cined.com/bytedance-seedance-2-5-api-goes-live-30-second-single-shot-clips-50-reference-inputs-and-3d-camera-blockouts/
- Wikipedia, Seedance 2.0: https://en.wikipedia.org/wiki/Seedance_2.0
- The Decoder on FLUX 3 Video general availability: https://the-decoder.com/black-forest-labs-makes-flux-3-video-generally-available-and-claims-it-beats-seedance-2-0/
- cellcog on Kling 4.0: https://cellcog.ai/blog/kling-4-0/
- Atlas Cloud, Kling 4 controlled camera movement: https://www.atlascloud.ai/de/blog/tips/kling-4-controlled-camera-movement
- Promptzone, Kling 4.0 API motion prompts: https://www.promptzone.com/flaqai/between-the-frames-motion-prompts-for-the-kling-40-api-5eaf.md
- PixVerse Kling 4.0 prompt guide: https://pixverse.ai/en/blog/kling-ai-4-0-prompt-guide
- dexhunter Seedance 2.0 skill: https://github.com/dexhunter/seedance2-skill
- Seedance 2.0 prompt guide (heyuan110): https://www.heyuan110.com/posts/ai/2026-07-11-seedance-2-prompt-guide/
- Veo 3.1 API guide (CometAPI): https://www.cometapi.com/how-to-use-veo-3-1-api/

**Cinematography and architecture**
- Filmmaker Magazine, Deakins on *Blade Runner 2049*: https://filmmakermagazine.com/?p=103272
- ASC, *Blade Runner 2049*: https://theasc.com/articles/uncanny-valley-blade-runner-2049
- ASC, *Dune*: https://theasc.com/articles/dune-fear-is-the-mind-killer
- Inverse, Greig Fraser on *Dune: Part Two*: https://www.inverse.com/entertainment/dune-2-greig-fraser-interview
- YMCinema, *Oppenheimer* and IMAX: https://ymcinema.com/2023/08/01/oppenheimers-contribution-to-imax-cinematography/
- CineD, van Hoytema on *Oppenheimer* close-ups: https://www.cined.com/emotional-close-ups-of-oppenheimer-conversation-with-cinematographer-hoyte-van-hoytema/
- British Cinematographer, Russell Carpenter on *Avatar: The Way of Water*: https://britishcinematographer.co.uk/russell-carpenter-asc-avatar-the-way-of-water/
- Post Magazine, James Cameron on *Avatar*: https://www.postmagazine.com/Publications/Post-Magazine/2010/January-1-2010/DIRECTORS-CHAIR-JAMES-CAMERON-AVATAR.aspx
- AP Almanac, making films about architecture: https://apalmanac.com/interviews/pictures-that-move-an-in-depth-look-at-making-films-about-architecture-11709
- Manfrotto, slider shots: https://www.manfrotto.com/global-en/stories/6-slider-shots-every-filmmaker-should-know/
- Adorama, gimbal and slider moves: https://www.adorama.com/alc/effective-gimbal-and-slider-moves/
- Amateur Photographer, converging verticals: https://amateurphotographer.com/technique/camera_skills/beat-converging-verticals-and-leaning-in-lines
- Phillip Reeve, tilt/shift lenses: https://phillipreeve.net/blog/working-with-tilt-shift-lenses/
- PetaPixel, tilt-shift introduction: https://petapixel.com/2015/04/06/a-quick-introduction-to-shooting-with-a-tilt-shift-lens/
- PetaPixel, perspective distortion and "lens compression": https://petapixel.com/2018/05/23/perspective-distortion-or-why-lens-compression-doesnt-exist
- RED, anamorphic lenses: https://www.red.com/red-101/anamorphic-lenses
- Cooke Optics, spherical vs anamorphic: https://cookeoptics.com/news-and-events/spherical-vs-anamorphic-lenses/