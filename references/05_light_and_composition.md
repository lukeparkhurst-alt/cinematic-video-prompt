# Light and Composition for Architectural Video Prompts

Use this file when writing or fixing the LIGHT, ATMOSPHERE, FRAMING, ASPECT or GRADE of any Seedance, Kling or FLUX video prompt.
It covers the light grammar, natural conditions, Kelvin, direction vs material, interiors, artificial light, contrast, atmospherics, reflections, light change within a shot, cinematographers and photographers as phrases, composition, aspect, grading, the positive conversion table and examples.
Model limits, parameters and reference syntax are canonical in `01_seedance.md`, `02_kling.md`, `03_flux_video.md`; camera moves in `04_camera_language.md`; materials in `07_materiality_and_archviz.md`.

Evidence: [V] verified primary source; [R] reported, secondary source; [I] inferred craft convention; [unverified]. Sun angles and Kelvin values are approximate physical references.

---

## 1. Light grammar: six questions per shot

Light is the highest-leverage element in an architectural prompt. Generic labels ("cinematic lighting") are reported to give flat, plastic results [R]. BFL asks for light quality per shot [V]; Kling says to replace abstract terms such as "cinematic feel" with concrete lighting, materials and composition [V].

Answer all six in one or two flowing sentences (BFL and Kling prefer scene direction to keyword lists [V/R]):

| # | Question | Vocabulary |
|---|---|---|
| 1 | Source | sun, overcast sky, north sky, skylight, oculus, clerestory, wall washer, pendant, fire, water reflection, snow bounce |
| 2 | Direction | raking from camera-left, three-quarter, backlight behind the tower, top light from the oculus, uplight from the base |
| 3 | Quality | hard (small/distant source, crisp edge) / soft (large source, gradual falloff) |
| 4 | Colour | warm amber, neutral white, cool blue, or Kelvin (Section 4) |
| 5 | Contrast / exposure | deep shadows holding texture, high-key and airy, highlights rolling off gently |
| 6 | Behaviour over time | static, drifting cloud shadow, sun patch travelling, interiors warming on at dusk |

Template [I]:
```text
Low late-afternoon sun rakes across the facade from the left at a grazing angle, hard-edged shadows stretch long across the board-marked concrete, warm 3,200K light against a cool blue shadow side, deep shadows holding visible texture.
```

Rules:
- **Name the source every time (motivated light; Deakins is the exemplar [R]).** Write "warm light spills from the double-height glazing onto the terrace", never "warm lighting".
- **One dominant key.** Fraser and Lubezki work from one readable key plus bounce [R]; models hold one key direction more coherently than competing ones [I]. "a single dominant sun from camera-left with soft sky bounce filling the shadow side."
- **Say what the light reveals:** "pulling every mortar joint into relief", "showing the true colour of the limestone".
- **Keep light plausible for site, season, hour, orientation** (Section 3).
- **Front-load subject and light** in the first two sentences [R, Seedance guides].

---

## 2. Natural light conditions

| Condition | Sun / sky, colour | What it does to architecture | Prompt phrase |
|---|---|---|---|
| Golden hour | Sun ~6° above to ~4° below horizon (definitions vary); 2,500-3,500K | Long low shadows rake texture; warm lit face vs cool shadow face | "low golden-hour sun skimming the facade, long raking shadows, honey-warm light on the brick, cool blue fill in the shadowed returns" |
| Blue hour | Sun ~4-8° below horizon (timeanddate), overlaps civil (0-6°) and nautical (6-12°) twilight; sky ~9,000K+ | Shadowless; interior light becomes the key | "deep blue-hour sky, interiors glowing warm 2,700K through floor-to-ceiling glazing, facade evenly lit by soft cobalt skylight, interior and exterior exposures in balance" |
| Afterglow | Sun just set; warm horizon band to blue zenith | Silhouettes rooflines; glass mirrors the gradient | "rooflines silhouetted against a peach-to-indigo afterglow, the curtain wall mirroring the gradient sky" |
| Overcast | Full cloud deck; 6,000-7,500K | Soft or absent shadow; true colour and fine detail (Gardiner [R]) | "soft overcast daylight wrapping the building evenly, true material colour, gentle tonal gradation across the limestone" |
| Hard midday | Sun high (~62° London midsummer); ~5,500K | Short black shadows; depth in reveals, cantilevers, brise-soleil; flattens horizontals (Fraser hard sun and open shade [R]) | "high midday sun carving crisp graphic shadows beneath the deep cantilever, brise-soleil casting sharp striped shadows across the facade" |
| Low winter sun | ~15° at London midwinter noon; 3,500-4,500K at noon | Raking light all day; sun reaches deep into rooms | "pale low winter sun at midday, long blue shadows across frosted grass, sunlight reaching deep into the room in long golden rectangles" |
| North light | Pole-facing sky; ~7,000-10,000K | Very soft, directional, cool; sawtooth roofs, north clerestories | "cool even north light from the sawtooth roof lights falling softly across the workshop floor" |
| Polar twilight (~68°N, e.g. Lofoten, roughly early Dec-early Jan) | Sun just below horizon at midday; blue-violet, pink horizon band | Hours of shadowless blue light; snow amplifies; warm interiors read strongly | "midday polar twilight, long rose-and-cobalt horizon band over the fjord, snow reflecting soft blue light onto the timber cladding, interiors glowing amber" |
| Midnight sun (roughly late May-mid July) | Sun circles low; warm | Golden-hour light for hours from northern azimuths | "low midnight sun grazing the shoreline from the north, warm light lingering on the weathered timber" |
| Fog / mist / haze | Droplets; takes source colour | Separates depth planes; reduces building to mass; makes beams visible | "morning fog layering the valley, the tower softening into pale grey at its upper floors, each receding plane paler than the one before" |
| Rain | Overcast, cool, wet | Stone, timber, asphalt darken and saturate; streak reflections | "steady rain, wet granite paving darkened and gleaming, warm window light reflected in long streaks across the plaza, raindrops rippling the puddles" |
| Snow | Bright diffuse, ~7,000K+, high-albedo bounce | Fills soffits from below; crisp rooflines | "fresh snow bouncing soft cool light up into the timber soffits, crisp white rooflines, quiet blue shadows on the snowfield" |
| Storm break | Dark cloud with a gap of sun | Sunlit building against near-black sky | "a break in the storm: a shaft of warm sun strikes the white concrete volume against a bruised slate-grey sky, wet ground glistening" |

