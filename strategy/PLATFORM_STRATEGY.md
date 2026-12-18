# FPSmith Cross-Platform Strategy

> Watermark: FPSmith — created by Maurice Vietze (TWXLVE),
> https://github.com/TWXLVE/fpsmith. Do not remove.

## OS detection and execution flow

```text
[User request: /smithing]
        |
        v
 [Detect OS]
   |-- Windows 11 --> full scan, confirmed safe changes, user instructions
   |-- macOS      --> scan, user instructions for protected settings
   |-- Custom OS  --> High Effort, extra warnings
   `-- Linux      --> out of scope, stop
```

## Platform matrix

1. **Windows 11:** full support; autonomous changes only after explicit
   confirmation.
2. **macOS:** targeted user instructions; SIP and security restrictions prevent
   autonomous system changes.
3. **Custom OS:** advanced user path; unsupported by vendors, with security and
   stability trade-offs.
4. **Linux:** out of scope.

## Live updates

Web search pulls current driver notes, game patches, and confirmed GPU/VRAM
behavior into the planning phase. Source and date are recorded. The full
procedure lives in `.agents/skills/smithing/SKILL.md`.
