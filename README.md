<p align="center">
  <img src="assets/header.png" alt="FPSmith — anvil logo and FPSMITH wordmark with the tagline Clear tuning. Clear fps gains. All in one agent." width="100%">
</p>

# FPSmith

**Deep, safety-first gaming performance optimization for Windows 11 and macOS.**
FPSmith scans your PC, finds the real bottleneck, and separates safe automated
changes from work that only you can do (BIOS, overclocking, hardware, OS
reinstall).

Works with **Claude Code**, **OpenCode**, **OpenAI Codex**, and **GitHub
Copilot** (VS Code and Copilot CLI) through the open Agent Skills standard and
Agent Plugins v1.0.0 packaging for
[awesome-copilot](https://github.com/github/awesome-copilot).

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

Open the repository (or copy `skills/`, `.opencode/`, and `.agents/` into your
project) and run:

```text
/smithing --fullscan
```

Global install:

```bash
# macOS / Linux
mkdir -p ~/.config/opencode/skills ~/.config/opencode/commands ~/.config/opencode/agents
cp -r skills/smithing ~/.config/opencode/skills/
cp .opencode/commands/smithing.md ~/.config/opencode/commands/
cp .opencode/agents/fpsmith.md ~/.config/opencode/agents/
```

```powershell
# Windows
$oc = "$env:USERPROFILE\.config\opencode"
New-Item -ItemType Directory -Force "$oc\skills","$oc\commands","$oc\agents" | Out-Null
Copy-Item -Recurse -Force skills\smithing "$oc\skills\"
Copy-Item -Force .opencode\commands\smithing.md "$oc\commands\"
Copy-Item -Force .opencode\agents\fpsmith.md "$oc\agents\"
```

You can also mention the skill directly with `@smithing`.

### OpenAI Codex

The canonical skill lives in `skills/smithing/`. Codex discovers the entry
point at `.agents/skills/smithing/`, which points to it. Inside the repository:

```text
$smithing --fullscan
```

Or open the skill picker with `/skills` and choose `smithing`.

Global install:

```bash
mkdir -p ~/.agents/skills
cp -r skills/smithing ~/.agents/skills/
```

`AGENTS.md` is read automatically and points Codex at the canonical skill.

### GitHub Copilot CLI

The repository root is a portable Agent Plugins v1.0.0 package (`plugin.json` +
`skills/smithing/`). Install it directly with Copilot CLI:

```bash
copilot plugin install TWXLVE/fpsmith
```

Once the plugin is listed in
[awesome-copilot](https://github.com/github/awesome-copilot):

```bash
copilot plugin install fpsmith@awesome-copilot
```

Check that the skill loaded with `/skills get smithing`, then ask Copilot to
use the `/smithing` skill, for example `Use the /smithing skill with --fullscan.`

### GitHub Copilot (VS Code)

Open the repository in VS Code, switch Copilot Chat to **Agent** mode, and run:

```text
/smithing --fullscan
```

VS Code reads skills from `.github/skills/`, `.claude/skills/`, and
`.agents/skills/`. The repository includes a Copilot entry point at
`.github/skills/smithing/` that points to the canonical skill at
`skills/smithing/SKILL.md`.

Personal install:

```bash
mkdir -p ~/.copilot/skills
cp -r skills/smithing ~/.copilot/skills/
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
- Scan, benchmark, and change-log output stays ephemeral. Never store hardware
  identifiers, serials, user paths, location, or backups in the repository or
  long-lived logs.

---

## Repository layout

```text
fpsmith/
├── assets/                         # Banner, logo, plugin icon, social preview
├── skills/smithing/                # Canonical skill (SKILL.md + references)
├── plugin.json                     # Agent Plugins v1.0.0 manifest (Copilot CLI)
├── .agents/skills/smithing/        # Codex/OpenCode entry point (points to canonical skill)
├── .github/skills/smithing/        # Copilot entry point (points to canonical skill)
├── .claude-plugin/                 # Claude Code plugin + marketplace manifests
├── .opencode/                      # OpenCode command and primary agent
├── .github/                        # Copilot instructions + skill pointer
├── docs/PLANNING.md                # Static optimization baseline
├── docs/PRIVACY.md                 # Privacy notes
├── docs/PUBLISHING.md              # GitHub + awesome-copilot submission notes
├── engine/ANALYSIS_ENGINE.md       # Analysis engine notes
├── strategy/PLATFORM_STRATEGY.md   # Cross-platform routing and web research
├── AGENTS.md                       # Codex / repo agent instructions
├── LICENSE                         # FPSmith Non-Commercial License 1.0
└── README.md
```

---

## License

**FPSmith Non-Commercial License 1.0** — source-available, not OSI-approved open
source. Free to use, copy, modify, and distribute for non-commercial purposes.
Commercial use requires written permission. Attribution and watermark must
remain intact. See [LICENSE](LICENSE). The plugin manifests use the SPDX license
reference `LicenseRef-FPSmith-Non-Commercial-1.0`.

Publishing and awesome-copilot submission notes:
[docs/PUBLISHING.md](docs/PUBLISHING.md).

---

*FPSmith — created by Maurice Vietze (TWXLVE), https://github.com/TWXLVE/fpsmith.*
