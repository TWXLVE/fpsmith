# FPSmith Optimization Baseline

> Watermark: FPSmith — created by Maurice Vietze (TWXLVE),
> https://github.com/TWXLVE/fpsmith. Do not remove.

This is the static baseline. The `smithing` skill generates a hardware-specific
plan and updates it with current web sources. Impact ranges vary by hardware.

| # | Option | What it requires | Est. FPS impact | Effort | Risk | Mode |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | In-game settings and upscaling | Game menu | 10–100% | Low | Low | Guided |
| 2 | GPU driver update | Vendor installer | 0–10% | Low | Low | Autonomous |
| 3 | Dual-channel RAM / XMP-EXPO | Hardware or BIOS | 5–30% | Low–Medium | Medium | User |
| 4 | Resizable BAR | BIOS + GPU support | 0–10% | Low | Medium | User |
| 5 | Power plan / visual effects / Game Mode | Settings | 0–3% | Low | Low | Autonomous |
| 6 | Startup, overlay, and DVR cleanup | Settings | 0–5%, better 1% lows | Low | Low | Autonomous |
| 7 | HAGS test | Reboot | −2–5% either way | Low | Low | Test |
| 8 | VBS / memory integrity off | Reboot | 0–15% | Low | Medium | User |
| 9 | Thermal cleaning / repaste | Physical work | Restores lost clocks | High | Medium | User |
| 10 | GPU undervolt / overclock | Vendor tool / BIOS | 3–10% | Medium–High | High | User |
| 11 | GPU upgrade | Hardware | Largest for GPU-bound | High | Low | User |
| 12 | CPU / platform upgrade | Hardware | Large if CPU-bound | High | Medium | User |
| 13 | Clean OS install | Backup | 5–20% if degraded | High | Medium | User |
| 14 | Custom OS (LTSC, AtlasOS, ReviOS) | Reinstall | 0–10%, trade-offs | Very High | High | User |
| 15 | NVIDIA app / GPU control-panel profile (power mode, latency, filtering, VRR/cap) | Driver panel | 0–5%, latency/title-dependent | Low | Low | Guided |

*Autonomous actions require explicit confirmation. User instructions require
manual execution. No guarantees; measure before and after.*
