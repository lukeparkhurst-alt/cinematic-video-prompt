# Research Brief: Materiality, Detail and the Craft of Architectural Animation for AI Video Prompting

**For:** SEEDANCE_PROMPT_EXPERT skill authors
**Date of research:** 2026-11-02
**Evidence key:** **[V]** verified from a primary source (official docs or model card) · **[R]** reported by a secondary source (practitioner blog, aggregator, press) · **[I]** inferred from established arch-viz, photography and construction practice, or synthesised by the researcher. Most of the craft and materials knowledge below is [I]. Most model facts are [V] or [R], and each is labelled.

---

## 0. Model reality check (scoped to what matters for materials and stability)

| User's name | What actually exists (as of 2026-11-02) | Status | Notes relevant to this brief |
|---|---|---|---|
| Seedance 2.0 | Dreamina Seedance 2.0 (BytePlus ModelArk ID reported as `dreamina-seedance-2-0-260128`, plus a fast variant) | [V] page exists; [R] specs | 4–15 s, 480p/720p/1080p on fal. Multimodal references: up to 9 images, 3 videos and 3 audio files, cited as `@image1`, `@video1`. Asset roles are `first_frame`, `last_frame`, `reference_image`, `reference_video` and `reference_audio`. First/last-frame mode and omni-reference mode are separate scenarios. An image sent without a role is treated as the first frame. |
| Newer Seedance | **Seedance 2.5** | [V] BytePlus lists a "Dreamina Seedance 2.5 prompt guide" and tutorial; [R] specs | 4–30 s, 480p/720p, 24 fps. Separate T2V, I2V (`image_url` + optional `end_image_url`) and reference-to-video endpoints (up to 50 files: 30 images, 10 videos, 10 audio). GA status on ModelArk is reported inconsistently. |
| "Kling 4" | **Kling 3.0** (Video 3.0 / 3.0 Omni, Feb 2026) is the confirmed generally available family. **Kling 4.0** is reported in limited or early access from late Sept 2026. | 3.0 [R] press release; 4.0 [R] conflicting | Kling 3.0 on fal: 3–15 s, start image, `end_image_url`, `@Element1` references, multi-shot `multi_prompt`, `cfg_scale` (default 0.5). Kling's API **has a `negative_prompt` field** that defaults to "blur, distort, and low quality". Under the skill's hard rule, the skill leaves that field at its platform default or empty and writes only a positive main prompt. |
| "FLUX 3 video" | **FLUX 3 Video** from Black Forest Labs (announced 23 Jul 2026; API about 4 Aug 2026), plus FLUX Video Upscale (19 Aug 2026) | [V] docs.bfl.ai prompting guides; [R] specs | Up to 20 s with native audio [R]. Supports startframe, start + end frame, and keyframes (3+ images or `[seconds, image]` pairs read as an ordered timeline) [V]. The docs describe no negative-prompt syntax [V]. |

**Implication for the skill [I]:** All three families advise one camera move per clip, concrete nouns and verbs over mood adjectives, and short clips for stability. All three accept a start frame and an end frame. This matches arch-viz practice closely: one slow, motivated move per shot, assembled in an edit.

---

## 1. The arch-viz animation craft

### 1.1 Canonical shot sequence for competition and marketing films

There is no published industry standard for shot counts. The structure below is consolidated from course material (Studio Matrx, Autodesk University handouts), client briefs and observed practice [R/I].

| # | Shot | Typical edit length | Camera behaviour | Purpose | AI generation note [I] |
|---|---|---|---|---|---|
| 1 | **Establishing aerial / context** | 6–10 s | High slow drone drift or descending crane; long lens (or a wide lens at height); horizon level | Site, landscape, scale, climate | Generate 6–8 s. A slow lateral drift keeps parallax gentle. Present the building as one clear massing read. |
| 2 | **Approach** | 5–8 s | Eye-level (1.5–1.7 m) gimbal walk or slow dolly along the path; building grows in frame | Arrival, anticipation, landscape threshold | Dolly forward along a straight path. Name the ground surface (gravel, granite setts). |
| 3 | **Threshold / entrance** | 4–6 s | Slow push toward the door, canopy or portal; light contrast from bright outside to compressed shade | Compression before release | Pin the first frame on the entrance. A last frame can pin the doorway view. |
| 4 | **Interior reveal** | 6–10 s | Camera turns or tracks into the volume; dark to light, tight to open; hold at the end | Payoff space, the "hero interior" | Studio Matrx: "delay the payoff… never show it in the first frame". Hold about 2 s at the end. |
| 5 | **Interior sequence** | 4–8 s each, 2–5 shots | Slow lateral tracks, locked-off frames with life moving through, gentle tilts up atria | Spatial flow, programme, daylight | Locked-off camera with moving light or people is the most stable form. |
| 6 | **Detail inserts** | 2–5 s each | Macro or close tracks across joints and textures; rack focus; light sweeping | Materiality, craft, tectonics | Very stable in AI because the geometry is simple. Ideal for showcasing material vocabulary. |
| 7 | **People / life** | 3–6 s | Static or slow-follow frames; figures crossing, sitting, children, cyclists | Inhabitation, social value | Keep figures mid-ground or soft-focus, and keep faces incidental. |
| 8 | **Dusk hero** | 8–12 s | Slow pull-back or lateral drift at blue hour; interior glowing warm against a cool sky | Emotional climax, the poster frame | The final hold is the frame the film is remembered by. Use first and last frame both pinned to the hero still. |
| 9 | **End card / resting frame** | 3–5 s | Locked-off, near-static | Settle, title | |

**Totals [R/I]:** A competition teaser runs 30–60 s. A full competition or marketing film runs 90 s to 3 min. Studio Matrx's lesson targets 20–40 s for a single walkthrough sequence. Real-estate AI pipelines (Segmind on Seedance 2.5) use a hero exterior of 8–12 s, interior groups of 10–15 s, and an amenity or twilight sequence of about 15 s.

