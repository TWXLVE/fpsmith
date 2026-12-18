# FPSmith In-Depth Analysis Engine

## Architecture & OS Scope

FPSmith performs targeted hardware telemetry collection depending on the detected operating system.

### Windows 11 Engine (PowerShell / WMI)
```powershell
# CPU Architecture & Speed
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, MaxClockSpeed

# GPU & VRAM Detection
Get-CimInstance Win32_VideoController | Select-Object Name, AdapterRAM, DriverVersion

# RAM Speed & Capacity
Get-CimInstance Win32_PhysicalMemory | Select-Object Capacity, Speed, Manufacturer
```

### macOS Engine
- Checks active Game Mode (Sonoma+).
- Inspects thermal limits via `pmset` / `sysctl`.
- Analyzes Unified Memory allocation.

### Real-Time Web Intelligence
During `--fullscan`, the agent queries verified web sources for the latest driver optimizations, VRAM fixes, and game-patch performance guidelines.

## Safety & Liability

**BIOS changes and hardware overclocking carry permanent risk.**
- Users bear 100% of the responsibility.
- The developer and agent assume zero liability for hardware degradation or data loss.
