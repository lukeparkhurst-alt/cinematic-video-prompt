# Materiality, Detail and Arch-Viz Film Craft

Use this file when writing or diagnosing a prompt where architecture, a material, a construction detail or a building's light response is the subject: competition films, marketing films, interiors, landscape, detail inserts and macro shots.
It gives the shot grammar of architectural film, a materials encyclopedia of paste-ready positive clauses, the stability phrase bank and worked examples.
Model limits, IDs, parameters and reference syntax are canonical in `01_seedance.md`, `02_kling.md` and `03_flux_video.md`. Look them up there; this file only points to them.

Evidence key: **[V]** verified from a primary source · **[R]** reported by a secondary source · **[I]** inferred from arch-viz, photography and construction practice. Most craft and materials knowledge here is [I].

---

## 1. Ground rules for architectural prompts

1. **Architecture is the subject.** The building is rigid and photoreal in every frame. Only light, weather, water, planting, fabric and people move.
2. **One slow, motivated, single-axis camera move per clip.** All three model families give this advice (one camera move per clip, concrete nouns and verbs over mood adjectives, short clips for stability) [R/V]. It is also arch-viz practice: one move per shot, assembled in an edit.
3. **First frame by default for real projects.** Animate an approved, perspective-corrected render. Pure text-to-video lets the model re-solve the perspective grid every frame [R].
4. **Short generations, built into an edit.** Practitioners cut 4-6 s clips together. Warping tends to appear late in long generations [R]. Each model's own duration range is in its canonical file.
5. **Describe materials as systems.** Use material + finish + joint pattern/module + light behaviour + age in one clause (Section 7).
6. **Positive wording only inside prompts.** Every failure is prevented by describing the target state (Section 10). Where a host exposes a negative-prompt field (legacy Kling endpoints), leave it unauthored; see `02_kling.md` for the host default and which versions have the field. Seedance 2.x and FLUX 3 Video have no negative field [V] (`01_seedance.md`, `03_flux_video.md`).
7. **Audio defaults to diegetic location sound.** Leave the score to the edit (Section 3.3).
8. **Every sentence in a prompt changes visible pixels or audible sound.** Cut mood words that name a feeling ("calm", "serene", "tactile") and write the light, surface or motion that produces it.

---

## 2. Arch-viz film structure

No published industry standard fixes shot counts. The sequence below is consolidated from Studio Matrx course material, Autodesk University handouts, client briefs and observed practice [R/I].

### 2.1 Canonical shot order

| # | Shot | Edit length | Camera behaviour | Purpose | Generation note [I] |
|---|---|---|---|---|---|
| 1 | **Establishing aerial / context** | 6-10 s | High, slow drone drift or descending crane; long lens or wide lens at height; horizon level | Site, landscape, scale, climate | Generate 6-8 s. Slow lateral drift keeps parallax gentle. One clear massing read. |
| 2 | **Approach** | 5-8 s | Eye-level (1.5-1.7 m) gimbal walk or slow dolly along the path; building grows in frame | Arrival, anticipation, landscape threshold | Straight-line dolly forward. Name the ground surface (self-binding gravel, granite setts). |
| 3 | **Threshold / entrance** | 4-6 s | Slow push toward door, canopy or portal; bright outside to compressed shade | Compression before release | Pin the first frame on the entrance; a last frame can pin the doorway view. |
| 4 | **Interior reveal** | 6-10 s | Camera turns or tracks into the volume; dark to light, tight to open; hold at the end | The hero interior | Studio Matrx: delay the payoff and keep it out of the first frame. Hold about 2 s at the end. |
| 5 | **Interior sequence** | 4-8 s each, 2-5 shots | Slow lateral tracks, locked-off frames with life passing, gentle tilts up atria | Spatial flow, programme, daylight | Locked-off camera with moving light or people is the most stable form. |
| 6 | **Detail inserts** | 2-5 s each | Macro or close tracks across joints and textures; rack focus; light sweeping | Materiality, craft, tectonics | Very stable because geometry is simple. Showcase the material vocabulary here (Section 9). |
| 7 | **People / life** | 3-6 s | Static or slow-follow; figures crossing, sitting, children, cyclists | Inhabitation, social value | Figures mid-ground or soft focus; faces incidental. |
| 8 | **Dusk hero** | 8-12 s | Slow pull-back or lateral drift at blue hour; warm interior against cool sky | Emotional climax, poster frame | Pin first and last frame to the hero still. The final hold is the frame the film is remembered by. |
| 9 | **End card / resting frame** | 3-5 s | Locked-off, near-static | Settle, title | Generate the plate; add type in the edit. |

### 2.2 Running times [R/I]

| Film | Typical length |
|---|---|
| Competition teaser | 30-60 s |
| Full competition or marketing film | 90 s - 3 min |
| Single walkthrough sequence (Studio Matrx target) | 20-40 s |
| Real-estate AI pipeline (Segmind on Seedance 2.5) | Hero exterior 8-12 s; interior groups 10-15 s; amenity or twilight sequence about 15 s |

Plan the film as a shot list first, then write one prompt per shot. Keep camera height, lens family, speed and time of day consistent across shots unless the change is the point.

---

## 3. Pacing, cutting and sound

### 3.1 Speed curve [R, Studio Matrx]
- Start slow on the establishing shot, build gradually, peak at the reveal, then settle.
- Hold on important views. Keep speed, easing, camera height, lens and time of day consistent across the film.
- Every move needs a reason. Studio Matrx: "A camera that moves without a reason is just a screensaver."

### 3.2 Cuts [R]
- The plain cut is the default. Use dissolves only for deliberate shifts in time or place.
- A camera move through space must be physically possible against the plan. A cut is free of that constraint, so cut where the path would pass through a wall.
- Time-lapse light is a narrative device: Alex Roman combined camera movement, object movement and light movement, and used time-lapse to convey transitions in time [R, Filmnosis]. He preferred suggestion, showing the photographer only as silhouette, shadow and reflection.

### 3.3 Sound [I, with R/V notes]
- Architectural films usually carry a sparse piano, string or ambient-electronic score, cut on musical phrases (4- or 8-bar shot lengths). Under it sits layered sound design: footsteps on named surfaces, wind in grasses, water, distant city hush, room tone, door latches.
- With native-audio models, describe location sound positively in an `Audio:` sentence, e.g. "Audio: natural location ambience of wind through birch leaves and footsteps on gravel."
- Seedance and FLUX guides note that unspecified audio tends to come back scored [R/V]. A Segmind test reported music requests triggering audio-policy rejections [R]. Default to diegetic ambience and add the score in the edit.
- Match sound to material: gravel crunch, hollow timber deck, hard footfall on stone, rain patter on zinc, water trickle over a weir, soft room tone under plaster and linen.
- Per-model audio switches and bracket markers live in the canonical model files.