### 1.2 Pacing, editing and sound

- **Speed curve [R, Studio Matrx]:** Start slow on the establishing shot, build gradually, peak at the reveal, then settle. Hold on important views and keep speed, easing, camera height, lens and time of day consistent unless change is the point. "A camera that moves without a reason is just a screensaver."
- **Cuts [R]:** The plain cut is the default. Use dissolves only for deliberate shifts in time or place. A camera move through space must be physically possible against the plan, while a cut is free of that constraint.
- **Time-lapse light [R, Alex Roman via Filmnosis]:** Roman combined "camera movements, objects' movements and, finally, lights' movements". He used time-lapse as "a very interesting narrative and symbolic device" for conveying transitions in time. He also favoured "suggesting, and abstaining from showing explicitly", with the photographer present only as silhouette, shadow and reflection.
- **Music and sound [I]:** Arch films typically use a sparse piano, string or ambient-electronic score, edited on musical phrases (4- or 8-bar shot lengths). Sound design is layered under the score: footsteps on specific surfaces, wind in grasses, water, distant city hush, room tone and door latches. For AI models with native audio, describe the location sound positively ("audio: natural location ambience of wind through birch leaves and footsteps on gravel"). Seedance and FLUX guides note that unspecified audio tends to come back scored [R/V], and a Segmind test reported that music requests triggered audio-policy rejections [R]. The skill should therefore default to diegetic ambience and leave scoring to the edit.

### 1.3 Motion style vocabulary (positive phrasing)

| Move | Arch-viz use | Paste-ready phrase |
|---|---|---|
| Slow dolly in | Approach, threshold, reveal | "the camera dollies slowly and steadily forward at eye level along the central axis" |
| Slow lateral track | Façade rhythm, colonnades, interiors | "a smooth lateral tracking shot parallel to the façade, gliding left at walking pace" |
| Pedestal / crane up | Atria, tall façades, rising over a wall | "the camera rises vertically on a smooth crane move, verticals staying perfectly parallel" |
| Locked-off | Life, light change, detail | "locked-off tripod frame; only the light, leaves and people move" |
| Gentle pan | Panoramas, interiors (use sparingly) | "a slow, even pan right across the room, horizon level" |
| Slow pull-back | Dusk hero, ending | "the camera eases backward in a slow, steady pull-out, revealing the full elevation" |
| Drone drift | Establishing | "a high, slow aerial drift across the valley, horizon level, building held in the lower third" |
| Rack focus | Detail inserts | "focus racks softly from the foreground timber joint to the courtyard beyond" |
| Gimbal walk | Human-scale approach | "a stabilised gimbal walk at 1.6 m eye height, smooth and weighted" |

Practitioner consensus for AI [R, Hailuo field notes]: locked-off tilts, gentle dollies and slow pans work. Orbits, parallax sweeps and complex crane sweeps cause most geometry "melting". Keep to one axis of motion and use the words "slow" and "steady".

### 1.4 Studio reference points (for style cues, not imitation)

| Studio | Signature (what to borrow as observable choices) | Evidence |
|---|---|---|
| **Alex Roman** (*The Third & The Seventh*, 2009) | Fully CG film in 3ds Max/V-Ray/After Effects, with Roman doing modelling through to music [R]. Photographic grammar: long lenses, shallow depth of field on details, handheld-feeling framing, time-lapse light, colour as "the real thermometer" of style, surreal counterpoint to rational architecture [R]. | Filmnosis, Indigo forum |
| **MIR** (Bergen) | Images as "emotions rather than stories". Grey northern skies, desaturated palettes, dominant landscape and weather, painterly natural settings, narrative kept in the background [R]. | designboom, Kanto, Architizer |
| **Luxigon** | Story-led, energetic, populated scenes; entourage as narrative ("the era of powerful buildings and weak entourage is over", ArchDaily headline) [R]. | Kanto, ArchDaily |
| **Squint/Opera** | Film production studio mixing visual communication and architecture; playful and immersive; works with BIG [R]. | ArchDaily, Archinect |
| **Brick Visual** | Photoreal-to-fantasy blends (Gelephu with BIG and Squint/Opera); poetic short animations, e.g. for Kengo Kuma [R]. | CGArchitect, AP Almanac |
| **Factory Fifteen** | Bartlett-born; cinematic, editorial worlds; speculative urban narrative films; chooses stylised or photoreal per project [R]. | Funambulist, factoryfifteen.com |
| **DBOX** (NY) | High-end marketing films with a directorial, story-first approach; 3D Awards-winning films [R]. | Chaos, CGArchitect podcast |
| **Binyan** (Melbourne) | "Capture the atmosphere of a design in photoreal detail" (Paul Gannon); broadcast-grade commercials [R]. | Autodesk, Adobe |
| **Plomp** | **Not verified.** No studio of this name was found in searches. It may be a misspelling; ask the user for a URL before citing it. | n/a |

Also relevant [R]: Recent Spaces (London) describes moving away from fly-throughs toward viewing buildings "the way an architectural photographer would". Spirit of Space pairs architectural film with custom music.

### 1.5 What makes arch film read as photographic rather than CG

These cues come from consolidated practice [I], supported by CGArchitect, Blender Guru's "Photorealism Explained" syllabus (glare, depth of field, chromatic aberration, barrel distortion) and the RedShark review of a Studio Aiko film ("dirt on the lens, the handheld camera, and missed focus" giving character) [R].

