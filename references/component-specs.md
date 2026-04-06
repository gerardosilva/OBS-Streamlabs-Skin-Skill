# Component Specs

Use these defaults unless the brief gives stronger constraints.

## Webcam Frame

- target width: `18%` to `24%` of canvas on gameplay streams
- preferred corners: lower-left or upper-left unless the game HUD blocks them
- chrome weight: light to medium
- include: optional status label, subtle accent, and safe inner padding
- avoid: thick ornamental borders that shrink the camera feed

## Lower Third

- width: `28%` to `44%` of canvas
- height: `8%` to `14%` of canvas
- use for: creator name, guest tag, socials, announcements
- motion: one clean entrance, no constant animation
- hold readable contrast across bright and dark scenes

## Event Alert

- anchor: upper-center or lower-center depending on webcam placement
- lifetime: `3s` to `8s`
- entrance: `400ms` to `900ms`
- use more motion and contrast than persistent overlays
- keep text hierarchy obvious: event type first, supporter name second, amount or note third

## Goal Bar

- width: `24%` to `40%` of canvas
- height: `3%` to `7%` of canvas
- supports: followers, subs, donos, milestones
- show exact progress without forcing cluttered labels
- if space is tight, separate label from bar body

## Chat Frame

- place in side column or lower-right block
- reserve readable padding for platform chat widgets
- frame styling should not compete with message text
- if the user wants a decorative chat frame, make the text area itself quiet

## Sponsor Slot

- size small by default
- keep isolated from alerts and webcam
- must remain readable at a glance
- if multiple sponsors exist, rotate them intentionally instead of stacking tiny logos

## Scene Backplates

- `starting-soon`: strongest atmosphere, timers, social prompts, music or status area
- `live`: lightest persistent chrome
- `brb`: stronger messaging than live, but not visually louder than starting soon
- `offline`: schedule, call to action, and clean link hierarchy

