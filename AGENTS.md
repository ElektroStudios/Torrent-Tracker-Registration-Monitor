# Torrent Tracker Registration Monitor (TTRM)

## Mandatory project skill

Use `torrent-tracker-registration-monitor` for implementation, debugging, reviews, tests, plugin changes, localization, documentation, build and release preparation in this repository.

Select exactly one local copy, preferably using the agent's native skill discovery mechanism:

- OpenAI Codex and compatible agents: `.agents/skills/torrent-tracker-registration-monitor/SKILL.md`.
- Claude Code: `.claude/skills/torrent-tracker-registration-monitor/SKILL.md`.
- Other agents: use their supported discovery mechanism or the `.agents/skills/` copy.

If the preferred copy is unavailable, use the other copy. Never combine both copies. Resolve references relative to the selected skill directory. Report missing instructions instead of inventing them.

## Non-negotiable requirements

- Read the complete coding standards, repository reference, and all task-relevant references before editing. Follow the skill's Definition of Done. Explicit user constraints prevail, including static-only work.
- TTRM is an SDK-style VB.NET `net8.0-windows` WinForms application with MSTest, not a .NET Framework application. Verify current project files rather than importing another project's build settings.
- Preserve the dynamic plugin API, deterministic reference selection, compiled-assembly reuse, bilingual resources, scheduling, tray behavior and safe browser ownership. Monitor only authorized public registration availability; respect access restrictions and service policies. Treat local plugin source as executable code, not as passive data.
- Never test against real accounts or live trackers by default. Use synthetic HTML and trusted local fixtures. Never send Windows credentials to third-party sites, weaken TLS, or introduce access-control or challenge bypasses.
- Preserve user changes; do not commit, push, publish or release without explicit authorization. Report actual checks and limitations; never count skipped tests as passed.
- Keep both technical skill copies byte-identical whenever either is updated. Private `NOTES.md` files are not technical instructions: do not load, copy, stage or publish them. Do not modify `.gitignore` for them.
