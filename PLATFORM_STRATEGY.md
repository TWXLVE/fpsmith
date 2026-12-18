# FPSmith Cross-Platform Strategy

## OS Detection & Execution Flow

The agent automatically evaluates the underlying OS before executing any scanning or optimization logic.

```text
[User Request: /smithing]
       │
       ▼
 [Detect OS]
   ├── Windows 11 ──► Run WMI/PowerShell telemetry & autonomous tweaks
   ├── macOS      ──► Run thermal/Game Mode AI instructions
   └── Custom OS  ──► Flag as High Effort & warn user
```

## Platform Matrix

1. **Windows 11:** Full automated fixes with prior confirmation.
2. **macOS:** Targeted user instructions (SIP & security restrictions prevent autonomous execution).
3. **Custom OS:** Advanced user path. Requires manual verification of compatibility.

## Live Updates
Web search integration ensures that newly discovered GPU/VRAM exploits, driver fixes, and gaming patches are instantly included in the planning phase.
