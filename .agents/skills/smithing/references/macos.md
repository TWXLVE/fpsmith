# macOS Reference — FPSmith

> Watermark: FPSmith — created by Maurice Vietze (TWXLVE),
> https://github.com/TWXLVE/fpsmith. Do not remove.

macOS protects most performance-relevant settings. Expect user instructions
rather than autonomous changes. Never disable SIP or Gatekeeper for gaming.

## 1. Identity

```bash
sw_vers
uname -m
sysctl -n machdep.cpu.brand_string
system_profiler SPHardwareDataType
system_profiler SPSoftwareDataType
```

Record: macOS version, Apple Silicon or Intel, chip, RAM, storage, model.

## 2. GPU and display

```bash
system_profiler SPDisplaysDataType
```

Record: GPU model, Metal support, resolution, refresh rate, external displays.
Apple Silicon uses unified memory, so there is no separate VRAM to tune.
Monitor memory pressure instead:

```bash
memory_pressure
```

## 3. Power and thermals

```bash
pmset -g
pmset -g therm
sudo powermetrics --samplers smc -n 1    # optional, needs sudo
```

- On MacBooks, disable Low Power Mode while gaming (System Settings → Battery).
- Confirm the charger is connected and has enough wattage.
- Watch for thermal throttling in long sessions. Vents and ambient temperature
  matter more than any software tweak.

## 4. Game Mode

Game Mode exists on macOS Sonoma (14) and newer. It activates automatically for
supported fullscreen games and prioritizes CPU/GPU resources. There is no
supported CLI toggle; confirm the game runs fullscreen and that the menu bar
shows the Game Mode indicator.

## 5. Background load

- System Settings → General → Login Items: disable unneeded items.
- Activity Monitor: check CPU, memory, and energy impact during the game.
- Close browsers, sync clients, and recording tools.
- Keep at least 15% of the disk free.

## 6. Display and responsiveness

- Set the display to its native resolution and maximum refresh rate.
- Enable "High Refresh Rate" or ProMotion where available.
- Test with and without V-Sync; a frame cap often improves frame pacing.
- For external displays, verify the cable and port support the target
  resolution and refresh rate.

## 7. Windows games on macOS

CrossOver, Whisky, and the Game Porting Toolkit can run Windows titles, but
performance and compatibility vary. Treat them as **High Effort**: user-driven,
no guarantees, and outside Apple support. Native macOS versions are always the
better first choice.

## 8. Custom OS

There is no supported custom macOS build for gaming. Asahi Linux and other
Linux installs are **out of scope** for FPSmith. Do not recommend disabling SIP,
Gatekeeper, or system integrity protections.

## 9. Candidate optimizations

| Candidate | Requires | Impact | Effort | Risk | Mode |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Game Mode active | Sonoma+, fullscreen | 0–10% | Low | Low | User check |
| Disable Low Power Mode | System Settings | 0–10% on laptops | Low | Low | User |
| Trim login items | System Settings | 0–5% | Low | Low | User |
| Close background apps | Manual | 0–10% | Low | Low | User |
| Free disk space | Cleanup | Prevents stutter | Low | Low | User |
| Max refresh rate | System Settings | Perceived smoothness | Low | Low | User |
| Frame cap / V-Sync test | In game | Better frame pacing | Low | Low | User |
| Thermal cleaning / stand | Physical | Restores clocks | Medium | Low | User |
| External GPU (Intel Macs) | Hardware | Varies, limited support | High | Medium | User |
| CrossOver / GPTK | Install + config | Varies widely | High | Medium | User |
| Clean macOS reinstall | Backup | +5–15% if degraded | High | Medium | User |
| Custom OS | Not supported | Unknown | Very High | High | Out of scope |

## 10. Pitfalls

- Do not disable SIP, Gatekeeper, or FileVault for performance.
- Do not install kernel extensions or "cleaner" apps from unknown sources.
- Do not compare Apple Silicon and Intel results directly.
- Do not expect Windows-only tuning guides to apply.