---

## 4. Motion vocabulary (positive phrasing)

| Move | Arch-viz use | Paste-ready phrase |
|---|---|---|
| Slow dolly in | Approach, threshold, reveal | "the camera dollies slowly and steadily forward at eye level along the central axis" |
| Slow lateral track | Façade rhythm, colonnades, interiors | "a smooth lateral tracking shot parallel to the façade, gliding left at walking pace" |
| Pedestal / crane up | Atria, tall façades, rising over a wall | "the camera rises vertically on a smooth crane move, verticals staying perfectly parallel" |
| Locked-off | Life, light change, detail | "locked-off tripod frame; only the light, leaves and people move" |
| Gentle pan | Panoramas, interiors (sparingly) | "a slow, even pan right across the room, horizon level" |
| Slow pull-back | Dusk hero, ending | "the camera eases backward in a slow, steady pull-out, revealing the full elevation" |
| Drone drift | Establishing | "a high, slow aerial drift across the valley, horizon level, building held in the lower third" |
| Rack focus | Detail inserts | "focus racks softly from the foreground timber joint to the courtyard beyond" |
| Gimbal walk | Human-scale approach | "a stabilised gimbal walk at 1.6 m eye height, smooth and weighted" |

**Risk ranking [R, Hailuo field notes]:** locked-off frames, tilts, gentle dollies and slow pans hold. Orbits, parallax sweeps, complex crane sweeps and fast pans cause most geometry "melting". Keep to one axis and use the words "slow" and "steady". Full camera grammar is in the camera reference file.

---

## 5. Studio reference points (borrow observable choices)

Translate a studio name into what the frame shows. Put the observable choices in the prompt; a studio name alone carries little.

| Studio | Observable choices to borrow | Evidence |
|---|---|---|
| **Alex Roman** (*The Third & The Seventh*, 2009) | Fully CG (3ds Max / V-Ray / After Effects), one author from modelling to music. Long lenses, shallow depth of field on details, handheld-feeling framing, time-lapse light, colour as the "thermometer" of style, surreal counterpoint to rational architecture. | [R] Filmnosis, Indigo forum |
| **MIR** (Bergen) | Images as emotions rather than stories. Grey northern skies, desaturated palettes, dominant landscape and weather, painterly natural settings, narrative in the background. | [R] designboom, Architizer, Kanto |
| **Luxigon** | Story-led, energetic, populated scenes; entourage as narrative (ArchDaily headline: "the era of powerful buildings and weak entourage is over"). | [R] Kanto, ArchDaily |
| **Squint/Opera** | Film production mixing visual communication and architecture; playful, immersive; works with BIG. | [R] ArchDaily, Archinect |
| **Brick Visual** | Photoreal-to-fantasy blends (Gelephu with BIG and Squint/Opera); poetic short animations, e.g. for Kengo Kuma. | [R] CGArchitect |
| **Factory Fifteen** | Bartlett-born; cinematic, editorial worlds; speculative urban narrative; stylised or photoreal per project. | [R] Funambulist |
| **DBOX** (New York) | High-end marketing films, directorial and story-first; 3D Awards-winning films. | [R] Chaos, CGArchitect podcast |
| **Binyan** (Melbourne) | Atmosphere of a design in photoreal detail (Paul Gannon); broadcast-grade commercials. | [R] Autodesk, Adobe |
| **Recent Spaces** (London) | Buildings viewed the way an architectural photographer would, moving away from fly-throughs. | [R] |
| **Spirit of Space** | Architectural film paired with custom music. | [R] |

"Plomp" could not be verified as a studio [unverified]. Ask the user for a URL before citing it.

Example translations [I]:
- *MIR-like:* "flat silver overcast sky, desaturated cool palette, the building small in a wide wet landscape of heather and rock, low cloud resting on the ridge."
- *Roman-like:* "long-lens close view, shallow depth of field, a sun patch travelling across the wall in accelerated time, a figure seen only as a shadow crossing the floor."

---

## 6. What makes architectural film read as photographic

Consolidated practice [I], supported by CGArchitect, Blender Guru's "Photorealism Explained" (glare, depth of field, chromatic aberration, barrel distortion) and RedShark on a Studio Aiko film (lens dirt, handheld camera and missed focus giving character) [R].

| Cue | Why it reads as real | Positive prompt phrase |
|---|---|---|
| Surface imperfection | Perfect surfaces read synthetic | "subtle weathering, faint water staining below sills, softly worn edges, honest patina of use" |
| Atmospheric depth | Real air holds haze and moisture | "light aerial haze softening the distant ridge, gentle atmospheric perspective" |
| Lens behaviour | Cameras have optics | "shot on a 35 mm cinema lens, gentle natural vignette, soft highlight bloom around the sun on glass, faint lateral colour fringing at frame edges" |
| Highlight roll-off | Film and sensors compress highlights softly | "highlights roll off smoothly, deep shadows retain detail, filmic tonal curve" |
| Grain | Breaks the clinical digital look | "fine 35 mm film grain, organic texture" |
| Motion blur | 180° shutter at 24 fps | "natural 24 fps motion cadence with soft motion blur on walking figures and moving leaves" |
| Organic motion | Nature keeps moving | "birch leaves trembling in a light breeze, long grasses swaying, sheer linen curtains breathing at the open window, ripples crossing the reflecting pool" |
| Imperfect light | Real skies vary | "broken cloud shadows drifting slowly across the façade" |
| Human scale | Entourage gives scale | "a few figures strolling slowly across the plaza, softly out of focus" |
| Weighted camera | Real rigs have inertia | "smooth, weighted camera with gentle easing in and out" |

**Calibrate every lens effect** with "faint", "subtle", "gentle" or "soft". Heavy bloom, fringing or vignette pushes the frame back toward CG.

---

## 7. The material clause

### 7.1 Formula [I]
Name **material + finish + joint pattern / module + light behaviour + age** in one clause.

> "pale honed travertine in long-format slabs with tight joints, warm grazing sun revealing its open pores, softly weathered at the base"

Add a dimension wherever the module matters (plank width, seam centres, mullion grid). Numbers anchor scale and rhythm.

### 7.2 Light-response axes (state at least two per hero material)

| Axis | Vocabulary |
|---|---|
| Roughness | matte · honed · satin · polished |
| Specularity | sharp mirror reflections ↔ broad soft sheen |
| Grain / pattern scale | reads at distance ↔ reads only at macro |
| Relief | revealed by raking light only. Raking light (oblique, near-parallel to the surface) lifts topography: raised areas catch light, recesses hold shadow [R, National Gallery, conservation literature] |
| Age | patina · staining · wear · weathering gradient (sheltered vs exposed) |

