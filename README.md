# FPSmith

Ultimate AI-powered gaming PC & system optimizer skill for **Claude Code**, **OpenCode**, **GitHub Copilot**, and **OpenAI Codex**. Maximizes frame rates in current video games by scanning your hardware, identifying bottlenecks, and applying safe optimizations.

---

## Quick Start

The core logic lives in the [`skills/fpsmith.skill`](skills/fpsmith.skill) file. Install it into your preferred AI coding agent:

### 🤖 Claude Code / OpenCode
1. Copy `skills/fpsmith.skill` to your agent's skills directory:
   - **macOS/Linux:** `~/.claude/skills/` or `~/.opencode/skills/`
   - **Windows:** `%USERPROFILE%\.claude\skills\` or `%USERPROFILE%\.opencode\skills\`
2. Restart your agent.
3. Run: `/smithing --fullscan`

### 🐙 GitHub Copilot (VS Code)
1. Install the **"Copilot Skills"** extension (if available) or use the built-in skill loading.
2. Add the `skills/fpsmith.skill` file to your workspace `.github/copilot-skills/` folder.
3. Reload VS Code.
4. Use `/smithing` in Copilot Chat.

### ⚡ OpenAI Codex
1. Place `skills/fpsmith.skill` in your Codex skills directory:
   - `~/.codex/skills/`
2. Restart Codex CLI.
3. Execute `/smithing --help`

---

## Commands

| Command | Description |
| :--- | :--- |
| `/smithing --fullscan` | Deep hardware & OS analysis + live web tweak fetch |
| `/smithing --optimize` | Apply autonomous fixes (requires confirmation) |
| `/smithing --bottleneck` | Identify CPU/GPU/RAM bottlenecks |
| `/smithing --recommendations` | Cost-effective hardware upgrade paths |

---

## Documentation

| File | Purpose |
| :--- | :--- |
| [`docs/README.md`](docs/README.md) | Full feature list, disclaimer & license |
| [`docs/PLANNING.md`](docs/PLANNING.md) | Optimization roadmap & impact table |
| [`engine/ANALYSIS_ENGINE.md`](engine/ANALYSIS_ENGINE.md) | Windows/macOS telemetry logic |
| [`strategy/PLATFORM_STRATEGY.md`](strategy/PLATFORM_STRATEGY.md) | Cross-platform routing & web intelligence |
| [`docs/LICENSE`](docs/LICENSE) | MIT License (Non-Commercial) |

---

## Supported Platforms

- **Windows 11** – Full automated & manual support
- **macOS** – Targeted optimization via AI instructions (Game Mode, Thermal)
- **Custom OS** – **High Effort** (Advanced users only)

---

## ⚠️ Disclaimer

**BIOS modifications and hardware overclocking can permanently damage your system.**

- All changes are **at your own risk**.
- The FPSmith agent and its developer accept **zero liability** for hardware damage, data loss, or instability.
- Verify your specific hardware limits before applying manual instructions.

---

## License

MIT License – Free to use and distribute, **not for commercial use**.  
See [`docs/LICENSE`](docs/LICENSE).

---

*FPSmith – Optimized by [Your Name]. Contact: [your-reference].*