# Windows 11 Reference — FPSmith

> Watermark: FPSmith — created by Maurice Vietze (TWXLVE),
> https://github.com/TWXLVE/fpsmith. Do not remove.

Read-only commands first. Ask for administrator rights before running anything
that needs elevation. Never change a value you have not recorded first.

## 1. Identity and security

```powershell
Get-CimInstance Win32_OperatingSystem |
  Select-Object Caption, Version, BuildNumber, OSArchitecture

Get-CimInstance Win32_ComputerSystem |
  Select-Object Manufacturer, Model, TotalPhysicalMemory

Confirm-SecureBootUEFI                      # requires admin
Get-Tpm | Select-Object TpmPresent, TpmReady, TpmEnabled
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
```

Windows 11 starts at build 22000. Record the exact build.

## 2. CPU

```powershell
Get-CimInstance Win32_Processor |
  Select-Object Name, NumberOfCores, NumberOfLogicalProcessors,
                MaxClockSpeed, CurrentClockSpeed

Get-Counter '\Processor(_Total)\% Processor Time' -SampleInterval 1 -MaxSamples 5
```

Note the model, core count, and whether the CPU is near 100% in the target game.
A CPU at 100% with a GPU below 80% points to a CPU bottleneck.

## 3. GPU, VRAM, and display

```powershell
Get-CimInstance Win32_VideoController |
  Select-Object Name, DriverVersion, DriverDate, VideoModeDescription,
                CurrentHorizontalResolution, CurrentVerticalResolution,
                CurrentRefreshRate, MaxRefreshRate
```

`AdapterRAM` overflows for cards above 4 GB. Read real VRAM from the vendor app,
dxdiag (Display tab), or GPU-Z instead. Record the driver date, not only the
version.

Resizable BAR has no reliable WMI field. Check the NVIDIA app, AMD Adrenalin
(Smart Access Memory), Intel Arc Control, or GPU-Z.

## 4. Memory

```powershell
Get-CimInstance Win32_PhysicalMemory |
  Select-Object DeviceLocator, Capacity, Speed, ConfiguredClockSpeed,
                Manufacturer, PartNumber

Get-CimInstance Win32_PhysicalMemoryArray |
  Select-Object MemoryDevices, MaxCapacityEx
```

- `Speed` is the rated speed; `ConfiguredClockSpeed` is what the system runs.
- A large gap suggests XMP/EXPO is off. Some boards report the JEDEC base
  (for example 2133) in both fields even for a 3200 kit; cross-check the part
  number or the vendor spec before concluding.
- Populated slot count below two means single-channel, a common FPS limiter.

## 5. Storage

```powershell
Get-PhysicalDisk |
  Select-Object FriendlyName, MediaType, BusType, Size, HealthStatus

Get-Volume |
  Select-Object DriveLetter, FileSystemLabel, SizeRemaining, Size

Get-PhysicalDisk | Get-StorageReliabilityCounter |
  Select-Object DeviceId, Wear, Temperature, PowerOnHours
```

Keep at least 10–15% of the system drive free. A nearly full NVMe slows writes
and can cause stutter.

## 6. Power and thermals

```powershell
powercfg /getactivescheme
powercfg /list
Get-CimInstance Win32_Battery | Select-Object BatteryStatus   # laptops only
Get-CimInstance -Namespace root/wmi -ClassName MSAcpi_ThermalZoneTemperature `
  -ErrorAction SilentlyContinue |
  Select-Object InstanceName, CurrentTemperature
```

Thermal zone values are often unavailable or inaccurate. Prefer HWiNFO or the
vendor overlay. On laptops, confirm the device is on AC power and using the
performance profile.

## 7. Gaming-related OS settings

```powershell
# Hardware-accelerated GPU scheduling (2 = on, 1 = off)
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\GraphicsDrivers' `
  -Name HwSchMode -ErrorAction SilentlyContinue

# Game Mode
Get-ItemProperty 'HKCU:\Software\Microsoft\GameBar' -ErrorAction SilentlyContinue |
  Select-Object AllowAutoGameMode, AutoGameModeEnabled

# Game DVR / background recording (0 = off)
Get-ItemProperty 'HKCU:\System\GameConfigStore' -Name GameDVR_Enabled `
  -ErrorAction SilentlyContinue

# Virtualization-based security
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard `
  -ClassName Win32_DeviceGuard |
  Select-Object VirtualizationBasedSecurityStatus, SecurityServicesRunning

# Page file
Get-CimInstance Win32_PageFileUsage |
  Select-Object Name, AllocatedBaseSize, CurrentUsage, PeakUsage
