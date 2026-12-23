# Publishing FPSmith 1.0.0 (awesome-copilot)

> Watermark: FPSmith — created by Maurice Vietze (TWXLVE),
> https://github.com/TWXLVE/fpsmith. Do not remove.

Status: the sanitized tree is committed locally on a rewritten `main`; the
public remote still points to the old history until you force-push. Complete
the steps below from the repository root.

## 1. GitHub repository metadata

Set the Description to:

> Deep, safety-first gaming performance optimization for Windows 11 and macOS.
> Scans hardware, finds the real bottleneck, and separates confirmed safe
> changes from user-only BIOS, overclocking, and hardware steps.

Recommended Topics (remove `fps-cheat-2026` and `fps-hack-2026`):

```text
agent-skills, agent-plugins, copilot, claude-code, opencode, codex,
gaming, fps, windows-11, macos, performance-optimization
```

Check that the social preview still uses `assets/social_preview.png`
(1280 × 640) and that the license is detected as "Other / NOASSERTION"
(`LICENSE` is the FPSmith Non-Commercial License 1.0).

## 2. Force-push rewritten history, tag, push tag

`main` was rewritten locally to drop the old machine-specific evidence files
and hardware data from all commits. The public remote still serves the old
history until you force-push. Old clones, forks, and GitHub caches can retain
copies; delete other clones or ask GitHub Support to purge cached views if
needed.

Never commit scan logs, registry exports, benchmarks, local backups, or any
personal/hardware-identifying data. `.gitignore` keeps known scan artifacts
(`nvidia_output.xml`, `out.txt`) out of Git; delete them after use.

```bash
git status --short
# the lease expects the old remote main bdf08d289e5c9add8a9fb818e1ce5a3d8df23d80
git push --force-with-lease=main:bdf08d289e5c9add8a9fb818e1ce5a3d8df23d80 origin main
git tag -a v1.0.0 -m "FPSmith 1.0.0"
git push origin v1.0.0
git rev-parse "v1.0.0^{commit}"
```

If the lease is rejected, someone else changed remote `main`; inspect before
retrying. Record the 40-character commit SHA from the last command.

## 3. awesome-copilot external plugin issue

Open a new issue using the **External plugin submission** form:
https://github.com/github/awesome-copilot/issues/new?template=external-plugin.yml

| Field | Value |
| :--- | :--- |
| Plugin name | `fpsmith` |
| Short description | Safety-first gaming performance optimization for Windows 11 and macOS. Scans hardware, finds bottlenecks, and separates confirmed safe changes from user-only BIOS, overclocking, and hardware steps. |
| GitHub repository | `TWXLVE/fpsmith` |
| Plugin path inside the repository | leave empty (plugin is at the repository root) |
| Ref to review | `v1.0.0` |
| Commit SHA to review | full 40-character SHA of the `v1.0.0` commit |
| Version | `1.0.0` |
| License identifier | `LicenseRef-FPSmith-Non-Commercial-1.0` |
| Author name | `Maurice Vietze (TWXLVE)` |
| Author URL | `https://github.com/TWXLVE` |
| Homepage URL | `https://github.com/TWXLVE/fpsmith` |
| Keywords | `gaming, fps, windows-11, macos, performance, optimization, bottleneck, hardware, tuning, agent-skill` |

Additional notes for reviewers:

```text
FPSmith is a safety-first gaming performance optimization skill for Windows 11
and macOS. Root plugin.json follows Agent Plugins v1.0.0, the skill lives at
skills/smithing/SKILL.md, and README.md documents install and rollback rules.
The license is source-available (FPSmith Non-Commercial License 1.0), not an
OSI-approved open-source license; non-SPDX LicenseRef is intentional. The skill
never writes BIOS/UEFI, firmware, voltages, clocks, partitions, or security
settings; those are user instructions only. It requires no MCP server, hooks,
or scripts at runtime. The repository contains no machine-specific hardware
data, local user paths, or personal data.
```

Tick all four submission checkboxes (public repository; immutable ref/SHA;
follows policies; not already listed).

## 4. Optional local checks (need tools not installed on this machine)

```bash
claude plugin validate .
copilot plugin install TWXLVE/fpsmith
# in Copilot CLI: /skills get smithing
```

Already verified locally on 2026-12-23:

- Root `plugin.json` passes the Agent Plugins v1.0.0 schema and awesome-copilot
  external-plugin manifest rules.
- `@microsoft/vally` lint passes on `skills/smithing` (skill spec, references).
- Plugin layout exposes `skills/smithing/SKILL.md`; JSON/YAML parse cleanly.
- Only intended files exist; scratch artifacts (`nvidia_output.xml`, `out.txt`)
  were deleted, and `.gitignore` keeps them out of Git.

## License note

Do not submit FPSmith as a direct `awesome-copilot/skills/` pull request under
its current license: awesome-copilot contributions are MIT-licensed. The
external plugin route above keeps the FPSmith Non-Commercial License 1.0.
