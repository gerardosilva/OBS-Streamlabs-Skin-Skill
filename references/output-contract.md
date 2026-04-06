# Output Contract

When the user wants files, create a deliverable package with this layout:

```text
deliverables/<project-slug>/
  brand/
    skin-direction.md
    tokens.json
  scenes/
    scene-map.md
  overlays/
    webcam-frame.svg
    lower-third.html
    lower-third.css
    event-alert.html
    event-alert.css
    goal-bar.html
    goal-bar.css
  setup/
    obs-sources.md
    streamlabs-sources.md
```

## File Expectations

- `brand/skin-direction.md`
  - creative direction
  - palette rationale
  - type system
  - motion language
  - component behavior notes

- `brand/tokens.json`
  - canonical colors
  - font stacks
  - spacing units
  - border radii
  - shadows
  - animation timing tokens

- `scenes/scene-map.md`
  - scene names
  - active sources per scene
  - what changes between `starting-soon`, `live`, `brb`, and `offline`

- `overlays/*`
  - production-ready, editable files
  - transparent background unless explicitly designed otherwise
  - CSS variables wired to token names where possible

- `setup/*.md`
  - per-source placement
  - dimensions
  - stacking order
  - toggles and scene usage

## Delivery Rule

If the user asks only for a concept, do not create the whole package. Return:

- brief summary
- art direction
- component list
- recommended next implementation step

If the user asks for a working kit, create files instead of describing files.

## Format Matrix

Choose formats deliberately:

- `SVG`: webcam frames, badges, decorative corners, static chrome, logos the user owns
- `HTML/CSS`: lower thirds, alerts, goal bars, chat frames, modular browser sources
- `PNG`: only for flattened exports or user-requested static assets
- `WEBM`: only for explicit stingers or animation assets that cannot be achieved cleanly in CSS
- `JSON`: design tokens, configurable theme data, or simple alert payload structure

Default to `SVG` and `HTML/CSS` for editable overlays.

## Validation Hook

Before final delivery, run `references/validation-checklist.md`.
