# cinematic-video-prompt

A Claude skill for writing video-generation prompts for architectural animation: competition films, arch-viz, interiors, landscape, and material and detail shots. It writes for Seedance 2.0 and 2.5, Kling VIDEO 4.0 and FLUX 3 Video, and turns a brief, a render, a set of references or a shot list into paste-ready prompts that read as one photographed, directed shot of a real building.

For still images, use the companion skill, [cinematic-image-prompt](https://github.com/lukeparkhurst-alt/cinematic-image-prompt).

## The principle

The camera moves gently, the world moves softly, the building never moves. Light, weather, water, planting, fabric and people carry the motion. The architecture stays rigid, photoreal and constant from the first frame to the last.

## Positive prompts only

Every prompt describes only the wanted state. None of the target models has a negative-prompt field in its current version, and naming an unwanted thing tends to bring it into the shot. So the skill prevents each failure by describing its opposite: "rigid, perfectly stable architecture; straight true verticals; mullion spacing constant through the whole shot; one continuous take". Real switches, such as audio or watermarks, go in the request parameters rather than the prose.

## What it does

1. Reads the brief: model and host, workflow, number of shots, each shot's one job, the building and its identity anchors, materials, site, season, light, aspect ratio and duration.
2. Chooses the workflow. Where renders or a model exist, it defaults to an image-conditioned route (first frame, first and last frame, keyframes or references) and keeps text-to-video for mood and concept studies.
3. Gives every reference one role, hero building first, and keeps the same set and order across a sequence.
4. Builds a continuity bible that separates what never changes (massing, openings, module counts, materials, joints) from what can (camera, light, weather, people).
5. Designs one camera move per shot, with a start, route, direction relative to the building, speed and end state.
6. Writes the light by source, direction, quality, colour temperature, contrast and behaviour over time, and keeps the sun plausible for the site and season.
7. Writes each material as a system: material, finish, joint or module, light response and age.
8. Translates a named director, film or studio into observable choices of lens, movement, light, palette and pacing, without putting the name in the prompt.
9. Checks every prompt against a silent preflight, including a scan for negative wording and the host's own syntax, then returns the prompt with a settings line in the host's field names.

## Contents

| File | Covers |
|---|---|
| `SKILL.md` | Entry point: positive-only rule, model defaults, workflow, output contract, architectural defaults |
| `references/01_seedance.md` | Seedance 2.0, Fast, Mini and 2.5: versions, hosts and field names, modes, limits, reference syntax per host, multi-shot, audio, seeds, chaining |
| `references/02_kling.md` | Kling VIDEO 4.0 and 4.0 Flash: kling.ai entry points, host schemas, limits, reference tags, Smart Storyboard, multi-prompt |
| `references/03_flux_video.md` | FLUX 3 Video, Video Edit and Upscale, FLUX image models as keyframe generators, the model routing table, lessons from other video models |
| `references/04_camera_language.md` | Shot sizes, angles, lenses, depth of field, tilt-shift, the movement vocabulary, speed and easing, what each move reveals in a building |
| `references/05_light_and_composition.md` | Light grammar, natural conditions including polar and winter light, colour temperature, daylit interiors, atmospherics, reflections, composition, grading |
| `references/06_directors_and_styles.md` | Villeneuve, Nolan and Cameron in depth, a wider set of directors and cinematographers, architectural filmmakers and studios |
| `references/07_materiality_and_archviz.md` | Arch-viz film structure and pacing, sound, what reads as photographic, a materials encyclopedia, detail and macro shots, stability language |
| `references/08_workflows_and_positive_prompting.md` | Choosing a workflow, image-to-video prompting, keyframe design, reference roles, keyframe pipelines from 3D, continuity, the negative-to-positive conversion table |
| `references/09_templates_and_examples.md` | Prompt architecture and word counts, templates per workflow and model, a 24-shot architectural library, director-informed examples, a complete worked sequence for a bathhouse film, settings-line formats, the preflight |
| `research/` | The source research behind each reference file, with every link |

Facts in the reference files carry evidence labels: **[V]** verified against a primary source or a host's published schema, **[R]** reported by a secondary source, **[I]** an inferred recommendation to test before relying on it.

## Install

**Claude Code**

```bash
git clone https://github.com/lukeparkhurst-alt/cinematic-video-prompt ~/.claude/skills/cinematic-video-prompt
```

On Windows the folder is `%USERPROFILE%\.claude\skills\`. To install it for one project only, clone it into that project's `.claude/skills/` folder instead.

Claude uses the skill when you ask for video or animation prompts, or you can call it directly:

```
/cinematic-video-prompt animate this render as a slow dusk push-in --model kling4 --mode i2v --host fal
```

**Claude apps**

Download the repository as a ZIP (Code, then Download ZIP) and upload it under Skills in Claude's settings.

**Other models and tools**

The files are plain Markdown. `SKILL.md` and the reference files work as a system prompt or knowledge base with any capable language model.

## Example requests

- "A 60-second competition film for this museum in eight shots, Seedance 2.5, from these four renders."
- "Animate this interior render: first frame only, morning light moving across the floor, 8 seconds."
- "Two keyframes from the model, approach and threshold. Write a first-and-last-frame prompt that joins them."
- "A slow orbit of the tower in the spirit of Villeneuve, Kling 4.0, 21:9."

## Models

Model facts were checked on 2 November 2026. Video models and their hosts change quickly, so check limits, field names and prices against the provider's documentation before relying on a specific number. The skill is written to avoid promising features that have not been released.

## Licence

MIT. See [LICENSE](LICENSE).

## About

Made by [Afterform Studio](https://www.afterform.co.uk), an architect-led studio working across architecture, visualisation, film and AI. The release is described on [AF_LAB](https://www.afterform.co.uk/af-lab/cinematic-prompt-skills/).