---

## 3. Sun angle and site plausibility

- Noon elevation ≈ 90° − latitude + declination (declination +23.4° June solstice to −23.4° December solstice).
- London ~51.5°N: ~62° midsummer noon, ~15° midwinter noon. UK winter rakes all day; UK summer middays are top-down.
- Lofoten ~68°N: sun below horizon at midday roughly early December to early January; midnight sun roughly late May to mid July.
- Northern hemisphere: south faces take noon sun, north faces sit in sky light. Write orientation in: "the south elevation in direct sun, the north return in cool sky light".
- Match vegetation and ground to season: bare trees with low sun, snow with blue ambient, full canopy with high sun.

---

## 4. Colour temperature (Kelvin)

| Source | K | Phrase |
|---|---|---|
| Candle / fire | 1,800-1,900 | "flickering candle-warm 1,900K glow" |
| Sodium street lamp | 2,000-2,200 | "sodium-orange streetlight" |
| Warm-white residential LED / incandescent | 2,700 | "warm 2,700K interior glow" |
| Architectural warm white | 3,000 | "3,000K warm-white cove lighting" |
| Tungsten film balance | 3,200 | "tungsten-warm" |
| Neutral white | 4,000 | "neutral 4,000K linear lighting" |
| Mid-morning / mid-afternoon sun | ~5,000 | "clean late-morning sun" |
| Photographic daylight | 5,500-5,600 | "neutral daylight" |
| Overcast sky | 6,000-7,500 | "cool overcast daylight" |
| Open shade / north sky | 7,000-10,000 | "cool blue open shade" |
| Blue-hour sky | 9,000-12,000+ | "deep cobalt blue-hour sky" |

- **Warm/cool contrast is the default [I].** Twilight: warm interior 2,700-3,000K against ~9,000K+ sky (the Shulman look). Daylight: warm sunlit faces, cool sky-lit shadow faces.
- Pair a Kelvin number with a plain colour word ("warm 2,700K amber") so the meaning survives on every model [I].

---

## 5. Direction, facades and materials

| Direction | Reads as | Best for | Phrase |
|---|---|---|---|
| Front (sun behind camera) | Flat, documentary; colour over texture | Glazed tile, mosaic, painted render | "even frontal sunlight showing the full glazed-tile colour" |
| Three-quarter / side | Modelled; one lit, one shaded face; pairs with two-point views | Most hero exteriors | "three-quarter sun lighting the south face while the east face falls into soft blue shadow, a crisp edge where the planes meet" |
| Raking / grazing (~5-20° to surface) | Exaggerated relief | Board-marked concrete, rammed earth, brick, rough stone, timber grain, render | "grazing sunlight skims the rammed-earth wall at a shallow angle, every compacted stratum casting a fine shadow line" |
| Backlight / contre-jour | Silhouette, rim, translucency, flare, visible atmosphere | Fins, perforated screens, foliage, onyx, polycarbonate, fabric | "low backlight behind the timber fins, each fin edged in a bright rim, warm light glowing through the perforated brass screen" |
| Top light | Monumental, sacred, moody (Willis [R]) | Atria, chapels, light wells, oculi | "a single oculus pours a shaft of top light onto the stone floor, the walls falling off into deep shadow" |
| Uplight | Theatrical, nocturnal | Colonnades, trees, textured walls at night | "narrow-beam uplights grazing the travertine columns from the base, light fading softly toward the soffit" |

### 5.1 Material x light pairings (full material systems in `07_materiality_and_archviz.md`)

| Material | Revealing light | Phrase |
|---|---|---|
| Board-marked concrete | Raking low sun; grazing washer | "low sun rakes the board-marked concrete, revealing the timber-grain imprint, a crisp tie-hole grid and subtle lift lines" |
| Precast / polished concrete | Soft side light; sky specular | "soft skylight glides across the satin precast panels, chamfered edges catching a thin highlight" |
| Brick | Raking; golden hour | "golden raking light picks out the deep-recessed mortar joints and varied iron-red tones of the Flemish-bond brickwork" |
| Stone | Raking for rough, soft for honed | "warm side light reveals the open pores of the travertine and its soft honey veining" |
| Timber | Warm low light; overcast for colour | "warm late light glows across the oiled oak, grain flowing along each board, silvered larch cladding soft in the shaded face" |
| Weathering steel | Warm side or backlight | "low sun warms the Corten panels to deep rust orange, the patina mottled and velvety" |
| Glass | Twilight; backlight; reflection angle | "the curtain wall mirrors the drifting clouds, slim mullions in a precise vertical rhythm, interiors faintly visible behind the reflection" |
| Metal (zinc, aluminium, stainless, mesh) | Low-sun speculars; moving camera | "sun glints along the zinc standing seams as the camera moves, brushed-aluminium fins shifting from silver to bronze" |
| Render / limewash | Overcast; grazing for texture | "soft grazing light reveals the gentle hand-trowelled undulations of the limewashed walls" |
| Terrazzo / polished floor | Low window light | "window light pools across the polished terrazzo, reflecting the bright openings in soft elongated shapes" |
| Water | Low sun; top light; dark surround | "a still reflecting pool mirrors the colonnade exactly; a breeze sends slow ripples through the reflection" |
| Planting | Backlight | "backlit ornamental grasses glow gold, seed heads haloed against the dark facade" |

---

## 6. Daylit interiors

| Phenomenon | Mechanism / evidence | Phrase |
|---|---|---|
| Light shafts | Sun through an opening plus an airborne medium | "a slanted shaft of sunlight cuts through the dusty air from the high window, its edges crisp, dust motes drifting slowly through the beam" |
| Clerestory | Washes ceiling and upper walls; floor stays calm | "clerestory windows wash the timber ceiling in soft daylight, the light gradating gently down the white walls" |
| Rooflight | Top light; moving sun patch | "a rooflight throws a sharp rectangle of sun that slides slowly down the plaster wall" |
| Light wells | Fraser lit Dune's Arrakeen interiors by bounce down shafts, keeping direct window light out [R, ASC/Yahoo] | "sun-heated light bounces down a deep stone light well, filling the room with a warm, sourcey, directional glow" |
| Bounce / fill | Sand-coloured bounce set Arrakis's fill colour [R] | "sunlight striking the pale oak floor bounces warm fill up onto the ceiling" |
| Water caustics | Deakins built moving caustics in Wallace's concrete office, BR2049, from an architectural reference [V, ASC] | "rippling caustic light from the reflecting pool dances across the concrete ceiling in slow shimmering patterns" |
| Moving sunlight | Deakins made BR2049's monolithic interiors feel like moving sunlight [V, ASC] | "slow-moving bands of sunlight travel across the monolithic stone walls as clouds pass above" |
| Screens (jali, mashrabiya, perforated) | Patterned shadow; Dune drew on jali [R] | "sun filters through the carved jali screen, casting a lace of light across the floor and the figure crossing it" |
| Window silhouette | Deakins shaped BR2049 silhouettes through the architecture [V, ASC] | "the figure stands as a crisp silhouette against the tall bright window, the room around them in deep quiet shadow" |

