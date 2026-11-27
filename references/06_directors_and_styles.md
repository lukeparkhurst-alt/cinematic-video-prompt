# Directors, Cinematographers and Architectural Film Styles

Use this file when the user names a director, cinematographer, film or arch-viz studio as a style target, or asks for a look ("make it feel like Dune", "Kubrick corridor", "MIR weather").
It turns each style into observable choices (lens, height, move, light, atmosphere, palette, pacing, sound) for architectural video prompts.
Model limits, parameters and syntax live in 01_seedance.md, 02_kling.md and 03_flux_video.md; reference-role wording lives in 08_workflows_and_positive_prompting.md. This file only points to them.

**Evidence labels:** [V] verified from a primary source (ASC / American Cinematographer, manufacturer or studio page, filmmaker's own words in a reputable outlet). [R] reported (trade press, secondary interview summaries, standard credits). [O] observed on screen. [I] inferred synthesis, useful for prompting but unconfirmed. [unverified] could not be confirmed.

---

## 1. The governing rule: describe the look, never the name

1. **Never put a director's, cinematographer's or studio's name in the prompt text.** A name is a label for a set of choices; video models treat names unevenly, and a description of visible choices can be checked and repeated. Write the choices out.
2. When the user names a style, silently map it through Section 2 (eight slots) using the director section below, then write those slots as plain visual language.
3. Film titles are also names: "Dune look" becomes "monochrome burnt-orange dust haze, tiny figure against a monumental plane, slow weighted push-in".
4. Architecture stays the subject. A style changes lens, light, atmosphere, palette and pacing; it never changes the building's massing, openings, proportions or materials. Always include the stability vocabulary (Section 2.2).
5. One style per shot. Blending is allowed only slot by slot (e.g. one director's light with another's framing), and every blended slot must still be one coherent instruction.
6. Every sentence in a prompt must change visible pixels or audible sound. Drop "iconic", "masterpiece", "in the style of", "cinematic" as standalone words.
7. Prompts are positive only (see Section 10 for converting failure modes into target states). Quotes in this file that contain negations ("no reflectors, no flags, no fill") are evidence, not prompt text.
8. You may mention the reference director in your explanation to the user (e.g. "this borrows Deakins-style single-source light"), but not inside the paste-ready prompt.

---

## 2. Style grammar

### 2.1 The eight slots (fill in this order) [I]

Order follows common video-model guides: shot and camera first, style last.

| Slot | What to state | Positive example phrasing |
|---|---|---|
| 1. Shot and lens | Shot size, focal-length feel, camera height | "wide establishing shot on a 24mm lens at eye level, 1.6 m" |
| 2. Camera move | One move, its speed, its end state | "a slow, steady dolly forward of about two metres, settling to a locked frame" |
| 3. Subject and architecture | Form, scale cue, geometry | "a monolithic board-formed concrete hall, a single figure for scale" |
| 4. Materiality | Material, finish, joints, module, weathering, light response | "visible tie-holes, timber grain printed in the concrete, wet sheen at the base" |
| 5. Light | Source, direction, hardness, time | "one hard shaft of low sun raking across the wall from frame left" |
| 6. Atmosphere | Haze, rain, dust, depth | "fine haze that turns the beam into a visible column" |
| 7. Palette and grade | 2-3 colours, contrast, film feel | "restrained monochrome of warm grey and ochre, deep soft blacks" |
| 8. Pacing and sound | Tempo, duration, audio bed | "contemplative pace; low wind tone and distant footsteps echoing" |

### 2.2 Stability vocabulary (always include one or two)

"rigid, perfectly stable architecture" / "straight, true verticals" / "crisp, consistent edges and mullions" / "geometry holds exactly as the camera moves" / "one continuous shot from first frame to last" / "fixed scale and proportion throughout" / "mullion spacing constant through the whole shot".

### 2.3 Large-format lens conversion [I, arithmetic]

IMAX 15/70 frame diagonal is about 88 mm against about 43 mm for full frame (factor ~0.5).

| IMAX lens | Full-frame feel to prompt |
|---|---|
| 40 mm (custom Sasaki) | ~20 mm |
| 50 mm | ~25 mm |
| 80 mm | ~40 mm |

So the large-format "wide lens close to the subject" look is prompted as a 20-28 mm feel at close distance, never as a long lens.

### 2.4 Cinema habits worth borrowing in every arch-viz shot [I]

From the best architectural films (Section 8): one motivated move per shot; light that changes during the shot (sun travel, cloud shadow, lamps switching on); inhabitation at small scale to fix the sense of size.

---

## 3. Credit corrections (encode these; briefs often get them wrong)

| Film | Director | Director of photography | Label |
|---|---|---|---|
| Prisoners (2013), Sicario (2015), Blade Runner 2049 (2017) | Villeneuve | Roger Deakins | [V] ASC |
| Arrival (2016) | Villeneuve | **Bradford Young** (not Deakins or Fraser) | [V] ASC Dec 2016 |
| Enemy (2013) | Villeneuve | **Nicolas Bolduc** | [R] |
| Dune (2021), Dune: Part Two (2024) | Villeneuve | Greig Fraser | [V] ASC |
| The Dark Knight (2008), Inception (2010) | Nolan | Wally Pfister | [V] ASC video |
| Interstellar, Dunkirk, Tenet, Oppenheimer, The Odyssey (2026) | Nolan | Hoyte van Hoytema | [V]/[R] |
| Avatar (2009) | Cameron | Mauro Fiore (Oscar) | [R] |
| Titanic, Avatar: The Way of Water, Avatar: Fire and Ash | Cameron | Russell Carpenter | [V]/[R] |
| Aliens (1986) | Cameron | Adrian Biddle | [R] |
| The Abyss (1989) | Cameron | Mikael Salomon | [R] |
| Terminator 2 (1991) | Cameron | Adam Greenberg | [R] |
| Ex Machina (2014) | Garland | Rob Hardy | [V] AC May 2015 |
| The Zone of Interest (2023) | Glazer | Łukasz Żal | [V] Leitz |
| Blade Runner (1982) | Ridley Scott | Jordan Cronenweth | [V] ASC |
| In the Mood for Love (2000) | Wong Kar-wai | Christopher Doyle, shared with Mark Lee Ping Bin | [R] IFI |
| Stalker (1979) | Tarkovsky | Aleksandr Knyazhinsky (reshoot) | [R] |

---

## 4. Denis Villeneuve (Deakins / Young / Fraser): monumental minimalism

### 4.1 Signature

| Slot | Evidence | Label |
|---|---|---|
| Working method | Heavy storyboarding with Deakins; mostly single-camera (Deakins refused the nine units a line producer expected on BR2049). Young on Arrival: get one frame right before deciding where to move next. **Prompt meaning: each clip is one deliberate composition, not coverage.** | [R] / [V] |
| Lenses: Arrival | 28 mm for up to 90% of the film; 40 mm for detail; 20 mm tested and judged "too aggressive". Camtec Vintage Ultra Primes (softer, lower contrast) near wide open, T1.9 | [V] ASC |
| Lenses: Dune: Part Two | Spherical only (Villeneuve: "the more I use anamorphic, the more I'm convinced I'm a spherical guy"). ALEXA 65 framed for IMAX 1.43:1, protected for 2.39:1. Fairly shallow depth of field, ND to stay near wide open. Portraits 58/85/135 mm (tighter than Part One's 55/75). Two families: Moviecam rehoused Olympus (sharp) and IronGlass Soviet Helios 44-2, Jupiter-9, Mir-1V (soft, characterful) | [V] ASC |
| Lenses: BR2049 | ARRI ALEXA, Arri/Zeiss Master Primes, crisp | [R] |
| Movement | Mostly static composed frames; track and dolly only when needed. Arrival: small or no dolly moves, plus cranes and remote heads. Moves are slow, procedural, motivated | [R] / [V] |
| Framing | Tiny figures against monumental planes; centred or heavily weighted negative space; horizon very low or very high; silhouettes against luminous backgrounds; doorways and apertures as frames | [O] |
| Light: BR2049 | Single source, the rest falls off: K's first scene is one window side-light bounced off a cabinet, the rest black. Moving sources re-model faces; "soft, insidious" rather than hard noir. Wallace HQ: gold-toned brutalist interiors with rippling water reflections motivated by pools | [R] |
| Light: Arrival | "Less is more"; a lamp in frame is the only source. Ship interior lit by one 72x40 ft bleached-muslin screen backed by 32 LED fixtures, shadowless even with a hand close to it. Hard in the entry tunnel, softening into the chamber, dimmers running 100% down to 20% along the tunnel | [V] ASC |
| Light: Dune 2 | Hard sun and open shade. Sietch lit as if through rock slits with beadboard shafts. Unreal Engine sun-tracking timed shots to exact windows (e.g. 9:03-9:43 a.m.) for chosen shadow positions. Pixel-mapped muslin backing simulated sunrise | [V] ASC |
| Palette: BR2049 | One monochrome per location. LA: fluorescent blue-green, dim smog daylight. LAPD: neutral white. Las Vegas: soft orange-red, "almost Martian", from photos of the 2009 Australian dust storm, in-camera Tiffen filter packs plus Lee gels. Deakins: "Denis thought it would contrast the cold look of LA" | [R] Deakins forum |
| Palette: Arrival | Cool, muted LUT, "aggressively dark", "everything exists in the toe", referencing *Army of Shadows* | [V] |
| Palette: Dune 2 | Giedi Prime shot in true infrared (IR-cut removed, 87C filter): colourless near-monochrome under a "black sun". Arrakis deep red eclipse made in camera with a variable IR filter | [V] ASC |
| Palette: Enemy | Pervasive yellow-sepia haze over Toronto's concrete towers | [O] |
| Atmosphere | Smog, mist, rain, snow, dust turn figures to silhouettes; haze keeps depth readable inside monochrome. Arrival: "dirty sci-fi", a ship glimpsed behind trees on a humid, cloudy day | [R] / [V] |
| Pacing and sound | Long holds, few cuts, slow build of scale. Dune blurs sound design and score; wind, sand, deep sub-bass drones, resonant silences | [O] / [R] |

### 4.2 Prompt phrases (positive, observable)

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
- "sun timed so the shadow edge sits exactly on the joint line" (from the sun-tracking method)
- "low, resonant sub-bass drone, wind across stone, long reverberant silence"

### 4.3 Example prompts

**V1. Seedance 2.0 · text-to-video · 10 s · 16:9 · competition-film opener**

```text
Wide establishing shot on a clean spherical 28mm lens at low eye level. A vast brutalist hall of board-formed concrete: timber-grain imprint in every lift, regular tie-holes on a 600 mm grid, a forty-metre ceiling of deep square coffers. A single small figure in a dark coat stands at the far end for scale. The camera performs a very slow, steady dolly forward of about two metres and settles into a locked frame. One narrow skylight slot sends a hard, crisp-edged shaft of pale morning sun diagonally across the polished concrete floor. Fine haze makes the beam a visible column and lifts the far wall to a soft grey. Restrained palette of warm grey stone and cool shadow, deep soft blacks. Rigid, perfectly stable architecture, straight true vertical edges, coffer spacing constant through the whole shot. Contemplative pace. Sound: low wind tone, one distant echoing footstep, long reverberant stillness.
```

**V2. Kling VIDEO 4.0 · first frame (I2V) · 10 s · 16:9 · approved render, desert museum**

```text
The building stays exactly as shown in the first frame: identical massing, openings and proportions. A low rammed-earth museum on a desert plateau, its compacted strata of ochre, rust and pale sand clearly legible in 150 mm lifts, under a dense orange dust haze that turns the sun into a soft disc. Locked camera on a 35mm lens with a slight upward tilt. The only motion is fine dust crossing the façade in slow veils and the light breathing from amber to deeper red as the haze thickens. A lone figure walks slowly across the forecourt in silhouette. Monochrome burnt-orange palette, soft low contrast, creamy highlights. Crisp, true horizontals along the parapet line, every rammed-earth layer holding its exact position. Sound: steady low wind, fine grit hissing against earth walls, a deep distant drone.
```

---

## 5. Christopher Nolan (van Hoytema / Pfister): immersive large format

### 5.1 Signature

| Slot | Evidence | Label |
|---|---|---|
| Format | Dunkirk: about 70% on 15-perf 65mm IMAX, 5-perf 65mm mainly for dialogue (IMAX cameras too noisy) | [V] ASC |
| Format: Oppenheimer | IMAX MKIV, MSM 9802, Panaflex System 65. Kodak engineered a new large-format 65mm B&W stock (Double-X 5222). Thinner stock meant re-engineered pressure plates and magazines | [V] Kodak / [R] |
| Format: The Odyssey | Released 17 July 2026; first feature shot entirely on IMAX film cameras; MSM 9802 with a newly developed blimp Hoytema called "the most essential piece of equipment on this production" | [R] IMAX, Kodak, Variety |
| Lenses | Hoytema's habitual IMAX 50 mm and 80 mm; custom Sasaki 40 mm for Oppenheimer close-ups (Filmmaker, British Cinematographer). On the IMAX frame these behave like ~20-40 mm full frame (Section 2.3): wide lens close to faces and objects, immersive, slightly expansive | [R] / [I] |
| Movement | IMAX rigs re-engineered for handheld on Interstellar; Dunkirk first feature with handheld IMAX. Aerials: IMAX on the wing of a Yak dressed as a Spitfire; Piper Aerostar with IMAX in nose and tail. Stately helicopter aerials (Gotham/Chicago, Interstellar glaciers). Inception aerials on VistaVision | [R] / [O] |
| Practical work | Interstellar spacecraft as large physical miniatures ("maxatures"); as much as possible in camera | [R] |
| Light | Natural and weather-true. Hoytema on Dunkirk: "We wanted to capture the weather as truthfully as we could." Overcast seas, hard noon desert at Los Alamos, practical firelight and window light | [R] / [O] |
| Palette and grade | Photochemical Kodak-negative character: neutral to slightly warm skin, dense rich blacks, gentle highlight roll-off, fine organic grain, true colour. Oppenheimer alternates colour with high-contrast silver B&W | [O]/[I] / [V] |
| Scale | Monumental real locations at true scale: Icelandic glaciers, Dunkirk mole, New Mexico mesas | [O] |
| Time | Tenet reversed motion; Inception slow-motion dream levels; Dunkirk cross-cut timescales | [O] |
| Sound | Ticking-clock pulses, Shepard-tone rising tension, organ (Interstellar); very loud practical effects against sudden silence | [O] |

### 5.2 Prompt phrases

- "shot on large-format 65mm film: extraordinary resolution, fine organic grain, deep rich blacks, smooth highlight roll-off"
- "wide lens held close to the material, the concrete texture filling the foreground while the building recedes behind"
- "tall, near-square framing emphasising vertical scale" (the source films use IMAX 1.43:1; set the nearest ratio the host offers, see 01/02/03)
- "stately helicopter aerial sweeping low over the landscape, then rising to reveal the full building"
- "camera rigidly mounted to a moving vehicle, horizon steady, landscape streaming past"
- "real overcast daylight, soft and directional, true natural colour"
- "high-contrast silver black-and-white with luminous whites and inky shadows"
- "monumental real location at true scale: glacier, salt flat, sea wall"
- "physical, tangible miniature-like precision of every panel and rivet"
- "time-lapse of light sweeping across the façade in one continuous shot"
- "a slow, steady handheld drift with gentle organic weight"
- "a rising ticking pulse and deep organ tone"

### 5.3 Example prompts

**N1. Seedance 2.0 · text-to-video · 12 s · 16:9 · landscape reveal**

```text
Large-format 65mm film look: fine organic grain, deep rich blacks, true natural colour. A low helicopter aerial skims a grey North Atlantic coastline at dawn, then rises steadily in one continuous move to reveal a long, low observatory of weathered Corten steel plate and dark basalt set into the cliff edge. The steel shows a warm, velvety rust patina with darker streaks below each horizontal seam; the basalt blocks are wet and glistening from sea spray, their coursed joints sharp. Real overcast daylight, soft and directional from the sea. Low cloud moves fast overhead and fine rain mist drifts through frame. Steady, level horizon. The architecture stays rigid and perfectly stable, its long horizontal lines crisp and true. Majestic, slow, measured pace. Sound: rotor thrum fading into heavy surf, wind, and a rising low organ note.
```

**N2. Seedance 2.0 (fal) · first + last frame (`image_url` + `end_image_url`, `aspect_ratio: auto`) · 10 s · 4:3 frames · material-to-building reveal**

Frame images go in the host fields and are named in plain words in the prompt; first/last-frame and reference modes cannot share a request (see 01).

```text
The first frame is a close wide-angle view of a raw concrete column base; the last frame is the full colonnade of a civic plaza. One continuous shot. The camera starts a hand's width from a raw concrete column base on a wide 21mm lens, every aggregate stone, blowhole and formwork seam sharp. It pulls back and rises steadily in one smooth crane move to reveal forty identical columns marching into the distance across a sunlit civic plaza at midday. Hard high sun casts short, crisp shadows at the foot of each column. Large-format black-and-white film: silver-bright highlights, inky shadows, fine grain. The geometry stays exact and consistent, every column perfectly vertical and identically spaced. The shot arrives precisely at the closing composition of the last frame and holds still for the final second. Sound: a single deep ticking pulse that slowly accelerates.
```

---

## 6. James Cameron (Carpenter / Fiore): engineered worldbuilding

### 6.1 Signature

| Slot | Evidence | Label |
|---|---|---|
| Virtual production: Avatar (2009) | Cameron-Pace Fusion 3D rig: two Sony F950s, micro-motor interocular/convergence, beam splitter allowing a half-inch interaxial. Simulcam composited CG into the eyepiece in real time so Cameron could operate "within" Pandora | [R] Definition, Slashfilm |
| The Way of Water | Native 3D on Sony VENICE rigs; every morning the live-action 3D camera was aligned to the virtual camera ("a painstaking process", Carpenter) | [R] |
| Frame rate | Switches between 24 and 48 fps scene by scene. Prompt as "ultra-smooth, crystal-clear motion" in water or action passages | [R] / [I] |
| Underwater light | Sixty ARRI SkyPanel S60-Cs over the tank for high, even ambient level; surface reflections controlled because they corrupted the mocap. The Abyss and Titanic set the precedent of real tanks and water | [R] / [O] |
| Fire and Ash (Dec 2025) | Overhead LED grids programmed to "zip" past actors to simulate flaming arrows. Cameron asked the digital world to mimic the flaws of physical cameras | [R] Cinematography Podcast ep. 344 |
| Palette | Aliens / T2: steel-blue industrial, hard backlight through smoke, strobing practicals, wet metal. Avatar: deep cyan-teal night with saturated bioluminescent cyan, magenta, green; lush humid daylight with volumetric canopy shafts. Titanic: warm golden hour against cold blue night water | [O] |
| Depth staging (3D thinking) | Layered foreground / midground / background; floating particulate (spores, plankton, embers) in the near foreground for parallax; long smooth tracking moves that reveal depth | [O] |
| Detail | Dense functional detail: bolts, cable runs, signage, organic textures; everything "looks like it works" | [O] |

### 6.2 Prompt phrases

- "layered depth staging: drifting particles in the near foreground, the building in the midground, distant mist-softened landscape behind"
- "ultra-smooth high-frame-rate motion, crystal-clear and fluid"
- "precise, engineered detail on every surface: bolts, seams, cable trays, gaskets"
- "steel-blue palette, wet brushed metal, hard white backlight through drifting smoke"
- "bioluminescent accents: soft cyan and violet glow tracing the edges of plants and paving at night"
- "underwater-clear light: rippling caustic patterns dancing across pale stone"
- "smooth floating tracking shot gliding through the space at a steady, buoyant speed"
- "photoreal natural imperfections: subtle lens breathing, gentle highlight bloom"
- "glowing interactive light sweeping across faces and façades"

### 6.3 Example prompts

**C1. Seedance 2.0 · text-to-video · 10 s · 16:9 · landscape pavilion at night**

```text
A smooth, buoyant tracking shot glides at knee height along a larch boardwalk through a rainforest garden at night toward a lightweight pavilion of curved glulam ribs and translucent ETFE cushions. Layered depth: glowing spores drift slowly in the near foreground, the pavilion sits in the midground, mist-softened tree silhouettes stand behind. Bioluminescent accents of soft cyan and violet trace the edges of ferns and the pavilion's ribs. A warm amber glow from inside the pavilion lights the ETFE from within against the deep teal night. Every joint is precise and engineered: stainless pin connections at each rib foot, crisp laminate lines in the glulam, taut cushion seams. Ultra-smooth, crystal-clear motion. The structure stays perfectly rigid, every rib holding its exact curve. Sound: dense nocturnal insects, dripping water, soft resonant chimes.
```

**C2. Kling VIDEO 4.0 · Omni Reference (multi-reference) · 10 s · 16:9 · aquatic centre interior**

```text
@Image1 defines the building; preserve its exact geometry and ribbed roof structure.
@Image2 defines the limestone tile and concrete finishes; preserve their colour and module.
The interior of an aquatic centre: a long pool lined in pale honed limestone tiles on a 300 mm module beneath a ribbed in-situ concrete roof. The camera begins just below the water surface, rises smoothly through it in one continuous move, and travels forward across the pool at a steady, gliding pace. Sunlight from a long clerestory refracts through the water and throws rippling caustic patterns across the tiles and up the concrete soffit. Clear turquoise water against warm stone, cool steel-blue shadows. High-frame-rate clarity, fine detail on grout lines and brushed stainless handrails. Straight, true roof ribs and stable proportions throughout. Sound: muffled underwater hush breaking into bright echoing splashes and the hum of a large hall.
```

Kling 4.0 uses `@Image1…` on kling.ai and fal and `<<<image_1>>>` on Runware, with one "defines ___; preserve its ___" role line per asset; confirm current syntax and limits in 02_kling.md.

---

## 7. Shorter studies (directors especially relevant to space)

### 7.1 Evidence and phrases

| Director (DP) | Evidence | Prompt phrases (positive, observable) |
|---|---|---|
| **Kubrick**: one-point symmetry | *The Shining*: Garrett Brown (Steadicam inventor) glided the Overlook corridors, Danny's tricycle shots at child height with the Steadicam on a wheelchair [V]/[R] ASC. Wide lenses exaggerate space [R]. One-point perspective across *2001*, *The Shining*, *Barry Lyndon* [O] | "perfect one-point perspective, vanishing point dead centre"; "bilaterally symmetrical corridor"; "smooth gliding stabilised camera at low height following the floor"; "wide 18mm lens, walls stretching toward the vanishing point"; "evenly lit, bright, clinical light from ceiling panels" |
| **Tarkovsky** (Knyazhinsky): duration, water, decay | "Sculpting in time" [R]. *Stalker*: long takes, slow tripod and dolly moves, objects beneath water, rain, reflections; decay as beauty (cracked surfaces, lichen, broken glass, oil stains); sepia outside the Zone, colour inside [R, secondary] | "one slow, measured continuous take"; "slow lateral dolly gliding over shallow still water"; "submerged tiles, moss and rust beneath the surface"; "rain dripping from a broken concrete roof into puddles"; "muted sepia-green palette"; "lichen-covered weathered concrete, peeling plaster" |
| **Antonioni**: architecture and alienation | *L'Eclisse* ends with a ~seven-minute sequence in Rome's unfinished EUR district with the main characters absent: empty streets, rationalist and fascist-era buildings, everyday objects [R] Rosenbaum, NGA. Figures small within windows and doorways [R] TCM | "empty modernist street at dusk, stark rationalist façades"; "a lone figure small within a large window frame"; "long static hold on an architectural detail"; "flat, cool afternoon light"; "high-contrast black-and-white, crisp geometry" |
| **Tati**: *Playtime* deep tableau | "Tativille", a purpose-built glass-and-steel city [R]. 70mm, mainly long shots using the format's clarity and depth; Tati disliked close-ups; deep staging lets gags play in the background; plate glass makes frames within the frame [R] Rosenbaum/Artforum | "deep-focus wide tableau in sharp 70mm-like clarity"; "many small figures moving through a gridded glass office"; "reflections in plate glass layering several rooms at once"; "cool grey-blue and steel palette with tiny accents of colour" |
| **Malick** (Lubezki): natural light, floating wide camera | Natural light as much as possible [R]; Lubezki: "We used real light, and the sun, wind and rain ... became part of the story" [R]. Wide lenses keep the environment in deep focus [R]. "The dogma" rule set exists, no reliable full list found. "95% natural light" and "14-24 mm" claims: [unverified] | "floating stabilised camera drifting gently, close to the subject, wide 14mm-feel lens"; "golden-hour backlight, low sun flaring softly through grass and glazing"; "wind moving curtains and long grass"; "slow upward tilt toward sky and trees" |
| **Wes Anderson**: planimetric symmetry | Bordwell borrowed "planimetric" from Wölfflin: frontal staging against a background perpendicular to the lens. Anderson uses fairly wide lenses (often 40 mm) where most planimetric directors use long lenses; cuts in 90° and 180° compass-point moves [V] Bordwell | "perfectly frontal, planimetric composition, the façade parallel to the frame"; "centred symmetrical framing"; "lateral track sliding sideways at a constant speed"; "dusty pink, mint and mustard"; "flat, even soft light" |
| **Ridley Scott** (Cronenweth): *Blade Runner* | Shafts of light need "some medium, which necessitated the use of smoke"; filters changed with backlight strength and smoke density; "I can never use enough backlighting." Warm soft foreground uplight, hard backlight and smoke behind; Scott referenced *Citizen Kane* [V] ASC 1999 | "hard searchlight beams sweeping through dense smoke"; "strong backlight rimming every edge"; "warm low practical uplight in the foreground"; "rain-slick surfaces reflecting neon"; "venetian-blind light bars across walls" |
| **Wong Kar-wai** (Doyle; *In the Mood for Love* shared with Mark Lee Ping Bin [R] IFI) | Colour as symbolism [R] No Film School. Step-printing and wide lenses give a dreamlike, fragmented feel [R, secondary] | "saturated deep reds and jade greens"; "framed through doorways, bars and smeared glass"; "slow motion with smeared motion trails of passing figures"; "warm tungsten pools in narrow corridors"; "patterned wallpaper, terrazzo, worn handrails" |
| **Garland** (Hardy): *Ex Machina*, architecture as character | Juvet Landscape Hotel, Valldal, Norway, by Jensen & Skodvin, a found location [V] AC May 2015, MUBI. Sony F65/F55; Cooke Xtal Express, Kowa, Angenieux Optimo anamorphics [V] AC. Landscape shot "almost as if it's an alien landscape"; "six amazing shots instead of 12 good ones" [V] AC. Tungsten standardised; lights built into the set incl. ceiling for 360° shooting, dimmable [R]. Red emergency light in power cuts [O] | "minimal timber-and-glass cabin dissolving into a mossy forest"; "frameless glass reflecting the landscape across the interior"; "warm tungsten glow from ceiling and floor coves"; "cool green-grey Nordic daylight outside"; "anamorphic feel, gentle horizontal flare"; "sudden shift to deep red emergency light" |
| **Glazer** (Żal): *The Zone of Interest*, objective static framing | ~ten hidden, remotely monitored Sony VENICE cameras in a reconstructed house and garden; likened to reality TV; long takes, "no resets" [V]/[R]. Leitz M 0.8 primes, mainly 28/24/21 mm, 24 mm the favourite; frames "very geometric", centred, "as unaesthetic and objective as possible". Midday sun accepted, harsh shadows included; nights only practicals ("no reflectors, no flags, no fill") [V] Leitz | "locked-off, objective, surveillance-like wide on a 24mm lens"; "centred, geometric frontal composition"; "flat midday sun with hard short shadows"; "domestic interior lit only by its own practical lamps"; "long uninterrupted hold" |

### 7.2 Example prompts (check durations and aspects against 01/02/03)

**K1 (one-point glide). Seedance 2.0 · text-to-video · 10 s · 16:9 · gallery**

```text
Low, smooth gliding stabilised shot at 60 cm height, moving steadily forward down the exact centre of a long symmetrical gallery in a modernist museum. Perfect one-point perspective, vanishing point dead centre. A wide 18mm lens stretches the white plaster walls and the grey terrazzo floor, with its brass divider strips every 1.2 m, toward a tall bright window at the end. A continuous ceiling of luminous panels gives even, clinical light, and the polished terrazzo carries soft reflections. Straight, true lines converging precisely to the centre, divider strips evenly spaced to the far wall. Steady, hypnotic pace. Sound: soft rolling footsteps on stone, a faint ventilation hum.
```

**T1 (material duration). Kling VIDEO 4.0 · text-to-video · 10 s · 16:9 · ruin / adaptive reuse**

```text
One slow, measured continuous take. The camera glides slowly sideways, very close above a sheet of shallow, still water covering the floor of an abandoned concrete pump house. Beneath the surface, submerged white ceramic tiles, a rusted iron grille and strands of green moss are perfectly clear. Water drips steadily from cracks in the roof slab, sending slow rings across the surface. Soft grey overcast light falls through a broken skylight. Muted sepia-green palette, damp and tactile, every pore and rust stain of the weathered concrete legible. Meditative, very slow pace. Sound: individual water drops, distant wind, a faint train far away.
```

**TA1 (deep tableau). Seedance 2.0 · text-to-video · 10 s · 16:9 · workplace interior**

```text
Static deep-focus wide tableau, everything sharp from foreground to far background, in a large open-plan office of floor-to-ceiling glass partitions in slim steel frames and a ceiling grid of square light panels. Dozens of small figures in grey suits move through separate glass cubicles. Each pane reflects neighbouring rooms, so several spaces read through one another. Cool grey-blue and steel palette with tiny accents of green from potted plants. Even, bright fluorescent light. Crisp, perfectly orthogonal mullions, constant module across the whole frame. Gentle, observational pace. Sound: soft ventilation hum, the squeak of chairs, distant ringing telephones.
```

**WA1 (planimetric track). Seedance 2.0 · text-to-video · 8 s · 16:9 · façade rhythm**

```text
Perfectly frontal planimetric composition. The camera faces a symmetrical three-storey pastel-pink hotel façade square-on, centred, on a 40mm lens. It performs a smooth lateral track sliding right at a constant speed past identical arched windows, each revealing a tiny staged interior. Flat, even soft daylight. Dusty pink render, mint shutters and mustard awnings, crisp cream mouldings and polished brass details. Every line horizontal or vertical, the window rhythm exact. Precise, brisk pace. Sound: light pizzicato strings, a distant tram bell.
```

**G1 (architecture as character). Kling VIDEO 4.0 · first frame (I2V) · 10 s · 16:9 · landscape retreat**

```text
The building remains exactly as shown in the first frame. A slow lateral dolly along a structural all-glass wall of butt-jointed panes inside a minimal concrete-and-oak retreat set into a Norwegian river gorge. The glass reflects mossy boulders and a waterfall so landscape and interior overlay. Inside, warm tungsten light glows from linear coves in the ceiling and floor and grazes smooth grey concrete with fine shutter-board lines. Outside, cool green-grey overcast daylight. Anamorphic lens feel, gentle horizontal flare, oval highlights. Crisp, perfectly straight silicone glazing joints, rigid stable structure. Calm, controlled pace. Sound: the waterfall muffled through the glass, a soft electrical hum.
```

**Z1 (objective record). Seedance 2.0 · text-to-video · 12 s · 16:9 · domestic garden**

```text
Locked-off wide shot on a 24mm lens at chest height, centred and geometric, looking straight down a domestic garden toward the rear façade of a 1930s stucco house with green timber shutters. Flat, hard midday sun throws short black shadows beneath shrubs. A tall, plain rendered boundary wall stands behind. Neat flower beds of red salvia, a greenhouse with reflective glass, a raked gravel path. A figure tends plants calmly in the midground. Neutral, period-true colour. The frame holds perfectly still, objective and observational, every façade line square to the frame. Sound: birdsong, a distant low industrial rumble, the scrape of a garden tool.
```

**A1 (alienated modernism). Seedance 2.0 · text-to-video · 10 s · 16:9 · civic plaza**

```text
Static, precisely composed wide shot on a 40mm lens at eye level of an empty rationalist plaza in late afternoon: colonnades clad in honed travertine slabs with tight hairline joints, a low timber construction hoarding, a single cast-iron streetlamp. Crisp high-contrast black-and-white. Long shadows lie in clean diagonal bands across the stone paving. Wind slides a sheet of paper slowly across the ground, the light dims gradually, and the streetlamp glows on. The frame holds perfectly still for the whole shot, every column vertical and evenly spaced. Sound: distant traffic hum, a sprinkler ticking, quiet wind.
```

**M1 (floating lyricism). Kling VIDEO 4.0 · text-to-video · 12 s · 16:9 · timber house**

```text
A floating stabilised camera drifts gently through a timber farmhouse at golden hour on a wide 16mm-feel lens held close to the surfaces. It passes a linen curtain lifting in the breeze, glides low over wide oiled oak floorboards with tight tongue-and-groove joints, and drifts out through a wide open glass door into tall meadow grass. Low sun backlights everything, haloing dust motes and seed heads and flaring softly through the glazing. The camera tilts slowly upward toward the larch-clad eaves and the sky. Warm honey and green palette, natural and luminous. The timber frame stays straight and rigidly stable. Lyrical, breathing pace. Sound: wind in grass, birdsong, a faint creak of floorboards.
```

**S1 (backlit atmosphere). Seedance 2.0 · text-to-video · 10 s · 16:9 · night atrium**

```text
Interior of a cavernous Mayan-revival concrete atrium at night, its textile-block walls cast in deep geometric relief. A slow, steady push-in at eye level on a 35mm lens. Hard white searchlight beams sweep slowly through dense smoke from tall windows behind, rimming every column edge with light. Warm amber uplight from low brass lamps glows in the foreground. Rain streams down the exterior glass, its moving shadows rippling across the polished floor. Palette of deep shadow, amber and cold white. Rigid, stable architecture, every block course crisp and aligned. Sound: rain drumming, distant sirens, a low synthesiser pad.
```

**W1 (saturated texture). Seedance 2.0 · text-to-video · 8 s · 16:9 · heritage stairwell**

```text
Framed through a half-open doorway and a pane of rain-smeared glass: a narrow 1960s stairwell with green terrazzo steps flecked with marble chips, a worn timber handrail polished dark by hands, and deep red patterned wallpaper. A warm tungsten pool from a single wall lamp falls on the landing. The camera holds still while a figure passes in slow motion, leaving soft smeared motion trails. Saturated reds, jade greens and amber, rich film grain. The stair and door frame stay sharp and rigid. Intimate, languid pace. Sound: rain, a distant radio playing a slow waltz, footsteps on stone.
```

For the remaining studies, build the prompt from the phrase column through the eight slots (Section 2.1).

---

## 8. Architectural filmmakers and visualisation studios

| Maker | What they do (evidence) | Promptable takeaway (observable) |
|---|---|---|
| **Ila Bêka & Louise Lemoine** | *Living Architectures* series (from 2008). *Koolhaas Houselife* shows Maison Bordeaux through its housekeeper; they observe how people relate to space rather than explaining structure [R] Domus | Inhabited, handheld, everyday: "a cleaner polishing the stair, the building seen through daily use, natural available light, documentary intimacy" |
| **Alex Roman (Jorge Seva), *The Third & The Seventh* (2009)** | 3ds Max, V-Ray, After Effects, Premiere; made to push V-Ray "combining camera movements, objects' movements and ... lights' movements". Silhouettes, shadows, reflections, the photographer as a "ghost"; surrealism balances architectural rationality [V] Filmnosis, CGPress. Kahn-like monumental concrete subjects [O] | Photographic camera emulation: "tight macro rack-focus across a concrete edge", "time-lapse of sun sweeping a façade", "the photographer's silhouette reflected in glass", "shallow depth of field, real lens flare" |
| **Factory Fifteen (London)** | Grew out of the Bartlett's Unit 15; speculative, dystopian design-fiction films (*Megalomania*, *Robots of Brixton*) [R] | Narrative urbanism: "an endless city under construction, cranes and scaffolds layered to the horizon, grey dawn" |
| **MIR (Bergen)** | Founded 2000 by Trond Greve Andersen and Mats Andersen; images as "emotions more than stories"; weather, colour and light of western Norway; rich atmosphere, natural settings [R] Designboom, Architizer | "low cloud resting on the fjord, soft diffuse Nordic light, the building small within the landscape, muted moss and slate palette, painterly atmosphere" |
| **Squint/Opera (London/NY)** | Films and immersive content for the built environment; clients include BIG, UNStudio, Heatherwick; merged with Journey in 2022 [R] NLA | Client-ready narrative films mixing people, life and architecture |
| **Beauty and the Bit (Madrid, Victor Bonafonte)** | *Landmark* (2018), non-commissioned short, CGArchitect award; homage to Scott, Kubrick, Villeneuve; Bonafonte argues for "a cinematographic language for archviz" [R] Chaos | Cinematic grammar in arch-viz: motivated moves, story beats, film-like light |
| **"Plomp"** | [unverified]: no studio by this name found. Closest match: Plotvis (Rotterdam; painterly renders, cinematic animation, VR) | Ask the user to confirm the name before citing it |

**Example: material macro in the photographic-emulation manner. FLUX 3 Video · text-to-video · 8 s · 16:9**

```text
Tight macro shot on a 100mm lens along the arris of a polished in-situ concrete wall, shallow depth of field. A slow rack-focus travels from a cluster of fine blowholes in the foreground to a bronze window reveal in the background. Low winter sun rakes along the surface, its light sliding gradually across the face over the shot, picking out every aggregate fleck. The faint silhouette of a photographer reflects in the dark glass. Real lens flare blooms softly as the sun edge reaches the reveal. Cool grey concrete, warm bronze, deep soft shadow. The edge stays razor straight and perfectly stable. Sound: a quiet room tone, one distant door closing.
```

---

## 9. Cross-director lookup tables

### 9.1 Camera and lens by style

| Style target | Lens feel | Height | Move | Hold |
|---|---|---|---|---|
| Monumental minimalism (Villeneuve) | 28-35mm spherical | low eye level | very slow push or locked | long |
| Immersive large format (Nolan) | 20-28mm close to subject; tall 1.43:1-like frame | varied; aerial | helicopter rise, vehicle mount, steady handheld drift | medium |
| Engineered worldbuilding (Cameron) | 24-35mm, deep layering | knee to eye | buoyant glide, through-water transition | medium |
| One-point symmetry (Kubrick) | 18mm wide | low (child height) | stabilised forward glide | long |
| Material duration (Tarkovsky) | 35-50mm | close above surfaces | slow lateral dolly | very long |
| Alienated modernism (Antonioni) | 40mm | eye | locked | long |
| Deep tableau (Tati) | wide, deep focus | eye | locked | long |
| Floating lyricism (Lubezki) | 12-18mm close | variable | floating stabilised drift, upward tilts | medium |
| Planimetric (Anderson) | 40mm frontal | centred | lateral track, whip pan | short |
| Backlit atmosphere (Scott/Cronenweth) | 35-50mm | eye | slow push-in | medium |
| Saturated texture (Wong/Doyle) | wide, framed through apertures | eye | locked or slow motion | medium |
| Architecture as character (Garland/Hardy) | anamorphic feel | eye | slow lateral dolly | medium |
| Objective surveillance (Żal) | 21-28mm | chest | locked | very long |

### 9.2 Light and atmosphere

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
| Light that changes in-shot | "the sun edge travels slowly across the façade over the shot" / "the lamps glow on one by one" |

### 9.3 Palette and grade

| Look | Phrase |
|---|---|
| Kodak large-format film | "large-format film look: fine organic grain, rich dense blacks, smooth highlight roll-off, true natural colour" |
| Silver B&W | "high-contrast silver black-and-white, luminous whites, inky shadows" |
| Single-hue monochrome (Villeneuve) | "restrained single-hue palette of [ochre / blue-green / ash grey], deep soft blacks" |
| Dark "toe" look (Arrival) | "low-key, shadow-rich image with highlights kept gentle and contained" |
| Cameron steel | "cool steel-blue palette, wet brushed metal, hard white backlight" |
| Wong Kar-wai saturation | "saturated deep reds, jade greens and amber, rich grain" |
| Anderson pastel | "pastel pink, mint and mustard, crisp cream trim" |
| MIR Nordic | "muted moss, slate and pale birch palette, soft diffuse northern light" |

### 9.4 Brief-to-style chooser [I]

| Architectural brief | Best-fit style slots | Why |
|---|---|---|
| Competition film opener / monumental civic | Villeneuve framing + light; Nolan aerial reveal | Scale through a tiny figure; one weighted move |
| Landscape building in weather | MIR atmosphere; Nolan overcast truth | Building small in its setting; weather carries emotion |
| Material / construction detail | Alex Roman macro; Nolan wide-close-to-material; Tarkovsky texture | Lens near the surface reads joints, aggregate, weathering |
| Long gallery, corridor, transit hall | Kubrick one-point glide | Symmetry exposes spatial order |
| Workplace / large glazed interior | Tati deep tableau | Many small figures read the plan |
| Residential, timber, garden | Lubezki floating golden hour; Żal objective locked | Warmth and inhabitation, or sober record |
| Heritage / adaptive reuse | Tarkovsky water and decay; Wong Kar-wai texture | Patina becomes the subject |
| Pool, spa, water-led | Cameron caustics and through-water move | Light through water models stone |
| Night, hospitality, retail | Scott backlight and smoke; Cameron bioluminescence | Practicals and haze build depth |
| Façade rhythm / frontage | Anderson planimetric track | Square-on frame tests the module |
| Inhabited / post-occupancy film | Bêka & Lemoine | Everyday use, available light |
| Speculative urban / design fiction | Factory Fifteen | Layered city, narrative urbanism |

---

## 10. Failure modes rewritten as positive phrases

Left column is explanation only; use only the right column inside prompts.

| Unwanted outcome | Positive phrasing to use |
|---|---|
| Warping or melting geometry | "rigid, perfectly stable architecture; geometry holds exactly as the camera moves" |
| Bending verticals | "straight, true verticals; two-point perspective corrected like a shift lens" |
| Flickering texture | "consistent, steady surface texture and material detail across every frame" |
| Extra cuts or scene changes | "one continuous shot from start to finish" |
| Camera shake | "smooth, steady, stabilised movement at a constant speed" |
| Over-busy motion | "the architecture stays still; motion limited to drifting haze and moving light" |
| Plastic CG look | "photographic realism, physically accurate light, natural material imperfections and weathering" |
| Crowds stealing focus | "a single small figure for scale, walking calmly" |
| Oversaturation | "restrained, natural colour with gentle contrast" |
| Scale confusion | "true human scale: a 1.8 m figure beside a 3 m door" |
| Style overriding the design | "the building appears exactly as designed in every frame; style lives in light, lens and atmosphere" |
| Name-dropping drift | Replace the name with its eight slots (Section 2.1) |

---

## 11. Pairing styles with conditioning workflows [I]

Verify limits and syntax in 01_seedance.md, 02_kling.md, 03_flux_video.md; reference-role patterns in 08 workflows.

- **Text-to-video:** atmosphere-led looks where exact design matters less: Villeneuve haze, MIR weather, Tarkovsky water, Factory Fifteen cityscapes.
- **First frame (I2V):** arch-viz with an approved render. Open with a preservation line ("The building remains exactly as shown in the first frame."), then animate only light, atmosphere, people and one camera move. On Kling, keep the re-description of the still short and spend the words on what changes; re-describing the image can make it drift (02). Matches Villeneuve's and Żal's single deliberate move and Alex Roman's moving light.
- **First + last frame:** Nolan-style reveals (close material to full building) and time-lapse light sweeps where both ends are approved compositions. Describe the path as "one continuous smooth [crane/dolly] move" and end with "arrives precisely at the closing composition".
- **Multi-reference:** design references (façade, material sample, interior) plus a mood frame for light and palette. State each role in words: "@Image1 for geometry, @Image2 for the concrete texture, @Image3 for light and palette only". Tag syntax differs by host (Seedance: fal `@Image1`, Replicate `[Image1]`, Morphic `@Image 1`; Kling 4.0: kling.ai/fal `@Image1`, Runware `<<<image_1>>>`); see 01/02. Seedance first-frame, first+last and reference modes cannot be mixed in one request [R]; Kling kling.ai cannot combine Omni Reference and Keyframes in one task [V]; see 01/02.
- **Multi-shot sequences:** keep one style's palette, grade and sound bed constant across shots; vary only lens and move per shot.
- **Audio-capable models:** end every prompt with a short "Sound:" line. Every director here treats sound as structure: Villeneuve's drones, Nolan's ticking, Glazer's off-screen rumble, Tarkovsky's drops.

---

## 12. Pre-flight checklist for a style-led prompt

1. No director, cinematographer, studio or film title in the prompt text.
2. All eight slots filled, in order, each with a concrete value.
3. One camera move with speed and end state (or an explicit locked frame).
4. Materials written as systems: material, finish, joints, module, weathering, light response.
5. One or two stability phrases (Section 2.2).
6. Light changes during the shot where the style allows it.
7. Scale cue (figure, door, furniture) present.
8. "Sound:" line on audio-capable models.
9. Scan the prompt for negation wording and rewrite any into the target state (Section 10).
10. Labelled with model + workflow + duration + aspect, values checked against 01/02/03.

---

## Sources

**Villeneuve / Deakins / Fraser / Young**
- https://theasc.com/articles/expanding-view-dune-part-two
- https://theasc.com/articles/arrival-cinematography-bradford-young
- https://theasc.com/articles/uncanny-valley-blade-runner-2049
- https://theasc.com/blog/the-film-book/sicario-interview-with-roger-deakins-asc-bsc
- https://theasc.com/articles/beyond-the-law-prisoners
- https://neiloseman.com/?p=10056
- https://www.rogerdeakins.com/?p=215425
- https://www.ecgprod.com/lighting-design-blade-runner-2049/
- https://britishcinematographer.co.uk/roger-deakins-cbe-bsc-asc-blade-runner-2049/
- https://nofilmschool.com/dune-part-2-infrared
- https://britishcinematographer.co.uk/greig-fraser-asc-acs-dune-part-two/
- https://thewrap.com/dune-movie-making-denis-villeneuve-craft
- https://www.slashfilm.com/660574/dune-production-designer-patrice-vermette-dreams-without-limitations-interview

**Nolan / van Hoytema / Pfister**
- https://kodak.com/en/motion/blog-post/oppenheimer
- https://www.kodak.com/en/motion/blog-post/the-odyssey/
- https://www.imax.com/md/movie/the-odyssey
- https://au.variety.com/2025/film/news/christopher-nolan-the-odyssey-imax-cameras-2-22695/
- https://britishcinematographer.co.uk/hoyte-van-hoytema-asc-nsc-fsf-oppenheimer/
- https://filmmakermagazine.com/?p=123961
- https://theasc.com/articles/dunkirk-discussion-with-hoyte-van-hoytema-asc-fsf-nsc
- https://www.hollywoodreporter.com/movies/movie-news/interstellar-cinematographer-dishes-joining-christopher-751398/
- https://wolfcrow.com/why-interstellar-still-looks-like-a-billion-bucks/
- https://theasc.com/video/wally-pfister-asc-the-dark-knight-and-imax/

**Cameron / Carpenter / Fiore**
- https://theasc.com/articles/avatar-the-way-of-water
- https://www.newsshooter.com/2022/12/21/avatar-the-way-of-water-cinematography-with-russell-carpenter-asc/
- https://britishcinematographer.co.uk/russell-carpenter-asc-avatar-fire-and-ash/
- https://www.camnoir.com/ep344/
- https://definitionmagazine.com/features/production-avatar-fire-and-ash/
- https://theasc.com/articles/avatar
- https://definitionmagazine.com/features/the-cameras-of-avatar/

**Other directors**
- https://theasc.com/magazine/mar99/blade/pg1.htm
- https://theasc.com/articles/steadicam-shining-revisited
- https://www.leitz-cine.com/interview/lukasz-zal-psc
- https://petapixel.com/2024/04/15/how-this-oscar-winning-film-was-shot-with-no-cameramen-crew-or-lighting
- https://www.nxtbook.com/nxtbooks/ac/ac0515/index.php?startid=32
- https://nofilmschool.com/2015/06/ex-machina-cinematographer-rob-hardy-anamorphic-sony-f65
- https://mubi.com/notebook/posts/sketch-to-screen-production-designer-mark-digby-discusses-ex-machina
- https://www.davidbordwell.net/blog/2014/03/26/the-grand-budapest-hotel-wes-anderson-takes-the-43-challenge/
- https://www.artforum.com/columns/doug-aitken-2-174718/
- https://www.sensesofcinema.com/2022/cteq/a-geography-of-fractured-desire-michelangelo-antonionis-leclisse-1962/
- https://webarchive.library.unt.edu/web/20121009225115/http://www.nga.gov/pdf/film_archive/antonioni_notes.pdf
- https://britishcinematographer.co.uk/?p=645
- https://nofilmschool.com/2017/01/watch-how-wong-kar-wai-masters-color
- https://colorculture.org/stalker-cinematography-analysis/

**Architectural filmmakers**
- https://domusweb.it/en/interviews/2016/04/16/ila_beka_and_louise_lemoine.html
- https://filmnosis.com/interviews/alex-roman-on-the-making-of-the-third-the-seventh/2
- https://cgpress.org/archives/alex_roman_on_the_third_the_seventh.html
- https://factoryfifteen.com/article/15-years-of-films/
- https://www.designboom.com/architecture/visualization-studio-mir-interview-trond-greve-andersen-mats-andersen-06-02-2021/
- https://architizer.com/blog/practice/materials/the-art-of-rendering-mir/
- https://nla.london/members/squint-opera
- https://www.chaos.com/blog/you-wont-see-another-arch-viz-movie-like-landmark-anytime-soon
