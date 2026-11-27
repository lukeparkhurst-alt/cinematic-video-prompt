# Director and Cinematographer Style Studies for Architectural Video Prompts
### Research brief for the SEEDANCE_PROMPT_EXPERT skill (as of 2026-11-02)

---

## 0. How to read this brief

**Evidence labels**
- **VERIFIED**: from a primary source. That means an ASC/American Cinematographer article, a manufacturer or studio page, or the filmmaker's own words in an interview published by a reputable outlet that I read directly.
- **REPORTED**: from secondary trade press, search-result summaries of interviews, or standard filmography credits.
- **INFERRED / OBSERVED**: my own synthesis or what anyone can see on screen. These are useful for prompting but have not been confirmed by the filmmakers.

**Core translation rule for the skill.** A director's name is a label for a set of choices. Prompts should spell out the choices: lens, camera height, movement, light direction and quality, atmosphere, palette, pacing and sound. They should not use the name itself. Video models treat names unevenly, and a description of what the viewer sees can be checked and repeated. All prompt phrasing below is positive: it describes the state you want rather than what to avoid.

**Credit corrections the skill should encode.** The topic brief groups some films with the wrong cinematographers.

| Film | Director | Director of photography | Label |
|---|---|---|---|
| Prisoners (2013), Sicario (2015), Blade Runner 2049 (2017) | Villeneuve | Roger Deakins | VERIFIED (ASC) |
| Arrival (2016) | Villeneuve | **Bradford Young** (not Deakins or Fraser) | VERIFIED (ASC Dec 2016) |
| Enemy (2013) | Villeneuve | **Nicolas Bolduc** | REPORTED |
| Dune (2021), Dune: Part Two (2024) | Villeneuve | Greig Fraser | VERIFIED (ASC) |
| The Dark Knight (2008), Inception (2010) | Nolan | Wally Pfister | VERIFIED (ASC videos) |
| Interstellar, Dunkirk, Tenet, Oppenheimer, The Odyssey (2026) | Nolan | Hoyte van Hoytema | VERIFIED/REPORTED |
| Avatar (2009) | Cameron | Mauro Fiore (Oscar) | REPORTED |
| Titanic, Avatar: The Way of Water, Avatar: Fire and Ash | Cameron | Russell Carpenter | VERIFIED/REPORTED |
| Aliens (1986) | Cameron | Adrian Biddle | REPORTED (standard credit) |
| The Abyss (1989) | Cameron | Mikael Salomon | REPORTED (standard credit) |
| Terminator 2 (1991) | Cameron | Adam Greenberg | REPORTED (standard credit) |
| Ex Machina (2014) | Garland | Rob Hardy | VERIFIED (AC May 2015) |
| The Zone of Interest (2023) | Glazer | Łukasz Żal | VERIFIED (Leitz) |
| Blade Runner (1982) | Ridley Scott | Jordan Cronenweth | VERIFIED (ASC) |

---

## 1. A grammar for turning a style into a prompt

Every style below breaks down into the same eight slots. The skill should fill them in this order. This order is INFERRED from common practice in video-model prompt guides, which put the shot and camera first and the style last.

| Slot | What to state | Positive example phrasing |
|---|---|---|
| 1. Shot and lens | Shot size, focal-length feel, height | "wide establishing shot on a 24mm lens at eye level, 1.6 m" |
| 2. Camera move | One move, its speed, its end state | "a slow, steady dolly forward of about two metres, settling to a locked frame" |
| 3. Subject and architecture | Form, scale cue, geometry | "a monolithic board-formed concrete hall, a single figure for scale" |
| 4. Materiality | Surfaces, joints, weathering | "visible tie-holes, timber grain printed in the concrete, wet sheen at the base" |
| 5. Light | Source, direction, hardness, time | "one hard shaft of low sun raking across the wall from frame left" |
| 6. Atmosphere | Haze, rain, dust, depth | "fine haze that turns the beam into a visible column" |
| 7. Palette and grade | 2–3 colours, contrast, film feel | "restrained monochrome of warm grey and ochre, deep soft blacks" |
| 8. Pacing and sound | Tempo, duration, audio bed | "contemplative pace; low wind tone and distant footsteps echoing" |

**Stability vocabulary for architecture.** This is always worth including, phrased positively: "rigid, perfectly stable architecture", "straight, true verticals", "crisp, consistent edges and mullions", "geometry holds exactly as the camera moves", "one continuous unbroken shot", "fixed scale and proportion throughout".

**Converting large-format lens numbers (INFERRED arithmetic).** IMAX 15/70 has a frame diagonal of about 88 mm, against about 43 mm for full frame. Nolan's IMAX 50 mm therefore looks like a ~25 mm full-frame lens, the 80 mm like ~40 mm, and the custom 40 mm like ~20 mm. To get the Nolan/Hoytema look of "wide lens close to the subject", prompt a 20–28 mm feel at close distance, not a long lens.

---

## 2. Denis Villeneuve (with Roger Deakins, Greig Fraser, Bradford Young)

### 2.1 Observable signature

**Working method**
- Heavy storyboarding with Deakins from day one. Shooting is mostly single-camera. Deakins refused the nine camera units a line producer expected on BR2049 (REPORTED). On Arrival, Young describes the approach as "get one frame right before deciding where to move the camera next" (VERIFIED, ASC).
- *Prompt meaning:* each generated clip is one deliberate composition, not a montage of coverage.

**Lenses**
- *Arrival:* a 28 mm lens covered up to 90% of the work. A 40 mm was used for detail. A 20 mm was tested and judged "too aggressive". The glass was Camtec Vintage Ultra Primes, softer and lower in contrast, shot near wide open at T1.9 (VERIFIED, ASC).
- *Dune: Part Two:* spherical only. Villeneuve: "the more I use anamorphic, the more I'm convinced I'm a spherical guy." The main camera was the ALEXA 65, framed for IMAX 1.43:1 and protected for 2.39:1. Fairly shallow depth of field, with ND to stay near wide open. Portraits went to 58/85/135 mm, tighter than the 55/75 mm of Part One. Two lens families: Moviecam (rehoused Olympus, sharp) and IronGlass Soviet Helios 44-2, Jupiter-9 and Mir-1V (soft, characterful) (VERIFIED, ASC).
- *BR2049:* ARRI ALEXA with Arri/Zeiss Master Primes, crisp (REPORTED).

