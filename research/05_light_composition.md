# Lighting and Composition for Cinematic Architectural Imagery in Motion: Research Brief for SEEDANCE_PROMPT_EXPERT

**Evidence labels.** VERIFIED means confirmed from a primary source (official docs, the practitioner's own words in a first-party interview, or ASC/AC text read directly). REPORTED means it comes from a secondary source (press, vendor blogs, reviews or search summaries of interviews). INFERRED means it is synthesis or a craft convention, not attributed to a source. Physical facts such as sun angles and Kelvin values are standard reference values and are approximate.

**Hard rule reminder.** Every phrase in this brief that is meant for a prompt is written as a positive description. Section 15 is a conversion table for turning unwanted outcomes into wanted states.

---

## 0. Model reality check (lighting and composition relevance only)

| User's name | What actually exists (as of 2026-11-02) | Status | Notes relevant to light and composition |
|---|---|---|---|
| Seedance 2.0 | Dreamina Seedance 2.0 and 2.0 Fast (`dreamina-seedance-2-0-260128`, `dreamina-seedance-2-0-fast-260128`) | VERIFIED (BytePlus ModelArk docs, via search snippet) | Supports first-frame I2V, first+last-frame I2V, video extension, audio generation, draft mode and returning the last frame. BytePlus lists 480p/720p and six aspect ratios from 21:9 to 9:16. fal.ai lists 720p/1080p and 4–15 s or "auto" (REPORTED). Example prompts refer to images as "[Image 1]". The Dreamina UI uses @Image1/@Video1 role tags (REPORTED). |
| Newer Seedance | Dreamina Seedance 2.5 | VERIFIED that it exists (a BytePlus "Seedance 2.5 prompt guide" page, last updated 2026-10-16) | REPORTED specs: 30 s single generation and up to 50 multimodal references. Resolution claims conflict (4K at launch vs 720p/1080p on platforms). The page body could not be extracted, so check the guide directly. |
| "Kling 4" | No Kling 4 found. Latest is Kling 3.0 family (Video 3.0, Video 3.0 Omni, 3.0 Turbo) | REPORTED (Kuaishou press release Feb 2026; fal.ai guide) | Up to 15 s, multi-shot storyboards up to 6 shots, native audio. 4K announced Apr 2026 (REPORTED). Kling's blog lists the prompt components as subject, action, setting, camera language, lighting and mood. I2V treats the image as an "anchor" for layout. |
| "FLUX 3 video" | FLUX 3 Video from Black Forest Labs, announced 2026-07-23, generally available on the BFL API about 2026-08-04/05 | VERIFIED (docs.bfl.ai prompting pages) + REPORTED (The Decoder: modes, 20 s, HD/Full HD, audio) | BFL docs ask for light quality per shot, named palette anchors and one framing + one movement + one action. The docs document no negative-prompt feature. Modes are T2V, I2V, keyframes and continuation (REPORTED). BFL's roadmap lists "reference capabilities" as future (REPORTED), so multi-reference is not confirmed. |

**Shared prompting lesson across all three (VERIFIED for BFL and Kling, REPORTED for Seedance):** name physical light sources and their behaviour. Generic labels like "cinematic lighting" are reported to give flat, plastic results. Several Seedance guides call lighting one of the highest-leverage prompt elements (REPORTED).

---

## 1. A grammar for prompting light

Every lighting description in a prompt should answer six questions. Write them as one or two sentences, not a keyword list. BFL and Kling both say they prefer scene direction to noun lists (VERIFIED/REPORTED).

1. **Source.** What emits the light: sun, overcast sky, north sky, skylight, wall washer, pendant, fire, water reflection.
2. **Direction.** Where it comes from relative to the facade or camera: raking from the left, backlight from behind the tower, top light from an oculus.
3. **Quality.** Hard (small or distant source, crisp shadow edge) or soft (large source, gradual falloff).
4. **Colour.** Warm amber, neutral white, cool blue, or a Kelvin value (Section 3).
5. **Contrast and exposure intent.** Deep shadows holding detail, bright high-key, or highlights rolling off gently.
6. **Behaviour over time.** Static, drifting cloud shadow, a sun shaft travelling across the floor, interiors warming on at dusk.

**Template phrase (INFERRED, model-agnostic):**
> "Low late-afternoon sun rakes across the facade from the left at a grazing angle, hard-edged shadows stretch long across the board-marked concrete, warm 3,200K light against a cool blue-shadow side, deep shadows holding visible texture."

**Motivated light rule (craft convention; Deakins is the exemplar, REPORTED).** Every light in the frame should have a plausible source the viewer could point to. For generative models this means always naming the source. "Warm light spills from the double-height glazing onto the terrace" works better than "warm lighting".

**One dominant source.** Fraser's and Lubezki's practice both lean on one readable key (sun or sky) plus bounce (REPORTED). Generative models also handle one clear key direction more coherently than several competing ones (INFERRED from BFL's "one framing, one movement" guidance). Phrase it as: "a single dominant sun from camera-left with soft sky bounce filling the shadow side."

---

## 2. Natural light conditions: what they reveal and how to prompt them

| Condition | Approx. sun / sky state | Approx. colour | Shadow character | What it does to architecture | Positive prompt phrasing |
|---|---|---|---|---|---|
| Golden hour | Sun roughly 6° above to 4° below horizon (definitions vary) | 2,500–3,500K direct sun | Very long, warm-edged, low | Rakes across texture and turns stone, brick and timber warm. Sets a warm sunlit face against a cool shadowed face | "low golden-hour sun skimming the facade, long raking shadows, honey-warm light on the brick, cool blue fill in the shadowed returns" |
| Blue hour | Sun roughly 4–8° below horizon (timeanddate). Overlaps civil (0–6°) and nautical (6–12°) twilight | Sky about 9,000K+ | Shadowless, ambient | Even sky light. Interior lighting becomes the key. The classic "interior glow vs dusk sky" balance | "deep blue-hour sky, interiors glowing warm 2,700K through floor-to-ceiling glazing, the facade evenly lit by soft cobalt skylight, interior and exterior exposures in balance" |
| Civil-twilight afterglow | Sun just set | Warm horizon band grading to blue zenith | Very soft | Silhouettes rooflines. Glass reflects the gradient | "rooflines silhouetted against a peach-to-indigo afterglow, the glass curtain wall mirroring the gradient sky" |
| Overcast diffuse | Full cloud deck | 6,000–7,500K | Soft or almost none | Shows true material colour and fine detail evenly. Rory Gardiner's signature (REPORTED). Good for timber, render and muted palettes | "soft overcast daylight wrapping the building evenly, true material colour, gentle tonal gradation across the limestone, quiet muted palette" |
| Hard midday | Sun high (e.g. ~62° at London midsummer noon) | ~5,500K | Short, black, crisp, vertical | Shows depth through deep reveals, cantilever undersides and brise-soleil shadow patterns. Flattens horizontal surfaces. Fraser's Arrakis look uses hard sun and open shade (REPORTED) | "high midday sun carving crisp graphic shadows beneath the deep cantilever, brise-soleil casting sharp striped shadow patterns across the facade, bright open-shade interiors" |
| Low winter sun | Low noon sun (e.g. ~15° at London winter solstice) | 3,500–4,500K even at noon | Long all day | Raking light at any hour. Long shadows of trees across facades. Shafts reach deep into interiors | "pale low winter sun at midday, long blue shadows across frosted grass, sunlight reaching deep into the room in long golden rectangles" |
| North light | Indirect sky from the pole-facing side | Cool, ~7,000–10,000K (varies) | Very soft, directional | The painter's and studio light. Even, cool and shows texture well. Typical of sawtooth roofs and north clerestories | "cool, even north light from the sawtooth roof lights falling softly across the workshop floor, crisp but gentle modelling on the plaster walls" |
| Polar twilight / polar night (~68°N, e.g. Lofoten, roughly early Dec–early Jan) | Sun stays just below horizon. Long civil/nautical twilight at midday | Blue-violet with pink horizon band | Shadowless | Hours of blue-hour-like light. Snow amplifies it. Warm interiors read strongly | "midday polar twilight, long rose-and-cobalt horizon band over the fjord, snow reflecting soft blue light onto the timber cladding, interiors glowing amber" |
| Midnight sun (high latitudes, roughly late May–mid July) | Sun circles low around the horizon | Warm, low | Long, rotating | Golden-hour light lasting for hours from northern azimuths | "low midnight sun grazing the shoreline from the north, warm light lingering on the weathered timber" |
| Fog / mist / haze | Water droplets or particulates | Neutral to cool, takes on the source colour | Softens and reduces contrast with distance | Separates depth planes (atmospheric perspective). Simplifies a building to silhouette and mass. Makes light shafts visible | "morning fog layering the valley, the tower dissolving into soft grey at its upper floors, each receding plane paler than the one before" |
| Rain | Overcast plus wet surfaces | Cool | Soft, with mirror reflections | Wet surfaces darken and saturate (stone, timber, asphalt). Specular reflections of lights. Puddle mirrors | "steady rain, wet granite paving darkened and gleaming, warm window light reflected in long streaks across the plaza, raindrops rippling the puddles" |
| Snow | Bright diffuse with high-albedo ground bounce | Cool, ~7,000K+ | Soft, up-lit | Snow acts as a giant reflector that fills soffits and undersides. Shows rooflines and horizontals | "fresh snow bouncing soft cool light up into the timber soffits, crisp white rooflines, quiet blue shadows on the snowfield" |
| Storm light | Dark cloud mass with a gap of direct sun | Warm sun against slate sky | Hard key against dark ground | The most dramatic: a sunlit building against a near-black sky | "a break in the storm: shaft of warm sun striking the white concrete volume against a bruised slate-grey sky, wet ground glistening" |

**Sun angle cheat sheet (standard formula, approximate):** noon sun elevation ≈ 90° − latitude + solar declination. Declination ranges from +23.4° (June solstice) to −23.4° (December solstice). Use it to keep prompts physically plausible, for example a London winter scene with "low sun even at noon".

---

## 3. Colour temperature reference (Kelvin)

| Source | Approx. K | Prompt phrasing |
|---|---|---|
| Candle / fire | 1,800–1,900K | "flickering candle-warm 1,900K glow" |
| Sodium street lamp | ~2,000–2,200K | "sodium-orange streetlight" |
| Warm-white residential LED / incandescent | 2,700K | "warm 2,700K interior glow" |
| Architectural warm white | 3,000K | "3,000K warm-white cove lighting" |
| Tungsten film balance | 3,200K | "tungsten-warm" |
| Neutral white | 4,000K | "neutral 4,000K linear lighting" |
| Direct sun, mid-morning / mid-afternoon | ~5,000K | "clean late-morning sun" |
| Photographic daylight | 5,500–5,600K | "neutral daylight" |
| Overcast sky | 6,000–7,500K | "cool overcast daylight" |
| Open shade / north sky | 7,000–10,000K | "cool blue open shade" |
| Blue-hour sky | 9,000–12,000K+ | "deep cobalt blue-hour sky" |

**Warm/cool contrast is the architectural default (INFERRED, widely practised):** a warm key against cool fill or ambient. Twilight shots work best with a warm interior (2,700–3,000K) against a cool sky (~9,000K+), which is the Shulman look. Daylight shots work with warm sunlit faces and cool sky-lit shadow faces.

---

## 4. Direction: front, side, back and top light on facades and materials

| Direction | Reads as | Best for | Prompt phrasing |
|---|---|---|---|
| Front light (sun behind camera) | Flat, documentary, shows colour, hides texture | Colour-led facades, signage, mosaic, painted render | "even frontal sunlight showing the full glazed-tile colour" |
| Three-quarter / side light | Modelled, dimensional. One lit and one shaded face (two-point perspective works especially well) | Most hero exteriors | "three-quarter sun lighting the south face while the east face falls into soft blue shadow, crisp edge where the planes meet" |
| Raking / grazing light (light nearly parallel to the surface, roughly 5–20°) | Exaggerates relief. Every board mark, mortar joint and chisel line casts a shadow | Board-marked concrete, rammed earth, brick, rough stone, timber grain, corrugated metal, textured render | "grazing sunlight skims the rammed-earth wall at a shallow angle, every compacted stratum casting a fine shadow line" |
| Backlight / contre-jour | Silhouette, rim light, glowing translucency, flare, visible atmosphere | Thin profiles, perforated screens, foliage, translucent materials (onyx, polycarbonate, fabric, alabaster), fins | "low backlight behind the timber fins, each fin edged in a bright rim, warm light glowing through the perforated brass screen" |
| Top light | Monumental, sacred, moody. Deep eye sockets in figures (Willis) | Atria, galleries, chapels, light wells, oculi | "a single oculus pours a shaft of top light onto the stone floor, the walls falling off into deep shadow" |
| Under light / uplight | Theatrical, night-time, monumental | Colonnades, trees, textured walls at night | "narrow-beam uplights grazing the travertine columns from the base, light fading softly toward the soffit" |

### Material x light pairing table (for materiality-led prompts)

| Material | Light that reveals it best | Detail words to add | Positive prompt phrasing |
|---|---|---|---|
| Board-marked / béton brut concrete | Raking low sun; grazing wall-washer | tie-holes, timber grain imprint, lift lines, aggregate | "low sun rakes the board-marked concrete, revealing the timber grain imprint, crisp tie-hole grid and subtle lift lines" |
| Polished / precast concrete | Soft side light; specular from sky | satin sheen, crisp arrises, chamfers | "soft skylight glides across the satin precast panels, crisp chamfered edges catching a thin highlight" |
| Brick | Raking light; golden hour | recessed mortar joints, colour variation, bond pattern | "golden raking light picks out the deep-recessed mortar joints and the varied iron-red tones of the Flemish-bond brickwork" |
| Natural stone (travertine, limestone, granite) | Raking for rough; soft for honed | voids, veining, fossils, flame-textured, split-face | "warm side light reveals the open pores of the travertine and its soft honey veining" |
| Timber (CLT, glulam, shou sugi ban, oak) | Warm low light; overcast for colour | grain, end-grain, charred alligator texture, silvering | "warm late light glows across the oiled oak, grain flowing visibly along each board, silvered larch cladding soft in the shadowed face" |
| Weathering steel (Corten) | Warm side or backlight | rust bloom, patina gradient, laser-cut edges | "low sun warms the Corten panels to deep rust orange, the patina mottled and velvety" |
| Glass (curtain wall, fritted, channel glass) | Twilight; backlight; reflection angles | mullion rhythm, reflections, frit dots, translucency | "the curtain wall mirrors the drifting clouds, slim mullions in a precise vertical rhythm, interiors faintly visible behind the reflection" |
| Metal (anodised aluminium, zinc, stainless, mesh) | Specular from low sun; moving camera | brushed grain, standing seams, mesh moiré | "sun glints along the zinc standing seams as the camera moves, brushed-aluminium fins shifting from silver to bronze" |
| Render / plaster / limewash | Soft overcast; grazing for texture | trowel marks, hand-applied undulation | "soft grazing light reveals the gentle hand-trowelled undulations of the limewashed walls" |
| Terrazzo / polished floors | Low reflected window light | aggregate chips, reflections of openings | "window light pools across the polished terrazzo, reflecting the bright openings in soft elongated shapes" |
| Water features | Low sun; top light; dark surroundings | caustics, ripples, mirror stillness | "a still reflecting pool mirrors the colonnade perfectly; a breeze sends slow ripples through the reflection" |
| Landscape / planting | Backlight | translucent leaves, rim-lit grasses | "backlit ornamental grasses glow gold, seed heads haloed against the dark facade" |

---

## 5. Daylit interiors

| Phenomenon | Mechanism | Prompt phrasing |
|---|---|---|
| Light shafts (god rays) | Direct sun through an opening plus airborne particles. Visible only with haze, dust or steam | "a slanted shaft of sunlight cuts through the dusty air from the high window, its edges crisp, dust motes drifting slowly through the beam" |
| Clerestory light | High glazing washes ceilings and upper walls, so the floor plane stays calmer | "clerestory windows wash the timber ceiling in soft daylight, the light gradating gently down the white walls" |
| Skylight / roof light | Top light. Moving sun patches across walls | "a rooflight throws a sharp rectangle of sun that slides slowly down the plaster wall" |
| Light wells and indirect shafts | Sun bounces down a shaft into deep spaces. Fraser describes Dune's Arrakeen interiors as bounce light arriving through shafts, with no direct window light (REPORTED; ASC/Yahoo interview) | "sun-heated light bounces down a deep stone light well, filling the room with warm, sourcey, directional glow" |
| Bounce / fill | Sunlit floor or wall reflects coloured fill. Sand-coloured bounce screens set Arrakis's fill colour (REPORTED, VFX supervisor) | "sunlight striking the pale oak floor bounces warm fill up onto the ceiling" |
| Water caustics | Sunlight refracted by a moving water surface makes dancing net patterns. Deakins built moving caustic light in Wallace's concrete-box office in BR2049 from an architectural reference that used water on the ceiling (VERIFIED, ASC) | "rippling caustic light from the reflecting pool dances across the concrete ceiling in slow shimmering patterns" |
| Moving sunlight in windowless spaces | Deakins wanted BR2049's monolithic interiors to feel like moving sunlight, using moving light patterns on severe sets (VERIFIED, ASC) | "slow-moving bands of sunlight travel across the monolithic stone walls as if clouds were passing above" |
| Screens / jali / mashrabiya / perforated skins | Patterned shadow cast into the room. Dune drew on jali screens (REPORTED) | "sun filters through the carved jali screen, casting a lace of light across the floor and the figure crossing it" |
| Window light and silhouette | Bright opening against a dark interior. Deakins shaped a BR2049 silhouette as much through the architecture as through lighting (VERIFIED, ASC) | "the figure stands as a crisp silhouette against the tall bright window, the room around them in deep, quiet shadow" |

---

## 6. Artificial architectural lighting and practicals

| Type | What it looks like | Prompt phrasing |
|---|---|---|
| Warm interior glow at dusk | Lit rooms read as lanterns. Floor plates stack as warm bands | "every floor glows warm 2,700K, the tower reading as a stack of lantern-lit bands against the blue sky" |
| Cove lighting | Hidden linear source washing a ceiling or wall | "concealed 3,000K cove lighting washes the vaulted ceiling in a soft even glow" |
| Wall grazing / wall washing | Fixture close to the wall at a steep angle; reveals texture | "linear grazers at the base of the stone wall pull every chisel mark into sharp relief" |
| Uplights / in-ground | Columns, trees, colonnades lit from below | "in-ground uplights lift the colonnade out of the night, each column crowned in soft falloff" |
| Downlights / pendants | Pools of light; rhythm | "a rhythm of warm pools from slim pendants along the dining table" |
| Linear / slot lighting | Graphic lines in ceilings and handrails | "a crisp slot of light traces the stair handrail" |
| Practicals (lamps, screens, signage, fire) | Visible sources that motivate the scene's light | "a fireplace and two brass reading lamps provide the room's only light, warm and low" |
| Facade media / LED | Coloured illumination. In Skyfall's Shanghai scene LED screens provided almost all the light, and glass layers gave the reflections (VERIFIED, ASC/BTL) | "a vast blue LED display behind multiple glass layers lights the empty office floor, reflections stacking in the panes" |

**The Shulman twilight balance (VERIFIED from a secondary account of his technique, Fstoppers):** For the Kaufmann House, Shulman made separate exposures for sky, interior and pool on one sheet of film over about 45 minutes. For Case Study House #22 he used flash plus a multi-minute exposure to register the city lights, hiding the flash reflection behind a beam. The generative-prompt equivalent is to ask for the balanced state directly:
> "dusk exposure in perfect balance: luminous warm interior, glowing turquoise pool, deep blue sky with the last warm band at the horizon, every zone holding detail."

---

## 7. Contrast, exposure and mood

| Contrast intent | Key:fill (approx.) | Architectural use | Prompt phrasing |
|---|---|---|---|
| Low / soft | ~2:1 | Overcast, Gardiner-style calm, interiors | "soft low-contrast light, gentle gradations, shadows open and luminous" |
| Moderate | ~4:1 | Most hero shots | "clear modelling between sunlit and shaded faces, shadows rich yet detailed" |
| High / graphic | 8:1+ | Midday modernism, brutalism, Fraser's hard sun | "bold high-contrast sun, inky graphic shadows with crisp edges" |
| Low-key | Mostly shadow | Willis-style (top light, unlit eye sockets, underexposure; REPORTED); Binet's shadow-led images | "low-key, mostly in deep shadow, a single top light defining the stone volume" |
| High-key | Mostly bright | Gallery, healthcare, white minimalism | "bright airy high-key interior, soft white light bouncing everywhere" |

**Gordon Willis (REPORTED):** top light, a refusal to light the eyes of the main figure, and underexposure. Conrad Hall nicknamed him the "Prince of Darkness". **Architectural translation:** let top-lit volumes fall into deep, rich shadow and trust the darkness to carry mass.
> "overhead light only, the hall's lower walls dissolving into velvety darkness."

**Highlight handling (FLUX docs pattern, VERIFIED):** BFL's own schema example asks for high dynamic range keeping both highlights and shadow detail. Prompt phrasing: "wide dynamic range, bright sky and dark interior both holding detail."

---

## 8. Atmospherics and volumetrics

- Volumetrics need a medium: haze, dust, steam, mist, smoke, pollen, rain or snow. Always name the medium and the beam source together (INFERRED; physics).
- **Atmospheric perspective:** distance reads as lighter and cooler. This is the most effective depth cue for large sites and landscapes.
- **Useful phrasings:**
  - "fine haze hangs in the atrium, sun shafts from the clerestory drawn as crisp diagonal beams"
  - "morning mist pools in the valley below the cantilever, the far ridges fading in pale blue layers"
  - "steam rises from the thermal pool into cold air, catching the low backlight in glowing curls"
  - "fine dust drifts through the construction site, sun beams slanting between the scaffold lifts"
  - "light snowfall against the dark timber facade, flakes catching the warm window light as they pass"

---

## 9. Reflections and specular highlights

| Surface | Behaviour | Prompt phrasing |
|---|---|---|
| Curtain wall glass | Mirrors sky and context. Reflection shifts as the camera moves (parallax) | "the glass facade reflects the passing clouds and neighbouring towers, reflections sliding naturally as the camera tracks" |
| Glass at twilight | Interior shows through as exterior light drops | "as dusk deepens the reflections fade and the warm interior emerges through the glazing" |
| Still water | Perfect mirror, symmetry partner | "mirror-still reflecting pool doubles the pavilion in perfect symmetry" |
| Wet ground | Elongated streak reflections of lights | "rain-wet stone reflects the lamps as long vertical streaks of gold" |
| Polished metal | Moving glints, crisp highlights | "a single bright glint travels along the stainless handrail as the camera rises" |
| Polished floors | Soft reflections of openings | "the polished concrete floor softly reflects the row of tall windows" |

**Deakins on Skyfall (VERIFIED via BTL/ASC):** reflections in glass were hard to predict, so they shot wide coverage. For AI video, keep reflections physically described and slow-moving (INFERRED).

---

## 10. Light changing during a shot

The research found no documented second-level lighting-cue syntax for Seedance, Kling or FLUX (REPORTED gap). What is documented:

- FLUX 3 supports **timestep prompting** with time-ranged beats. BFL recommends about 2–3 beats for 5 s and marking a hard cut when the angle changes (VERIFIED).
- Seedance practitioner guides use bracketed timestamps. They recommend 2–3 beats per 5 s and one camera position, one action and one atmosphere detail per beat. Seedance is reported to treat a change in shot description as a transition (REPORTED).
- Kling 3.0 multi-shot uses labelled shots with durations (REPORTED).

**Recommended patterns (INFERRED, keep within one continuous take):**

| Light event | Prompt pattern |
|---|---|
| Cloud shadows | "large cloud shadows drift slowly across the hillside and over the facade, the building alternating between bright sun and soft shade" |
| Sun-patch travel (interior) | "a rectangle of sunlight slowly travels across the oak floor and climbs the far wall" |
| Day-to-dusk time-lapse | "time-lapse from late afternoon to blue hour: shadows lengthen and turn blue, the sky deepens to cobalt, interior lights warm on floor by floor" |
| Lights switching on | "[0–3s] blue-hour facade, interiors dim; [3–6s] warm lights come on floor by floor from the ground up; [6–8s] fully glowing lantern against deep blue sky" |
| Storm break | "a gap opens in the clouds and a shaft of warm sun sweeps across the plaza, lighting the white stone" |
| Fog lifting | "morning fog slowly thins, the tower emerging from soft grey to full crisp detail" |
| Sunrise reveal | "first sun touches the top of the tower, the line of golden light descending steadily down the facade" |

**First+last-frame advantage (INFERRED):** for big lighting changes, a first frame at golden hour and a last frame at blue hour, with the same camera position, gives the model both endpoints. The prompt then only needs to describe the transition: "the light transitions smoothly from warm late sun to deep blue dusk while the camera holds perfectly steady."

---

## 11. Cinematographers: approaches translated for architecture

| Cinematographer | Approach (evidence) | Architectural translation | Positive phrase bank |
|---|---|---|---|
| **Roger Deakins** | Motivated, believable sources; often a few large soft sources or a single source (REPORTED). Composition and camera movement prioritised over lighting (VERIFIED, AC 2004). Moving sunlight and water caustics in BR2049's monolithic interiors; silhouettes made through architecture (VERIFIED, ASC). Skyfall: LED screens as nearly sole light, strong blue palette, reflections through glass (VERIFIED, BTL/ASC) | Monolithic concrete interiors lit by one moving, motivated source. Bold single-colour sequences. Silhouettes against glazing | "a single soft source from the high window, motivated and believable"; "moving caustic light across a concrete box"; "silhouette against a bright opening, the room in quiet shadow"; "one bold colour field dominating the frame" |
| **Emmanuel Lubezki** | Natural light; The Revenant shot almost entirely with sun, moon and fire, with locations studied repeatedly before shooting (REPORTED). Tree of Life rules prioritised natural light (REPORTED, single-sourced wording). Frequent backlight and twilight (REPORTED) | Real-sky light, backlit facades, dawn and dusk windows, immersive wide-lens moving takes through spaces | "backlit by the low sun, flare blooming softly at the edge of frame"; "natural sky light only, the building lit by the open sky"; "wide-lens continuous drift through the rooms" |
| **Greig Fraser** | Dune: hard sun and open shade outside; inside, fortress-like rock buildings with no direct window light, lit by bounce through shafts and light wells (REPORTED, ASC/Yahoo). Built a controllable "sun" rig for sharp, clean interior shafts (REPORTED, Newsshooter 2026). Giedi Prime in black and white (REPORTED). Cites futuristic Brutalism meeting Mesopotamian architecture (REPORTED, podcast) | Brutalist megastructures. Thick walls, light wells and slots. Harsh exteriors against cool shaded interiors | "massive brutalist walls, light arriving only as bounced glow down deep shafts"; "a sharp clean blade of sun cuts across the dim hall"; "hard desert sun with cool open shade"; "monochrome high-contrast sun on raw concrete" |
| **Hoyte van Hoytema** | Naturalistic lighting on Oppenheimer; IMAX and 65mm mix; prototype 65mm black-and-white stock; precisely synced interactive light (REPORTED, British Cinematographer/ASC) | Large-format clarity and fine resolving detail. Practical sources. Interactive light timed to events | "large-format clarity, fine detail resolving across the whole facade"; "naturalistic daylight"; "interactive firelight flickering across the stone" |
| **Vittorio Storaro** | Light and colour as meaning; colour progression across a film (REPORTED; his *Writing with Light* books) | A colour arc across a sequence of shots, e.g. cool dawn to warm noon to violet dusk for a building's day | "the sequence's palette moves from cool dawn blue to warm amber noon"; "colour as emotion: deep orange interior warmth against violet dusk" |
| **Gordon Willis** | Top light, deep shadow, underexposure, eyes unlit (REPORTED) | Top-lit halls, oculi, deep rich shadow, low-key interiors | "top light only, rich deep shadows, mass defined by darkness" |

### Directors named by the user (composition and light tendencies)

| Director | Tendency (evidence) | Architectural prompt translation |
|---|---|---|
| **Denis Villeneuve** | Monumental scale, minimal palettes, brutalist and monolithic forms, silence, tiny figures against vast structures (INFERRED from his films; Fraser/Vermette's Brutalism remarks REPORTED). Dune: Part Two shot fully with IMAX-certified cameras, about 40 min in 1.43:1 (REPORTED) | "a lone figure, tiny at the base of a vast windowless concrete monolith, pale haze, restrained ochre-and-grey palette, the frame holding still and patient" |
| **Christopher Nolan** | Practical photography, IMAX/65mm, verticality and scale (REPORTED/INFERRED) | "large-format IMAX-style clarity, towering vertical frame, practical daylight, the camera rising steadily up the facade" |
| **James Cameron** | Layered depth, water and underwater light, bioluminescent night palettes, immersive 3D-style foreground layering (INFERRED from filmography; not researched to primary sources here) | "deep layered depth from foreground fronds to distant towers, rippling underwater caustics on the pool walls, soft bioluminescent night glow along the landscape paths" |

---

## 12. Architectural photographers: approaches translated for motion

| Photographer | Approach (evidence) | Motion translation | Positive phrase bank |
|---|---|---|---|
| **Hélène Binet** | Analogue film, mostly black and white; light and shadow as the subject; fragments and partial views that invite imagining the whole; multiple visits for the right light. Has criticised contemporary images as too perfect to enter and uniform (VERIFIED, Dezeen 2024; Phaidon 2012) | Slow, close, fragmentary moves along a single surface or edge. Shadow-dominant | "a slow glide along a curved concrete edge, half the form in deep shadow, light describing only a fragment"; "black-and-white film, rich silver tones, shadow as material" |
| **Iwan Baan** | Documentary; people and context central; wide views showing life around the building; aerials; intuitive, not waiting for perfect light (REPORTED, Vitra/Architect/Dezeen) | Wide contextual aerials and tracking shots with everyday life in and around the building | "high aerial view placing the building in its dense neighbourhood, residents crossing the plaza, laundry and market stalls, everyday afternoon light" |
| **Julius Shulman** | Twilight exposures balanced across sky, interior and pool; staged figures; modernist horizontals (VERIFIED secondary, Fstoppers) | Locked-off or very slow dusk shots. Interiors glowing. Figures seated in conversation | "Shulman-style twilight: low horizontal glass house, two figures in quiet conversation inside, city lights spread below, interior glow and dusk sky in balance" |
| **Ezra Stoller** | The single synoptic view that gives the best insight into the building; "Stollerized" coined by Philip Johnson; Fallingwater images backlit by rising sun (REPORTED). Large-format precision (commonly reported, not verified here) | One perfectly chosen, perfectly corrected vantage held calmly. Crisp black-and-white | "a single definitive vantage, verticals perfectly parallel, crisp black-and-white tonality, the cantilevers backlit by early sun" |
| **Hufton+Crow** | Digital spontaneity catching light and human activity; slower composition training; retouching as important as shooting; described pre-digital work as staged (REPORTED, Dezeen/Arcspace) | Dynamic skies, sculptural sweeping forms, people as scale and motion | "sweeping white parametric curves against a deep blue sky, crisp highlights along the folds, a few figures for scale walking the plaza" |
| **Fernando Guerra (FG+SG)** | Former architect. Uninterested in purely descriptive images; layers people, dogs, passers-by; photos as time capsules; each building treated as an individual (REPORTED, Domus/Canon/ArchDaily) | Lived-in moments. Layered human activity across depth planes | "a child running across the white courtyard, a neighbour cycling past in the foreground, the house bright in Atlantic sun" |
| **Rory Gardiner** | Medium-format film (Mamiya RZ67, Arca-Swiss); soft overcast light, muted colour, textures; favours the flat bluish light after sundown (REPORTED, Architizer/Brick & Wonder) | Quiet, still, tactile. Overcast or post-sunset. Muted grade | "soft overcast light, muted earthy palette, fine medium-format film grain, quiet stillness, texture of lime plaster and raw timber" |

---

## 13. Composition

### 13.1 Perspective systems

| System | Effect | When | Positive prompt phrasing |
|---|---|---|---|
| One-point / symmetrical | Formal, monumental, ceremonial. Strongly directs the eye | Axes, corridors, colonnades, bridges, cathedrals, entrance sequences | "perfectly centred one-point perspective down the colonnade, vanishing point at the far doorway, mirrored symmetry" |
| Two-point (corner view) | Shows two facades and the volume. Dynamic yet stable | Hero exteriors, objects in landscape | "two-point corner view showing the long south facade and the short east return, crisp vertical corner edge" |
| Three-point (worm's or bird's-eye with converging verticals) | Vertigo, power, drama. A purposeful rule-break | Towers, atria, stair wells | "dramatic worm's-eye view up the tower, verticals converging boldly toward the sky" |
| Elevation / orthographic-feel (frontal, long lens) | Graphic, diagrammatic, flattened facade pattern | Facade rhythm, screens, competition boards | "frontal elevation view on a long lens, the facade flattened into a precise graphic grid" |
| Axonometric-feel aerial | Explains plan, massing and site | Masterplans, campuses | "high oblique aerial, the whole complex legible as a clear composition of volumes and courtyards" |

### 13.2 Corrected verticals

The architectural standard is parallel verticals, achieved with shift lenses or by keeping the camera level (VERIFIED as standard practice from multiple guides). One practitioner guide suggests a 1–2° residual convergence can feel more natural (REPORTED).

**Prompt phrasing:** "camera held perfectly level, verticals straight and parallel, architectural-photography perspective correction, shift-lens look."

**In motion (INFERRED):** "level camera height throughout the move, verticals remain parallel as the camera tracks."

### 13.3 Horizon placement

- Low horizon (lower third): sky-dominant, emphasises cloudscape and silhouette. "horizon in the lower third, vast evolving sky above."
- High horizon: ground-dominant, emphasises landscape, paving and plan. "high horizon, the landscape and paving pattern filling the frame."
- Centred horizon: formal, mirror-like. Pairs with reflecting water. "horizon centred, the pavilion and its reflection in perfect symmetry."
- Eye-level horizon (about 1.5–1.7 m camera): human experience; the arch-viz default. "camera at standing eye height, horizon level."

### 13.4 Lines, frames, layers

| Device | Prompt phrasing |
|---|---|
| Leading lines | "the paving joints and the long bench draw the eye toward the entrance" |
| Frames within frames | "framed through a deep stone portal, the sunlit courtyard beyond"; "viewed through the slot window, the sea a bright band" |
| Foreground / midground / background layering | "out-of-focus olive branches in the foreground, the white house in sharp midground, hazy mountains behind" |
| Negative space | "the small pavilion placed low in the frame, a wide expanse of pale sky and calm water around it" |
| Scale figures | "a single figure in a dark coat at the base of the wall, giving the concrete its true monumental scale" |
| Rhythm / repetition | "the colonnade's repeating columns marching into depth, alternating light and shadow" |
| Diagonals | "a diagonal shadow line cuts the facade, adding tension to the calm grid" |
| Fragment / detail framing (Binet) | "tight on the junction where timber meets stone, only a fragment of the curve visible" |

### 13.5 Rules and purposeful breaking (INFERRED, craft convention)

| Convention | Purposeful break | Prompt phrasing |
|---|---|---|
| Parallel verticals | Steep three-point for awe in towers | "bold upward converging verticals for a sense of soaring height" |
| Thirds placement | Dead-centre symmetry for monumentality | "dead-centre, rigorously symmetrical framing" |
| Whole building visible | Fragment for intimacy (Binet) | "only the corner and its shadow, the rest left to the imagination" |
| Balanced exposure | Deep silhouette for mass | "the building a dark silhouette against a bright dawn sky" |
| Eye-level | Ground-level or overhead for abstraction | "camera at ground level, the paving texture rising in the foreground"; "top-down view turning the roofscape into an abstract pattern" |

### 13.6 Lens feel for architecture (INFERRED; standard practice)

| Focal (FF equiv.) | Feel | Prompt phrasing |
|---|---|---|
| 14–20mm | Expansive interiors; exaggerated depth | "wide 18mm interior view, deep space with straight verticals" |
| 24–35mm | Natural architectural standard | "35mm natural perspective" |
| 50mm | Human, intimate | "50mm human-eye view" |
| 85–200mm | Compression, facade pattern, stacking | "long-lens compression stacking the towers into a dense layered skyline" |
| Macro | Material detail | "macro view of the hand-thrown glazed tile surface, crazing and glaze pooling visible" |

**Depth of field:** architecture usually needs a deep, sharp focus field ("deep focus, everything crisp from foreground to horizon"). Shallow DOF is for detail and material studies ("shallow focus on the brass joint, background softly blurred"). BFL docs set DOF per shot (VERIFIED).

---

## 14. Aspect ratios and their effect on architecture

| Ratio | Effect on architecture | Model support (check per model) | Prompt / workflow note |
|---|---|---|---|
| 2.39:1 (scope) | Epic horizontality, landscape and long facades, strong negative space, the Villeneuve/Deakins cinema feel | Seedance 2.0: 21:9 (2.33:1) is the nearest native option (BytePlus lists 21:9 to 9:16; VERIFIED snippet). Letterbox in edit for true 2.39 | "wide anamorphic-style framing, the long low building stretched across the frame" |
| 1.43:1 / 1.90:1 (IMAX) | Height and immersion, towers, atria, scale. Dune: Part Two used 1.43 for about 40 min (REPORTED) | Native 1.43 is generally unavailable. 4:3 (1.33) is close where offered (INFERRED) | "tall immersive frame emphasising height" |
| 16:9 | Neutral default; competition films, presentations | All three | Standard |
| 9:16 | Towers, stairs, atria, vertical facades; social | Seedance (VERIFIED), Kling (REPORTED), FLUX (check docs) | "vertical frame tracing the full height of the tower from plinth to crown" |
| 4:5 | Instagram portrait; balanced vertical | Usually not native. Generate 3:4 or 9:16 and crop (INFERRED) | Compose with a safe central area |
| 1:1 | Graphic, object-like; plans, pavilions, details | Seedance (likely among the six; check), Kling (REPORTED) | "centred square composition, the pavilion as an object" |

**Rule:** compose the prompt for the ratio. In 2.39/21:9, use lateral tracks and wide negative space. In 9:16, use vertical crane or pedestal moves and stacked layers (INFERRED).

---

## 15. Composition through a camera move: start frame to end frame

A video shot is a composition that changes. Design the opening and closing compositions as two intentional frames, then describe the path between them (INFERRED; it matches the first+last-frame workflow that Seedance supports, VERIFIED, and FLUX keyframes, REPORTED).

| Pattern | Start composition | End composition | Prompt phrasing |
|---|---|---|---|
| Threshold reveal | Tight dark frame-within-frame (portal) | Bright open courtyard, one-point symmetry | "the camera glides forward through the dim stone portal into the sunlit courtyard, ending on a centred symmetrical view of the fountain" |
| Detail to context | Macro material texture | Full two-point hero view | "begins tight on the board-marked concrete texture in raking light, then pulls back steadily to reveal the whole building on the hillside" |
| Context to detail | Wide aerial | Entrance or joint detail | "slow descending aerial from the valley to the timber entrance canopy, ending on the oak joinery" |
| Compression to expansion | Low ceiling, narrow corridor | Double-height atrium | "tracking through the low timber corridor, the space opening upward into the bright double-height atrium" |
| Vertical ascent | Plinth and figure at eye level | Crown against sky | "pedestal rise from the entrance figures up the fluted facade to the crown against a clear sky" |
| Parallax orbit | Corner A, one face lit | Corner B, the other face lit | "a slow quarter-orbit around the corner, light shifting from the sunlit face to the shaded return, verticals straight throughout" |
| Lateral reveal | Foreground element masks the building | Building fully visible, layered | "lateral track past dark cypress trunks in the foreground, revealing the white villa layered behind" |

**First+last-frame rules for architecture (INFERRED):**
1. Both frames should share the same building geometry, materials and time of day, unless the light change is the point. Then keep the camera identical and change only the light.
2. Keep the implied camera path physically achievable: a sensible distance and plausible speed ("walking-pace glide", "slow crane").
3. In the prompt, describe the motion and the light behaviour, not the image content. Scenario's Seedance guide advises against re-describing the uploaded image and recommends naming each image's role (REPORTED). Kling treats the image as an anchor and asks for how the scene evolves (REPORTED).
4. For multi-reference: assign roles explicitly, for example "[Image 1] is the first frame; [Image 2] supplies the facade material and colour; [Image 3] supplies the dusk lighting mood" (INFERRED; Seedance's API reportedly uses numbered image placeholders, the Dreamina UI uses @Image1).

---

## 16. Colour palettes and grading for architecture

| Look | Character | Best for | Positive prompt phrasing |
|---|---|---|---|
| Natural / true-to-material | Accurate colour, neutral whites, gentle contrast | Client and competition work | "natural, true-to-material colour, neutral whites, gentle filmic contrast" |
| Restrained / desaturated | Muted, calm, slightly lifted blacks | Gardiner-style, Scandinavian, Japanese minimalism | "restrained muted palette, soft desaturated earth tones, lifted gentle shadows" |
| Warm/cool split | Warm highlights, cool shadows | Dusk, golden hour | "warm amber highlights, cool teal-blue shadows, balanced and natural" |
| Monochrome | Tonal focus on form and shadow | Binet, Stoller, Fraser's Giedi Prime | "black-and-white, rich silver-gelatin tonality, deep blacks and luminous whites" |
| Kodak Vision3 250D / 50D | Fine grain, natural daylight colour, smooth highlight roll-off | Daylight exteriors | "shot on Kodak Vision3 250D 35mm film, fine grain, natural daylight colour" |
| Kodak Vision3 500T | Tungsten-balanced, rich night colour, visible grain | Dusk and night, interiors | "Kodak 500T film look, warm practicals, cyan-leaning night shadows, gentle halation around lights" |
| Kodak Portra 400 | Soft warm skin-friendly pastels, low contrast | Lived-in residential, people | "Kodak Portra 400 palette, soft warm pastels, creamy highlights" |
| Fuji Eterna (look) | Low-saturation, cool-green bias, cinematic flatness | Moody overcast, concrete | "Fuji Eterna-style grade, low saturation, cool greens, soft contrast" |
| Fuji Velvia / Provia (slide look) | Saturated, punchy skies and greens | Landscape-led sites | "Velvia-rich saturated sky blues and landscape greens" |
| Large-format clarity | Very fine grain, resolving detail | Hero exteriors (van Hoytema/IMAX feel) | "large-format clarity, ultra-fine grain, every joint resolved" |

Film-stock names are prompt shorthand for looks (INFERRED). Their effect is a model behaviour, not a guaranteed emulation. BFL docs recommend naming palette anchors (e.g. "amber, cream, walnut") and a grain level (VERIFIED). For architecture, material-derived palette anchors work well: "palette of oxidised copper green, pale limestone, dark charred timber."

**Sequence colour arcs (Storaro-inspired, INFERRED):** keep one global style line identical across shots for consistency, which FLUX's schema treats as a "Style and color" global element (VERIFIED). Vary only the light state per shot.

---

## 17. Positive-phrasing conversion table (for the skill's hard rule)

| Unwanted outcome | Positive phrasing that prevents it |
|---|---|
| Warping or bending buildings | "rigid, perfectly stable architecture, every line straight and true throughout the move" |
| Converging or leaning verticals | "camera held level, verticals straight and parallel, shift-lens perspective" |
| Tilted horizon | "horizon perfectly level" |
| Flickering light | "steady, consistent light across every frame" |
| Morphing materials | "materials remain consistent: the same board-marked concrete and oiled oak from the first frame to the last" |
| Extra floors or changing window count | "the facade keeps its exact grid of twelve bays and four floors throughout" |
| Plastic CG look | "photographic realism, natural material imperfections, subtle weathering, real-world light falloff" |
| Over-saturated HDR look | "natural, restrained colour, gentle contrast, highlights rolling off softly" |
| Blown-out windows | "balanced exposure, the view through the windows clearly visible" |
| Muddy, crushed shadows | "deep shadows holding rich visible detail" |
| Jittery camera | "smooth, stabilised, gimbal-steady motion at a slow even pace" |
| Unwanted people or cars | "quiet, empty plaza in early-morning stillness" |
| Crowded, cluttered frame | "minimal, uncluttered composition with generous open space" |
| Random lens flare | "clean optics, crisp contrast" (or "a single soft flare at the sun's position" when wanted) |
| Text or watermarks | "clean, unbranded surfaces" (INFERRED; BFL's own example uses an inline exclusion, which this skill replaces with positive phrasing) |
| Fast or chaotic motion | "slow, deliberate, contemplative camera movement" |
| Fog hiding the building | "light haze in the distance, the building itself crisp and clear" |

Note: some third-party Seedance guides recommend phrases like "no warped buildings" (REPORTED). The skill should always use the right-hand column instead. Kling's API has historically exposed a negative-prompt field (REPORTED/INFERRED). The skill leaves it unused by design.

---

## 18. Model-specific lighting and composition notes

- **Seedance 2.0 / 2.5.** Front-load subject and light. Practitioner guides suggest roughly 50–100 words with the most important visual elements first (REPORTED). Bracketed timeline beats for light changes (REPORTED). Use first+last frame for lighting transitions (VERIFIED mode). 21:9 for scope compositions (VERIFIED snippet). With multiple references, give each a role sentence. 2.5's 30 s length (REPORTED) suits slow single-take walkthroughs with 4–6 beats.
- **Kling 3.0.** Scene-direction prose (REPORTED). Name a lighting setup explicitly, e.g. "golden hour backlight" (REPORTED). The I2V image anchors layout, so describe camera motion plus environmental change (REPORTED). Multi-shot uses labelled shots with durations, up to 6 (REPORTED). One competitor vendor claims Kling holds strict architectural geometry less consistently than other tools (REPORTED, low-trust, commercial bias). Lean on the stability phrasing from Section 17.
- **FLUX 3 Video.** Three documented formats: a one-liner (`[camera] shot of [subject] [action] in [environment]. [details]`), labelled fields (camera / subject+action / DOF / lighting+palette / motion / style), and timestep beats (VERIFIED). One framing term + one movement + one action; stacked camera terms reduce readability (VERIFIED). Lighting per shot, palette anchors, grain (VERIFIED). Short prompts let the model choose; long prompts lock details, but over-stuffing hurts motion coherence (VERIFIED). Reference images beyond keyframes are not confirmed (REPORTED roadmap).

---

## 19. Example prompts (all positive phrasing)

**A. T2V, golden-hour brutalist exterior (Seedance / Kling / FLUX)**
> Slow lateral dolly along a monumental board-marked concrete museum on a dry hillside. Low golden-hour sun rakes across the facade from the left at a grazing angle, pulling the timber-grain imprint and crisp tie-hole grid into sharp relief, long shadows stretching across the gravel forecourt. The shaded returns hold cool blue sky fill. A single figure in a dark coat walks along the base of the wall for scale. Camera at standing eye height, held level, verticals straight and parallel, rigid stable architecture throughout. 35mm natural perspective, deep focus, Kodak Vision3 250D look with fine grain, restrained ochre-and-grey palette. 21:9.

**B. First+last frame, day-to-dusk lantern (Seedance 2.0)**
> [Image 1] is the first frame and [Image 2] is the last frame. The camera holds perfectly still on a tripod-steady composition. The light transitions smoothly from warm late-afternoon sun to deep blue hour: shadows lengthen and cool, the sky deepens to cobalt, and warm 2,700K interior lights come on floor by floor from the ground up until the timber tower glows like a lantern. The facade grid, materials and proportions stay exactly consistent. Steady, even exposure progression.

**C. Interior light shafts and caustics (I2V)**
> The camera glides forward at walking pace into the double-height stone bathhouse hall. A sharp, clean shaft of low winter sun cuts diagonally through warm steam from a high slot window, its edges crisp, droplets drifting slowly through the beam. Rippling caustic light from the thermal pool dances across the honed limestone ceiling. Walls fall off into soft, deep shadow that holds texture. Level camera, straight verticals, materials consistent with the reference image. Quiet, contemplative pace.

**D. Binet-style fragment study**
> Extremely slow glide along the curved edge of a concrete wall, tight framing showing only a fragment of the curve. Low raking sun from behind the wall throws a sharp crescent of shadow across the surface, every shutter-board mark drawn in fine shadow lines. Black-and-white film, rich silver tonality, deep blacks, luminous whites, gentle grain. Contemplative stillness.

**E. Shulman twilight, locked-off**
> Static wide view of a low, horizontal glass-and-steel house cantilevered over a canyon at blue hour. Interior glows warm and luminous, two figures seated in quiet conversation beside the glazing, a turquoise pool lit from within, the city lights spread across the valley below. Interior, pool and dusk sky in perfect exposure balance, a thin warm band at the horizon. Verticals parallel, horizon level, two-point corner composition. Subtle movement only: pool surface shimmering, city lights twinkling.

**F. Timestep, threshold reveal with storm break (FLUX 3 / Seedance)**
> [0–3s] Dim, narrow corridor of rough-sawn timber, camera gliding forward toward a tall bright opening, the walls softly lit by cool bounce. [3–6s] The camera passes through the threshold into a wide stone courtyard under slate-grey storm cloud; wet paving gleams. [6–9s] A gap opens in the clouds and a shaft of warm sun sweeps across the courtyard, lighting the pale limestone facade against the dark sky; the camera settles on a centred one-point view of the far doorway. Global style: photographic realism, natural restrained colour, fine grain, level camera, rigid stable architecture.

**G. Vertical 9:16 tower ascent (Nolan-scale)**
> Vertical frame. Steady pedestal rise from the granite plinth, where commuters cross in soft morning shade, up the full height of a fluted bronze-and-glass tower to its crown against a clear pale sky. Early sun strikes the upper floors first, a line of golden light descending the bronze fins; the curtain wall mirrors drifting clouds, reflections sliding naturally with the rise. Large-format clarity, every mullion resolved, verticals straight and parallel throughout.

**H. Gardiner-style overcast residential**
> Slow, gentle push-in toward a limewashed courtyard house under soft overcast light. True material colour: chalky white walls with hand-trowelled undulations, raw oak shutters, terracotta floor tiles darkened by recent rain. A linen curtain moves slightly in the breeze. Muted earthy palette, medium-format film feel, soft contrast, quiet stillness, deep focus.

---

## Sources

**Model documentation and coverage**
- BytePlus ModelArk, Seedance 2.0 docs (via search snippet): https://docs.byteplus.com/docs/ModelArk/2291680
- BytePlus Seedance 2.5 prompt guide page (title and date verified; body not extractable): https://docs.byteplus.com/en/docs/modelark/seedance-2-5-prompt-guide
- BytePlus Seedance 2.0 prompt guide page: https://docs.byteplus.com/en/docs/modelark/seedance-2-0-prompt-guide
- BFL FLUX 3 text-to-video prompting guide: https://docs.bfl.ai/guides/prompting_video_text_to_video
- BFL camera terms page: https://docs.bfl.ai/guides/prompting_video_camera_terms
- The Decoder, FLUX 3 Video general availability: https://the-decoder.com/black-forest-labs-makes-flux-3-video-generally-available-and-claims-it-beats-seedance-2-0/
- Digital Applied, FLUX 3 launch: https://www.digitalapplied.com/blog/flux-3-black-forest-labs-multimodal-launch
- Bernama, Kling AI 3.0 launch: https://web11.bernama.com/en/press/news.php?id=2520757
- howaiworks.ai, Kling versions: https://howaiworks.ai/models/kling
- fal.ai Kling 3.0 prompting guide: https://blog.fal.ai/kling-3-0-prompting-guide/
- Kling blog prompt guide: https://kling.ai/blog/kling-ai-prompt-guide
- fal.ai Seedance 2.0 prompting guide: https://fal.ai/learn/tools/seedance-2-0-prompting-guide
- MindStudio, Seedance timeline prompting: https://www.mindstudio.ai/blog/timeline-prompting-seedance-2-cinematic-ai-video-2
- Scenario Seedance 2.0 guide: https://help.scenario.com/articles/7140699840-seedance-2-0-the-complete-guide
- Luma, How to prompt Seedance 2.0: https://lumalabs.ai/learning-center/articles/how-to-prompt-seedance-2.0
- Luma, FLUX 3 guide: https://lumalabs.ai/learning-center/articles/flux-3-complete-guide
- TechNode, Seedance 2.5 launch: https://technode.com/2026/07/31/bytedance-launches-seedance-2-5-video-generation-model/
- Digital Applied, Seedance 2.5: https://www.digitalapplied.com/blog/seedance-2-5-bytedance-ai-video-model-2026
- Seedance.tv camera prompts: https://www.seedance.tv/blog/seedance-camera-movement-prompts-2026
- NemoVideo architecture prompts: https://www.nemovideo.com/prompts/architecture-prompts
- Rendair, Runway alternatives (Kling geometry claim): https://rendair.ai/blog/tools-top-5-runway-alternatives-for-architects-designers

**Cinematographers and directors**
- ASC, Deakins on Blade Runner 2049: https://theasc.com/articles/deakins-blade-runner-2049
- ASC, Sicario interview with Deakins: https://theasc.com/blog/the-film-book/sicario-interview-with-roger-deakins-asc-bsc
- ASC, Skyfall: https://theasc.com/articles/skyfall-mi6-under-siege
- BTL, Deakins on Skyfall: https://www.btlnews.com/awards/contender-director-of-photography-roger-deakins-skyfall/
- FilmLocal, Deakins style: https://filmlocal.com/?p=1446849
- ASC, Dune (Fraser): https://theasc.com/articles/dune-fear-is-the-mind-killer
- Yahoo/Variety, Fraser on Dune: https://www.yahoo.com/entertainment/dune-cinematographer-greig-fraser-making-172034470.html
- Newsshooter, Dune sun rig (2026): https://www.newsshooter.com/2026/03/13/how-greig-fraser-acs-asc-created-the-epic-dune-sun-with-creamsource-vortex/
- Inverse, Dune 2 black and white: https://inverse.com/entertainment/dune-2-gladiator-fight-black-white-giedi-prime-denis-villeneuve-greig-fraser-interview
- Art of the Shot podcast with Fraser and Vermette: https://www.everand.com/podcast/654396772/Chasing-Simplicity-with-Dune-s-DP-Greig-Fraser-ASC-ACS-Production-Designer-Patrice-Vermette
- IMAX, Dune expanded ratio: https://www.imax.com/md/news/dune-experience-up-to-40-percent-more-picture-only-in-select-imax-theatres
- Videomaker, The Revenant natural light: https://www.videomaker.com/videonews/2015/12/epic-western-the-revenant-shot-using-only-natural-light/
- Slashfilm, The Revenant: https://slashfilm.com/827956/every-day-on-the-revenant-set-was-a-race-against-time
- British Cinematographer, Lubezki on The Tree of Life: https://britishcinematographer.co.uk/emmanuel-lubezki-amc-asc-the-tree-of-life/
- British Cinematographer, van Hoytema on Oppenheimer: https://britishcinematographer.co.uk/hoyte-van-hoytema-asc-nsc-fsf-oppenheimer/
- ASC, Nolan on Oppenheimer: https://theasc.com/articles/christopher-nolan-on-oppenheimer
- Cinephilia & Beyond, Writing with Light (Storaro): https://cinephiliabeyond.org/writing-light-vittorio-storaro-1992/
- No Film School, Storaro: https://nofilmschool.com/2013/05/vittorio-storaro-dps-write-with-light
- No Film School, Gordon Willis: https://nofilmschool.com/2016/11/gordon-willis-the-godfather
- The Phoenix, Gordon Willis: https://blog.thephoenix.com/Boston/Movies/92993-Prince-of-darkness/
- Wikipedia, Gordon Willis: https://en.wikipedia.org/wiki/Gordon_Willis

**Architectural photographers**
- Dezeen, Binet interview (2024): https://www.dezeen.com/2024/09/18/helene-binet-photography-interview/
- Phaidon, Binet ten questions: https://staging2.phaidon.com/agenda/photography/articles/2012/december/06/ten-questions-for-photographer-helene-binet
- Fstoppers, Shulman techniques: https://fstoppers.com/the-incredible-history-and-craftsmanship-behind-architectures-most-famous-photographs
- Docomomo, Shulman obituary: https://www.docomomo-us.org/news/julius-shulman-photographer-of-modernist-california-architecture-dies-at-98
- Vitra, Iwan Baan: https://www.vitra.com/en-us/magazine/details/moments-in-architecture
- Architect magazine, Baan Q&A: https://www.architectmagazine.com/design/q-and-a-with-architecture-photographer-iwan-baan_o/
- Wikipedia, Ezra Stoller: https://en.wikipedia.org/wiki/Ezra_Stoller
- Yossi Milo, Stoller on Wright: https://yossimilo.com/press/69-ezra-stoller-captures-frank-lloyd-wrights-iconic-buildings/
- Dezeen, Hufton+Crow: https://www.dezeen.com/2015/04/12/nick-hufton-allan-crow-interview-architectural-photography-digital/amp/
- RIBAJ, Hufton+Crow in Baku: https://ribaj.com/buildings/voluptuous-curves-in-baku
- Domus, Fernando Guerra: https://domusweb.it/en/architecture/gallery/2019/02/07/interview-with-architectural-photographer-ferando-guerra.html
- Canon, Fernando Guerra: https://www.canon-europe.com/get-inspired/tips-and-techniques/effective-architectural-photography/
- Architizer, Rory Gardiner: https://architizer.com/blog/?p=7081
- Yatzer, Rory Gardiner: https://www.yatzer.com/yatzerpedia/rory-gardiner

**Light physics and composition practice**
- timeanddate, blue hour: https://www.timeanddate.com/astronomy/blue-hour.html
- sunrise-sunset.org, twilight glossary: https://sunrise-sunset.org/glossary
- Photo Ephemeris, fixing converging verticals: https://photoephemeris.com/articles/architectural-photography-fixing-converging-verticals
- APalmanac, one-point perspective: https://apalmanac.com/architecture/powerful-compositional-tool-one-point-perspective-1547