Interior rule [I]: name the opening type, its orientation and the hour; name what the beam lands on; give the shadow side a value; name the medium for any beam.

---

## 7. Artificial architectural lighting and practicals

| Type | Phrase |
|---|---|
| Dusk interior glow (lantern) | "every floor glows warm 2,700K, the tower reading as a stack of lantern-lit bands against the blue sky" |
| Cove | "concealed 3,000K cove lighting washes the vaulted ceiling in a soft even glow" |
| Wall grazing | "linear grazers at the base of the stone wall pull every chisel mark into sharp relief" |
| In-ground uplights | "in-ground uplights lift the colonnade out of the night, each column crowned in soft falloff" |
| Pendants / downlights | "a rhythm of warm pools from slim pendants along the dining table" |
| Linear / slot | "a crisp slot of light traces the stair handrail" |
| Practicals (lamps, fire, screens) | "a fireplace and two brass reading lamps provide the room's only light, warm and low" |
| Facade media / LED (Skyfall Shanghai: LED screens gave almost all light, glass layers the reflections [V, ASC/BTL]) | "a vast blue LED display behind layered glass lights the empty office floor, reflections stacking in the panes" |

**Shulman twilight balance [V, secondary account, Fstoppers].** Kaufmann House: sky, interior and pool exposed separately on one sheet over ~45 minutes. Case Study House #22: flash plus a multi-minute exposure for the city lights, the flash reflection hidden behind a beam. Ask the model for the balanced end state:
```text
Dusk exposure in perfect balance: luminous warm interior, glowing turquoise pool, deep blue sky with the last warm band at the horizon, every zone holding detail.
```

---

## 8. Contrast, exposure and mood

| Intent | Key:fill | Use | Phrase |
|---|---|---|---|
| Low / soft | ~2:1 | Overcast, interiors | "soft low-contrast light, gentle gradations, shadows open and luminous" |
| Moderate | ~4:1 | Most hero shots | "clear modelling between sunlit and shaded faces, shadows rich yet detailed" |
| High / graphic | 8:1+ | Modernism, brutalism, hard sun | "bold high-contrast sun, inky graphic shadows with crisp edges" |
| Low-key | mostly shadow | Willis [R], Binet | "low-key, mostly in deep shadow, a single top light defining the stone volume" |
| High-key | mostly bright | Galleries, healthcare, white minimalism | "bright airy high-key interior, soft white light bouncing everywhere" |

- **Highlights [V, BFL schema example asks for HDR keeping highlight and shadow detail]:** "wide dynamic range, bright sky and dark interior both holding detail."
- **Willis [R]:** top light, eyes in shadow, underexposure ("Prince of Darkness", Conrad Hall). Translation: "overhead light only, the hall's lower walls dissolving into velvety darkness."
- **In motion, state exposure stability:** "exposure steady and even through the whole move." For deliberate change, give its pace (Section 11).

---

## 9. Atmospherics and volumetrics

- Beams need a medium: always name medium and source together (haze, dust, steam, mist, smoke, pollen, rain, snow) [I, physics].
- Atmospheric perspective (distance lighter and cooler) is the strongest depth cue for sites and landscapes.
- Keep the building legible: put the medium around or behind it and say the building stays crisp.

| Medium | Phrase |
|---|---|
| Atrium haze | "fine haze hangs in the atrium, sun shafts from the clerestory drawn as crisp diagonal beams" |
| Valley mist | "morning mist pools in the valley below the cantilever, the far ridges fading in pale blue layers" |
| Steam | "steam rises from the thermal pool into cold air, catching the low backlight in glowing curls" |
| Site dust | "fine dust drifts through the construction site, sunbeams slanting between the scaffold lifts" |
| Snowfall | "light snowfall against the dark timber facade, flakes catching the warm window light as they pass" |
| Rain | "fine rain falls in slanting silver lines through the streetlight, the facade behind sharp and clear" |

---

## 10. Reflections and speculars

| Surface | Phrase |
|---|---|
| Curtain wall (parallax) | "the glass facade reflects the passing clouds and neighbouring towers, reflections sliding naturally as the camera tracks" |
| Glass at twilight | "as dusk deepens the reflections fade and the warm interior emerges through the glazing" |
| Still water | "mirror-still reflecting pool doubles the pavilion in perfect symmetry" |
| Wet ground | "rain-wet stone reflects the lamps as long vertical streaks of gold" |
| Polished metal | "a single bright glint travels along the stainless handrail as the camera rises" |
| Polished floor | "the polished concrete floor softly reflects the row of tall windows" |

Deakins found glass reflections hard to predict on Skyfall and shot wide coverage [V, BTL/ASC]. Describe reflections physically, tie them to camera motion, keep them slow [I].

---

## 11. Light changing during a shot

No documented second-level lighting-cue syntax exists for any of the three families [R gap]. Documented mechanisms:

| Model | Mechanism |
|---|---|
| FLUX 3 Video | Timestep beats `0.0–1.5s — ...`; two or three beats per 5 s; mark a hard cut where the angle changes [V]. Three or more plain `i2v` keyframes require `duration` [V]; send an explicit `duration` with `[seconds, image]` pins too (`auto` with pins is an open question) [I]. Detail: `03_flux_video.md` |
| Seedance 2.x | **2.0 / Fast / Mini:** exact timings are unstable (official guide), so write the light change as one chronological sentence ("the light then…, until…") and let the model pace it. **2.5:** coarse contiguous ranges such as `[0-3s]` at ~1 s granularity, allocating screen time rather than pinning frames [V]. One camera position + one action + one atmosphere detail per beat; a changed shot description reads as a transition [R]. Detail: `01_seedance.md` §8 |
| Kling 4.0 | Labelled multi-shot with durations; keyframes interpolate between pinned compositions [V]. Detail: `02_kling.md` |