**Movement**
- Mostly static, carefully composed frames, with track and dolly only when needed (REPORTED, BR2049 analysis).
- On Arrival, small or no dolly moves, plus cranes and remote heads (VERIFIED).
- Movement is slow, procedural and motivated.

**Framing (OBSERVED)**
- Tiny human figures against monumental planes.
- Centred or heavily weighted negative space.
- Horizon placed very low or very high.
- Silhouettes against luminous backgrounds.
- Doorways and apertures used as frames.

**Light**
- *Single source, letting the rest fall off.* In BR2049, K's first scene is one window side-light bounced off a cabinet, with the rest of the frame black. Moving sources continually re-model faces. The light is "soft, insidious" rather than hard noir (REPORTED).
- *Arrival:* "less is more". If a lamp is in frame it is the only source. The ship interior is lit entirely by one 72×40 ft bleached-muslin screen backed by 32 LED fixtures, shadowless even with a hand close to it. Light is hard and sharp in the entry tunnel and softens into the chamber, with dimmers running from 100% down to 20% along the tunnel (VERIFIED, ASC).
- *Dune 2:* hard sun and open shade. The sietch is lit as if through slits in the rock, using beadboard shafts. Unreal Engine sun-tracking timed shots to exact windows (e.g. 9:03–9:43 a.m.) for chosen shadow positions. A pixel-mapped muslin backing simulated sunrise (VERIFIED, ASC).
- *Wallace HQ (BR2049):* gold-toned brutalist interiors with rippling water reflections moving across the walls, motivated by pools in the architecture (REPORTED).

**Palette and grade**
- *BR2049:* each location has its own monochrome palette.
  - LA: fluorescent blue-greens, with dim, smog-laden daylight.
  - LAPD: neutral white.
  - Las Vegas: soft orange-red, "almost Martian", based on photos of the 2009 Australian dust storm, made with in-camera Tiffen filter packs plus Lee gels (REPORTED).
  - Deakins on Vegas: "Denis thought it would contrast the cold look of LA" (REPORTED, Deakins forum).
- *Arrival:* a cool, muted LUT, "aggressively dark", with "everything exists in the toe", referencing *Army of Shadows* (VERIFIED).
- *Dune 2:* Giedi Prime was shot in true infrared. The IR-cut filter was removed and an 87C filter fitted, producing a colourless, near-monochrome world under a "black sun". Arrakis has a deep red eclipse look made in camera with a variable IR filter (VERIFIED, ASC).
- *Enemy:* pervasive yellow-sepia haze over Toronto's concrete towers (OBSERVED).

**Atmosphere**
- Smog, mist, rain, snow and dust render figures as silhouettes (REPORTED).
- Haze keeps the depth readable inside monochrome frames (REPORTED analysis).
- Arrival: "dirty sci-fi", for example a ship glimpsed behind trees on a humid, cloudy day (VERIFIED).

**Pacing and sound**
- Long holds, few cuts, and a slow build of scale.
- Dune blurs sound design and score (REPORTED, TheWrap). The sound world is wind, sand, deep sub-bass drones and resonant silences (OBSERVED).

### 2.2 Translate into prompt (positive phrases)
- "a single tiny figure at the base of a vast monolithic concrete wall, the figure occupying a sliver of the frame"
- "one deliberate locked-off composition held for the full shot"
- "a slow, almost imperceptible push-in, steady and weighted"
- "spherical 28mm lens feel, clean natural perspective, gentle softness at the frame edges"
- "single motivated light source; the rest of the space falls into deep, soft black"
- "a hard shaft of sunlight through a narrow slot, a crisp-edged bar of light travelling across raw concrete"
- "dense atmospheric haze, each plane of depth a paler tone than the one before"
- "monochromatic palette of burnt orange dust" / "cold blue-green fluorescent wash" / "colourless infrared-white stone under a dark sky"
- "silhouetted figure against a luminous wall of diffused white light"
- "moving water caustics rippling slowly across gold-toned brutalist walls"
- "brutalist scale: massive cantilevered slabs, deep shadow gaps, repetitive coffered ceilings"
- "low, resonant sub-bass drone, wind across stone, long reverberant silence"

### 2.3 Example architectural prompts

**V1: Monumental concrete hall, text-to-video**
> Wide establishing shot on a clean spherical 28mm lens at low eye level. A vast brutalist hall of board-formed concrete: timber-grain imprint, regular tie-holes, a forty-metre ceiling of deep coffers. A single small figure in a dark coat stands at the far end for scale. The camera performs a very slow, steady dolly forward of about two metres and settles into a locked frame. One narrow skylight slot sends a hard, crisp-edged shaft of pale morning sun diagonally across the floor. Fine haze makes the beam a visible column and lifts the far wall to a soft grey. Restrained palette of warm grey stone and cool shadow, with deep soft blacks. Rigid, perfectly stable architecture with straight vertical edges throughout. Contemplative pace. Sound: low wind tone, a distant echoing footstep, long reverberant stillness.

**V2: Desert museum in dust light, first-frame workflow**
> Animate the provided first frame. The building stays exactly as shown: identical massing, openings and proportions. A low rammed-earth museum on a desert plateau, its layered strata of ochre and rust earth clearly visible, under a dense orange dust haze that turns the sun into a soft disc. Locked camera on a 35mm lens with a slight upward tilt. The only motion is drifting dust crossing the façade in slow veils and the light breathing from amber to deeper red as the haze thickens. A lone figure walks slowly across the forecourt in silhouette. Monochrome burnt-orange palette with soft, low contrast and creamy highlights. Crisp, true horizontals along the parapet line. Sound: steady low wind, fine grit hissing against stone, a deep distant drone.

---

## 3. Christopher Nolan (with Hoyte van Hoytema, Wally Pfister)

### 3.1 Observable signature