### 7.3 Light choice by material [I]
- **Relief materials** (board-marked concrete, rammed earth, lime plaster, riven slate, yakisugi, bush-hammered surfaces): low raking sun or grazing artificial light.
- **Specular materials** (metals, glass, polished stone, glazed tile): a moving camera or moving light so highlights travel; give them something to reflect (sky, trees, warm interior).
- **Translucent materials** (marble edges, channel glass, ETFE, PTFE, linen sheers): backlight or dusk interior glow.
- **Matte, colour-led materials** (limestone, terracotta, Corten): warm low sun for glow; overcast for true colour and soft shadow.

---

## 8. Materials encyclopedia

Each entry gives visual properties under light, detail vocabulary, behaviour in motion and paste-ready positive phrases. All [I] unless labelled.

### 8.1 Concrete

| Type | Visual / light behaviour | Detail vocabulary | In motion | Prompt phrase |
|---|---|---|---|---|
| **Board-formed (board-marked) in-situ** | Transferred timber grain, knots and plank lines; Douglas fir gives pronounced straight grain [R]. Raking light reveals ridges; overcast shows a soft tonal stripe. | Plank module 100-150 mm, form-tie holes on a regular grid (feature or plugged [R]), pour lines, crisp arrises, chamfered corners | Plank lines stay perfectly parallel as the camera tracks; grazing light rolls across the ridges. | "board-formed concrete with crisp Douglas fir grain imprinted in 120 mm horizontal planks, a precise grid of form-tie holes, warm low sun raking across the relief" |
| **Smooth fair-faced** | Pale grey, satin-matte, slight cloudiness and blush; soft reflections when wet. | Panel joints, cone holes (Ando-style grid), shadow-gap reveals | Very stable; soft gradients slide across panels. | "silky fair-faced concrete, pale warm grey with gentle cloudy tonal variation, a regular grid of cone tie holes, panel joints aligned perfectly" |
| **Bush-hammered** | Exposed aggregate, granular, light-absorbing, quartz sparkle; matte in every light. | Tooled margin (smooth 20-30 mm border), sharp arrises | Texture shimmers subtly at macro scale. | "bush-hammered concrete with exposed granite aggregate, a smooth tooled margin at every edge, matte and granular in soft side light" |
| **Ground / polished** | Terrazzo-like aggregate sections, reflective floor sheen. | Saw-cut control joints, brass divider strips | Window reflections glide across the floor as the camera dollies. | "ground and polished concrete floor revealing speckled aggregate, satin sheen carrying long soft reflections of the windows" |
| **Precast** | Uniform colour, sharp profiles, repetitive modules, acid-etched or sandblasted. | Open drained joints 10-20 mm, consistent panel module, fixing pockets | The rhythm must hold. | "precast acid-etched concrete panels in a strict repeating module, sharp 15 mm open joints casting thin shadow lines" |
| **Rammed earth** | Horizontal strata of ochre, sienna and umber lifts; slightly irregular; soft eroded texture. | Compaction layers 150-300 mm, formwork lift lines, lime-stabilised drip edges | Raking light reveals layered relief; sun warms the strata. | "rammed earth walls in warm ochre and sienna strata, each compacted layer slightly irregular, low evening sun deepening the horizontal bands" |

Weathering: "faint darker water staining beneath copings", "soft efflorescence bloom", "lichen speckling on north faces", "darkened rain-washed lower courses".

### 8.2 Stone

| Stone | Visual / light behaviour | Detail vocabulary | In motion | Prompt phrase |
|---|---|---|---|---|
| **Travertine** | Warm cream to honey, pitted pores. Vein-cut: linear striations. Cross-cut: cloudy, flowery figure. Filled: smooth. Unfilled: open pores holding shadow. | Long-format slabs, honed or tumbled, book-matched, open-jointed rainscreen | Pores sparkle with shadow under raking sun. | "vein-cut honed travertine in long horizontal slabs, open pores catching tiny shadows in warm raking sun, warm cream and honey tones" |
| **Limestone** | Soft buff, cream or grey, fine grain, often fossiliferous. Glows in low sun; cool and flat in overcast. UK examples: Portland, Bath, Clipsham [I]. | Ashlar coursing, drafted margins, sawn or fine-rubbed face, lime mortar 3-5 mm | Soft light gradients across a near-matte face. | "fine-grained buff limestone ashlar in precise coursing, tight lime mortar joints, glowing softly in late-afternoon sun" |
| **Granite** | Speckled crystalline, mica glints. Flamed: rough sparkle. Polished: deep mirror. | Flamed, honed, split-face; kerbs, setts; 3-6 mm joints | Mica glints twinkle as the camera moves. | "flamed silver-grey granite paving with tiny mica glints, crisp sawn edges" |
| **Slate** | Dark blue-grey to green-black, cleft riven surface, subtle sheen when wet. | Riven tiles, double-lap roof courses, copper nails, diminishing courses | Wet slate mirrors the sky; sheen rolls across riven planes. | "riven Welsh slate roof in diminishing courses, rain-darkened with a soft silvery sheen" |
| **Basalt** | Near-black, fine-grained, sometimes columnar. Honed: velvety. Flamed: grey-black. | Columnar jointing, honed slabs, water features | Dark satin mirror when wet. | "honed black basalt with a velvety matte surface, deepening to a dark satin mirror where water flows over it" |
| **Marble** | Translucent subsurface glow, dramatic veining (Calacatta, Carrara, Nero Marquina), polished or honed. | Book-matched slabs, mitred edges, 1 mm joints | Veins stay locked to the surface; light glows through thin edges. | "book-matched Calacatta marble with bold grey veining flowing continuously across mitred edges, soft translucent glow in diffused light" |

### 8.3 Brick

| Aspect | Vocabulary | Prompt phrase |
|---|---|---|
| Handmade / waterstruck | Irregular arrises, creased faces, colour variation (clinker, red, buff, grey), sandfaced | "handmade waterstruck brick with softly irregular arrises and warm variegated red and plum tones" |
| Glazed | Specular ceramic face, subtle wobble in reflections, colour depth | "glazed bricks in deep bottle green, each face catching its own slightly wavering reflection of the sky" |
| Bonds | Flemish (alternating headers and stretchers in each course), English (alternating header and stretcher courses), stretcher, stack, hit-and-miss / perforated (jali-like) | "Flemish bond brickwork with darker burnt headers forming a quiet diaper rhythm"; "perforated hit-and-miss brick screen casting a dappled grid of light onto the floor" |
| Mortar joints | Flush, recessed / raked (deep shadow lines), weather-struck, bucket-handle; lime (soft, pale) vs cement (grey, hard); 10 mm standard, 3 mm thin-joint | "deeply raked lime mortar joints drawing crisp horizontal shadow lines in raking light" |
| Details | Soldier courses, corbelling, brick-on-edge copings, dog-tooth, arched heads, pier rhythm | "corbelled brick cornice stepping outward course by course" |
| Motion | Course lines stay level and continuous; raking light during a lateral track animates every joint | "brick courses running perfectly level as the camera tracks, each mortar joint sharp and continuous" |