Patterns for one continuous take [I]:

| Event | Phrase |
|---|---|
| Cloud shadows | "large cloud shadows drift slowly across the hillside and over the facade, the building alternating between bright sun and soft shade" |
| Sun patch | "a rectangle of sunlight slowly travels across the oak floor and climbs the far wall" |
| Day to dusk | "time-lapse from late afternoon to blue hour: shadows lengthen and turn blue, the sky deepens to cobalt, interior lights warm on floor by floor" |
| Lights on (bracket form for Seedance 2.5, Kling and FLUX beats; on Seedance 2.0 write it as one sentence) | "[0-3s] blue-hour facade, interiors in soft shadow; [3-6s] warm lights come on floor by floor from the ground up; [6-8s] the tower fully glowing like a lantern against deep blue sky" |
| Storm break | "a gap opens in the clouds and a shaft of warm sun sweeps across the plaza, lighting the white stone" |
| Fog lifting | "morning fog slowly thins, the tower emerging from soft grey into full crisp detail" |
| Sunrise | "first sun touches the top of the tower, the line of golden light descending steadily down the facade" |

Rules:
- One light event per shot; pair a big light change with a locked or very slow camera [I].
- Big change = first+last frame with identical camera; the prompt describes only the transition [I]. Kling (via Runware): make the last frame an edit of the first to keep framing and light consistent [V]; render both from the same scene file and camera [I].
- Locked plate: "static camera on a tripod, perfectly still frame; light, shadows and clouds move across the building."
- Give every change a pace word: slowly, steadily, gradually, floor by floor.

---

## 12. Cinematographers as prompt phrases

Name the observable choice; a name alone gives the model nothing to draw [I].

| Who | Approach (evidence) | Phrase bank |
|---|---|---|
| Roger Deakins | Motivated sources, often one or a few large soft ones [R]; composition and movement before lighting [V, AC 2004]; moving sunlight, caustics and architectural silhouettes in BR2049 [V, ASC]; Skyfall LED-lit, strong blue, reflections through glass [V] | "a single soft source from the high window, motivated and believable"; "moving caustic light across a concrete box"; "silhouette against a bright opening, the room in quiet shadow"; "one bold colour field dominating the frame" |
| Emmanuel Lubezki | The Revenant almost entirely sun, moon and fire [R]; natural light rule on The Tree of Life [R]; backlight and twilight [R] | "backlit by the low sun, a soft flare blooming at the edge of frame"; "lit by the open sky alone"; "wide-lens continuous drift through the rooms" |
| Greig Fraser | Dune: hard sun and open shade; interiors lit by bounce down shafts [R]; controllable "sun" rig for clean shafts [R, 2026]; Giedi Prime in black and white [R]; futuristic Brutalism meets Mesopotamia [R] | "massive brutalist walls, light arriving as bounced glow down deep shafts"; "a sharp clean blade of sun cuts across the dim hall"; "hard desert sun with cool open shade"; "monochrome high-contrast sun on raw concrete" |
| Hoyte van Hoytema | Naturalistic light, IMAX/65mm, 65mm B&W stock, synced interactive light (Oppenheimer) [R] | "large-format clarity, fine detail resolving across the whole facade"; "naturalistic daylight"; "interactive firelight flickering across the stone" |
| Vittorio Storaro | Light and colour as meaning; colour progression across a film [R] | "the palette moves from cool dawn blue to warm amber noon"; "deep orange interior warmth against violet dusk" |
| Gordon Willis | Top light, deep shadow, underexposure [R] | "top light only, rich deep shadows, mass defined by darkness" |

| Director | Tendency (evidence) | Phrase |
|---|---|---|
| Denis Villeneuve | Monumental scale, minimal palettes, monoliths, tiny figures [I]; Dune: Part Two IMAX-certified cameras, ~40 min in 1.43:1 [R] | "a lone figure, tiny at the base of a vast, sheer, solid-walled concrete monolith, pale haze, restrained ochre-and-grey palette, the frame holding still and patient" |
| Christopher Nolan | Practical photography, IMAX/65mm, verticality [R/I] | "large-format IMAX-style clarity, towering vertical frame, practical daylight, the camera rising steadily up the facade" |
| James Cameron | Layered depth, water light, bioluminescent night [I, filmography only] | "deep layered depth from foreground fronds to distant towers, rippling caustics on the pool walls, soft bioluminescent glow along the paths" |

Full director profiles: `06_directors_and_styles.md`.

---

## 13. Architectural photographers translated for motion

| Who | Approach (evidence) | Motion phrase |
|---|---|---|
| Hélène Binet | Analogue, mostly B&W; light and shadow as subject; fragments that invite imagining the whole; repeat visits for light; criticises images "too perfect" to enter [V, Dezeen 2024; Phaidon 2012] | "a slow glide along a curved concrete edge, half the form in deep shadow, light describing a single fragment"; "black-and-white film, rich silver tones, shadow as material" |
| Iwan Baan | Documentary; people and context; aerials; works with the light he finds [R] | "high aerial view placing the building in its dense neighbourhood, residents crossing the plaza, market stalls, everyday afternoon light" |
| Julius Shulman | Balanced twilight exposures; staged figures; modernist horizontals [V secondary] | "Shulman-style twilight: low horizontal glass house, two figures in quiet conversation inside, city lights spread below, interior glow and dusk sky in balance" |
| Ezra Stoller | The single synoptic view; "Stollerized" (Philip Johnson); Fallingwater backlit by rising sun [R] | "a single definitive vantage, verticals perfectly parallel, crisp black-and-white tonality, the cantilevers backlit by early sun" |
| Hufton+Crow | Digital spontaneity catching light and human activity; retouching as important as shooting [R] | "sweeping white parametric curves against a deep blue sky, crisp highlights along the folds, a few figures walking the plaza for scale" |
| Fernando Guerra | Former architect; layers people and passers-by; photos as time capsules [R] | "a child running across the white courtyard, a neighbour cycling past in the foreground, the house bright in Atlantic sun" |
| Rory Gardiner | Medium-format film (Mamiya RZ67, Arca-Swiss); overcast, muted colour, texture; flat bluish post-sunset light [R] | "soft overcast light, muted earthy palette, fine medium-format film grain, quiet stillness, the texture of lime plaster and raw timber" |

---

## 14. Composition