**Format**
- Large-format film. *Dunkirk:* about 70% shot on 15-perf 65mm IMAX, with 5-perf 65mm mainly for dialogue because IMAX cameras were too noisy (VERIFIED, ASC).
- *Oppenheimer:* IMAX MKIV, MSM 9802 and Panaflex System 65. Kodak engineered a new 65mm black-and-white stock, a large-format Double-X 5222 (VERIFIED, Kodak). The B&W stock was thinner, so camera pressure plates and magazines had to be re-engineered (REPORTED).
- *The Odyssey* (released 17 July 2026) is the first feature shot entirely on IMAX film cameras. It used the MSM 9802 with a newly developed blimp that Hoytema called "the most essential piece of equipment on this production" (REPORTED: IMAX, Kodak, Variety).

**Lenses**
- Hoytema's habitual IMAX lenses are the 50 mm and 80 mm. For Oppenheimer close-ups he used a custom Sasaki 40 mm (REPORTED, Filmmaker / British Cinematographer).
- On the IMAX frame these behave like ~20–40 mm full-frame lenses (INFERRED), giving the signature wide lens close to faces and objects with an immersive, slightly expansive perspective.

**Movement**
- IMAX rigs were re-engineered for handheld use on Interstellar, and Dunkirk was the first feature with handheld IMAX (REPORTED).
- Aerial work on Dunkirk: an IMAX camera on the wing of a Yak dressed as a Spitfire, and a Piper Aerostar with IMAX cameras in nose and tail (REPORTED).
- Nolan's films also use stately helicopter aerials, for example over Gotham/Chicago in The Dark Knight and the glaciers of Interstellar (OBSERVED).
- Inception's aerials used VistaVision (REPORTED).

**Practical and in-camera work**
- Interstellar's spacecraft were large physical miniatures ("maxatures"). The production aimed to do as much as possible in camera (REPORTED).