### 8.4 Timber

| Type | Visual / light behaviour | Detail vocabulary | Prompt phrase |
|---|---|---|---|
| **CLT** | Pale spruce, visible lamella edges at exposed slab edges, finger joints, warm diffused glow | Panel joints, exposed soffits, screw patterns, lamination layers | "exposed cross-laminated timber soffit in pale spruce, crisp panel joints, layered lamella edges visible at the slab edge, warm diffused daylight" |
| **Glulam** | Long laminated beams with parallel glue lines; curved members possible | Steel flitch plates, concealed dowels, knife plates, bolted shoes | "long glulam beams with fine parallel lamination lines, meeting the column through a concealed steel knife-plate connection" |
| **Shou sugi ban / yakisugi** | Charred cedar. Heavy char: deep "alligator" cracking, silvery-black iridescence. Light char brushed: black with raised grain. Oiled: satin black. | Vertical board-and-batten, open-jointed rainscreen | "yakisugi charred cedar cladding with deep alligator-cracked char, silvery-black iridescence where the sun grazes it" |
| **Oak** | Warm honey to grey; ray fleck (quarter-sawn); cathedral grain (crown-cut); oiled satin | Mortise and tenon, oak pegs, chamfers, fumed or smoked oak | "quarter-sawn white oak with silvery ray fleck, hand-oiled satin finish, softly chamfered edges" |
| **Larch / cedar cladding** | Fresh: orange-pink. Weathered: uneven silver-grey, darker under eaves, silver where rain-washed | Vertical boards, open joints 8-10 mm, battens, stainless fixings in line | "vertical Siberian larch boards weathered to soft silver-grey, warmer honey tones sheltered beneath the deep eave, stainless screws in neat lines" |
| **Shingles / shakes** | Overlapping, staggered butts, rich shadow texture, silvering | Coursing exposure, staggered joints, curved-roof wrapping | "hand-split cedar shingles in staggered courses, each butt casting a small shadow, weathered silver" |
| **Motion** | Grain runs continuously along members; warm gradients glide; slats create strong parallax rhythm in lateral tracks | | "slatted oak screen; the vertical battens stay evenly spaced as the camera glides past, light flickering softly between them" |

### 8.5 Metals

| Metal | Visual / light behaviour | Age and patina | Detail vocabulary | Prompt phrase |
|---|---|---|---|---|
| **Corten / weathering steel** | Matte, velvety, deep russet to chocolate ("testa di moro"). Early: patchy orange and blue-grey. Stable dark brown at about 12-18 months [R]. | Welds patina more slowly, giving uneven shading [R]; early rust run-off stains paving and concrete [R] | Folded plate, laser-cut perforations, plate thickness at edges, standing reveals | "matte Corten weathering steel in deep chocolate and rust tones, velvety oxidised surface, faint warm rust staining on the pale stone below" |
| **Zinc** | Natural: shiny, then uniform matt grey [R, VMZINC]. Pre-weathered: Quartz-Zinc mid-grey, Anthra-Zinc charcoal; Pigmento blue/green/red with grain showing through [R]. | Stable pre-weathered appearance | Standing seams (25 mm upstands at 430-600 mm centres), angled seams, flat-lock panels, interlocking shingles | "pre-weathered Quartz-Zinc standing-seam roof, soft mid-grey, crisp seams catching a thin highlight line in the low sun" |
| **Copper** | Bright: salmon-pink. Then russet and chestnut within months, chocolate over years, green verdigris after about 7-30 years by climate, bluer at the coast [R]. | Pre-patinated green and brown products exist [R] | Standing seam, shingles, flat-lock, domes, gutters | "copper cladding mellowed to deep chocolate brown with streaks of blue-green verdigris along the drip edges" |
| **Brass** | Warm gold; polished, brushed or darkened living finish | Fingerprints, handling wear | Handles, kick plates, edge trims, screens | "brushed brass door pull softly darkened by touch, warm specular glint as the light passes" |
| **Bronze** | Darker, chocolate to gold, statuary finish, rich depth | Deepens with age | Window frames, doors, fins | "slim bronze window frames with a deep statuary patina, soft warm highlights along each mullion" |
| **Anodised aluminium** | Satin, even, slightly metallic depth; champagne, bronze or natural silver | Stable | Extruded fins, mullion caps, cassette panels | "champagne anodised aluminium fins in a precise vertical rhythm, satin sheen rolling across them as the camera moves" |
| **Perforated / expanded mesh** | Semi-transparent by day, glowing veil at night; moiré risk | Stable | Perforation pattern, open-area gradient, folded edges | "perforated anodised aluminium screen with a graded perforation pattern, translucent by day, glowing softly from within at dusk" |

**Metals in motion [I]:** specular highlights sliding along seams and fins are the strongest cue that sells metal. Write highlights "rolling", "gliding" or "tracing a thin line" along edges. Fine regular perforations flicker; frame them at mid-distance or in soft focus and write "perforated screen seen at mid-distance, its pattern reading as a soft even texture".

### 8.6 Glass

| Type | Visual / light behaviour | Detail vocabulary | Prompt phrase |
|---|---|---|---|
| **Low-iron** | Water-white edges (green on standard float), high clarity, near-invisible in diffuse light | Structural silicone joints, glass fins, frameless corners | "low-iron glass with water-clear edges, frameless corner meeting in a hairline silicone joint" |
| **Curtain wall** | Mirror-like at oblique angles, transparent face-on (Fresnel); sky and tree reflections; slight pane-to-pane waviness (roller-wave distortion) sells realism | Mullion/transom grid (1.5 m module typical), pressure plates, caps, spandrel panels, unitised joints | "unitised curtain wall on a strict 1.5 m mullion grid, reflections of drifting clouds sliding across the panes, each pane with a faintly individual reflection" |
| **Fritted** | Ceramic dot or line patterns, gradient frit, softened reflections | Frit density gradient | "glass with a fine white ceramic frit gradient, dense at the top, fading to clear at eye level" |
| **Channel glass (U-glass)** | Translucent, milky, linear vertical channels; lantern at night | Channels about 260-330 mm, aluminium head and sill frames | "translucent channel glass in tall vertical profiles, diffusing daylight to a soft milky glow, glowing like a lantern at dusk" |
| **Interior glass** | Layered reflections inside and out, double images | Frameless partitions, slim steel glazing bars | "interior partitions of clear glass layering soft reflections of the courtyard over the room beyond" |

