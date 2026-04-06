---
name: stream-skin-forge
description: Design and generate branded stream skin systems for OBS and Streamlabs, including overlays, alerts, panels, scene kits, browser-source code, setup maps, and creator-specific visual direction.
---

# Stream Skin Forge

Use this skill when the user wants a new streaming skin, a redesign, or a full overlay system for OBS or Streamlabs.

It is meant for work such as:

- Twitch, Kick, YouTube Live, or multistream branding
- gamer, VTuber, podcaster, educator, or talking-head stream kits
- overlay packs, alerts, lower thirds, webcam frames, goal bars, chat boxes, BRB scenes, and sponsor placements
- browser-source implementations in HTML, CSS, SVG, and lightweight JS

## Goal

Turn a creator brief into a skin system that can actually be produced and wired into OBS or Streamlabs.

Default to editable deliverables such as HTML, CSS, SVG, JSON, and setup notes. Do not default to vague moodboards or hand-wavy art direction.

## Workflow Routing

Choose exactly one mode before generating work:

- `concept-only`: creative direction, token system, component family, and scene behavior without full file generation
- `production-pack`: production-ready files following `references/output-contract.md`
- `existing-brand-refresh`: preserve recognizable brand cues while updating structure, polish, legibility, and implementation quality

If the user is vague and asks for "a skin", default to `concept-only`.
If the user asks for files, a pack, overlays, browser sources, or setup steps, use `production-pack`.
If the user provides current assets, screenshots, colors, or brand rules, prefer `existing-brand-refresh`.

## First Pass

Before designing anything:

1. Identify the creator, audience, content category, and desired mood.
2. Route to one workflow mode.
3. Check what inputs are missing with `references/brief-schema.md`.
4. Select a matching creator profile from `references/content-profiles.md` if one applies.
5. If the brief is thin, ask only the smallest set of focused questions needed to avoid guessing badly. If the user prefers speed, make explicit assumptions and continue.

## Default Scope

If the user asks for a "skin" without narrowing the request, produce:

- a concise visual direction
- a token system for color, type, spacing, and motion
- scene concepts for `starting-soon`, `live`, `brb`, and `offline`
- component specs for webcam frame, lower third, alert, chat box, goal bar, and sponsor slot
- source maps for OBS and Streamlabs
- export guidance and asset list

If the user asks for implementation, follow `references/output-contract.md` and reuse the starter files in `assets/starter-pack/`.

## Required System Output

Every response, regardless of mode, must include these four layers:

1. `visual principle`: the central idea that keeps the pack cohesive
2. `token set`: color, type, spacing, shape, and motion rules
3. `scene behavior`: what changes across `starting-soon`, `live`, `brb`, and `offline`
4. `component family`: how webcam, lower third, alerts, chat, goals, and sponsor elements relate

Do not return isolated component ideas without the system that connects them.

## Design Rules

- Prioritize legibility on video first. The stream content is the primary subject.
- Keep motion restrained and purposeful. Alerts can be loud; persistent overlays should be quieter.
- Design on a `1920x1080` baseline unless the user explicitly needs another format.
- Reserve safe space for webcam, subtitles, chat, scoreboards, and sponsor slots.
- Keep branding consistent across scenes instead of treating each scene like a separate design.
- Use exact filenames and output structure from `references/output-contract.md` when creating files.
- If no image-generation or rendering tool is available, produce production-ready SVG/CSS/HTML directions rather than pretending raster art exists.
- Use `references/component-specs.md` when sizing or positioning common components.

## Platform Rules

Read `references/platform-rules.md` when:

- choosing source types or file formats
- implementing browser sources
- deciding animation intensity or performance budgets
- mapping layers for OBS versus Streamlabs

## Output Style

When returning the design itself, avoid generic phrases like "make it pop" or "modern gaming aesthetic."

Instead, specify:

- concrete palette choices
- typography mood and hierarchy
- material cues such as glass, chrome, ink, neon, paper, CRT, wireframe, metallic paint, or matte plastic
- animation timing, easing, and trigger conditions
- where each element sits on screen and why

## Production Expectations

When writing files, prefer this order:

1. `brand/skin-direction.md`
2. `brand/tokens.json`
3. `scenes/scene-map.md`
4. overlay files
5. setup files

If the user provides an existing brand, preserve its recognizable cues and update the system around them. Do not clone other creators, esports teams, or copyrighted game UI.

Before finalizing any production output, run the checks in `references/validation-checklist.md`.

## Licensing And IP

- Do not copy another creator's overlays, logo system, mascot, or UI language closely enough to be a clone.
- Do not use game logos, sprites, rank badges, or publisher-owned UI unless the user explicitly provides rights-cleared assets.
- Use fonts that are licensed, commonly available, or clearly replaceable with stated fallbacks.
- If a requested style is too derivative of a known brand or creator, translate the underlying traits into an original system instead of matching it directly.

## Examples

If the user struggles to describe what they want, load `references/example-briefs.md` and mirror that brief shape.

## References

Load only the references needed for the task:

- `references/brief-schema.md` for intake and missing inputs
- `references/content-profiles.md` for creator-type defaults
- `references/platform-rules.md` for implementation constraints
- `references/component-specs.md` for component sizing and behavior
- `references/output-contract.md` for file layout and naming
- `references/validation-checklist.md` for delivery QA
- `references/example-briefs.md` for canonical brief examples
- `references/agent-adapters.md` when packaging the skill for another AI runtime