**Light**
- Natural and weather-true. Hoytema on Dunkirk: "We wanted to capture the weather as truthfully as we could" (REPORTED).
- Overcast seas, hard noon desert (Oppenheimer's Los Alamos), practical firelight and window light (OBSERVED).

**Palette and grade**
- A photochemical, Kodak-negative character: neutral to slightly warm skin, dense rich blacks, gentle highlight roll-off, fine organic grain, true colour rather than stylised LUTs (OBSERVED/INFERRED).
- Oppenheimer alternates colour with high-contrast silver B&W (VERIFIED).

**Scale and time**
- Monumental real locations: Icelandic glaciers, Dunkirk mole, New Mexico mesas.
- Time manipulation: Tenet's reversed motion, Inception's slow-motion dream levels, Dunkirk's cross-cut timescales (OBSERVED).

**Sound (OBSERVED)**
- Ticking-clock pulses, Shepard-tone rising tension, organ (Interstellar).
- Very loud practical effects against sudden silence.

### 3.2 Translate into prompt (positive phrases)
- "shot on large-format 65mm film: extraordinary resolution, fine organic grain, deep rich blacks, smooth highlight roll-off"
- "wide lens held close to the material, the concrete texture filling the foreground while the building recedes behind"
- "tall, near-square 1.43:1 framing emphasising vertical scale"
- "stately helicopter aerial sweeping low over the landscape, then rising to reveal the full building"
- "camera rigidly mounted to a moving vehicle, horizon steady, landscape streaming past"
- "real overcast daylight, soft and directional, true natural colour"
- "high-contrast silver black-and-white with luminous whites and inky shadows"
- "monumental real location at true scale: glacier, salt flat, sea wall"
- "physical, tangible miniature-like precision of every panel and rivet"
- "time-lapse of light sweeping across the façade in one continuous shot" (time manipulation)
- "a slow, steady handheld drift with gentle organic weight"
- "a rising ticking pulse and deep organ tone"

### 3.3 Example architectural prompts

**N1: Coastal observatory aerial, text-to-video**
> Large-format 65mm film look, fine organic grain, deep rich blacks, true natural colour. A low helicopter aerial skims a grey North Atlantic coastline at dawn, then rises steadily in one continuous move to reveal a long, low observatory of weathered Corten steel and dark basalt set into the cliff edge. The steel shows a warm, velvety rust patina; the basalt is wet and glistening from sea spray. Real overcast daylight, soft and directional from the sea. Low cloud moves fast overhead and fine rain mist drifts through frame. Tall framing with a steady horizon. The architecture stays rigid and perfectly stable, its long horizontal lines crisp and true. Majestic, unhurried pace. Sound: rotor thrum fading into heavy surf, wind, and a rising low organ note.

**N2: Wide lens close to material, first+last frame workflow**
> First frame: a close, wide-angle view of a raw concrete column base, every aggregate stone and formwork seam sharp. Last frame: the full colonnade of a civic building at midday. Interpolate as one continuous, smooth backward-and-upward crane move. The camera starts a hand's width from the column on a wide 21mm lens, pulls back and rises steadily to reveal forty identical columns marching into the distance across a sunlit plaza. Hard high sun casts short, crisp shadows. Shot on large-format black-and-white film: silver-bright highlights, inky shadows, fine grain. The geometry stays exact and consistent, every column perfectly vertical and identically spaced. Sound: a single deep ticking pulse that slowly accelerates.

---

## 4. James Cameron (with Russell Carpenter, Mauro Fiore)

### 4.1 Observable signature

**Technical precision and virtual production**
- *Avatar* (2009): the Cameron-Pace Fusion 3D rig, built from two Sony F950s with micro-motor interocular/convergence and a beam splitter allowing a half-inch interaxial. Simulcam composited CG into the operator's eyepiece in real time, letting Cameron operate "within" Pandora (REPORTED: Definition, Slashfilm).
- *The Way of Water:* native 3D on Sony VENICE rigs. Every morning the live-action 3D camera was aligned to the virtual camera, which Carpenter called "a painstaking process" (REPORTED).

**High frame rate**
- The Way of Water switches between 24 and 48 fps scene by scene (REPORTED).
- For prompts this becomes "ultra-smooth, crystal-clear motion" in underwater or action passages (INFERRED).

**Underwater**
- Sixty ARRI SkyPanel S60-Cs were rigged over the tank for a high, even ambient level. Surface reflections had to be controlled because they corrupted the mocap (REPORTED).
- The Abyss and Titanic set the precedent of real tanks and real water (OBSERVED).

**Fire and Ash (Dec 2025)**
- Overhead LED grids were programmed to "zip" past actors to simulate flaming arrows (REPORTED, Cinematography Podcast ep. 344).
- Cameron asked that the digital world mimic the flaws of physical cameras (REPORTED).

**Palette (OBSERVED)**
- *Aliens / T2:* steel-blue industrial frames with hard backlight through smoke, strobing practicals, wet metal.
- *Avatar:* deep cyan-teal night punctuated by saturated bioluminescent cyan, magenta and green. Daylight is lush and humid, with volumetric shafts through canopy.
- *Titanic:* warm golden hour against cold blue night water.

**3D depth staging (OBSERVED)**
- Layered foreground, midground and background.
- Floating particulate (spores, plankton, embers) placed in the near foreground for parallax.
- Long, smooth tracking moves that reveal depth.

**Worldbuilding detail (OBSERVED)**
- Dense, functional detail: bolts, cable runs, signage, organic textures. Everything "looks like it works".

### 4.2 Translate into prompt (positive phrases)
- "layered depth staging: drifting particles in the near foreground, the building in the midground, distant mist-softened landscape behind"
- "ultra-smooth high-frame-rate motion, crystal-clear and fluid"
- "precise, engineered detail on every surface: bolts, seams, cable trays, gaskets"
- "steel-blue palette, wet brushed metal, hard white backlight through drifting smoke"
- "bioluminescent accents: soft cyan and violet glow tracing the edges of plants and paving at night"
- "underwater-clear light: rippling caustic patterns dancing across pale stone"
- "smooth floating tracking shot gliding through the space at a steady, buoyant speed"
- "photoreal natural imperfections: subtle lens breathing, gentle highlight bloom"
- "glowing interactive light sweeping across faces and façades"

### 4.3 Example architectural prompts

**C1: Bioluminescent landscape pavilion at night, text-to-video**
> A smooth, buoyant tracking shot glides at knee height along a timber boardwalk through a rainforest garden at night toward a lightweight pavilion of curved glulam ribs and translucent ETFE cushions. Layered depth: glowing spores drift slowly in the near foreground, the pavilion sits in the midground, and mist-softened tree silhouettes stand behind. Bioluminescent accents of soft cyan and violet trace the edges of ferns and the pavilion's ribs. A warm amber glow from inside the pavilion contrasts with the deep teal night. Every joint is precise and engineered, with stainless pin connections and crisp timber grain. Ultra-smooth, crystal-clear motion. The structure stays perfectly rigid and true. Sound: dense nocturnal insects, dripping water, soft resonant chimes.

**C2: Underwater-lit aquatic centre, reference-image workflow**
> Use the reference images for the building's exact geometry and materials. The interior of an aquatic centre: a long pool lined in pale limestone tiles beneath a ribbed concrete roof. The camera begins just below the water surface, rises smoothly through it in one continuous move, and travels forward across the pool at a steady, gliding pace. Sunlight from a long clerestory refracts through the water and throws rippling caustic patterns across the tiles and up the concrete soffit. Clear turquoise water against warm stone, with cool steel-blue shadows. High-frame-rate clarity, fine detail on grout lines and stainless handrails. Straight, true roof ribs and stable proportions throughout. Sound: muffled underwater hush breaking into bright echoing splashes and the hum of a large space.

---

## 5. Shorter studies: directors especially relevant to architecture and space

### 5.1 Stanley Kubrick: one-point symmetry, Steadicam corridors

**Evidence**
- In The Shining, Garrett Brown, the Steadicam's inventor, glided through the Overlook's corridors, including Danny's tricycle shots at child height. For those, the Steadicam was mounted on a wheelchair to keep pace (VERIFIED/REPORTED, ASC).
- Wide lenses exaggerate the space (REPORTED).
- The one-point perspective is a widely noted observation across 2001, The Shining and Barry Lyndon (OBSERVED, not confirmed by the sources reached).

**Prompt phrases**
- "perfect one-point perspective, vanishing point dead centre"
- "bilaterally symmetrical corridor"
- "smooth gliding stabilised camera at low height following the floor"
- "wide 18mm lens, walls stretching strongly toward the vanishing point"
- "evenly lit, bright, clinical light from ceiling panels"

**Example**
> Low, smooth gliding stabilised shot at 60 cm height, moving steadily forward down the exact centre of a long symmetrical gallery in a modernist museum. Perfect one-point perspective with the vanishing point dead centre. A wide 18mm lens stretches the white plaster walls and terrazzo floor toward a tall bright window at the end. A continuous ceiling of luminous panels gives even, clinical light, and the terrazzo carries soft reflections. Straight, true lines converging precisely to the centre. Steady, hypnotic pace. Sound: soft rolling footsteps on stone, a faint ventilation hum.

### 5.2 Andrei Tarkovsky: long takes, water, decay, materiality

**Evidence**
- Tarkovsky's own phrase for cinema was "sculpting in time" (REPORTED).
- Stalker: long takes, slow tripod and dolly movement, objects seen beneath water, rain and reflections. Decay is shown as beautiful: cracked surfaces, lichen, broken glass, oil stains. Sepia outside the Zone, colour within it (REPORTED, secondary).
- The reshoot was by Aleksandr Knyazhinsky (REPORTED).

**Prompt phrases**
- "one unhurried continuous take"
- "slow lateral dolly gliding over shallow still water"
- "submerged tiles, moss and rust beneath the surface"
- "rain dripping from a broken concrete roof into puddles"
- "soft overcast light, muted sepia-green palette"
- "lichen-covered weathered concrete, peeling plaster"

**Example**
> One unhurried continuous take. The camera glides slowly sideways, very close above a sheet of shallow, still water covering the floor of an abandoned concrete pump house. Beneath the surface, submerged ceramic tiles, a rusted iron grille and strands of green moss are perfectly clear. Water drips steadily from cracks in the roof, sending slow rings across the surface. Soft grey overcast light falls through a broken skylight. Muted sepia-green palette, damp and tactile, every pore of the weathered concrete legible. Meditative, very slow pace. Sound: individual water drops, distant wind, a faint train far away.

### 5.3 Michelangelo Antonioni: architecture and alienation

**Evidence**
- L'Eclisse ends with a roughly seven-minute sequence in the unfinished EUR district of Rome, without the main characters: empty streets, rationalist and fascist-era buildings, everyday objects (REPORTED: Rosenbaum, NGA notes).
- Figures are framed small within windows and doorways (REPORTED, TCM).

**Prompt phrases**
- "empty modernist street at dusk, stark rationalist façades"
- "a lone figure small within a large window frame"
- "long static hold on an architectural detail"
- "flat, cool afternoon light"
- "high-contrast black-and-white with crisp geometry"

**Example**
> Static, precisely composed wide shot of an empty rationalist plaza at late afternoon: travertine-clad colonnades, a water barrier construction fence, a single streetlamp. Shot in crisp high-contrast black-and-white on a 40mm lens at eye level. Long shadows lie in clean diagonal bands across the paving. Wind gently moves a sheet of paper across the ground, and the light slowly dims as a streetlamp flickers on. The frame holds perfectly still for the whole shot. Sound: distant traffic hum, a sprinkler ticking, quiet wind.

### 5.4 Jacques Tati: *Playtime*

**Evidence**
- "Tativille" was a purpose-built glass-and-steel city (REPORTED).
- Shot in 70mm, mainly in long shots that use the format's clarity and depth. Tati disliked close-ups. Deep staging lets gags play in the background, and plate-glass walls divide the space into frames within the frame (REPORTED: Rosenbaum via Artforum).

**Prompt phrases**
- "deep-focus wide tableau in sharp 70mm-like clarity"
- "many small figures moving through a gridded glass office"
- "reflections in plate glass layering several rooms at once"
- "cool grey-blue and steel palette with tiny accents of colour"

**Example**
> Static deep-focus wide tableau, everything sharp from foreground to far background, in a large open-plan office of floor-to-ceiling glass partitions and a ceiling grid of square light panels. Dozens of small figures in grey suits move through separate glass cubicles. Each pane reflects neighbouring rooms, so several spaces read through one another. Cool grey-blue and steel palette with tiny accents of green from plants. Even, bright fluorescent light. Crisp, perfectly orthogonal mullions throughout. Gentle, observational pace. Sound: soft ventilation hum, the squeak of chairs, distant ringing telephones.

### 5.5 Terrence Malick and Emmanuel Lubezki: natural light, wide floating camera

**Evidence**
- Natural light was used as much as possible (REPORTED). Lubezki: "We used real light, and the sun, wind and rain … became part of the story" (REPORTED).
- Wide lenses keep the environment around the subject in deep focus (REPORTED).
- A set of rules called "the dogma" exists, but no reliable full list was found.
- Spam-like sources claim "95% natural light" and "14–24 mm". Treat these as unverified.

**Prompt phrases**
- "floating stabilised camera drifting gently, close to the subject, on a wide 14mm-feel lens"
- "golden-hour backlight, low sun flaring softly through grass and glazing"
- "wind moving curtains and long grass"
- "wonder-filled upward tilt toward sky and trees"

**Example**
> A floating stabilised camera drifts gently through a timber farmhouse at golden hour on a wide lens close to the surfaces. It passes a linen curtain lifting in the breeze, moves over oiled oak floorboards, and drifts out through a wide open glass door into tall meadow grass. Low sun backlights everything, haloing dust motes and seed heads and flaring softly through the glazing. The camera tilts slowly upward toward the eaves and sky. Warm honey and green palette, natural and luminous. The timber frame stays straight and stable. Lyrical, breathing pace. Sound: wind in grass, birdsong, a faint creak of floorboards.

### 5.6 Wes Anderson: symmetry, planimetric staging

**Evidence**
- David Bordwell borrowed "planimetric" from Wölfflin for frontal staging against a background perpendicular to the lens.
- Anderson is unusual in using fairly wide lenses (often 40 mm) where most planimetric directors use long lenses. He cuts in 90° and 180° compass-point moves (VERIFIED, Bordwell).

**Prompt phrases**
- "perfectly frontal, planimetric composition, the façade parallel to the frame"
- "centred symmetrical framing"
- "lateral track sliding sideways at a constant speed"
- "pastel palette of dusty pink, mint and mustard"
- "flat, even soft light"

**Example**
> Perfectly frontal planimetric composition. The camera faces a symmetrical three-storey pastel-pink hotel façade square-on, centred, on a 40mm lens. It performs a smooth lateral track sliding right at a constant speed past identical arched windows, each revealing a tiny staged interior. Flat, even soft daylight. Dusty pink, mint and mustard palette with crisp cream mouldings and polished brass details. Every line horizontal or vertical, the geometry exact. Precise, brisk pace. Sound: light pizzicato strings, a distant tram bell.

### 5.7 Ridley Scott (with Jordan Cronenweth): *Blade Runner* atmosphere

**Evidence**
- Cronenweth: to create shafts of light "one must have some medium, which necessitated the use of smoke". He changed filters with backlight strength and smoke density. "I can never use enough backlighting." The look is warm soft foreground uplight with hard backlight and smoke behind. Scott's reference was *Citizen Kane* (VERIFIED, ASC 1999).

**Prompt phrases**
- "hard searchlight beams sweeping through dense smoke"
- "strong backlight rimming every edge"
- "warm low practical uplight in the foreground"
- "rain-slick surfaces reflecting neon"
- "venetian-blind light bars across walls"

**Example**
> Interior of a cavernous Mayan-revival concrete atrium at night, the textured block walls cast with deep relief patterns. A slow, steady push-in at eye level. Hard white searchlight beams sweep slowly through dense smoke from tall windows behind, rimming every column edge with light. Warm amber uplight from low brass lamps glows in the foreground. Rain streams down the exterior glass, its moving shadows rippling over the floor. Palette of deep shadow, amber and cold white. Rigid, stable architecture with crisp geometry. Sound: rain drumming, distant sirens, a low synthesiser pad.

### 5.8 Wong Kar-wai and Christopher Doyle: colour and texture

**Evidence**
- Colour is used as symbolism (REPORTED, No Film School).
- Step-printing and wide lenses give a dreamlike, fragmented feel. The source is secondary, so treat as REPORTED.
- In the Mood for Love's DP credit is shared with Mark Lee Ping Bin (REPORTED, IFI).

**Prompt phrases**
- "saturated deep reds and jade greens"
- "framed through doorways, bars and smeared glass"
- "slow-motion with stuttering, smeared motion trails of passing figures"
- "warm tungsten pools in narrow corridors"
- "close detail of patterned wallpaper, terrazzo, worn handrails"

**Example**
> Framed through a half-open doorway and a pane of rain-smeared glass: a narrow 1960s stairwell with patterned green terrazzo steps, a worn timber handrail and deep red wallpaper. A warm tungsten pool from a single wall lamp falls on the landing. The camera holds still while a figure passes in slow motion, leaving soft smeared motion trails. Saturated reds, jade greens and amber, rich film grain. Intimate, languid pace. Sound: rain, a distant radio playing a slow waltz, footsteps on stone.

### 5.9 Alex Garland (with Rob Hardy): *Ex Machina*, architecture as character

**Evidence**
- Exteriors and interiors were shot at the Juvet Landscape Hotel in Valldal, Norway, by Jensen & Skodvin Architects, a found location (VERIFIED, AC May 2015; MUBI/Digby).
- Sony F65/F55 cameras with Cooke Xtal Express, Kowa and Angenieux Optimo anamorphics (VERIFIED, AC).
- Hardy told the second unit to shoot the landscape "almost as if it's an alien landscape" and asked for "six amazing shots instead of 12 good ones" (VERIFIED, AC).
- Tungsten standardised across all sets. Lights were built into the set, including the ceiling, allowing 360° shooting, with dimmable sources (REPORTED).
- Red emergency lighting appears during power cuts (OBSERVED in film).

**Prompt phrases**
- "minimal timber-and-glass cabin dissolving into a mossy forest"
- "frameless glass reflecting the landscape across the interior"
- "warm tungsten glow embedded in ceiling and floor coves"
- "cool green-grey Nordic daylight outside"
- "anamorphic lens feel with gentle horizontal flare"
- "sudden shift to deep red emergency light"

**Example**
> A slow lateral dolly along a frameless glass wall inside a minimal concrete-and-oak retreat set into a Norwegian river gorge. The glass reflects mossy boulders and a waterfall so the landscape and interior overlay. Inside, warm tungsten light glows from linear coves in the ceiling and floor and grazes smooth grey concrete. Outside, cool green-grey overcast daylight. Anamorphic lens feel, gentle horizontal flare, oval highlights. Crisp, perfectly straight glazing joints, rigid stable structure. Calm, controlled pace. Sound: the waterfall muffled through the glass, a soft electrical hum.

### 5.10 Jonathan Glazer (with Łukasz Żal): *The Zone of Interest*, static architectural framing

**Evidence**
- About ten hidden, remotely monitored Sony VENICE cameras in a reconstructed house and garden. The approach was likened to reality TV, with long uninterrupted takes and "no resets" (VERIFIED/REPORTED).
- Leitz M 0.8 primes, mainly 28/24/21 mm, with the 24 mm as Żal's favourite. Frames are "very geometric", composed in the centre, and meant to be "as unaesthetic and objective as possible" (VERIFIED, Leitz).
- Daylight at midday was accepted, harsh shadows included. Nights used only practicals: "no reflectors, no flags, no fill" (VERIFIED, Leitz).

**Prompt phrases**
- "locked-off, objective, surveillance-like wide on a 24mm lens"
- "centred, geometric frontal composition"
- "flat midday sun with hard short shadows"
- "domestic interior lit only by its own practical lamps"
- "long uninterrupted hold"

**Example**
> Locked-off wide shot on a 24mm lens at chest height, centred and geometric, looking straight down a domestic garden toward the rear façade of a 1930s stucco house with green shutters. Flat, hard midday sun throws short black shadows beneath shrubs. A tall, plain boundary wall stands behind. Neat flower beds of red salvia, a greenhouse with reflective glass, a gravel path. A figure tends plants calmly in the midground. Neutral, period-true colour close to skin tones. The frame holds perfectly still, objective and observational. Sound: birdsong, a distant low industrial rumble, the scrape of a garden tool.

---

## 6. Architectural filmmakers and visualisation studios

| Maker | What they do (evidence) | Promptable takeaway |
|---|---|---|
| **Ila Bêka & Louise Lemoine** | *Living Architectures* series (from 2008). *Koolhaas Houselife* shows Maison Bordeaux through its housekeeper. They observe how people relate to space rather than explaining structure (REPORTED) | Inhabited, handheld, everyday: "a cleaner polishing the stair, the building seen through daily use, natural available light, documentary intimacy" |
| **Alex Roman (Jorge Seva), *The Third & The Seventh* (2009)** | Made in 3ds Max, V-Ray, After Effects and Premiere, to push V-Ray "combining camera movements, objects' movements and … lights' movements". Uses silhouettes, shadows and reflections, with the photographer as a "ghost". Surrealism balances architectural rationality (VERIFIED: Filmnosis, CGPress) | Photographic camera emulation: "tight macro rack-focus across a concrete edge", "time-lapse of sun sweeping a façade", "the photographer's silhouette reflected in glass", "shallow depth of field, real lens flare". He used Kahn-like monumental concrete subjects (OBSERVED) |
| **Factory Fifteen (London)** | Grew out of the Bartlett's Unit 15. Speculative, dystopian design-fiction films (*Megalomania*, *Robots of Brixton*) (REPORTED) | Narrative urbanism: "an endless city under construction, cranes and scaffolds layered to the horizon, grey dawn" |
| **MIR (Bergen)** | Founded 2000 by Trond Greve Andersen and Mats Andersen. Images as "emotions more than stories". Weather, colour and light from western Norway. The "MIR style" means rich atmosphere and natural settings (REPORTED: Designboom, Architizer) | "Low cloud resting on the fjord, soft diffuse Nordic light, the building small within the landscape, muted moss and slate palette, painterly atmosphere" |
| **Squint/Opera (London/NY)** | Films and immersive content for the built environment. Clients include BIG, UNStudio and Heatherwick. Merged with Journey in 2022 (REPORTED) | Client-ready narrative films mixing people, life and architecture |
| **Beauty and the Bit (Madrid, Victor Bonafonte)** | *Landmark* (2018), a non-commissioned short that won a CGArchitect award. Noted as homage to Scott, Kubrick and Villeneuve. Bonafonte talks about "a cinematographic language for archviz" (REPORTED) | Cinematic grammar applied to arch-viz: motivated moves, story beats, film-like light |
| **"Plomp"** | **Not verified.** No studio by this name was found. The closest match is Plotvis (Rotterdam: painterly renders, cinematic animation, VR) | Confirm the name with the user before citing it |

**Takeaway for the skill (INFERRED).** The best arch-viz films borrow three things from cinema: one motivated move per shot; light that changes over the shot (sun travel, clouds, lamps switching on); and inhabitation at small scale to give a sense of size.

---

## 7. Cross-director lookup tables

### 7.1 Camera and lens vocabulary by style

| Style target | Lens feel | Height | Move | Hold |
|---|---|---|---|---|
| Monumental minimalism (Villeneuve) | 28–35mm spherical | low eye level | very slow push or locked | long |
| Immersive large format (Nolan) | 20–28mm close to subject; tall 1.43:1 | varied; aerial | helicopter rise, vehicle mount, steady handheld drift | medium |
| Engineered worldbuilding (Cameron) | 24–35mm, deep layering | knee to eye | buoyant glide, through-water transition | medium |
| One-point symmetry (Kubrick) | 18mm wide | low (child height) | stabilised forward glide | long |
| Material duration (Tarkovsky) | 35–50mm | close above surfaces | slow lateral dolly | very long |
| Alienated modernism (Antonioni) | 40mm | eye | locked | long |
| Deep tableau (Tati) | wide, deep focus | eye | locked | long |
| Floating lyricism (Lubezki) | 12–18mm close | variable | floating stabilised drift, upward tilts | medium |
| Planimetric (Anderson) | 40mm frontal | centred | lateral track, whip pan | short |
| Objective surveillance (Żal) | 21–28mm | chest | locked | very long |

### 7.2 Light and atmosphere vocabulary

| Effect | Positive phrase |
|---|---|
| Single source | "one motivated window as the only light; the room falls into soft deep shadow" |
| Shaft through haze | "a hard, crisp-edged shaft of sun through a narrow slot, made visible by fine haze" |
| Moving reflections | "slow rippling water caustics travelling across the walls and soffit" |
| Dust storm | "dense orange dust haze, sun a soft amber disc, low contrast" |
| Infrared world | "colourless infrared look: foliage and skin glowing white, sky near black" |
| Overcast truth | "even, soft overcast daylight with gentle direction from the sea" |
| Embedded practicals | "warm tungsten glow from linear coves built into ceiling and floor" |
| Smoke and backlight | "strong backlight rimming every edge, beams sweeping through drifting smoke" |
| Midday objectivity | "flat high midday sun with short, hard shadows" |
| Golden backlight | "low golden sun behind the subject, soft flare, glowing dust motes" |
| Bioluminescence | "soft cyan and violet glow tracing edges against a deep teal night" |

### 7.3 Palette and grade vocabulary

| Look | Phrase |
|---|---|
| Kodak large-format film | "large-format film look: fine organic grain, rich dense blacks, smooth highlight roll-off, true natural colour" |
| Silver B&W | "high-contrast silver black-and-white, luminous whites, inky shadows" |
| Villeneuve-like monochrome | "restrained single-hue palette of [ochre / blue-green / ash grey], deep soft blacks" |
| Dark "toe" look | "low-key, shadow-rich image with highlights kept gentle and contained" |
| Cameron steel | "cool steel-blue palette, wet brushed metal, white hard backlight" |
| Wong Kar-wai saturation | "saturated deep reds, jade greens and amber, rich grain" |
| Anderson pastel | "pastel pink, mint and mustard, crisp cream trim" |
| MIR Nordic | "muted moss, slate and pale birch palette, soft diffuse northern light" |

### 7.4 Rewriting failure modes as positive phrases

| Unwanted outcome | Positive phrasing to use instead |
|---|---|
| Warping or melting geometry | "rigid, perfectly stable architecture; geometry holds exactly as the camera moves" |
| Bending verticals | "straight, true verticals; two-point perspective corrected like a shift lens" |
| Flickering texture | "consistent, steady surface texture and material detail across every frame" |
| Extra cuts or scene changes | "one continuous unbroken shot from start to finish" |
| Camera shake | "smooth, steady, stabilised movement at a constant speed" |
| Over-busy motion | "the architecture stays still; motion limited to drifting haze and moving light" |
| Plastic CG look | "photographic realism, physically accurate light, natural material imperfections and weathering" |
| Crowds stealing focus | "a single small figure for scale, walking calmly" |
| Oversaturation | "restrained, natural colour with gentle contrast" |
| Scale confusion | "true human scale: a 1.8 m figure beside a 3 m door" |

---

## 8. Workflow notes linking styles to conditioning modes (INFERRED)

These are recommendations synthesised from the style studies above. Verify model-specific limits in the model brief.

- **Text-to-video** suits atmosphere-led looks where the exact design matters less: Villeneuve haze, MIR weather, Tarkovsky water.
- **First frame (image-to-video)** suits arch-viz with an approved render. Start with a preservation line such as "The building remains exactly as shown in the first frame." Then animate only light, atmosphere, people and one camera move. This matches Villeneuve's and Żal's single deliberate move, and Alex Roman's moving lights.
- **First and last frame** suits Nolan-style reveals (close material to full building) and time-lapse light sweeps, where both ends are approved compositions. Describe the path between them as "one continuous smooth [crane/dolly] move".
- **Multi-reference** sets the design references (façade, material sample, interior), with style taken from a mood frame. State the role of each reference in words, for example "reference 1 for geometry, reference 2 for the concrete texture, reference 3 for the light and palette".
- **Audio-capable models:** end each prompt with a short "Sound:" line. Every director above treats sound as structure: Villeneuve's drones, Nolan's ticking, Glazer's off-screen rumble.

---

## 9. Sources

**Villeneuve / Deakins / Fraser / Young**
- ASC, "Expanding the View for Dune: Part Two": https://theasc.com/articles/expanding-view-dune-part-two
- ASC, Arrival – Bradford Young: https://theasc.com/articles/arrival-cinematography-bradford-young
- ASC, Blade Runner 2049 ("Uncanny Valley"): https://theasc.com/articles/uncanny-valley-blade-runner-2049
- ASC, Sicario interview with Roger Deakins: https://theasc.com/blog/the-film-book/sicario-interview-with-roger-deakins-asc-bsc
- ASC, Prisoners ("Beyond the Law"): https://theasc.com/articles/beyond-the-law-prisoners
- Neil Oseman, Deakins' BR2049: https://neiloseman.com/?p=10056
- Roger Deakins forum, warm orange lighting: https://www.rogerdeakins.com/?p=215425
- ECG, BR2049 lighting design: https://www.ecgprod.com/lighting-design-blade-runner-2049/
- British Cinematographer, Deakins BR2049: https://britishcinematographer.co.uk/roger-deakins-cbe-bsc-asc-blade-runner-2049/
- No Film School, Dune 2 infrared: https://nofilmschool.com/dune-part-2-infrared
- British Cinematographer, Fraser Dune Part Two: https://britishcinematographer.co.uk/greig-fraser-asc-acs-dune-part-two/
- TheWrap, Dune craft (sound): https://thewrap.com/dune-movie-making-denis-villeneuve-craft
- Slashfilm, Patrice Vermette interview: https://www.slashfilm.com/660574/dune-production-designer-patrice-vermette-dreams-without-limitations-interview

**Nolan / van Hoytema / Pfister**
- Kodak, Oppenheimer: https://kodak.com/en/motion/blog-post/oppenheimer
- Kodak, The Odyssey: https://www.kodak.com/en/motion/blog-post/the-odyssey/
- IMAX, The Odyssey: https://www.imax.com/md/movie/the-odyssey
- Variety, The Odyssey shot entirely with IMAX cameras: https://au.variety.com/2025/film/news/christopher-nolan-the-odyssey-imax-cameras-2-22695/
- British Cinematographer, Hoytema Oppenheimer: https://britishcinematographer.co.uk/hoyte-van-hoytema-asc-nsc-fsf-oppenheimer/
- Filmmaker Magazine, Hoytema on Oppenheimer: https://filmmakermagazine.com/?p=123961
- ASC, Dunkirk discussion: https://theasc.com/articles/dunkirk-discussion-with-hoyte-van-hoytema-asc-fsf-nsc
- Hollywood Reporter, Interstellar IMAX handheld: https://www.hollywoodreporter.com/movies/movie-news/interstellar-cinematographer-dishes-joining-christopher-751398/
- Wolfcrow, Interstellar: https://wolfcrow.com/why-interstellar-still-looks-like-a-billion-bucks/
- ASC video, Pfister on The Dark Knight and IMAX: https://theasc.com/video/wally-pfister-asc-the-dark-knight-and-imax/

**Cameron / Carpenter / Fiore**
- ASC, Avatar: The Way of Water: https://theasc.com/articles/avatar-the-way-of-water
- Newsshooter, Carpenter interview: https://www.newsshooter.com/2022/12/21/avatar-the-way-of-water-cinematography-with-russell-carpenter-asc/
- British Cinematographer, Carpenter Fire and Ash: https://britishcinematographer.co.uk/russell-carpenter-asc-avatar-fire-and-ash/
- The Cinematography Podcast ep. 344: https://www.camnoir.com/ep344/
- Definition, Production: Avatar Fire and Ash: https://definitionmagazine.com/features/production-avatar-fire-and-ash/
- ASC, Avatar (2009): https://theasc.com/articles/avatar
- Definition, The Cameras of Avatar: https://definitionmagazine.com/features/the-cameras-of-avatar/

**Other directors**
- ASC, Cronenweth Blade Runner (1999): https://theasc.com/magazine/mar99/blade/pg1.htm
- ASC, Steadicam / The Shining revisited: https://theasc.com/articles/steadicam-shining-revisited
- Leitz, Łukasz Żal / Zone of Interest: https://www.leitz-cine.com/interview/lukasz-zal-psc
- PetaPixel, Zone of Interest: https://petapixel.com/2024/04/15/how-this-oscar-winning-film-was-shot-with-no-cameramen-crew-or-lighting
- American Cinematographer May 2015, Ex Machina: https://www.nxtbook.com/nxtbooks/ac/ac0515/index.php?startid=32
- No Film School, Hardy on Ex Machina: https://nofilmschool.com/2015/06/ex-machina-cinematographer-rob-hardy-anamorphic-sony-f65
- MUBI Notebook, Mark Digby: https://mubi.com/notebook/posts/sketch-to-screen-production-designer-mark-digby-discusses-ex-machina
- David Bordwell, Grand Budapest Hotel / planimetric: https://www.davidbordwell.net/blog/2014/03/26/the-grand-budapest-hotel-wes-anderson-takes-the-43-challenge/
- Artforum (Playtime): https://www.artforum.com/columns/doug-aitken-2-174718/
- Senses of Cinema, L'Eclisse: https://www.sensesofcinema.com/2022/cteq/a-geography-of-fractured-desire-michelangelo-antonionis-leclisse-1962/
- NGA Antonioni notes: https://webarchive.library.unt.edu/web/20121009225115/http://www.nga.gov/pdf/film_archive/antonioni_notes.pdf
- British Cinematographer, Lubezki Tree of Life: https://britishcinematographer.co.uk/?p=645
- No Film School, Wong Kar-wai colour: https://nofilmschool.com/2017/01/watch-how-wong-kar-wai-masters-color
- Stalker (secondary): https://colorculture.org/stalker-cinematography-analysis/

**Architectural filmmakers**
- Domus, Bêka & Lemoine: https://domusweb.it/en/interviews/2016/04/16/ila_beka_and_louise_lemoine.html
- Filmnosis, Alex Roman interview: https://filmnosis.com/interviews/alex-roman-on-the-making-of-the-third-the-seventh/2
- CGPress, Alex Roman: https://cgpress.org/archives/alex_roman_on_the_third_the_seventh.html
- Factory Fifteen, 15 years of films: https://factoryfifteen.com/article/15-years-of-films/
- Designboom, MIR interview: https://www.designboom.com/architecture/visualization-studio-mir-interview-trond-greve-andersen-mats-andersen-06-02-2021/
- Architizer, MIR: https://architizer.com/blog/practice/materials/the-art-of-rendering-mir/
- NLA, Squint/Opera: https://nla.london/members/squint-opera
- Chaos, Beauty and the Bit *Landmark*: https://www.chaos.com/blog/you-wont-see-another-arch-viz-movie-like-landmark-anytime-soon