| Cue | Why it reads as real | Positive prompt phrase |
|---|---|---|
| Surface imperfection | Perfect surfaces read synthetic | "subtle weathering, faint water staining below sills, softly worn edges, honest patina of use" |
| Atmospheric depth | Real air has haze and moisture | "light aerial haze softening the distant ridge, gentle atmospheric perspective" |
| Real lens behaviour | Cameras have optics | "shot on a 35 mm cinema lens, gentle natural vignette, soft highlight bloom around the sun on glass, faint lateral colour fringing at frame edges" |
| Highlight roll-off | Film and sensors compress highlights softly | "highlights roll off smoothly, deep shadows retain detail, filmic tonal curve" |
| Grain | Removes the clinical digital look | "fine 35 mm film grain, organic texture" |
| Motion blur | 180° shutter at 24 fps | "natural 24 fps motion cadence with soft motion blur on walking figures and moving leaves" |
| Organic motion | Nature is never still | "birch leaves trembling in a light breeze, long grasses swaying, sheer linen curtains breathing at the open window, ripples crossing the reflecting pool" |
| Imperfect light | Real skies vary | "broken cloud shadows drifting slowly across the façade" |
| Human scale | Entourage gives scale | "a few unhurried figures crossing the plaza, softly out of focus" |
| Weighted camera | Real rigs have inertia | "smooth, weighted camera with gentle easing in and out" |

Keep lens effects subtle. The skill should use calibrating words such as "faint", "subtle", "gentle" and "soft".

---

## 2. Materials encyclopedia for prompts

**How to use [I]:** Each entry lists four things: (a) visual properties and how the material reads under different light, (b) detail vocabulary, (c) behaviour in motion, and (d) paste-ready positive phrases. The general rule is to name the **material + finish + joint pattern + light behaviour + age** in one clause, e.g. "pale honed travertine in long-format slabs with tight joints, warm grazing sun revealing its open pores, softly weathered at the base".

**Light-response axes for every material [I]:**
- **Roughness:** matte, honed, satin, polished.
- **Specularity:** sharp mirror reflections versus broad soft sheen.
- **Grain or pattern scale:** read at distance versus read at macro.
- **Relief:** shown only by raking light. Raking light (oblique, near-parallel to the surface) reveals topography because raised areas catch light and recesses hold shadow [R, National Gallery and conservation literature].
- **Age:** patina, staining, wear.

### 2.1 Concrete

| Type | Visual / light behaviour | Detail vocabulary | In motion | Prompt phrases |
|---|---|---|---|---|
| **Board-formed (board-marked) in-situ** | Transferred timber grain, knots and plank lines (Douglas fir gives pronounced straight grain [R]). Raking light reveals the grain ridges. Overcast light shows it as a soft tonal stripe. | Plank module (100–150 mm), form-tie holes on a regular grid (kept as features or plugged [R]), pour lines, crisp arrises, chamfered corners | Horizontal plank lines must stay perfectly parallel as the camera tracks. Grazing light rolls across the ridges. | "board-formed concrete with crisp Douglas fir grain imprinted in 120 mm horizontal planks, a precise grid of form-tie holes, warm low sun raking across the relief" |
| **Smooth fair-faced / architectural** | Pale grey, satin-matte, slight cloudiness and blush. Shows soft reflections in the wet. | Panel joints, cone holes (Tadao Ando-style grid), shadow-gap reveals | Very stable. Soft gradients slide across panels. | "silky fair-faced concrete, pale warm grey with gentle cloudy tonal variation, a regular grid of cone tie holes, panel joints aligned perfectly" |
| **Bush-hammered** | Exposed aggregate, granular, light-absorbing, sparkling quartz. Matte under every light. | Tooled margins (smooth 20–30 mm border), arrises left sharp | Texture shimmers subtly at macro scale. | "bush-hammered concrete with exposed granite aggregate, a smooth tooled margin at every edge, matte and granular in soft side light" |
| **Polished / ground** | Terrazzo-like aggregate cross-sections, reflective floor sheen. | Saw-cut control joints, brass divider strips | Window reflections glide across the floor as the camera dollies. | "ground and polished concrete floor revealing speckled aggregate, satin sheen carrying long soft reflections of the windows" |
| **Precast** | Uniform colour, sharp profiles, repetitive modules, acid-etched or sandblasted textures. | Open drained joints (10–20 mm), consistent panel module, fixing pockets | Rhythm must hold. | "precast acid-etched concrete panels in a strict repeating module, sharp 15 mm open joints casting thin shadow lines" |
| **Rammed earth** | Horizontal strata of ochre, sienna and umber lifts, slightly irregular, soft eroded texture. | 150–300 mm compaction layers, formwork lift lines, lime-stabilised drip edges | Raking light reveals the layered relief; sun warms the strata. | "rammed earth walls in warm ochre and sienna strata, each compacted layer slightly irregular, low evening sun deepening the horizontal bands" |

Weathering words [I]: "faint darker water staining beneath copings", "soft efflorescence bloom", "lichen speckling on north faces", "darkened rain-washed lower courses".

### 2.2 Stone

| Stone | Visual / light behaviour | Detail vocabulary | In motion | Prompt phrases |
|---|---|---|---|---|
| **Travertine** | Warm cream to honey, pitted pores. Vein-cut gives linear striations; cross-cut gives cloudy, flowery figure. Filled is smooth; unfilled is open-pored and catches shadow. | Long-format slabs, honed or tumbled, book-matched, open-jointed rainscreen | Pores sparkle with shadow under raking sun. | "vein-cut honed travertine in long horizontal slabs, open pores catching tiny shadows in warm raking sun, warm cream and honey tones" |
| **Limestone** | Soft buff, cream or grey, fine grain, often fossiliferous. Glows in low sun and goes cool and flat in overcast. | Ashlar coursing, drafted margins, sawn or fine-rubbed face, lime mortar 3–5 mm | Light gradients move softly across a near-matte surface. | "fine-grained buff limestone ashlar in precise coursing, tight lime mortar joints, glowing softly in late-afternoon sun" |
| **Granite** | Speckled crystalline, mica glints. Flamed gives a rough-sparkling finish; polished gives deep mirror. | Flamed, honed, split-face; kerbs, setts; 3–6 mm joints | Mica glints twinkle as the camera moves. | "flamed silver-grey granite paving with tiny mica glints, crisp sawn edges" |
| **Slate** | Dark blue-grey to green-black, cleft riven surface, subtle sheen when wet. | Riven tiles, double-lap roof courses, copper nails, diminishing courses | Wet slate mirrors the sky; sheen rolls across riven planes. | "riven Welsh slate roof in diminishing courses, rain-darkened with a soft silvery sheen" |
| **Basalt** | Near-black, fine-grained, sometimes columnar. Honed basalt is velvety; flamed is grey-black. | Columnar jointing, honed slabs, water features | Reflects as a dark satin mirror when wet. | "honed black basalt with a velvety matte surface, deepening to a dark satin mirror where water flows over it" |
| **Marble** | Translucent subsurface glow, dramatic veining (Calacatta, Carrara, Nero Marquina), polished or honed. | Book-matched slabs, mitred edges, 1 mm joints | Veins must stay locked to the surface. Light glows through thin edges. | "book-matched Calacatta marble with bold grey veining flowing continuously across mitred edges, soft translucent glow in diffused light" |