**Glass in motion [I]:** reflections move at the correct parallax rate: distant sky slowly, near trees faster. Write "reflections of the trees glide across the glass in step with the camera move". Mullion rhythm is the main stability risk: write "mullions perfectly vertical, evenly spaced and continuous from ground to parapet".

### 8.7 Render, plaster and reveals

| Material | Visual / detail | Prompt phrase |
|---|---|---|
| **Lime render / plaster** | Soft, chalky, slightly undulating, hand-trowelled marks, gentle mottling | "hand-trowelled lime plaster walls in warm chalk white, gentle undulations revealed by raking morning light" |
| **Tadelakt** | Polished, waterproof, satin, faint trowel marks | "satin tadelakt in soft terracotta, faint trowel marks glowing in candlelight" |
| **Clay plaster** | Earthy, matte, warm | "earthy clay plaster in warm umber, velvety matte, softly mottled in side light" |
| **Shadow gaps and reveals** | Recessed skirting, flush doors, frameless openings | "a crisp 10 mm shadow gap where the plaster wall meets the oak floor" |

### 8.8 Tile and ceramics

| Material | Visual / detail | Prompt phrase |
|---|---|---|
| **Zellige** | Handmade, uneven glaze pooling, each tile a slightly different reflection | "handmade zellige tiles in sea green, each glaze pooling unevenly so the wall shimmers with tiny individual reflections" |
| **Terracotta** | Matte, warm, worn at thresholds | "matte natural terracotta floor tiles in warm fired-clay tones, slightly worn at the threshold" |
| **Faience / glazed fins** | Glossy glazed ceramic, colour depth, specular edges | "glazed ceramic façade fins in deep cobalt, a bright highlight sliding down each fin as the camera tracks" |

Small tiles seen at distance are a flicker risk (Section 10.1). Show tile pattern close up; at distance describe it as an even field of colour.

### 8.9 Textiles

| Material | Visual / motion | Prompt phrase |
|---|---|---|
| Linen sheers | Translucent, breathe in a breeze, glow with backlight | "floor-to-ceiling linen sheers glowing with backlight and drifting gently in the breeze" |
| Wool bouclé | Looped, nubbly, soft shadow texture | "an oatmeal wool bouclé armchair, its looped texture catching soft window light" |
| Felt acoustic panels | Dense, matte, light-absorbing, crisp edges | "charcoal wool felt acoustic panels in a regular vertical module, deep matte surface" |
| Velvet | Directional pile, sheen shifts with angle | "deep green velvet banquette, its pile shifting from dark to silvery sheen as the camera moves" |

### 8.10 Membranes

| Material | Visual / light behaviour | Prompt phrase |
|---|---|---|
| ETFE cushions | Inflated, faint iridescent sheen, printed frit | "inflated ETFE cushions with a faint pearlescent sheen, softly translucent against the sky" |
| PTFE tensile fabric | Translucent white, luminous, taut curves | "taut white PTFE membrane canopy glowing with diffused daylight" |

### 8.11 Water

| Element | Visual / motion | Prompt phrase |
|---|---|---|
| Reflecting pool | Mirror calm with occasional ripples; knife edge, infinity edge or stone coping | "a still black reflecting pool holding a perfect mirror image of the façade, a slow ripple crossing it from a falling leaf" |
| Rills, weirs, cascades | Laminar sheet over a weir lip, glassy edge, foam at the base | "water slides in a glassy laminar sheet over a knife-edge bronze weir" |
| Rain on surfaces | Darkening, specular sheen, beading on glass, puddle reflections, drip lines | "rain darkens the limestone in soft patches, droplets bead and slide down the low-iron glass, puddles mirror the warm interior light" |

### 8.12 Planting and ground

| Element | Vocabulary | Prompt phrase |
|---|---|---|
| Planting | Name the species: birch (white bark, trembling leaves), multi-stem Amelanchier, Miscanthus, Calamagrostis (feather reed grass), moss, ferns, Japanese maple | "multi-stem birch trees with trembling leaves, drifts of feather reed grass swaying in a light breeze" |
| Ground | Self-binding gravel (crunch), granite setts, decking, lawn edges, steel edging strip | "pale self-binding gravel path edged in Corten steel strip" |
| Fog / haze | Volumetric beams, soft silhouettes | "morning mist drifting low through the pines, soft shafts of light falling between the trunks" |

Named species read more real than "trees" or "plants". Planting is the main carrier of organic motion in an exterior shot.

### 8.13 Snow and ice

| Element | Visual / motion | Prompt phrase |
|---|---|---|
| Snow | Soft subsurface glow, blue shadows, crisp ledges, accumulation on horizontal surfaces only, footprints | "fresh snow resting on every horizontal ledge, soft blue shadows, the warm interior glowing through the windows" |
| Hoarfrost | Crystals feathering timber edges | "delicate hoarfrost feathering the edges of the larch boards, catching the first low sun" |
| Frozen water / icicles | Frozen pond sheen, icicles at eaves | "a frozen pond with a dull pewter sheen, a row of slender icicles hanging evenly from the zinc eave" |

---

## 9. Detail and macro shots

### 9.1 Detail-insert grammar [I]

| Type | What it shows | Framing |
|---|---|---|
| **Junction** | Where two materials meet: timber on stone, glass on steel, roof edge on sky, column base on plinth. Tells the tectonic story. | Close-up or medium close-up, slightly angled to reveal depth |
| **Texture** | Macro across one surface under raking light: board-marked concrete, travertine pores, yakisugi char | Macro, slow lateral slide |
| **Hand / craft** | A hand along a handrail, a door pull, a carpenter's joint, stitched leather | Close-up; hand anonymous; use sparingly |
| **Light across material** | Locked-off; a sun patch, louvre shadow or cloud shadow travels across the surface | The most stable shot type, and among the most beautiful |
| **Weather on material** | Rain beading, droplets off a zinc seam, snow settling on a ledge, condensation on a window | Close-up, locked-off or very slow slide |

### 9.2 Camera and lens for details [I/R]
- Macro or close-focus lens, 60-105 mm macro equivalent [R]; shallow depth of field.
- Slow lateral slide of 10-30 cm ("by a hand's width") or a gentle push-in.
- Rack focus between two planes, e.g. foreground joint to background landscape.
- Locked-off frame with moving light for maximum stability.
- Raking light from a low sun or grazing artificial light for relief.
- Detail inserts are short in the edit (2-5 s). Generate a little longer and trim the cleanest section.

### 9.3 Detail templates (positive)
Full junction, texture and light-movement prompts are examples G, H and I in Section 12. Two more:
- *Texture (concrete):* "Macro shot gliding slowly across board-formed concrete, Douglas fir grain imprinted in the surface, low golden sun raking across the ridges, each tiny air pocket casting a pin-point shadow, fine film grain."
- *Craft:* "A hand slides along a hand-oiled oak handrail with a softly rounded profile, warm satin sheen following the palm, the black steel balusters below in soft focus."

