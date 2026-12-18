<p align="center">
  <img src="assets/header.png" alt="FPSmith — anvil logo and FPSMITH wordmark with the tagline Clear tuning. Clear fps gains. All in one agent." width="100%">
</p>

# FPSmith

**Deep, safety-first gaming performance optimization for Windows 11 and macOS.**
FPSmith scans your PC, finds the real bottleneck, and separates safe automated
changes from work that only you can do (BIOS, overclocking, hardware, OS
reinstall).

Works with **Claude Code**, **OpenCode**, **OpenAI Codex**, and **GitHub
Copilot** through the open Agent Skills standard.

> **Watermark.** FPSmith was created by **Maurice Vietze** (GitHub:
> [TWXLVE](https://github.com/TWXLVE)). The watermark and attribution must stay
> intact. Licensed for non-commercial use only.

---

## Install

### Claude Code (plugin)

```bash
claude plugin marketplace add TWXLVE/fpsmith
claude plugin install fpsmith@fpsmith
```

Run it as:

```text
/fpsmith:smithing --fullscan
```

Claude Code namespaces plugin skills under the plugin name. For a local test
without installing:

```bash
claude --plugin-dir /path/to/fpsmith
```

### OpenCode

Open the repository (or copy `.opencode/` and `.agents/` into your project) and
run:

```text
/smithing --fullscan
```

Global install:

```bash
# macOS / Linux
cp -r .agents/skills/smithing ~/.config/opencode/skills/
cp .opencode/commands/smithing.md ~/.config/opencode/commands/
cp .opencode/agents/fpsmith.md ~/.config/opencode/agents/
```

```powershell
# Windows
Copy-Item -Recurse .agents\skills\smithing "$env:USERPROFILE\.config\opencode\skills\"
Copy-Item .opencode\commands\smithing.md "$env:USERPROFILE\.config\opencode\commands\"
Copy-Item .opencode\agents\fpsmith.md "$env:USERPROFILE\.config\opencode\agents\"
```

You can also mention the skill directly with `@smithing`.

### OpenAI Codex

The repository ships the skill at `.agents/skills/smithing/`, which Codex
discovers automatically. Inside the repository:

```text
$smithing --fullscan
```

Or open the skill picker with `/skills` and choose `smithing`.

Global install:

```bash
mkdir -p ~/.agents/skills
cp -r .agents/skills/smithing ~/.agents/skills/
```

`AGENTS.md` is read automatically and points Codex at the canonical skill.

### GitHub Copilot (VS Code)

Open the repository in VS Code, switch Copilot Chat to **Agent** mode, and run:

```text
/smithing --fullscan
```

VS Code reads skills from `.github/skills/`, `.claude/skills/`, and
`.agents/skills/`. The repository includes a Copilot entry point at
`.github/skills/smithing/` that points to the canonical skill.

Personal install:

```bash
mkdir -p ~/.copilot/skills
cp -r .agents/skills/smithing ~/.copilot/skills/
```

---

## Usage

| Command | What it does |
| :--- | :--- |
| `/smithing --fullscan` | Detect OS, scan hardware, produce the optimization plan. No changes. |
| `/smithing --optimize` | Confirm and apply approved autonomous changes, then verify. |
| `/smithing --bottleneck` | Identify GPU, CPU, VRAM, RAM, thermal, or storage limits. |
| `/smithing --recommendations` | Cheapest-first hardware upgrade advice. |
| `/smithing --help` | Show the command table. |

No argument runs the full workflow, stops after the plan, and asks what to
apply. Claude Code uses `/fpsmith:smithing`; other agents use `/smithing` or
`$smithing`.

---

## What FPSmith does

1. **In-depth scan** — CPU, GPU, real VRAM, RAM channels and speed, storage,
   display, drivers, power plan, Game Mode, HAGS, VBS, Resizable BAR, startup
   load, overlays, thermals. Read-only first.
2. **Plan** — one table: option, requirement, estimated FPS impact, effort,
   risk, and mode. Sorted by impact-to-effort ratio.
3. **Split and confirm** — autonomous changes are batched by risk and require a
   clear "yes". BIOS, overclocking, hardware, and OS reinstalls become detailed
   user instructions.
4. **Implement and verify** — restore point, one change at a time, before/after
   check, change log, rollback on failure.
5. **Report** — applied changes, titled bottleneck table, and a separate
   hardware recommendation block, cheapest first.

FPSmith also searches the web for current driver notes, game patches, and
confirmed GPU/VRAM behavior, and cites source and date.

### Supported platforms

| Platform | Support |
| :--- | :--- |
| Windows 11 | Full: automated safe changes plus user instructions. |
| macOS | Supported: Game Mode, thermals, login items; protected settings need user action. |
| Custom OS | **High Effort**: unsupported, security and stability trade-offs. |
| Linux | **Out of scope.** |

---

## Safety and liability

**BIOS changes and overclocking can permanently damage hardware.**

- FPSmith never writes BIOS/UEFI, firmware, voltages, clocks, partitions, or
  security settings. Those are user instructions only.
- Every change comes with a risk note and a rollback.
- The user is responsible for every applied change. FPSmith and its author
  accept no liability for hardware damage, data loss, instability, or voided
  warranties.
- Estimates are ranges, not guarantees. Results vary by hardware, drivers, and
  game version.

---

## Repository layout

```text
fpsmith/
├── assets/                         # Header banner and logo
├── .agents/skills/smithing/        # Canonical skill (SKILL.md + references)
├── .claude-plugin/                 # Claude Code plugin + marketplace manifests
├── .opencode/                      # OpenCode command and primary agent
├── .github/                        # Copilot instructions + skill pointer
├── docs/PLANNING.md                # Static optimization baseline
├── engine/ANALYSIS_ENGINE.md       # Analysis engine notes
├── strategy/PLATFORM_STRATEGY.md   # Cross-platform routing and web research
├── AGENTS.md                       # Codex / repo agent instructions
├── LICENSE                         # FPSmith Non-Commercial License 1.0
└── README.md
```

---

## License

**FPSmith Non-Commercial License 1.0** — free to use, copy, modify, and
distribute for non-commercial purposes. Commercial use requires written
permission. Attribution and watermark must remain intact. See [LICENSE](LICENSE).

---

*FPSmith — created by Maurice Vietze (TWXLVE), https://github.com/TWXLVE/fpsmith.*