### 2.3 Brick

| Aspect | Vocabulary | Phrases |
|---|---|---|
| Handmade / waterstruck | Irregular arrises, creased faces, colour variation (clinker, red, buff, grey), sandfaced | "handmade waterstruck brick with softly irregular arrises and warm variegated red and plum tones" |
| Glazed | Specular ceramic face, subtle wobble in reflections, colour depth | "glazed bricks in deep bottle green, each face catching its own slightly wavering reflection of the sky" |
| Bonds | Flemish (alternating headers and stretchers), English (alternating courses), stretcher, stack bond, hit-and-miss / perforated (jali-like screens) | "Flemish bond brickwork with darker burnt headers forming a quiet diaper rhythm", "perforated hit-and-miss brick screen casting a dappled grid of light onto the floor" |
| Mortar joints | Flush, recessed / raked (deep shadow lines), weather-struck, bucket-handle; lime mortar (soft, pale) vs cement (grey, hard); 10 mm standard, thin-joint 3 mm | "deeply raked lime mortar joints drawing crisp horizontal shadow lines in raking light" |
| Details | Soldier courses, corbelling, brick-on-edge copings, dog-tooth, arched heads, pier rhythm | "corbelled brick cornice stepping outward course by course" |
| Motion | Course lines must remain level and continuous; raking light during a lateral track animates every joint | "brick courses running perfectly level as the camera tracks, each mortar joint sharp and continuous" |

### 2.4 Timber

| Type | Visual / light behaviour | Detail vocabulary | Phrases |
|---|---|---|---|
| **CLT** | Pale spruce, visible lamella edges on exposed slab edges, finger joints, warm diffused glow | Panel joints, exposed soffits, screw patterns, lamination layers | "exposed cross-laminated timber soffit in pale spruce, crisp panel joints, layered lamella edges visible at the slab edge, warm diffused daylight" |
| **Glulam** | Long laminated beams with parallel glue lines, curved members possible | Steel flitch plates, concealed dowel connections, knife plates, bolted shoes | "long glulam beams with fine parallel lamination lines, meeting the column through a concealed steel knife-plate connection" |
| **Shou sugi ban / yakisugi** | Charred cedar. Heavy char gives deep "alligator" cracking and silvery-black iridescence; light char brushed gives black with the grain raised; oiled gives a satin black | Vertical board-and-batten, open-jointed rainscreen | "yakisugi charred cedar cladding with deep alligator-cracked char, silvery-black iridescence where the sun grazes it" |
| **Oak** | Warm honey to grey, ray fleck (quarter-sawn), cathedral grain (crown-cut), oiled satin | Mortise and tenon, oak pegs, chamfers, fumed or smoked oak | "quarter-sawn white oak with silvery ray fleck, hand-oiled satin finish, softly chamfered edges" |
| **Larch / cedar cladding** | Fresh: orange-pink. Weathered: silver-grey, uneven (darker under eaves, silver where rain-washed) | Vertical boards, open joints 8–10 mm, battens, stainless fixings in line | "vertical Siberian larch boards weathered to soft silver-grey, warmer honey tones sheltered beneath the deep eave, stainless screws in neat lines" |
| **Shingles / shakes** | Overlapping, staggered butts, rich shadow texture, silvering | Coursing exposure, staggered joints, curved-roof wrapping | "hand-split cedar shingles in staggered courses, each butt casting a small shadow, weathered silver" |
| **Motion** | Grain runs continuously along members; warm light gradients glide; timber slats generate strong parallax rhythms during lateral tracks | | "slatted oak screen; the vertical battens stay evenly spaced as the camera glides past, light flickering softly between them" |

### 2.5 Metals