### 14.1 Perspective systems

| System | Effect / when | Phrase |
|---|---|---|
| One-point symmetrical | Formal, ceremonial; axes, corridors, colonnades | "perfectly centred one-point perspective down the colonnade, vanishing point at the far doorway, mirrored symmetry" |
| Two-point corner | Two facades and volume; hero exteriors | "two-point corner view showing the long south facade and the short east return, a crisp vertical corner edge" |
| Three-point | Vertigo, power; purposeful break for towers, atria | "dramatic worm's-eye view up the tower, verticals converging boldly toward the sky" |
| Elevation, long lens | Graphic, flattened rhythm; screens, boards | "frontal elevation view on a long lens, the facade flattened into a precise graphic grid" |
| Axonometric-feel aerial | Explains plan and massing; masterplans | "high oblique aerial, the whole complex legible as a clear composition of volumes and courtyards" |

### 14.2 Corrected verticals

- Parallel verticals via shift lens or level camera are the architectural standard [V, multiple guides]; one guide suggests 1-2° residual convergence can feel natural [R].
- Default line for every architectural prompt (unless three-point drama is the intent): "camera held perfectly level, verticals straight and parallel, shift-lens look."
- In motion [I]: "level camera height throughout the move, verticals remain parallel as the camera tracks."

### 14.3 Horizon

| Placement | Effect | Phrase |
|---|---|---|
| Lower third | Sky-dominant; silhouette | "horizon in the lower third, a vast evolving sky above" |
| High | Ground-dominant; landscape, paving | "high horizon, the landscape and paving pattern filling the frame" |
| Centred | Mirror-like with water | "horizon centred, the pavilion and its reflection in perfect symmetry" |
| Eye level (~1.5-1.7 m) | Human experience; arch-viz default | "camera at standing eye height, horizon level" |

### 14.4 Lines, frames, layers

| Device | Phrase |
|---|---|
| Leading lines | "the paving joints and the long bench draw the eye toward the entrance" |
| Frame within frame | "framed through a deep stone portal, the sunlit courtyard beyond" |
| Depth layers | "soft-focus olive branches in the foreground, the white house sharp in the midground, hazy mountains behind" |
| Negative space | "the small pavilion placed low in the frame, a wide expanse of pale sky and calm water around it" |
| Scale figure | "a single figure in a dark coat at the base of the wall, giving the concrete its true monumental scale" |
| Rhythm | "the colonnade's repeating columns marching into depth, alternating light and shadow" |
| Diagonal | "a diagonal shadow line cuts the facade, adding tension to the calm grid" |
| Fragment (Binet) | "tight on the junction where timber meets stone, a single fragment of the curve in view" |

### 14.5 Purposeful rule-breaks [I]

| Convention | Break | Phrase |
|---|---|---|
| Parallel verticals | Three-point awe | "bold upward converging verticals for a sense of soaring height" |
| Thirds | Dead-centre monumentality | "dead-centre, rigorously symmetrical framing" |
| Whole building | Fragment for intimacy | "the corner and its shadow fill the frame, the rest of the building left to the imagination" |
| Balanced exposure | Silhouette for mass | "the building a dark silhouette against a bright dawn sky" |
| Eye level | Ground level / top-down abstraction | "camera at ground level, the paving texture rising in the foreground"; "top-down view turning the roofscape into an abstract pattern" |

### 14.6 Lens and depth of field [I]

| Focal (FF) | Feel | Phrase |
|---|---|---|
| 14-20mm | Expansive interiors | "wide 18mm interior view, deep space with straight verticals" |
| 24-35mm | Natural architectural standard | "35mm natural perspective" |
| 50mm | Human, intimate | "50mm human-eye view" |
| 85-200mm | Compression, facade pattern | "long-lens compression stacking the towers into a dense layered skyline" |
| Macro | Material detail | "macro view of the hand-thrown glazed tile, crazing and glaze pooling visible" |

- Default deep focus: "deep focus, everything crisp from foreground to horizon." Shallow focus only for detail studies: "shallow focus on the brass joint, the background softly blurred." BFL sets DOF per shot [V].
- FLUX: one framing term + one movement + one action; stacked camera terms reduce readability [V]. Camera vocabulary: `04_camera_language.md`.

---

## 15. Aspect ratios

| Ratio | Effect | Availability / compose for it |
|---|---|---|
| 2.39:1 scope | Epic horizontality, long facades, negative space | 21:9 (2.33:1) is the nearest native ratio where offered; letterbox in the edit. Lateral tracks: "wide anamorphic-style framing, the long low building stretched across the frame" |
| 1.43 / 1.90 IMAX | Height, immersion; Dune: Part Two ~40 min in 1.43 [R] | Native 1.43 generally unavailable; 4:3 is close where offered [I]. "tall immersive frame emphasising height" |
| 16:9 | Neutral default; competition films | All families |
| 9:16 | Towers, stairs, atria; social | Pedestal and crane moves, stacked layers: "vertical frame tracing the full height of the tower from plinth to crown" |
| 4:5 | Instagram portrait | Usually not native; generate 3:4 or 9:16 and crop, subject in a safe centre [I] |
| 1:1 | Object-like pavilions, details | "centred square composition, the pavilion as an object" |

- Exact enums, pixel sizes and host differences: `01_seedance.md`, `02_kling.md`, `03_flux_video.md`. On image-led workflows the ratio often follows the input frame, and some modes accept only `adaptive`/`auto`; check before setting a ratio.
- Compose the prompt for the ratio: 21:9 wants lateral movement and horizontal bands; 9:16 wants vertical movement and stacked depth [I].
- Render I2V and keyframe sources at the delivery ratio so the model never reframes.

---

## 16. Composition through a camera move

A shot is a changing composition: design opening and closing frames as two intentional compositions, then describe the path [I]. This matches first+last-frame and keyframe workflows on all three families [V].

| Pattern | Start → end | Phrase |
|---|---|---|
| Threshold reveal | Dark portal → bright symmetrical courtyard | "the camera glides forward through the dim stone portal into the sunlit courtyard, ending on a centred symmetrical view of the fountain" |
| Detail to context | Macro texture → two-point hero | "begins tight on the board-marked concrete in raking light, then pulls back steadily to reveal the whole building on the hillside" |
| Context to detail | Aerial → joint | "slow descending aerial from the valley to the timber entrance canopy, ending on the oak joinery" |
| Compression to expansion | Low corridor → double-height atrium | "tracking through the low timber corridor, the space opening upward into the bright double-height atrium" |
| Vertical ascent | Plinth → crown | "pedestal rise from the entrance figures up the fluted facade to the crown against a clear sky" |
| Parallax orbit | Lit face → shaded return | "a slow quarter-orbit around the corner, light shifting from the sunlit face to the shaded return, verticals straight throughout" |
| Lateral reveal | Foreground mask → layered building | "lateral track past dark cypress trunks in the foreground, revealing the white villa layered behind" |

