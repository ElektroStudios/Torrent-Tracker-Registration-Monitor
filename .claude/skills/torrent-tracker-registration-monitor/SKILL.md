---
name: torrent-tracker-registration-monitor
description: >-
  Maintain Torrent Tracker Registration Monitor (TTRM), a VB.NET net8.0-windows WinForms application with Roslyn-compiled plugins, Selenium, scheduling, bilingual resources and MSTest. Use for code reviews, plugin contracts, regression fixes, UI, tests, localization and releases. Usar al mantener TTRM, sus plugins, temporizador, compilador dinámico, Selenium o pruebas.
---

# TTRM project workflow

1. Read [coding standards](references/coding-standards.md) completely before code, UI, tests or scripts, then [repository and standards](references/repository-and-standards.md). Project-specific rules override generic defaults where they conflict. Current user instructions take precedence.
2. Inspect the actual worktree, project configuration and affected callers. Identify public plugin contracts, shared state, control affinity, browser/process ownership, trust boundaries and localization. Preserve existing behavior unless a change is requested or a defect is demonstrated.
3. Read the applicable domain references:
   - [Plugin model and dynamic compilation](references/plugin-model-and-compilation.md): JSON, catalog, reflection, cache and assembly lifetime.
   - [Scheduling and concurrency](references/scheduling-and-concurrency.md): timer, manual/automatic runs, cancellation and close.
   - [Selenium and network safety](references/selenium-and-network-safety.md): profiles, driver lifetime, HTTP, bounded waits and authorized monitoring.
   - [UI, localization and persistence](references/ui-localization-and-persistence.md): dynamic controls, resources, tray, Jot and Win32.
4. Read [lessons and regressions](references/lessons-and-regressions.md) before touching related behavior. Historical reports are evidence, not proof of current behavior; verify against current source. Do not implement unrelated audit candidates without scope authorization.
5. Follow [testing and verification](references/testing-and-verification.md) and [delivery and release](references/delivery-and-release.md). Respect static-only requests; check tool availability before running commands.

## Definition of Done

- Preserve plugin compatibility, active/archived catalog distinction, localized resource parity, correct registration/application/unknown states and single-owner execution.
- Validate actual net8.0-windows project and package compatibility. Do not migrate the framework, packages or public API just to make a sandbox build pass.
- Protect UI responsiveness, settings, credentials, files and owned processes. Never access restricted services or execute untrusted plugin code to verify a change.
- Add focused regression tests using the existing MSTest infrastructure, including all relevant failure and concurrency paths. State actual build/test counts, skips and Windows-specific checks not performed.
- Synchronize version and changelog for behavioral fixes as directed; keep unreleased changes in the same version when requested. Deliver requested files with exact paths and an English commit title/body; report in Spanish.
