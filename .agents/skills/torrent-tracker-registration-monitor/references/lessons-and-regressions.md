# Lessons and regressions

## Evidence and scope

The supplied 203-line conversation concerns TTRM throughout. Relevant history: commit `8673134bc8383e2069b75ff41e16fb6f75bd915c` (tests and concurrency fixes), `7fcf6c644b3a8b1139bb003d272de57b8a112d6c` (AppVeyor), `957d5c75d4e27301da3b02e2aa9c2021aaa28d26` (GitHubRelease). `Docs/CHANGELOG.md` v1.2.1 records the fixes. Earlier v1.1.13 moved two dead plugins outside active catalog and improved accent-insensitive matching. v1.2.0 introduced colored logs. Do not import other repositories' net48, xUnit, resource-removal or UI conventions.

| Historical regression | Invariant / regression check |
|---|---|
| Each run compiled and loaded another assembly | Cache successful compilation per plugin; check repeated runs and memory growth. |
| Compiler references depended on first-use loaded assemblies | TPA plus necessary app/Selenium references, no test-only preloading requirement. |
| Auto timer checked a panel never disabled | Check actual execution lifecycle; same-plugin/profile exclusion. |
| First completed parallel run enabled controls | Count active executions and distinguish auto batch. |
| Exception left timer permanently stopped | Restore state in Finally, respecting shutdown and current settings. |
| Sleep option prevented screen off and stayed on after auto disabled | Only ES_SYSTEM_REQUIRED with both options, reset when disabled. |
| Remember-off still persisted interval | Track/forget/clear interval along with other settings. |
| Reflection exception hid actual plugin error | Unwrap TargetInvocationException and preserve real diagnostic. |
| HTTP helper sent default Windows credentials | UseDefaultCredentials=False; no secret logging. |
| Selenium Manager cache path contained literal quotes | Use ArgumentList values without manual quoting. |
| Non-version cache folder broke lookup | Version.TryParse and numeric order. |
| ClickElementJs did not actually click | Check intended authorized action with local fixture. |
| DOM rerender broke WaitForElement | Retry stale element within bounded wait. |
| Focus handlers accumulated | Subscribe once; detach on disposal. |
| Plugin load failure triggered more load errors after close | Stop loading on terminal failure/close. |
| Fullscreen detection used last P/Invoke error for HRESULT | Report actual HRESULT. |
| Version suffixes hid releases | Numeric regex extraction and malformed tag tests; no infinite regex wait. |
| Equal Unicode plugin names had different hashes | Same comparer for Equals/GetHashCode. |
| Sync GitHub wrappers called themselves | Delegate to async counterparts. |
| Hosted tests read runner assembly metadata | Read TTRM assembly identity; retain assembly-relative paths. |
| Test files included in distribution | Preserve actual current artifact exclusions and inspect final ZIP. |

## Current static audit candidates (not reproduced, not requirements to preserve)

- **High — TLS:** `NetworkHelper.GetUrlStatusCodeAsync` installs a callback accepting all certificates. The default-credentials fix does not address server authentication. Review normal certificate validation and error reporting; no insecure fallback.
- **High — first-use and reload:** `DynamicPlugin.RunAsync` reads/writes `compiledAssembly` without synchronization. `VbCode` is mutable with no invalidation. Concurrent calls may load multiple assemblies and share one profile; changing source can execute stale code. `_isRunning` is set only after compilation/instantiation. Verify admission and cache lifecycle, do not claim current cache is thread-safe.
- **High — busy state:** `UIHelper.RunPluginFromButtonAsync` increments the count and performs UI work before entering Try/Finally. Failure there leaks the count. Separate Boolean writes and out-of-order UI updates can race with other starts/completions. Test both completion orders and exceptions during setup.
- **High — timer and close:** fullscreen deferral occurs before `IsRunningPluginsAutomatically`/busy are set; user choices or closing can change during awaits. Finally unconditionally starts timer. FormClosing kills selected child drivers but does not cancel/join active tasks; queued UI callbacks may run during teardown. Establish lifecycle before refactoring.
- **High — trust/path containment:** `DynamicPlugin.New(jsonPath)` combines icon/code paths without explicit containment or validation of generated cache identity. Local plugin code runs with host permissions; require trusted source and controlled destinations, do not treat JSON or collectible context as security boundary.
- **Medium — resource lifetime:** `CopyMembersTo` copies image and control references, while `Dispose` releases controls. `Image.FromFile` can hold an underlying file open. Do not indiscriminately dispose transient instances or use forced GC as a replacement for ownership; current execution finally forces multiple collections which can hurt responsiveness.
- **Medium — Selenium Manager:** `WaitForExit(TimeSpan.FromMinutes(5))` result and exit code ignored in initialize/clear. Disposing Process is not termination. Verify controlled process completion and cache consistency before use or cleanup.
- **Medium — state classification:** arbitrary nonblank error/interstitial content without expected trigger can map to Open/Closed. Preserve documented polarity for valid pages but report Unknown for unverified/error responses; add offline fixtures for ambiguity, blank triggers and HTTP failures.
- **Medium — thread affinity:** application-form evaluation directly reads a main-form checkbox; inspect all callbacks, notifications and resource lookups used by parallel workers. Synchronous UI Invoke and forced collections need measurement and lifecycle testing.
- **Medium — localization/persistence:** MainForm_Shown stops tracking when Remember is false, then starts several trackers unconditionally. Verify actual Jot effects, restoration order and clearing behavior; do not claim bug fixed without isolated tests. MainForm_FormClosing stops tracking before user confirms exit.
- **Medium — update models:** numeric suffix parsing does not provide prerelease precedence, and GitHubRelease equality operators dereference operands while Equals/GetHashCode delegate to base. Audit consistency and null semantics before changing public model behavior.
- **Documentation:** developer manuals show `UrlRegister`, while actual config uses `UrlRegistration`; active count differs from historical 59. Keep docs and real catalog consistent if in scope. Current AppVeyor excludes `Source/Tests/bin` and `Source/*.Tests/bin`, not the older proposed `-xr!TTRM.Tests` rule; verify 7-Zip output rather than restore old YAML blindly.

These candidates describe source-level observations, not runtime-confirmed defects or authorization to make unrelated changes. Prioritize security, data integrity and lifecycle failures; reproduce with safe fixtures before claiming a fix.
