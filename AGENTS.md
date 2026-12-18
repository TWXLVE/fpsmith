# AGENTS.md — FPSmith

FPSmith is an AI skill for maximum gaming FPS on Windows 11 and macOS. The
canonical workflow lives in `.agents/skills/smithing/SKILL.md`; platform
details live in `.agents/skills/smithing/references/`.

## For agents working in this repository

- Read the canonical skill before changing behavior or answering optimization
  questions.
- Keep every file in English.
- Keep the safety contract intact: no BIOS/firmware writes, no overclocking
  automation, no destructive commands, no silent security changes.
- Keep the watermark and attribution to Maurice Vietze (TWXLVE) in every skill
  and entry point.
- When adding an agent entry point, point it at the canonical skill instead of
  duplicating the full text.

## Layout

| Path | Purpose |
| :--- | :--- |
| `.agents/skills/smithing/` | Canonical skill (open Agent Skills standard) |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests |
| `.opencode/` | OpenCode command and primary agent |
| `.github/` | Copilot instructions and skill pointer |
| `docs/` | Planning notes |
| `engine/` | Analysis engine notes |
| `strategy/` | Cross-platform strategy |

## Watermark and license

FPSmith — created by Maurice Vietze (TWXLVE),
https://github.com/TWXLVE/fpsmith. Licensed under the FPSmith Non-Commercial
License 1.0. Attribution and watermark must remain intact. Commercial use
requires written permission.
