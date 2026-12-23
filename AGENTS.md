# AGENTS.md — FPSmith

FPSmith is a safety-first agent skill for gaming performance optimization on
Windows 11 and macOS. The canonical workflow lives in `skills/smithing/SKILL.md`;
platform details live in `skills/smithing/references/`.

## For agents working in this repository

- Read the canonical skill before changing behavior or answering optimization
  questions.
- Keep every file in English.
- Keep the safety contract intact: no BIOS/firmware writes, no overclocking
  automation, no destructive commands, no silent security changes.
- Never persist personal or hardware-identifying data: no hardware serials,
  UUIDs, MAC addresses, machine names, local user paths, location, account
  names, or scan/benchmark dumps in repository files, long-lived logs, or shared
  artifacts. Keep scan output ephemeral, delete temporary files, and redact
  identifiers in examples.
- Keep the watermark and attribution to Maurice Vietze (TWXLVE) in every skill
  and entry point.
- When adding an agent entry point, point it at the canonical skill instead of
  duplicating the full text.
- Keep `plugin.json`, `.claude-plugin/plugin.json`, and the skill's `version`
  metadata on the same version.

## Layout

| Path | Purpose |
| :--- | :--- |
| `skills/smithing/` | Canonical skill (Agent Skills standard and plugin package) |
| `plugin.json` | Portable Agent Plugins v1.0.0 manifest |
| `.agents/skills/smithing/` | Codex/OpenCode project entry point (points to canonical skill) |
| `.github/skills/smithing/` | Copilot project entry point (points to canonical skill) |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests |
| `.opencode/` | OpenCode command and primary agent |
| `.github/` | Copilot instructions and skill pointer |
| `docs/` | Planning notes, privacy, publishing |
| `engine/` | Analysis engine notes |
| `strategy/` | Cross-platform strategy |

## Watermark and license

FPSmith — created by Maurice Vietze (TWXLVE),
https://github.com/TWXLVE/fpsmith. Licensed under the FPSmith Non-Commercial
License 1.0 (source-available; not an OSI-approved open-source license).
Attribution and watermark must remain intact. Commercial use requires written
permission.