| Metal | Visual / light behaviour | Age and patina | Detail vocabulary | Phrases |
|---|---|---|---|---|
| **Corten / weathering steel** | Matte, velvety, deep russet to chocolate ("testa di moro"). Early stage: patchy orange and blue-grey. Stable dark brown at about 12–18 months [R]. Welds patina more slowly, giving uneven shading [R]. | Rust run-off stains adjacent paving and concrete early on [R] | Folded plate, laser-cut perforations, plate thickness at edges, standing reveals | "matte Corten weathering steel in deep chocolate and rust tones, velvety oxidised surface, faint warm rust staining on the pale stone below" |
| **Zinc** | Natural: shiny, then a uniform matt grey [R VMZINC]. Pre-weathered: Quartz-Zinc mid-grey and Anthra-Zinc charcoal; Pigmento blue/green/red with grain visible through the colour [R] | Stable pre-weathered appearance | Standing seams (25 mm upstands at 430–600 mm centres), angled seams, flat-lock panels, interlocking shingles | "pre-weathered Quartz-Zinc standing-seam roof, soft mid-grey, crisp seams catching a thin highlight line in the low sun" |
| **Copper** | Bright: salmon-pink. Then russet and chestnut brown within months, chocolate over years, green (verdigris) after about 7–30 years depending on climate, bluer at the coast [R] | Pre-patinated green and brown products exist [R] | Standing seam, shingles, flat-lock, domes, gutters | "copper cladding mellowed to deep chocolate brown with streaks of blue-green verdigris along the drip edges" |
| **Brass** | Warm gold, polished vs brushed vs darkened (living finish); fingerprints and handling wear | Handles, kick plates, edge trims, screens | | "brushed brass door pull softly darkened by touch, warm specular glint as the light passes" |
| **Bronze** | Darker, chocolate to gold, statuary finish, rich depth | Window frames, doors, fins | | "slim bronze window frames with a deep statuary patina, soft warm highlights along each mullion" |
| **Anodised aluminium** | Satin, even, slightly metallic depth; champagne, bronze or natural silver | Extruded fins, mullion caps, cassette panels | | "champagne anodised aluminium fins in a precise vertical rhythm, satin sheen rolling across them as the camera moves" |
| **Perforated / expanded mesh** | Semi-transparent by day, glowing veil at night; moiré risk | Perforation pattern, open-area gradient, folded edges | | "perforated anodised aluminium screen with a graded perforation pattern, translucent by day, glowing softly from within at dusk" |

**Motion behaviour of metals [I]:** Specular highlights slide along seams and fins as the camera moves, which is the strongest cue for selling the material. Ask for highlights "rolling", "gliding" or "tracing a thin line" along edges. Keep repetitive fine perforations at mid-distance or soft focus, since fine regular patterns are where AI models flicker. Write that as "perforated screen seen at mid-distance, its pattern reading as a soft even texture."

### 2.6 Glass

| Type | Visual / light behaviour | Detail vocabulary | Phrases |
|---|---|---|---|
| **Low-iron** | Water-white edges (versus green float edges), high clarity, near-invisible in diffuse light | Structural silicone joints, glass fins, frameless corners | "low-iron glass with water-clear edges, frameless corner meeting in a hairline silicone joint" |
| **Curtain wall** | Mirror-like at oblique angles, transparent at normal incidence (Fresnel); reflections of sky and trees; slight panel-to-panel reflection waviness (roller-wave distortion) sells realism | Mullion and transom grid (1.5 m module typical), pressure plates, caps, spandrel panels, unitised joints | "unitised curtain wall on a strict 1.5 m mullion grid, reflections of drifting clouds sliding across the panes, each pane with a faintly individual reflection" |
| **Fritted** | Ceramic dot or line patterns, gradient frit, softens reflections | Frit density gradient | "glass with a fine white ceramic frit gradient, dense at the top, fading to clear at eye level" |
| **Channel glass (U-glass)** | Translucent, milky, linear vertical channels, glowing lantern at night | Vertical channels at about 260–330 mm, aluminium head and sill frames | "translucent channel glass in tall vertical profiles, diffusing daylight to a soft milky glow, glowing like a lantern at dusk" |
| **Interior glass** | Reflections layering inside and out, double images | | "interior partitions of clear glass layering soft reflections of the courtyard over the room beyond" |

**Glass in motion [I]:** Reflections must move at the correct parallax rate: distant sky reflections move slowly while near trees move faster. Write "reflections of the trees glide across the glass in step with the camera move". Mullion rhythm is the main stability risk. Write "mullions perfectly vertical, evenly spaced and continuous from ground to parapet".

### 2.7 Plaster, render, tile, textiles, membranes

| Material | Visual / detail | Phrases |
|---|---|---|
| **Lime render / plaster** | Soft, chalky, slightly undulating, hand-trowelled marks, gentle colour mottling; tadelakt (polished, waterproof, satin); clay plaster (earthy, matte) | "hand-trowelled lime plaster walls in warm chalk white, gentle undulations revealed by raking morning light", "satin tadelakt in soft terracotta, faint trowel marks glowing in candlelight" |
| **Shadow gaps and reveals** | Recessed skirting, flush doors, frameless openings | "a crisp 10 mm shadow gap where the plaster wall meets the oak floor" |
| **Tile / ceramics** | Zellige (handmade, uneven glaze pooling, each tile a slightly different reflection), terracotta (matte, warm), faience, Japanese tile, glazed ceramic façade fins | "handmade zellige tiles in sea green, each glaze pooling unevenly so the wall shimmers with tiny individual reflections", "unglazed terracotta floor tiles, warm and matte, slightly worn at the threshold" |
| **Textiles** | Linen sheers (translucent, breathe in a breeze), wool bouclé, felt acoustic panels, velvet | "floor-to-ceiling linen sheers glowing with backlight and drifting gently in the breeze" |
| **Membranes / ETFE / PTFE** | ETFE cushions (inflated, faint iridescent sheen, printed frit), PTFE tensile fabric (translucent white, luminous) | "inflated ETFE cushions with a faint pearlescent sheen, softly translucent against the sky", "taut white PTFE membrane canopy glowing with diffused daylight" |

### 2.8 Water, landscape, snow and ice

| Element | Visual / motion | Phrases |
|---|---|---|
| **Reflecting pool** | Mirror calm with occasional ripples; edge detail (knife edge, infinity edge, stone coping) | "a still black reflecting pool holding a perfect mirror image of the façade, a slow ripple crossing it from a falling leaf" |
| **Rills, weirs, cascades** | Laminar sheet-flow over a weir lip, glassy edge, foam at the base | "water slides in a glassy laminar sheet over a knife-edge bronze weir" |
| **Rain on surfaces** | Darkening, specular sheen, beading on glass, puddle reflections, drip lines | "rain darkens the limestone in soft patches, droplets bead and slide down the low-iron glass, puddles mirror the warm interior light" |
| **Planting** | Specific species aid realism: birch (white bark, trembling leaves), multi-stem Amelanchier, ornamental grasses (Miscanthus, Calamagrostis), moss, ferns, Japanese maple | "multi-stem birch trees with trembling leaves, drifts of feather reed grass swaying in a light breeze" |
| **Ground** | Gravel (self-binding, crunch), granite setts, decking, lawn edges | "pale self-binding gravel path edged in Corten steel strip" |
| **Snow** | Soft subsurface glow, blue shadows, crisp edges on roof ledges, accumulation on horizontal surfaces only, footprints | "fresh snow resting on every horizontal ledge, soft blue shadows, the warm interior glowing through the windows" |
| **Ice / frost** | Hoarfrost crystals on timber, frozen pond sheen, icicles at eaves | "delicate hoarfrost feathering the edges of the larch boards, catching the first low sun" |
| **Fog / haze** | Volumetric beams, soft silhouettes | "morning mist drifting low through the pines, soft shafts of light falling between the trunks" |