---

## 10. Keeping architecture stable and photoreal

### 10.1 Why slow and static helps [R/I]
- Video models predict pixels; they have no concept of a building as a solid object [R, Hailuo field notes]. Large camera displacement forces the model to re-solve perspective each frame, so mullions, courses and edges drift.
- A first frame anchors the perspective grid; pure T2V lets it redefine the grid every frame [R].
- Shorter clips hold better. fal's Kling guidance says 3-6 s [R]; practitioners use 4-6 s clips assembled in an edit, and warping tends to appear late in longer generations [R]. Per-model duration ranges are in the canonical files.
- Orbits, parallax sweeps, complex crane sweeps and fast pans shear edges. Locked-off frames, single-axis slow dollies and slow tilts hold [R].
- Fine repetitive patterns (lattices, mesh, small tiles at distance) are hardest to hold. Large, clear geometric units are most stable [R].
- High-contrast, well-defined light helps edge tracking. Heavy fog or very low light makes edges harder to hold [R]. For mist, keep the building crisp in the foreground and place the mist in the distance.

### 10.2 Stability phrase bank

| Intent (author-side) | Positive phrase for the prompt |
|---|---|
| Rigid geometry | "solid, rigid, immovable architecture; every wall, slab and frame holds its exact shape throughout the shot" |
| Straight edges | "precise, perfectly straight edges and crisp arrises" |
| Verticals | "true verticals, two-point perspective, architectural shift-lens correction; vertical lines stay parallel to the frame edges" |
| Façade rhythm | "consistent mullion spacing on a regular grid, every module identical and evenly repeated" |
| Coursing | "brick courses and stone joints run perfectly level and continuous" |
| Camera | "one slow, steady, single-axis camera move with smooth easing" |
| First-frame fidelity | "the building matches the opening frame exactly: same proportions, openings, materials and colours" |
| Calm scene | "only natural elements move: leaves, water, clouds, light and a few walking figures" |
| Continuous take | "one continuous take from the first frame to the last" |
| People | "a few people walking naturally at the edges of frame, softly out of focus, with natural proportions and an easy, relaxed gait" |

### 10.3 Conversion table: failure to positive prompt

| Unwanted outcome (never write this in a prompt) | Positive replacement |
|---|---|
| warping / melting | "rigid, structurally solid, geometry locked across every frame" |
| flicker on fine patterns | "the perforated screen reads as a soft, even, stable texture at mid-distance" |
| wobbly verticals | "verticals stay plumb and parallel throughout" |
| fast or erratic camera | "a slow, deliberate, steady glide" |
| plastic CG look | "honest material imperfections: soft weathering, gentle staining, worn edges, fine film grain" |
| oversaturated | "restrained natural palette, true-to-life colour" |
| cuts appearing | "one continuous shot from start to finish" |
| extra floors / changed design | "exactly four storeys with the same window pattern as the opening frame" |
| distorted people | "natural, well-proportioned figures moving at an easy walking pace" |
| "no text / watermark" | "a clean photographic frame, the full image area devoted to the scene" |
| "no music" | "Audio: natural location ambience only: wind, birdsong, distant traffic hush, footsteps on stone" |
| mullions drifting | "mullions perfectly vertical, evenly spaced and continuous from ground to parapet" |
| material changing colour mid-shot | "the travertine stays warm cream throughout as the sun lowers" |
| sliding or swimming reflections | "reflections of the trees glide across the glass in step with the camera move" |

Practitioner guides (fal, some Seedance 2.5 material, the official Seedance guide) use inline "no music / no cuts / no subtitles". Convert all of these with the table above before the prompt leaves Claude.

---

## 11. Workflow matrix (materials focus)

| Workflow | Best arch-viz use | How to describe materials | Stability strategy |
|---|---|---|---|
| **Text-to-video** | Mood tests, atmospheric landscape, abstract material studies | Full material clause (Section 7.1) | Lowest geometric fidelity. Simple subjects, slow moves. |
| **First frame (I2V)** | Default for real projects: animate an approved render | Describe **motion, light change and what moves**. Restate key materials briefly to reinforce them ("the travertine stays warm cream as the sun lowers"). Seedance I2V: keep motion prompts short; one guide says under 20 words for simple moves [R]. | Render the still with corrected verticals (two-point perspective). The first frame defines the geometry. On Seedance 2.5 Ark first-frame modes only `ratio: adaptive` is accepted, so the image ratio is the output ratio [V, `01_seedance.md` §6]; fal Kling I2V likewise follows the start image. |
| **First + last frame** | Same view day to dusk; controlled dolly between two renders; threshold to interior | Name the change between frames ("daylight fades to blue hour, interior lights warm up room by room") | Keep both frames closely related; the wider the gap, the less predictable the result [V, BFL]. Same camera height and lens in both. Check support per model (e.g. Kling 4.0 Flash lacks start+last frames, see `02_kling.md`). |
| **Keyframes (FLUX 3 Video; Kling 4.0 Keyframes, `02_kling.md` §11)** | Multi-beat sequences at timed waypoints | Describe the motion between states [R] | Render every keyframe at the same, final aspect ratio, ideally all edited from one base image [R]; space them so each transition is achievable [V]; set `duration` explicitly for timestamped or 3+ keyframe requests [V]. See `03_flux_video.md`. |
| **Multi-reference** (Seedance `@Image1`/`@Video1`/`@Audio1`; Kling elements) | Material swatches, façade details, landscape, camera-move reference video | Give every reference one role: "@Image1 is the façade and massing; @Image2 is the travertine and bronze material reference; @Video1 is the camera movement only" [R]. Unassigned references bleed lighting and framing [R]. | Hero building as `@Image1` (lowest index holds identity most consistently [V, Runware]). Feed an approved anchor shot back as `@Video1` for sequence consistency [R]. In Seedance 2.0, first-frame mode and reference mode are separate scenarios, and an image sent with no role becomes the first frame [R]. Host tag syntax differs; see `01_seedance.md`. |

**Material board as reference [I]:** a single swatch image with 2-4 materials photographed under the target light works better than many separate swatches. Name each material in the prompt in the same order it appears on the board.

---

## 12. Example prompts

All examples are positive-only. Durations and aspects are intended values; check each model's limits in its canonical file. Bracketed labels sit outside the prompt text. Focal lengths are [I] defaults: keep one lens family across a film.

In first-frame and first + last workflows the aspect follows the image: render the still at the listed aspect, then set the host's adaptive/auto value where it requires one (Seedance 2.5 on Ark accepts only `adaptive` in these modes; Kling's fal I2V has no aspect field). Details in `01_seedance.md` and `02_kling.md`.

