# Brief Schema

Use this file when the user's request is too broad or underspecified.

## Core Inputs

Capture these first:

- creator or channel name
- streaming platforms
- content category or game
- audience vibe
- preferred tone in 3 to 5 adjectives
- brand colors to keep or avoid
- logo or mascot status
- webcam usage: none, small, medium, large
- chat box: yes or no
- sponsor slots: yes or no
- key overlays needed
- scene list needed

## Useful Follow-Ups

Ask only if they materially change the design:

- face-cam rectangle or circular crop
- desire for animated alerts versus static overlays
- whether the style should feel clean, loud, cute, technical, premium, retro, or chaotic
- whether the creator streams solo, with guests, or as a team
- whether the kit must support dark games, bright games, or both

## Fast Default Assumptions

If the user wants speed, assume:

- 16:9 canvas at `1920x1080`
- one webcam frame in the upper-left or lower-left, whichever leaves gameplay clearer
- one alert style for follow, sub, dono, raid, and member events
- one lower third for announcements and social handles
- one quiet persistent top or bottom accent bar
- a palette with one primary, one accent, one neutral dark, one neutral light

## Brief Output Format

Summarize the brief back in this structure before generating the kit:

```md
Project:
Audience:
Platform:
Primary mood:
Must keep:
Must avoid:
Required components:
Required scenes:
Assumptions:
```