---

## 3. Detail and macro shots

### 3.1 The detail-insert grammar [I]

1. **Junction shots:** Where two materials meet, such as timber on stone, glass on steel, roof edge on sky, or column base on plinth. These tell the tectonic story. Frame at close-up or medium-close, at a slight angle to reveal depth.
2. **Texture shots:** Macro across a single surface with raking light, such as board-marked concrete, travertine pores or yakisugi char.
3. **Hand / craft shots:** A hand running along a handrail, a door pull, a carpenter's joint or stitched leather. Use these sparingly and keep the hand anonymous.
4. **Light-moving-across-material shots:** Locked-off camera; a sun patch, louvre shadow or cloud shadow travels across the surface. These are the most stable AI shot type and among the most beautiful.
5. **Weather-on-material shots:** Rain beading, droplets running off a zinc seam, snow settling on a ledge, condensation on a window.

### 3.2 Camera and lens choices for details [I/R]

- Macro or close-focus lens (60–105 mm macro equivalent [R]), shallow depth of field, slow lateral slide of 10–30 cm, or a gentle push-in.
- Rack focus between two planes, e.g. foreground joint to background landscape.
- Locked-off frame with light moving gives maximum stability.
- Raking light from a low sun or grazing artificial light gives relief.

### 3.3 Detail prompt templates (positive)

- *Junction:* "Close-up of the junction where a slender bronze window mullion meets the honed limestone sill, a precise 5 mm shadow gap between them, warm late sun grazing the stone's fine grain, shallow depth of field, the camera slides slowly to the right by a hand's width."
- *Texture:* "Macro shot gliding slowly across board-formed concrete, Douglas fir grain imprinted in the surface, low golden sun raking across the ridges, each tiny air pocket casting a pin-point shadow, fine film grain."
- *Light movement:* "Locked-off frame of a lime-plastered wall; a sharp slatted shadow from the timber brise-soleil travels slowly across the plaster as the afternoon passes, the gentle undulations of the hand-trowelled surface revealed by the moving light."
- *Rain:* "Close-up of a pre-weathered zinc standing seam in steady rain, droplets gathering along the seam and running down in bright beads, the matte grey surface darkening to a soft sheen, audio: close rain patter on metal."
- *Craft:* "A hand slides along a hand-oiled oak handrail with a softly rounded profile, warm satin sheen following the palm, the black steel balusters below in soft focus."

---

## 4. Keeping architecture stable and photoreal using positive language

### 4.1 Why slow and static helps [R/I]

- Video models "do not know a building is a solid object; they predict pixels" [R, Hailuo field notes]. Every frame of large camera displacement asks the model to re-solve perspective, which lets mullions, courses and edges drift.
- Pure text-to-video lets the model redefine the perspective grid every frame. A first frame (image-to-video) anchors it [R].
- Shorter clips hold better: Kling guidance says 3–6 s [R, fal], and practitioners use 4–6 s clips assembled in an edit [R]. Warping tends to appear late in longer generations [R].
- Orbits, parallax sweeps, complex crane sweeps and fast pans shear edges. Locked-off frames, single-axis slow dollies and slow tilts hold [R].
- Fine repetitive patterns (lattices, mesh, small tiles at distance) are the hardest to hold. Large clear geometric units are more stable [R].
- High-contrast, well-defined light helps edge tracking. Heavy fog or very low light makes edges harder to hold [R]. Where mist is wanted, keep the building crisp in the foreground and let the mist sit in the distance.

### 4.2 Stability phrase bank (all positive)

| Intent (author-side note) | Positive phrase to put in the prompt |
|---|---|
| Rigid geometry | "solid, rigid, immovable architecture; every wall, slab and frame holds its exact shape throughout the shot" |
| Straight edges | "precise, perfectly straight edges and crisp arrises" |
| Verticals | "true verticals, two-point perspective, architectural shift-lens correction; vertical lines stay parallel to the frame edges" |
| Façade rhythm | "consistent mullion spacing on a regular grid, every module identical and evenly repeated" |
| Coursing | "brick courses and stone joints run perfectly level and continuous" |
| Camera | "one slow, steady, single-axis camera move with smooth easing" |
| Fidelity to the first frame | "the building matches the opening frame exactly: same proportions, openings, materials and colours" |
| Calm scene | "only natural elements move: leaves, water, clouds, light and a few walking figures" |
| Continuous take | "one continuous, unbroken take" |
| Clean frame | "a clean, uncluttered photographic frame with the full image area devoted to the scene" (replaces "no text / watermark") |
| Audio | "audio: natural location ambience only: wind, birdsong, distant traffic hush, footsteps on stone" (replaces "no music") |
| People | "a few people walking naturally at the edges of frame, softly out of focus, with natural proportions and an unhurried gait" |

### 4.3 Rewrite rules for the skill (negative intent to positive prompt)

