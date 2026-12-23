# Hardware and Bottleneck Reference — FPSmith

> Watermark: FPSmith — created by Maurice Vietze (TWXLVE),
> https://github.com/TWXLVE/fpsmith. Do not remove.

## 1. Identify the bottleneck

Measure during the actual game, same scene and settings.

| Evidence | Likely bottleneck | First checks |
| :--- | :--- | :--- |
| GPU 95–100%, CPU below 70% | GPU-bound | In-game settings, upscaling, VRAM, GPU upgrade |
| GPU below 80%, CPU at or near 100% | CPU-bound | RAM channels/speed, background load, driver overhead |
| Both below 70%, frame time spikes | Frame pacing, storage, thermal, or cap | Frame cap, V-Sync/VRR, SSD health, temperatures |
| VRAM at or near limit | VRAM-bound | Textures down, render scale, GPU with more VRAM |
| RAM at or near limit | RAM-bound | Close apps, add RAM, check page file |
| Clocks drop under load | Thermal or power limit | Cooling, repaste, undervolt, PSU |
| Long load screens, traversal stutter | Storage | Free space, NVMe health, game install location |

Rules:

- GPU utilization comes from the vendor overlay or PresentMon, not Task Manager.
- Check per-core CPU load; a single saturated thread can bottleneck a game.
- Test at the lowest settings: if FPS barely rises, the CPU or cap is the limit.
- Laptop results depend on power profile and thermals.

## 2. Impact expectations

Ranges are rough and hardware-dependent. Never present them as guarantees.

| Change | Typical impact | Notes |
| :--- | :--- | :--- |
| In-game settings (shadows, textures, effects) | 10–100% | Largest, cheapest lever |
| Upscaling (DLSS, FSR, XeSS) | 20–100% | Quality trade-off; check game support |
| Frame generation | Up to ~2× displayed FPS | Adds latency; not for competitive play |
| Dual-channel RAM | +10–30% in CPU-bound games | Huge if currently single-channel |
| XMP/EXPO | +5–15% CPU-bound | Stability test required |
| Resizable BAR | 0–10% | Title-dependent |
| GPU driver update | 0–10% | Read release notes |
| VBS / memory integrity off | 0–15% | Security trade-off |
| HAGS toggle | −2–5% either way | Test, do not assume |
| Power plan / mode | 0–3% | Bigger on laptops |
| Windows visual effects off/custom (`Darstellungsoptionen`) | 0–2% | Less UI/compositor work; mainly responsiveness and 1% lows |
| NVIDIA app / Control Panel 3D profile | 0–5%, lower latency | Title-dependent; power mode, low-latency mode, filtering |
| Startup and overlay cleanup | 0–5%, better 1% lows | Smoothness more than peak FPS |
| Thermal repaste | Restores lost clocks | Only if throttling is measured |
| GPU undervolt | +3–10% via thermal headroom | Advanced, user-driven |
| Overclocking | +3–10% | High risk, low priority |
| GPU upgrade | Largest for GPU-bound | Check PSU, connectors, case |
| CPU upgrade | Large if CPU-bound | Often needs a new platform |
| NVMe upgrade | Load times, fewer stutters | Rarely raises peak FPS |
| Clean OS install | +5–20% if degraded | Backup required |
| Custom OS | 0–10% | Support and security trade-offs |

## 3. Cheapest-first upgrade logic

1. **Free fixes**: settings, upscaling, drivers, overlays, power mode, storage
   space, thermal cleaning.
2. **Low cost**: RAM to dual-channel or rated speed, better cooler, case fans,
   NVMe if the system drive is full or slow.
3. **Mid cost**: GPU in the current platform, PSU if headroom is insufficient.
4. **High cost**: CPU plus motherboard plus RAM, or a new platform.
5. **Last resort**: full rebuild.

## 4. Budget tiers (adjust to current market)

Prices vary by region and date. Check current prices before recommending.

| Tier | Target | Typical picks |
| :--- | :--- | :--- |
| Entry | 1080p, 60–120 FPS | Used RTX 3060 / RX 6600 class, 16 GB dual-channel, 1 TB NVMe |
| Mid | 1440p, 100–165 FPS | RTX 4060 Ti / 4070 class, RX 7700 XT / 7800 XT class, 32 GB |
| High | 1440p high refresh or 4K | RTX 4070 Ti Super / 5070 class and up, RX 7900 XT class, 32 GB |
| Enthusiast | 4K high refresh | RTX 4080 / 4090 / 5080 class, RX 7900 XTX class, 32–64 GB |

Used-market caveats: verify warranty, mining history, coil whine, and test under
load before paying. Prefer local returns.

## 5. VRAM guidance

| VRAM | Realistic target |
| :--- | :--- |
| 6 GB | 1080p low/medium, older titles |
| 8 GB | 1080p high, some 1440p medium |
| 12 GB | 1440p high |
| 16 GB | 1440p ultra, entry 4K |
| 20 GB+ | 4K, ray tracing, heavy texture packs |

Textures and ray tracing consume VRAM first. Lower them before buying hardware.

## 6. Compatibility checks before recommending hardware

- PSU wattage, age, and connectors (12VHPWR/12V-2x6 for newer NVIDIA cards).
- Case clearance: GPU length, slot thickness, cooler height.
- Motherboard socket and BIOS support for the proposed CPU.
- RAM type and speed support (DDR4 vs DDR5).
- Monitor resolution and refresh rate: a faster GPU is wasted on a 60 Hz panel.
- Laptop upgrades are usually limited to RAM and storage, if anything.

## 7. Custom OS

Custom Windows builds (LTSC, AtlasOS, ReviOS, tiny11) can reduce overhead but
are **High Effort**: no vendor support, security trade-offs, update risks, and
possible anti-cheat problems. Present them as an option, never as a default.
Linux remains out of scope.
