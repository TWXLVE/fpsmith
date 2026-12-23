# FPSmith Privacy Notes

> Watermark: FPSmith — created by Maurice Vietze (TWXLVE),
> https://github.com/TWXLVE/fpsmith. Do not remove.

FPSmith is a local agent skill: Markdown instructions plus reference files. The
author operates no FPSmith servers and collects no telemetry, accounts,
analytics, or uploaded hardware data.

- **Runs locally.** Scan commands, change logs, registry exports, and backups
  are created on your machine at the paths your agent chooses. FPSmith does not
  send them anywhere. Keep them out of the repository and delete temporary
  artifacts when no longer needed.
- **Your agent is the network boundary.** Web lookups for drivers, patches, and
  known hardware behavior are performed by the AI agent and model provider you
  chose. Their data handling, logging, and retention apply to anything that
  leaves your machine.
- **Share only what you choose.** Logs, exports, and benchmark files can contain
  machine names, user paths, serial numbers, or hardware identifiers. Review and
  redact them before posting publicly.
- **No hidden collection.** FPSmith does not install monitoring, read browser
  data, or contact author-controlled endpoints.

The repository contains no machine-specific data: no hardware inventory, serial
numbers, UUIDs, local user paths, account names, or location. Never add scan
logs, registry exports, benchmark files, or backups to the repository; keep
them ephemeral or local-only and delete them when no longer needed.

Questions or concerns: https://github.com/TWXLVE/fpsmith/issues
