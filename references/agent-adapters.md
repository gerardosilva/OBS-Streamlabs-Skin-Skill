# Agent Adapters

This repository is intentionally source-first.

The canonical behavior lives in `SKILL.md`. Do not fork the instructions per agent unless a runtime requires a wrapper.

## Adapter Rule

For Codex or OpenAI-compatible runtimes:

- use `SKILL.md` as the canonical instruction file
- use `agents/openai.yaml` for UI metadata

For Claude, Gemini, OpenClaw, or any other runtime:

- treat `SKILL.md` as the base system or skill prompt
- keep reference files in the same relative locations
- load references on demand instead of merging everything into one huge prompt

## Portability Guidelines

- preserve file names and relative paths
- keep repo-specific logic out of the prompt unless the target runtime requires it
- wrap the skill, do not rewrite it
- if another runtime needs a manifest or registry file, point it back to `SKILL.md`

## Minimal Wrapper Template

Use a wrapper like this if the runtime needs one:

```md
Load `SKILL.md` as the main instruction set for this skill.
Load files from `references/` only when the task requires them.
Prefer creating concrete overlay deliverables over high-level design talk.
```