| Unwanted outcome | Positive replacement |
|---|---|
| warping / melting | "rigid, structurally solid, geometry locked across every frame" |
| flicker on fine patterns | "the perforated screen reads as a soft, even, stable texture at mid-distance" |
| wobbly verticals | "verticals stay plumb and parallel throughout" |
| fast or erratic camera | "a slow, deliberate, steady glide" |
| plastic CG look | "honest material imperfections: soft weathering, gentle staining, worn edges, fine film grain" |
| oversaturated | "restrained natural palette, true-to-life colour" |
| cuts appearing | "one continuous shot from start to finish" |
| extra floors or changed design | "exactly four storeys with the same window pattern as the opening frame" |
| distorted people | "natural, well-proportioned figures moving at an easy walking pace" |

### 4.4 Workflow matrix (materials-focused)

| Workflow | Best use in arch-viz | How to describe materials | Stability strategy |
|---|---|---|---|
| **Text-to-video** | Mood tests, atmospheric landscape, abstract material studies | Full material clause: material + finish + joints + light + age | Lowest geometric fidelity. Keep subjects simple and moves slow. |
| **First frame (I2V)** | Default for real projects: animate an approved render | Describe **motion, light change and what moves**. Restate key materials briefly to reinforce them ("the travertine stays warm cream as the sun lowers"). Seedance I2V: keep motion prompts short (one guide says under 20 words for simple moves [R]). | Render the still with verticals corrected (two-point perspective). The first frame defines the geometry. Seedance 2.5 `adaptive` aspect inherits the image framing [R]. |
| **First + last frame** | Dusk transitions (same view, day to dusk), controlled dolly between two renders, threshold to interior reveal | Name the change between frames ("daylight fades to blue hour, interior lights warm up room by room") | Keep both frames closely related; the wider the gap, the less predictable the result [V, BFL]. Same camera height and lens. |
| **Keyframes (FLUX 3 Video)** | Multi-beat sequences at timed waypoints | Prompt describes the motion between states [R] | Equal aspect ratio across keyframes [R]. Space them so each transition is achievable [V]. Duration must be set explicitly [V]. |
| **Multi-reference (Seedance `@image1`, Kling `@Element1`, Seedance 2.5 up to 50 files)** | Material swatches, façade details, landscape, camera-move reference video | Assign every reference a role: "@image1 = façade and massing; @image2 = travertine and bronze material reference; @video1 = camera movement only" [R]. Unassigned references bleed lighting and framing [R]. | Use an anchor shot fed back as `@video1` for consistency across a sequence [R]. In Seedance 2.0, first-frame mode and reference mode are separate; an unroled image becomes the first frame [R]. |

---

## 5. Example paste-ready prompts (positive only)

**A. Dusk hero, first frame + last frame (Seedance 2.x / Kling 3.0 / FLUX 3 Video)**
> Locked-off wide shot of a low pavilion of honed travertine and slender bronze mullions beside a still black reflecting pool. Over the shot, daylight fades into deep blue hour and the interior warms to a soft amber glow, room by room, mirrored perfectly in the water. Birch leaves tremble in a light breeze and a slow ripple crosses the pool. Solid, rigid architecture with true verticals and evenly spaced mullions, matching the opening frame exactly. 35 mm lens, gentle bloom around the interior lights, fine film grain. Audio: evening birdsong, soft wind, distant water trickle.

**B. Approach (I2V)**
> The camera dollies slowly and steadily forward at 1.6 m eye height along a pale gravel path toward the entrance; vertical larch boards weathered to silver-grey stay evenly spaced and plumb as the building grows in frame; drifts of feather reed grass sway at the path edges; soft overcast light. One continuous take. Audio: footsteps on gravel, light wind.

**C. Material insert (T2V or I2V)**
> Macro shot gliding slowly to the right across yakisugi charred cedar cladding, deep alligator-cracked char catching a silvery iridescence where low winter sun grazes it, a crisp open joint and a line of stainless screws passing through frame, shallow depth of field, fine film grain, calm and tactile.

**D. Interior reveal**
> The camera tracks slowly out of a narrow, dim board-formed concrete corridor and turns gently into a double-height hall washed with daylight from a long clerestory; a soft band of sun travels across the hand-trowelled lime plaster; linen sheers breathe at an open door; the oak floor carries long satin reflections. Rigid, perfectly stable architecture with straight edges throughout; the camera settles and holds on the final view. Audio: soft room tone, distant voices, a door latch.

**E. Multi-reference (Seedance)**
> @image1 is the façade and massing; @image2 is the copper and limestone material reference; @video1 is the camera movement only. A slow lateral track along the street elevation of @image1, copper panels mellowed to chocolate brown with blue-green verdigris at the drip edges, limestone base glowing in late sun, highlights gliding along each standing seam, geometry identical to @image1 throughout. Audio: quiet street ambience and footsteps on stone.

---

## 6. Gaps and cautions for the skill author

- No official, retrievable BytePlus prompt-guide body text was obtained (the pages exist but rendered as navigation only). Seedance prompting rules here are from fal, heyuan110, Segmind and similar [R].
- Kling 4.0 availability conflicts across sources. Default to Kling 3.0 wording and parameters and mention 4.0 as early access [R].
- FLUX 3 Video maximum resolution is reported as both 720p and 1080p at launch [R].
- "Plomp" could not be verified as a studio.
- Kling's `negative_prompt` field exists. The skill's positive-only rule means leaving it at its default or empty rather than writing exclusions.
- Several practitioner guides (fal, Seedance 2.5) use inline "no music / no cuts". The skill must convert these to the positive equivalents in §4.3.

---

## Sources