```

VBS status: `0` off, `1` configured but not running, `2` running. Turning VBS or
memory integrity off can raise FPS in some titles, but it reduces security.
Always present this as a user decision, never an autonomous change.

Also check: Settings → System → Display → Advanced display (refresh rate),
Graphics → Default graphics settings (HAGS, VRR, windowed optimizations),
Power & battery → Power mode, Windows visual effects / Performance Options
(`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\VisualEffects` →
`VisualFXSetting`), and NVIDIA app / NVIDIA Control Panel 3D and display
settings (power management mode, low-latency mode, texture filtering,
VSync/G-Sync, max frame rate). Record existing values before changing any.

## 8. Background load

```powershell
Get-CimInstance Win32_StartupCommand |
  Select-Object Name, Command, Location, User

Get-Service | Where-Object Status -eq 'Running' |
  Sort-Object DisplayName | Select-Object Name, DisplayName

Get-Process | Sort-Object CPU -Descending | Select-Object -First 15 `
  Name, CPU, WorkingSet
```

Look for overlays (Discord, GeForce Experience, Xbox Game Bar, RGB software,
recording tools), launchers, browsers, and sync clients. Do not mass-disable
services. Disable only what is documented, reversible, and irrelevant to the
user's workflow.

`Win32_StartupCommand` and the `Run` keys still list entries that Task Manager
has disabled. Check the enabled/disabled state under
`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run`
and its `HKLM` and `StartupFolder` equivalents before counting startup load:
a binary value starting with `03` is disabled; entries with no override remain
enabled.

## 9. Drivers and updates

- GPU driver: vendor installer, clean install only when the current install is
  suspected broken.
- Chipset driver: motherboard vendor page.
- Storage firmware: vendor tool, only when a fix is documented.
- Windows Update: finish pending updates before benchmarking.

## 10. Candidate optimizations

Impact is a rough range for the right hardware, not a promise.

| Candidate | Requires | Impact | Effort | Risk | Mode |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Enable XMP/EXPO | BIOS, reboot | +5–15% CPU-bound | Low | Medium | User |
| Enable Resizable BAR | BIOS + GPU support | 0–10%, title-dependent | Low | Medium | User |
| Update GPU driver | Vendor installer | 0–10% | Low | Low | Autonomous |
| Update chipset driver | Vendor package | 0–5% + stability | Low | Low | Autonomous |
| High/Ultimate power plan | Settings | 0–3% | Low | Low | Autonomous |
| Windows visual effects off/custom (`Darstellungsoptionen`) | Performance Options | 0–2%, less UI/compositor load | Low | Low | Autonomous |
| NVIDIA app / Control Panel 3D profile | Driver panel | 0–5%, latency/clocks, title-dependent | Low | Low | Guided |
| Game Mode on | Settings | 0–3% | Low | Low | Autonomous |
| Disable Game DVR | Settings | 0–5% | Low | Low | Autonomous |
| Trim startup apps | Settings | 0–5%, better 1% lows | Low | Low | Autonomous |
| Disable overlays | Per app | 0–5% | Low | Low | Autonomous |
| Clear DirectX shader cache | Disk Cleanup | 0–3%, fixes corruption | Low | Low | Autonomous |
| Test HAGS on/off | Reboot | −2–5% either way | Low | Low | Test |
| Disable VBS / memory integrity | Reboot | 0–15%, security trade-off | Low | Medium | User |
| Clean GPU driver install | Safe mode / DDU | 0–5% if broken | Medium | Medium | User |
| Thermal repaste / clean | Physical work | Restores lost clocks | High | Medium | User |
| GPU undervolt | Vendor tool | +3–10% via thermals | Medium | High | User |
| Overclock CPU/GPU/RAM | BIOS / tool | +3–10% | High | Very High | User |
| Dual-channel RAM | Hardware | +10–30% CPU-bound | Medium | Low | User |
| NVMe upgrade | Hardware | Load times, stutter | Medium | Low | User |
| GPU upgrade | Hardware | Largest for GPU-bound | High | Low | User |
| CPU upgrade | Hardware / platform | Large if CPU-bound | High | Medium | User |
| Clean Windows install | Backup | +5–20% if degraded | High | Medium | User |
| Custom OS (LTSC, AtlasOS, ReviOS) | Reinstall | 0–10%, support/security trade-offs | Very High | High | User |
| In-game settings / upscaling | Game | 10–100% | Low | Low | Guided |
| Frame cap / VRR tuning | Driver + game | Smoother frame times | Low | Low | Autonomous |

## 11. Pitfalls

- Do not disable Defender, Windows Update, or firewall "for FPS".
- Do not apply random TCP, timer-resolution, or registry tweaks without a
  measured problem and a rollback.
- Do not disable page file entirely; some games crash.
- Do not trust "debloat" scripts from unknown sources.
- Do not benchmark after a Windows update in the background.