**A. Dusk hero** - Seedance 2.0 / 2.5, Kling VIDEO 4.0 or FLUX 3 Video · first + last frame (both from the hero still, day and dusk) · 10 s · 16:9
```text
Locked-off wide shot of a low pavilion of honed travertine and slender bronze mullions beside a still black reflecting pool. Over the shot, daylight fades into deep blue hour and the interior warms to a soft amber glow, room by room, mirrored perfectly in the water. Birch leaves tremble in a light breeze and a slow ripple crosses the pool. Solid, rigid architecture with true verticals and evenly spaced mullions, matching the opening frame exactly. 35 mm lens, gentle bloom around the interior lights, fine film grain. Audio: evening birdsong, soft wind, distant water trickle.
```

**B. Establishing aerial** - Seedance 2.5 or FLUX 3 Video · text-to-video · 8 s · 21:9 or 16:9
```text
A high, slow long-lens aerial drift to the right across a wet upland valley of heather and grey rock, horizon level, a long low building of dark riven slate and silver larch held in the lower third. Low cloud rests on the far ridge and light aerial haze softens the distance. Broken cloud shadows drift slowly across the hillside and the roof. Flat silver overcast light, desaturated cool palette, fine film grain. Solid, rigid architecture, one clear massing read, one steady single-axis move. Audio: wind across open moorland, a distant curlew.
```

**C. Approach** - Kling VIDEO 4.0 or Seedance 2.0 · first frame (I2V) · 6 s · 16:9
```text
The camera dollies slowly and steadily forward at 1.6 m eye height along a pale self-binding gravel path toward the entrance. Vertical larch boards weathered to silver-grey stay evenly spaced and plumb as the building grows in frame. Drifts of feather reed grass sway at the path edges in soft overcast light. 35 mm lens, true verticals. One continuous take. Audio: footsteps on gravel, light wind.
```

**D. Short I2V motion prompt** - Seedance 2.0 Fast / 2.0 Mini · first frame · 5 s · ratio `adaptive` (fal: `auto`)
```text
Slow steady push toward the oak door; linen curtain breathes; architecture rigid and identical to the opening frame.
```

**E. Threshold to interior reveal** - Seedance 2.0 / 2.5 or Kling VIDEO 4.0 · first frame (corridor render) · 8 s · 16:9
```text
The camera tracks slowly out of a narrow, dim board-formed concrete corridor and turns gently into a double-height hall washed with daylight from a long clerestory. A soft band of sun travels across the hand-trowelled lime plaster. Linen sheers breathe at an open door and the oak floor carries long satin reflections. Rigid, perfectly stable architecture with straight edges throughout; the camera settles and holds on the final view for two seconds. 24 mm lens at 1.6 m eye height, two-point perspective. Audio: soft room tone, distant voices, a door latch.
```

**F. Façade track** - Kling VIDEO 4.0 or Seedance 2.5 · first frame · 6 s · 16:9
```text
A smooth lateral tracking shot parallel to a unitised curtain wall on a strict 1.5 m mullion grid, gliding left at walking pace. Reflections of drifting clouds and street trees slide across the panes in step with the camera move, each pane holding a faintly individual reflection. Champagne anodised aluminium caps catch a thin highlight line that rolls from mullion to mullion. Mullions perfectly vertical, evenly spaced and continuous from ground to parapet. 50 mm lens, two-point perspective. Late-afternoon sun, restrained natural palette. Audio: quiet city hush, footsteps on granite paving.
```

**G. Light across material (detail)** - any model · first frame or text-to-video · 5 s · 16:9 (3:4 on Seedance or FLUX for a portrait insert)
```text
Locked-off close frame of a hand-trowelled lime plaster wall in warm chalk white. A sharp slatted shadow from a timber brise-soleil travels slowly across the plaster as the afternoon passes, revealing the gentle undulations and faint trowel marks of the surface. A crisp 10 mm shadow gap runs along the base where the wall meets the oak floor. 85 mm lens, fine film grain, soft highlight roll-off. Audio: soft room tone, a distant bird outside.
```

**H. Macro texture** - Seedance 2.5 or FLUX 3 Video · text-to-video · 5 s · 16:9
```text
Macro shot gliding slowly to the right across yakisugi charred cedar cladding. Deep alligator-cracked char catches a silvery iridescence where low winter sun grazes it. A crisp open joint and a line of stainless screws pass through frame. Shallow depth of field, 100 mm macro lens, fine film grain. Audio: light wind against the wall.
```

**I. Junction with rack focus** - Kling VIDEO 4.0 or Seedance 2.0 · first frame · 5 s · 16:9
```text
Close-up of the junction where a slender bronze window mullion meets a honed limestone sill, a precise 5 mm shadow gap between them, warm late sun grazing the stone's fine grain. The camera slides slowly to the right by a hand's width while focus racks softly from the bronze joint to the walled garden beyond, where multi-stem birch leaves tremble. 90 mm lens, shallow depth of field. Solid, rigid architecture, edges crisp and straight. Audio: birdsong in the garden, a faint breeze.
```

**J. Weather on material** - Seedance 2.5 or FLUX 3 Video · text-to-video or first frame · 6 s · 16:9
```text
Close-up of a pre-weathered Quartz-Zinc standing-seam roof edge in steady rain. Droplets gather along each 25 mm seam and run down in bright beads. The matte mid-grey surface darkens to a soft sheen. Locked-off frame on a 100 mm macro lens, shallow depth of field. Audio: close rain patter on metal, steady drips onto stone.
```

**K. Winter exterior** - Kling VIDEO 4.0 or Seedance 2.5 · first frame · 8 s · 16:9
```text
A slow, steady pull-back at eye height on a 35 mm lens from a timber house clad in silver-weathered larch at blue hour. Fresh snow rests on every horizontal ledge and along the zinc eave, with soft blue shadows across the garden. The warm interior glows amber through tall low-iron windows, and a few snowflakes drift down through the light. Rigid architecture, true verticals, window pattern identical to the opening frame. Audio: muffled winter quiet, snow settling, a distant dog bark.
```

**L. Multi-reference** - Seedance 2.0 / 2.5 (reference-to-video; fal/Runware tag syntax) · 8 s · 16:9
```text
@Image1 is the façade and massing; @Image2 is the copper and limestone material reference; @Video1 is the camera movement only. A slow, steady lateral track at walking pace on a 40 mm lens along the street elevation of @Image1. Copper panels mellowed to chocolate brown with blue-green verdigris at the drip edges, a limestone base glowing in late sun, highlights gliding along each standing seam. Geometry identical to @Image1 throughout, every opening and module in place. Audio: quiet street ambience and footsteps on stone.
```

