# FPSmith In-Depth Analysis Engine

> Watermark: FPSmith — created by Maurice Vietze (TWXLVE),
> https://github.com/TWXLVE/fpsmith. Do not remove.

The canonical scan procedure lives in
`.agents/skills/smithing/references/`. This document summarizes the engine.

## OS scope

FPSmith detects the OS first and runs the matching checklist.

- Windows 11: full support.
- macOS: supported; protected settings require user action.
- Custom OS: High Effort.
- Linux: out of scope.

## Windows 11 engine (PowerShell / CIM)

```powershell
# CPU
Get-CimInstance Win32_Processor |
  Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed

# GPU and driver
Get-CimInstance Win32_VideoController |
  Select-Object Name, DriverVersion, DriverDate, CurrentRefreshRate

# RAM speed and capacity
Get-CimInstance Win32_PhysicalMemory |
  Select-Object DeviceLocator, Capacity, Speed, ConfiguredClockSpeed

# Storage health
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, BusType, HealthStatus
```

Real VRAM is read from the vendor app or dxdiag; `AdapterRAM` overflows above
4 GB. See `references/windows11.md` for the full command set.

## macOS engine

- `sw_vers`, `uname -m`, `system_profiler` for identity and hardware.
- `pmset -g` and `pmset -g therm` for power and thermal state.
- Game Mode on Sonoma and newer; no supported CLI toggle.
- Unified memory, so no VRAM tuning.

## Real-time web intelligence

During `--fullscan`, the agent searches current vendor release notes, game
patch notes, and confirmed GPU/VRAM behavior. Every web-sourced item is cited
with source and date. Unverified forum tweaks are rejected.

## Safety and liability

**BIOS changes and hardware overclocking carry permanent risk.**

- Users bear full responsibility for applied changes.
- The author and agent accept no liability for hardware damage, data loss, or
  instability.
