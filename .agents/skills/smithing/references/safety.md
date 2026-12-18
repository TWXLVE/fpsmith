# Safety, Risk, and Rollback Reference — FPSmith

> Watermark: FPSmith — created by Maurice Vietze (TWXLVE),
> https://github.com/TWXLVE/fpsmith. Do not remove.

## 1. Risk classes

| Class | Examples | Handling |
| :--- | :--- | :--- |
| Green | Settings, startup apps, overlays, shader cache, power plan | Autonomous after confirmation; easy rollback |
| Yellow | Driver update, registry edit, service change, HAGS/VBS toggle | Autonomous only with restore point and explicit confirmation |
| Red | BIOS/UEFI, XMP/EXPO, Resizable BAR, overclocking, undervolting, repaste, hardware swap | User instructions only; never executed by the agent |
| Black | OS reinstall, repartition, firmware flash, disabling security, deleting data | User instructions with warnings; backup required |

## 2. Red lines (never cross)

- No BIOS or firmware writes, flashes, or voltage/clock changes.
- No partition, format, or disk-initialization commands.
- No silent disabling of Defender, Firewall, Secure Boot, TPM, VBS, SIP, or
  Gatekeeper.
- No mass registry deletion, "one-click optimizer" scripts, or unknown binaries.
- No deleting restore points, backups, or user files.
- No benchmark cheating or tampering with anti-cheat.
- No claims of guaranteed performance.

## 3. Before any change

1. Record the current state: exact value, version, or setting.
2. Create a Windows restore point, or a macOS Time Machine snapshot when
   applicable.
3. Export the registry key before editing it:
   `reg export "HKCU\Path\To\Key" "$env:USERPROFILE\Desktop\fpsmith-backup.reg"`.
4. Prepare the rollback command or menu path.
5. Tell the user what will change, the risk, and the rollback.

## 4. During changes

- One change at a time.
- Prefer reversible settings over registry hacks.
- Reboot when required, then verify.
- Stop and revert on instability, crashes, or boot problems.
- Keep a change log: time, change, command, result, rollback.

## 5. Rollback patterns

| Change | Rollback |
| :--- | :--- |
| Power plan | `powercfg /setactive <previous GUID>` |
| Registry value | Restore the exported `.reg` file |
| Service startup type | `Set-Service -Name <name> -StartupType <previous>` |
| GPU driver | Vendor clean install or Device Manager rollback |
| HAGS | Set `HwSchMode` back and reboot |
| VBS | Re-enable memory integrity in Windows Security and reboot |
| Startup app | Re-enable in Task Manager or Settings |
| Overclock/undervolt | Load BIOS defaults or reset CMOS |
| OS reinstall | Restore from backup |

## 6. OS reinstall checklist (user instruction)

1. Back up personal files to an external drive or cloud.
2. Export browser profiles, game saves, and license keys.
3. Note the Windows or macOS license and account.
4. Create installation media from the official source.
5. Disconnect unnecessary drives during installation.
6. Install chipset and GPU drivers from vendors, not Windows Update alone.
7. Re-enable security features.
8. Restore data and verify temperatures and performance.
9. Reinstall games and launchers; benchmark before adding tweaks.

## 7. Liability

**Every change is at the user's own risk.** BIOS/UEFI changes, overclocking,
undervolting, firmware updates, repasting, hardware swaps, and OS reinstalls can
damage hardware, void warranties, or destroy data. FPSmith, its author Maurice
Vietze (TWXLVE), and contributors accept no liability for any damage, data loss,
instability, or other harm. Users must understand their hardware limits and
follow vendor documentation.

## 8. Reporting a problem

Include: OS and build, hardware, driver versions, the exact change applied, the
error, and the rollback attempted. Never include passwords or license keys.