**M. Timed keyframes** - FLUX 3 Video (native `i2v`) · `keyframes: [[0,"approach.png"],[4,"door.png"],[8,"hall.png"]]`, explicit `duration: 8` (fal uses `frame_index` instead; see `03_flux_video.md`) · 16:9
```text
The camera dollies slowly forward at eye height on a 24 mm lens along a granite sett path to a deep oak-lined entrance, passes through the compressed shade of the porch, and emerges into a bright double-height hall of exposed CLT and lime plaster. Daylight rises from cool shade to warm clerestory light across the move. Rigid, stable architecture with straight true verticals in every frame, materials and proportions matching each keyframe. Audio: footsteps changing from stone to timber, soft room tone.
```

---

## 13. Pre-flight checklist

- [ ] Shot type identified from Section 2.1; one single-axis move, or locked-off.
- [ ] Each hero material written as material + finish + module/joints + light behaviour + age.
- [ ] Light chosen to suit the material type (Section 7.3).
- [ ] At least one organic motion carrier (leaves, grass, water, fabric, cloud shadow, figures).
- [ ] Stability clause present (rigid geometry, true verticals, constant module, first-frame fidelity).
- [ ] Fine repetitive patterns placed close up or at soft mid-distance.
- [ ] `Audio:` sentence with diegetic sound matched to surfaces.
- [ ] Every sentence changes pixels or sound; mood words replaced with observable choices.
- [ ] Scanned for negation words inside the prompt text; any found converted with Section 10.3.
- [ ] Model limits, field names and reference syntax checked in `01_seedance.md`, `02_kling.md` or `03_flux_video.md`.

---

## Sources

**Models**
- BytePlus ModelArk Seedance docs: https://docs.byteplus.com/docs/ModelArk/2291680 ; https://docs.byteplus.com/docs/modelark/seedance-2-0-prompt-guide
- fal Seedance 2.0 prompting guide: https://fal.ai/learn/tools/seedance-2-0-prompting-guide
- fal Seedance 2.5 workflows: https://fal.ai/learn/tools/seedance-2-5-workflows
- heyuan110 Seedance 2.0 guide: https://www.heyuan110.com/posts/ai/2026-07-11-seedance-2-prompt-guide/
- Segmind, Seedance 2.5 real estate: https://blog.segmind.com/seedance-2-5-real-estate-video-every-shot-a-listing-needs/
- apiyi first frame vs reference: https://docs.apiyi.com/en/faq/seedance-first-frame-mixed-with-reference.md
- Pixo, Seedance 2 first frame / reference: https://pixo.video/blog/seedance-2-first-frame-reference-image
- fal Kling 3.0 Pro guide: https://fal.ai/learn/tools/how-to-use-kling-3-0-pro
- BFL FLUX 3 Video T2V guide: https://docs.bfl.ai/guides/prompting_video_text_to_video
- BFL FLUX 3 Video I2V guide: https://docs.bfl.ai/guides/prompting_video_image_to_video
- Hailuo, structural warping in architectural AI video: https://hailuoai.video/pages/knowledge/troubleshooting-structural-warping-ai-architectural-video

**Arch-viz craft and studios**
- Studio Matrx, storytelling in motion: https://www.studiomatrx.org/students/architectural-visualization-rendering/storytelling-in-motion
- Studio Matrx, the storytelling shot: https://www.studiomatrx.org/students/architectural-visualization-rendering/the-storytelling-shot
- Autodesk University handout (Gabriel): https://static.au-uw2-stg.autodesk.com/Class_Handout_AS323037_Stephen_Gabriel.pdf
- ArchiCGI, shot types: https://archicgi.com/cgi-services/types-of-shots-in-animation/
- Filmnosis, Alex Roman: https://filmnosis.com/interviews/alex-roman-on-the-making-of-the-third-the-seventh/2
- Indigo forum, Alex Roman: https://indigorenderer.com/forum/viewtopic.php?p=89500
- designboom, MIR: https://www.designboom.com/architecture/visualization-studio-mir-interview-trond-greve-andersen-mats-andersen-06-02-2021/
- Architizer, MIR: https://architizer.com/blog/practice/materials/the-art-of-rendering-mir/
- Kanto, MIR / Luxigon: https://kanto.ph/spaces/mir/ ; https://kanto.ph/?p=2931
- ArchDaily, BIG and Squint/Opera: https://www.archdaily.com/1019502/
- CGArchitect, Brick Visual: https://www.cgarchitect.com/features/articles/7a48f511-inside-look-how-brick-visual-built-an-architectural-fantasy
- Funambulist, Factory Fifteen: https://thefunambulist.net/editorials/great-speculations-urban-visions-by-factory-fifteen
- Chaos, DBOX: https://www.chaos.com/blog/matthew-bannister-founder-dbox
- Autodesk, Binyan: https://area.autodesk.com/life-in-3d/from-sketch-to-render-using-3ds-max-binyan-studios
- Chaos, imperfections: https://cgconnect.chaos.com/features/articles/1b719e03-add-imperfections-to-your-architectural-renderings
- Photorealism Explained (Blender Guru): https://classcentral.com/course/youtube-photorealism-explained-133286
- RedShark, imperfection in CG: https://www.redsharknews.com/post-vfx/item/4784-can-you-create-perfection-with-imperfection

**Materials and light**
- Copper patina: https://www.worldcoppersmith.com/copper-patina-information/
- Aurubis Nordic Copper: https://archipro.co.nz/assets/MemberUploads/Aurubis-Nordic-Copper-Architectural-Brochure.pdf
- City Design Corten finishes: https://www.bsfg.co.uk/media/82/da/d1/1773763550/CITY-DESIGN-FINISHES-CORTEN-2026-03-17.pdf
- Weathering steel FAQ: https://archipro.co.nz/article/the-answers-to-7-common-questions-about-weathering-steel-aka-corten-straightcurve-garden-edging
- VMZINC surface aspects: https://architizer.com/blog/practice/materials/vmzinc-surface-aspects/
- VMZINC Pigmento: https://www.buildingcentre.co.uk/news/articles/vmzinc-adds-bespoke-pigmento-colours
- Board-formed concrete: https://build-construct.com/concrete/board-formed-architectural-concrete-techniques-materials-and-design/ ; https://www.jlconline.com/how-to/interiors/tips-for-building-with-board-form-concrete_o/
- Abodo, in-situ concrete finishes: https://www.abodo.co.nz/resources/articles/architectural-in-situ-concrete-finishes
- Raking light: https://en.wikipedia.org/wiki/Raking_light ; https://nationalgallery.org.uk/paintings/glossary/raking-light
- B&H, lighting textures: https://www.bhphotovideo.com/explora/lighting/tips-and-solutions/lighting-to-photograph-textures
- Wall grazing: https://eldesign.com/pages/wall-grazing-lighting-for-textured-walls