**Models**
- BytePlus ModelArk Seedance 2.0 / 2.5 docs index: https://docs.byteplus.com/docs/ModelArk/2291680 ; https://docs.byteplus.com/docs/modelark/seedance-2-0-prompt-guide
- fal.ai Seedance 2.0 prompting guide: https://fal.ai/learn/tools/seedance-2-0-prompting-guide
- fal.ai Seedance 2.5 workflows: https://fal.ai/learn/tools/seedance-2-5-workflows
- Seedance 2.0 prompt guide (heyuan110): https://www.heyuan110.com/posts/ai/2026-07-11-seedance-2-prompt-guide/
- Segmind, Seedance 2.5 real estate shots: https://blog.segmind.com/seedance-2-5-real-estate-video-every-shot-a-listing-needs/
- apiyi Seedance first-frame vs reference FAQ: https://docs.apiyi.com/en/faq/seedance-first-frame-mixed-with-reference.md
- Pixo, Seedance 2 first frame / reference: https://pixo.video/blog/seedance-2-first-frame-reference-image
- Renderforest, Seedance 2.5: https://www.renderforest.com/blog/how-to-use-seedance-2-5
- Leadde, Seedance 2.5 availability: https://leadde.ai/blog/where-to-use-seedance-2-5
- Kling 3.0 launch (Bernama): https://web11.bernama.com/en/press/news.php?id=2520757
- fal.ai Kling 3.0 Pro guide: https://fal.ai/learn/tools/how-to-use-kling-3-0-pro
- Kling 4.0 status reports: https://pixverse.ai/en/blog/kling-4-release-date ; https://www.gradually.ai/en/ai-models/kling-4-0/
- BFL FLUX 3 Video text-to-video guide: https://docs.bfl.ai/guides/prompting_video_text_to_video
- BFL FLUX 3 Video image-to-video guide: https://docs.bfl.ai/guides/prompting_video_image_to_video
- BFL skills repo: https://github.com/black-forest-labs/skills
- FLUX 3 Video coverage: https://www.mindstudio.ai/blog/flux-3-video-model-launch ; https://openrouter.ai/black-forest-labs/flux-3-video-20260804 ; https://runtimewire.com/article/black-forest-labs-flux-3-video-api-native-audio
- Hailuo field notes, structural warping in architectural AI video: https://hailuoai.video/pages/knowledge/troubleshooting-structural-warping-ai-architectural-video

**Arch-viz craft and studios**
- Studio Matrx, storytelling in motion: https://www.studiomatrx.org/students/architectural-visualization-rendering/storytelling-in-motion
- Studio Matrx, the storytelling shot: https://www.studiomatrx.org/students/architectural-visualization-rendering/the-storytelling-shot
- Autodesk University handout (Gabriel): https://static.au-uw2-stg.autodesk.com/Class_Handout_AS323037_Stephen_Gabriel.pdf
- ArchiCGI, shot types: https://archicgi.com/cgi-services/types-of-shots-in-animation/
- Filmnosis, Alex Roman interview: https://filmnosis.com/interviews/alex-roman-on-the-making-of-the-third-the-seventh/2
- Indigo forum, Alex Roman credits: https://indigorenderer.com/forum/viewtopic.php?p=89500
- fxguide, Above Everything Else: https://www.fxguide.com/?p=22143
- designboom, MIR interview: https://www.designboom.com/architecture/visualization-studio-mir-interview-trond-greve-andersen-mats-andersen-06-02-2021/
- Architizer, MIR: https://architizer.com/blog/practice/materials/the-art-of-rendering-mir/
- Kanto, MIR: https://kanto.ph/spaces/mir/
- Kanto, Luxigon: https://kanto.ph/?p=2931
- ArchDaily, BIG and Squint/Opera: https://www.archdaily.com/1019502/
- CGArchitect, Brick Visual: https://www.cgarchitect.com/features/articles/7a48f511-inside-look-how-brick-visual-built-an-architectural-fantasy
- Funambulist, Factory Fifteen: https://thefunambulist.net/editorials/great-speculations-urban-visions-by-factory-fifteen
- Chaos, Matthew Bannister / DBOX: https://www.chaos.com/blog/matthew-bannister-founder-dbox
- Autodesk, Binyan: https://area.autodesk.com/life-in-3d/from-sketch-to-render-using-3ds-max-binyan-studios
- CGArchitect / Chaos, imperfections: https://cgconnect.chaos.com/features/articles/1b719e03-add-imperfections-to-your-architectural-renderings
- Class Central, Photorealism Explained (Blender Guru): https://classcentral.com/course/youtube-photorealism-explained-133286
- RedShark, imperfection in CG: https://www.redsharknews.com/post-vfx/item/4784-can-you-create-perfection-with-imperfection
- Design Observer, Shulman and Stoller: https://designobserver.com/feature/ezra--julius/19788

**Materials and light**
- Copper patina information: https://www.worldcoppersmith.com/copper-patina-information/
- Aurubis Nordic Copper brochure: https://archipro.co.nz/assets/MemberUploads/Aurubis-Nordic-Copper-Architectural-Brochure.pdf
- City Design Corten finishes: https://www.bsfg.co.uk/media/82/da/d1/1773763550/CITY-DESIGN-FINISHES-CORTEN-2026-03-17.pdf
- Weathering steel FAQ: https://archipro.co.nz/article/the-answers-to-7-common-questions-about-weathering-steel-aka-corten-straightcurve-garden-edging
- VMZINC surface aspects: https://architizer.com/blog/practice/materials/vmzinc-surface-aspects/
- VMZINC Pigmento: https://www.buildingcentre.co.uk/news/articles/vmzinc-adds-bespoke-pigmento-colours
- Board-formed concrete: https://build-construct.com/concrete/board-formed-architectural-concrete-techniques-materials-and-design/ ; https://www.jlconline.com/how-to/interiors/tips-for-building-with-board-form-concrete_o/
- Abodo, in-situ concrete finishes: https://www.abodo.co.nz/resources/articles/architectural-in-situ-concrete-finishes
- Raking light: https://en.wikipedia.org/wiki/Raking_light ; https://nationalgallery.org.uk/paintings/glossary/raking-light
- B&H, lighting to photograph textures: https://www.bhphotovideo.com/explora/lighting/tips-and-solutions/lighting-to-photograph-textures
- Wall grazing light: https://eldesign.com/pages/wall-grazing-lighting-for-textured-walls