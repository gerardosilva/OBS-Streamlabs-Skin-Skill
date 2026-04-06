# Platform Rules

Use these rules when generating production-ready stream skins.

## Shared Rules

- Default to transparent-background browser sources where possible.
- Prefer SVG, CSS, and lightweight transforms over heavy video loops for persistent overlays.
- Keep persistent overlays away from the center third of the canvas.
- Avoid covering common HUD areas for the user's game or content category.
- Use web-safe or properly licensed fonts. If the font is unknown, provide a fallback stack.

## OBS

- Treat each visual element as a separate source whenever reuse helps scene composition.
- Browser source overlays should degrade cleanly if custom fonts fail to load.
- Keep looping animation CPU/GPU cost modest. Persistent overlays should remain smooth on creator machines that are already encoding video.
- Document exact source size, position, and stacking order in setup notes.

## Streamlabs

- Assume the user may install overlays through browser sources or scene duplication.
- Favor fewer moving parts when the same effect can be achieved with one reusable overlay file.
- Name sources clearly so non-technical creators can wire them without guesswork.

## Safe Zones

Start with these defaults unless the user overrides them:

- webcam frame: one corner, occupying roughly `16%` to `22%` of width
- chat box: side column or lower-right block
- top banner: max `12%` of height
- lower banner: max `14%` of height
- alert area: upper-center or lower-center without blocking webcam

## Animation Guidance

- persistent elements: `150ms` to `400ms` transitions
- alerts: `400ms` to `1200ms` entrance, short hold, clean exit
- use easing intentionally and specify it
- avoid constant pulsing, flicker, or particle spam unless the user explicitly wants that look