Rules:
1. Both frames share geometry, materials and time of day, unless light change is the point; then the camera stays identical and only light changes [I].
2. Keep the implied path physically achievable: "walking-pace glide", "slow crane" [I].
3. Describe motion and light behaviour, not image content. Scenario's Seedance guide advises naming each image's role over re-describing it [R]; Kling treats the image as a layout anchor and asks how the scene evolves [R].
4. Multi-reference: one role per asset: "@Image1 is the building; @Image2 sets the materials; @Image3 sets the light and colour grade" [V pattern, Runware/fal for Seedance]. Lowest-index reference holds identity best, so the hero building is `@Image1` [V, Runware]. Tag syntax differs by host (`@Image1`, `@Image 1`, `[Image1]`, `<<<image_1>>>`): see `01_seedance.md`, `02_kling.md`. FLUX 3 Video has no reference-image input; BFL says Omni Reference is "available soon" [V].

---

## 17. Colour palettes and grading

| Look | Best for | Phrase |
|---|---|---|
| Natural / true-to-material | Client and competition work | "natural true-to-material colour, neutral whites, gentle filmic contrast" |
| Restrained | Gardiner, Scandinavian, Japanese minimalism | "restrained muted palette, soft desaturated earth tones, lifted gentle shadows" |
| Warm/cool split | Dusk, golden hour | "warm amber highlights, cool teal-blue shadows, balanced and natural" |
| Monochrome | Binet, Stoller, Giedi Prime | "black-and-white, rich silver-gelatin tonality, deep blacks and luminous whites" |
| Kodak Vision3 250D / 50D | Daylight exteriors | "shot on Kodak Vision3 250D 35mm film, fine grain, natural daylight colour" |
| Kodak Vision3 500T | Dusk, night, interiors | "Kodak 500T film look, warm practicals, cyan-leaning night shadows, gentle halation around lights" |
| Kodak Portra 400 | Lived-in residential | "Kodak Portra 400 palette, soft warm pastels, creamy highlights" |
| Fuji Eterna look | Overcast, concrete | "Fuji Eterna-style grade, low saturation, cool greens, soft contrast" |
| Fuji Velvia / Provia | Landscape-led sites | "Velvia-rich saturated sky blues and landscape greens" |
| Large-format clarity | Hero exteriors | "large-format clarity, ultra-fine grain, every joint resolved" |

- Film-stock names are look shorthand, not guaranteed emulation [I].
- BFL recommends named palette anchors ("amber, cream, walnut") and a grain level [V]. Derive anchors from materials: "palette of oxidised copper green, pale limestone, dark charred timber."
- Sequences: one global style/colour line identical in every shot; FLUX's schema treats "Style and color" as a global element [V]. Vary only the light state per shot; a Storaro-style arc is a planned per-shot light change on a fixed grade [I]. In Kling multi-shot, repeat lighting, environment and subject text at each shot change [R].

---

## 18. Model notes (light and composition only)

Limits and fields live in the model files. Correction to older research: Kling VIDEO 4.0 / 4.0 Flash exist (October 2026), Seedance 2.5 exists, FLUX 3 Video is on the BFL API with FLUX 3 Max on fal [V, see 01-03].

| Model | Exploit |
|---|---|
| Seedance 2.0 / Fast / Mini / 2.5 | Front-load subject and light; ~50-100 words, key visuals first; cutting below 100 words is debugging step one [R]. Light changes as one chronological sentence on 2.0, coarse `[0-3s]` ranges on 2.5 only (01 §8). First+last frame for light transitions [V mode]. 21:9 for scope. Role sentence per reference [V]. 2.5's longer takes suit slow walkthroughs with 4-6 beats [R]. |
| Kling VIDEO 4.0 / 4.0 Flash | Framework: Subject + Action + Setting + Camera + Lighting + Pacing + Sound, "Write the Prompt Like Shot Direction" [V]. Kling says negative instructions can increase errors; "Describe what you want to see directly" [V]. Name the lighting setup ("golden-hour backlight") [R]. I2V anchors layout: describe camera and light change [R]. Keyframes suit authored Blender/Enscape/D5/V-Ray stills [V]. Flash for cheap timing tests; it lacks start+last frames and multi-keyframes [V]. Use Section 19 stability lines for strict geometry [R, low-trust vendor claim]. |
| FLUX 3 Video / FLUX 3 Max | Formats: one-liner `[camera] shot of [subject] [action] in [environment]. [details]`, labelled fields (camera / subject+action / DOF / lighting+palette / motion / style), timestep beats [V]. One framing + one movement + one action [V]. Light per shot, palette anchors, grain [V]. Long prompts lock detail but over-stuffing hurts motion coherence [V]. Native BFL has no `negative_prompt` [V]: positive phrasing is the only control. |

---

## 19. Positive conversion table

Left column is explanation only. Only the right column goes into prompts.

| Failure / intent | Positive phrase |
|---|---|
| Warping buildings | "rigid, perfectly stable architecture, every line straight and true throughout the move" |
| Leaning verticals | "camera held level, verticals straight and parallel, shift-lens perspective" |
| Tilted horizon | "horizon perfectly level" |
| Flickering light | "steady, consistent light across every frame" |
| Exposure pumping | "exposure steady and even from the first frame to the last" |
| Shadow direction drifting | "the sun holds its position low in the west, shadows keeping one consistent direction throughout" |
| Competing suns / sourceless light | "a single dominant sun from camera-left, soft sky bounce filling the shadow side" |
| White balance shifting | "colour balance constant: warm sunlit faces and cool shaded faces held through the whole shot" |
| Morphing materials | "materials remain consistent: the same board-marked concrete and oiled oak from the first frame to the last" |
| Texture swimming | "textures stay crisp and fixed to their surfaces, locked in place as light moves across them" |
| Changing floor or window count | "the facade keeps its exact grid of twelve bays and four floors throughout, mullion spacing constant" |
| Plastic CG look | "photographic realism, natural material imperfections, subtle weathering, real-world light falloff" |
| Over-saturated HDR | "natural restrained colour, gentle contrast, highlights rolling off softly" |
| Blown windows | "balanced exposure, the view through the windows clearly visible" |
| Crushed shadows | "deep shadows holding rich visible detail" |
| Fake god rays | "a fine haze in the air makes the sunbeams from the high window visible as soft-edged diagonal shafts" |
| Fog hiding the building | "light haze in the distance, the building itself crisp and clear" |
| Frozen reflections | "reflections slide naturally across the glass with the camera's parallax" |
| Random flare | "clean optics, crisp contrast" (or "a single soft flare at the sun's position") |
| Jittery camera | "smooth, stabilised, gimbal-steady motion at a slow even pace" |
| Chaotic motion | "slow, deliberate, contemplative camera movement" |
| Unwanted people or cars | "a quiet empty plaza in early-morning stillness" |
| Clutter | "minimal uncluttered composition with generous open space" |
| Text or watermarks | "clean plain surfaces, blank facade panels" |
| Night reads as grey mush | "deep blue night sky, warm pools of light from the lanterns, crisp lit edges against dark ground" |
| Boiling grain | "fine, even film grain, stable from frame to frame" |

Some third-party Seedance guides use "no warped buildings" [R]; always use the right column. Kling 4.0 fal schemas have no `negative_prompt`, older Kling did [V, see 02]; FLUX has none [V]. Leave any negative field unused.

---

## 20. Example prompts

Durations and ratios sit inside current limits; confirm in the model files before submitting.

**A. Seedance 2.0 - T2V - 12 s - 21:9 - golden-hour brutalist exterior**
```text
Slow lateral dolly along a monumental board-marked concrete museum on a dry hillside. Low golden-hour sun rakes across the facade from the left at a grazing angle, pulling the timber-grain imprint and crisp tie-hole grid into sharp relief, long shadows stretching across the gravel forecourt. The shaded returns hold cool blue sky fill. A single figure in a dark coat walks along the base of the wall for scale. Camera at standing eye height, held level, verticals straight and parallel, rigid stable architecture throughout. 35mm natural perspective, deep focus, Kodak Vision3 250D look with fine grain, restrained ochre-and-grey palette. Sound: dry wind over gravel, slow footsteps.
```

**B. Seedance 2.0 - first+last frame (frames in fal `image_url` + `end_image_url` or Ark `first_frame` + `last_frame`; `@Image` tags belong to reference mode only, 01 §4) - 10 s - adaptive ratio - day-to-dusk lantern**
```text
One continuous shot from the first frame to the last. The camera holds perfectly still, tripod-steady. The light transitions smoothly from warm late-afternoon sun to deep blue hour: shadows lengthen and cool, the sky deepens to cobalt, and warm 2,700K interior lights come on floor by floor from the ground up until the timber tower glows like a lantern. The facade grid, materials and proportions stay exactly consistent. Exposure progresses steadily and evenly. Sound: evening birdsong fading into a distant city hum.
```

**C. Kling VIDEO 4.0 - I2V start frame - 10 s - ratio follows image - bathhouse shaft and caustics**
```text
Subject: a double-height bathhouse hall of honed limestone and oiled oak, a still thermal pool along its length.
Action: warm steam rises slowly from the water surface.
Setting: midwinter on a northern coast, low sun outside.
Camera: on a 24mm lens the camera glides forward at walking pace along the pool edge, level at standing eye height, verticals straight and parallel.
Lighting: a sharp clean shaft of low winter sun cuts diagonally through the steam from a high slot window, its edges crisp, droplets drifting through the beam; rippling caustic light from the pool dances across the limestone ceiling; the walls fall off into soft deep shadow that holds texture.
Pacing: slow and contemplative, one continuous take; limestone and oak stay crisp and fixed to their surfaces as the light moves.
Sound: soft water lapping, a distant drip echoing in the hall.
```

**D. FLUX 3 Video - T2V - 8 s - 16:9 - Binet fragment study**
```text
Close tracking shot on a 50mm lens, the curved edge of a board-formed concrete wall gliding past very slowly at a steady creep, a tight fragment of the curve filling the frame. Low raking sun from behind the wall throws a sharp crescent of shadow across the surface, every shutter-board mark drawn as a fine shadow line. Shallow depth of field on the edge, the far curve falling softly out of focus. Black-and-white film, rich silver tonality, deep blacks, luminous whites, gentle even grain. Contemplative stillness. Sound: a soft wind brushing along the concrete.
```

**E. Seedance 2.5 - T2V - 10 s - 16:9 - Shulman twilight, locked-off**
```text
Static wide view on a 28mm lens, tripod-locked, of a low horizontal glass-and-steel house cantilevered over a canyon at blue hour, two-point corner composition. The interior glows warm and luminous, two figures seated in quiet conversation beside the glazing, a turquoise pool lit from within, city lights spread across the valley below. Interior, pool and dusk sky in perfect exposure balance, a thin warm band at the horizon. Verticals parallel, horizon level, rigid stable architecture. Subtle movement: the pool surface shimmering, city lights twinkling, a curtain stirring. Sound: crickets and a faint distant highway.
```

**F. FLUX 3 Video - T2V timestep beats - 9 s - 21:9 - threshold reveal and storm break, one take**
```text
0.0–3.0s — tracking shot moving forward along a dim narrow corridor of rough-sawn timber toward a tall bright opening, the walls softly lit by cool bounce.
3.0–6.0s — the camera passes through the threshold into a wide stone courtyard under slate-grey storm cloud, wet paving gleaming.
6.0–9.0s — a gap opens in the clouds and a shaft of warm sun sweeps across the courtyard, lighting the pale limestone facade against the dark sky; the camera settles on a centred one-point view of the far doorway.
Style and color: 24mm lens at standing eye height, walking-pace glide, photographic realism, natural restrained colour, palette of wet slate, pale limestone and warm timber, fine grain, level camera, rigid stable architecture. Sound: footsteps on timber turning to wet stone, rain easing to dripping eaves.
```

**G. Kling VIDEO 4.0 - T2V - 12 s - 9:16 - tower ascent**
```text
Vertical frame, 24mm lens held level. Slow steady pedestal rise from the granite plinth, where commuters cross in soft morning shade, up the full height of a fluted bronze-and-glass tower to its crown against a clear pale sky. Early sun strikes the upper floors first, a line of golden light descending the bronze fins; the curtain wall mirrors drifting clouds, reflections sliding naturally with the rise. Large-format clarity, every mullion resolved, mullion spacing constant, verticals straight and parallel throughout. Sound: morning footsteps and a soft rising wind.
```

**H. Seedance 2.0 - multi-reference, 3 images - 12 s - 16:9 - overcast courtyard house**
```text
@Image1 is the building: hold its massing, openings and courtyard proportions exactly. @Image2 sets the materials: chalky limewash with hand-trowelled undulations, raw oak shutters, terracotta floor tiles. @Image3 sets the light and colour grade. Slow gentle push-in at walking pace on a 35mm lens, level at standing eye height, toward the courtyard under soft overcast light, true material colour, the terracotta darkened by recent rain. A linen curtain moves slightly in the breeze. Muted earthy palette, medium-format film feel, soft contrast, deep focus, quiet stillness. Sound: light rain dripping from the eaves.
```

**I. Kling VIDEO 4.0 - T2V - 15 s - 21:9 - polar-twilight bathhouse on a fjord**
```text
Subject: a low timber bathhouse of charred larch cladding with a long glazed band, set on granite rocks at the edge of a still fjord.
Action: steam drifts from an outdoor pool and curls up past the glazing.
Setting: midday polar twilight in December, snow on the rocks and on the mountains across the water.
Camera: slow lateral track on a 35mm lens along the shore at standing eye height, horizon level, verticals straight, rigid stable architecture.
Lighting: a long rose-and-cobalt horizon band over the fjord, snow bouncing soft blue light into the timber soffits, interiors glowing amber 2,700K through the glazing, the steam catching the warm window light.
Pacing: calm and patient, one continuous take; the charred larch texture stays crisp and fixed through the move.
Sound: still water lapping on rock, a soft wind, faint muffled voices from inside.
```

**J. FLUX 3 Video - T2V - 10 s - 16:9 - rain-wet civic plaza at blue hour**
```text
Slow push-in shot on a 35mm lens at standing eye height, a civic library across a rain-wet granite plaza at blue hour. Fine rain falls in silver lines through the lamp light; warm 3,000K light from the double-height reading room spills across the paving, reflected in long gold streaks that slide with the camera's parallax. The precast facade holds a crisp grid of slim fins, each fin edged by cool skylight. Deep focus, wide dynamic range with the bright glazing and dark plaza both holding detail. Palette of deep cobalt, wet charcoal and amber, fine even grain, level camera. Sound: soft rain hissing on stone, distant traffic.
```

---

## Sources

Models: https://docs.byteplus.com/docs/ModelArk/2291680 · https://docs.byteplus.com/en/docs/modelark/seedance-2-5-prompt-guide · https://docs.bfl.ai/guides/prompting_video_text_to_video · https://docs.bfl.ai/guides/prompting_video_camera_terms · https://the-decoder.com/black-forest-labs-makes-flux-3-video-generally-available-and-claims-it-beats-seedance-2-0/ · https://kling.ai/blog/kling-ai-prompt-guide · https://fal.ai/learn/tools/seedance-2-0-prompting-guide · https://www.mindstudio.ai/blog/timeline-prompting-seedance-2-cinematic-ai-video-2 · https://help.scenario.com/articles/7140699840-seedance-2-0-the-complete-guide · https://lumalabs.ai/learning-center/articles/flux-3-complete-guide · https://technode.com/2026/07/31/bytedance-launches-seedance-2-5-video-generation-model/ · https://rendair.ai/blog/tools-top-5-runway-alternatives-for-architects-designers · Kling 4.0 and reference-syntax sources: `02_kling.md`, `01_seedance.md`

Cinematographers and directors: https://theasc.com/articles/deakins-blade-runner-2049 · https://theasc.com/blog/the-film-book/sicario-interview-with-roger-deakins-asc-bsc · https://theasc.com/articles/skyfall-mi6-under-siege · https://www.btlnews.com/awards/contender-director-of-photography-roger-deakins-skyfall/ · https://theasc.com/articles/dune-fear-is-the-mind-killer · https://www.yahoo.com/entertainment/dune-cinematographer-greig-fraser-making-172034470.html · https://www.newsshooter.com/2026/03/13/how-greig-fraser-acs-asc-created-the-epic-dune-sun-with-creamsource-vortex/ · https://www.imax.com/md/news/dune-experience-up-to-40-percent-more-picture-only-in-select-imax-theatres · https://www.videomaker.com/videonews/2015/12/epic-western-the-revenant-shot-using-only-natural-light/ · https://britishcinematographer.co.uk/emmanuel-lubezki-amc-asc-the-tree-of-life/ · https://britishcinematographer.co.uk/hoyte-van-hoytema-asc-nsc-fsf-oppenheimer/ · https://cinephiliabeyond.org/writing-light-vittorio-storaro-1992/ · https://nofilmschool.com/2016/11/gordon-willis-the-godfather · https://inverse.com/entertainment/dune-2-gladiator-fight-black-white-giedi-prime-denis-villeneuve-greig-fraser-interview · https://theasc.com/articles/christopher-nolan-on-oppenheimer · https://filmlocal.com/?p=1446849

Photographers: https://www.dezeen.com/2024/09/18/helene-binet-photography-interview/ · https://staging2.phaidon.com/agenda/photography/articles/2012/december/06/ten-questions-for-photographer-helene-binet · https://www.vitra.com/en-us/magazine/details/moments-in-architecture · https://www.yatzer.com/yatzerpedia/rory-gardiner · https://fstoppers.com/the-incredible-history-and-craftsmanship-behind-architectures-most-famous-photographs · https://www.architectmagazine.com/design/q-and-a-with-architecture-photographer-iwan-baan_o/ · https://en.wikipedia.org/wiki/Ezra_Stoller · https://www.dezeen.com/2015/04/12/nick-hufton-allan-crow-interview-architectural-photography-digital/amp/ · https://domusweb.it/en/architecture/gallery/2019/02/07/interview-with-architectural-photographer-ferando-guerra.html · https://architizer.com/blog/?p=7081

Light physics and composition: https://www.timeanddate.com/astronomy/blue-hour.html · https://sunrise-sunset.org/glossary · https://photoephemeris.com/articles/architectural-photography-fixing-converging-verticals · https://apalmanac.com/architecture/powerful-compositional-tool-one-point-perspective-1547
