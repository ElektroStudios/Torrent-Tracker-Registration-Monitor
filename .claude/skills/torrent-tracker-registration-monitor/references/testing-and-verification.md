# Testing and verification

## Existing tests

- `Source/TTRM.Tests/TTRM.Tests.vbproj`: MSTest 4.5.2, net8.0-windows, direct ProjectReference to TTRM. Preserve `DoNotParallelize` in `TestHelpers/AssemblyAttributes.vb` because culture, cache locations and static compiler references are shared. Do not switch to xUnit or a different target to satisfy generic defaults.
- Current files under `Tests/`: AppGlobalsTests, DynamicPluginTests, GitHubModelTests, LanguageComboBoxItemTests, LocalizationTests, PersistableCheckedListBoxTests, PluginBaseTests, PluginCatalogTests, PluginSupportTests, RegistrationFlagsTests, SeleniumHelperTests, UIHelperTests, Win32Tests. Helpers: FakePlugin, TemporaryDirectory, PluginCatalog, GitHubJsonFixtures and AssemblyAttributes.
- Baseline static counts: 105 TestMethod attributes, 107 DataRow attributes, six DynamicData attributes and three OSCondition attributes. Attribute counts are not case counts. Discover actual catalog at runtime (57 current active JSONs, not 59) and require nonzero enumeration. Validate JSON metadata, file existence, URL shape, unique names/generated member names, exact runtime compiler options and references, concrete derived class and parameterless Task(Of RegistrationFlags) entry point.
- `DynamicPluginTests.RunAsync_MultipleExecutions_LoadAssemblyOnlyOnce` guards the memory leak. Use trusted synthetic source, never invoke real bundled plugin RunAsync methods or access websites. Test invalid metadata, malformed source, duplicate names, compilation errors, exception propagation and successful reuse. Add concurrent first-use and stale-source tests if changing caching semantics. Preserve test fixture cleanup and avoid disposing shared UI references from fake instances.
- Test English/Spanish key and placeholder parity, all StatusMsg references, flags, canonical Unicode equality/hash, UI member transformation, blank page detection, trigger polarity and diacritics, version folders (including non-version directories), update tag suffixes, assembly identity and sync helper delegation. Windows-only tests use OSCondition(OperatingSystems.Windows); use STA for control/GDI work and isolate culture and settings. Do not remove platform guards or weaken assertions to make a portable run green.
- Prioritize regression tests for scheduler admission, count restoration, exceptions before await, fullscreen deferral, shutdown and cancellation, owned browser/process disposal, path containment and TLS/credential policy when touching those areas. Unit tests use local controlled fakes and temporary directories. Do not trigger ApplicationEvents startup, Selenium Manager downloads, real browser profiles, real trackers, login, notifications or sleep prevention from an ordinary unit suite. Keep integration/manual checks explicit.

## Windows verification example (PowerShell)

Run from the actual repository root, with .NET 8 SDK and Windows Desktop targeting/runtime available; use the current CI commands and actual tool versions. No restore/build/run if user requests static-only. Do not change project targets to work around missing tools. Example, not a previously executed result:

```powershell
$ErrorActionPreference = 'Stop'
$solution = Join-Path (Get-Location).Path 'Source\TTRM.sln'
$project = Join-Path (Get-Location).Path 'Source\TTRM.Tests\TTRM.Tests.vbproj'
if (-not (Test-Path -LiteralPath $solution -PathType Leaf)) { throw 'Solution not found.' }
if (-not (Get-Command dotnet -ErrorAction SilentlyContinue)) { throw '.NET SDK not found.' }
& dotnet --info
if ($LASTEXITCODE -ne 0) { throw 'dotnet --info failed.' }
& dotnet build $solution -c Release -p:GenerateResourceUsePreserializedResources=true
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('TTRM-tests-' + [Guid]::NewGuid().ToString('N'))
[IO.Directory]::CreateDirectory($results) | Out-Null
& dotnet test $project -c Release --no-build --logger 'trx;LogFileName=results.trx' --results-directory $results
$exit = $LASTEXITCODE
$trx = Join-Path $results 'results.trx'
if (-not (Test-Path -LiteralPath $trx -PathType Leaf)) { throw "No TRX produced (exit $exit)." }
[xml]$xml = Get-Content -LiteralPath $trx -Raw
$counters = $xml.SelectSingleNode("//*[local-name()='ResultSummary']/*[local-name()='Counters']")
if ($null -eq $counters) { throw 'TRX counters missing.' }
$total = [int]$counters.GetAttribute('total')
$executed = [int]$counters.GetAttribute('executed')
$passed = [int]$counters.GetAttribute('passed')
$failed = [int]$counters.GetAttribute('failed')
Write-Host "Total=$total Executed=$executed Passed=$passed Failed=$failed Exit=$exit TRX=$trx"
if ($exit -ne 0 -or $total -le 0 -or $executed -ne $total -or $passed -ne $total -or $failed -ne 0) {
    throw 'Full-suite verification incomplete or failed; inspect TRX for skipped/inconclusive/error outcomes.'
}
```

- Do not use stale `--no-build` output or pipe away failures. Distinguish tool exit code, actual TRX counts, skips/inconclusives and manual Windows verification. If the runner changes, adapt result parsing to the actual runner, never invent a success count. A restricted or skipped run can be useful but is not full verification. Use NoPause for unattended scripts; interactive wrappers may pause according to general standards.
- AppVeyor uses Visual Studio 2026, nuget restore, solution build and `dotnet test Source/TTRM.sln -c Release --no-build`. Sonar workflow uses dotnet build with preserialized resources true. Verify plugin artifacts in actual app and test output, test-bin exclusions in resulting ZIP and warnings/errors. Do not clear global NuGet caches unnecessarily just because CI does.
- Historical conversation reports 449/513 and later 459/523 passed, with 64 skipped under a Linux adaptation, not current native Windows results. Recount against present catalog; neither report proves live UI, Selenium or native Windows correctness.
- Manual Windows checklist (trusted local fixture only): startup/splash and tray restoration, keyboard navigation, language switching, saved/forgotten settings, selected plugin counts, same-plugin exclusion, independent parallel runs, full-screen deferral, timer recovery after failure, close-confirmation, no stale callbacks or lingering owned drivers, sleep-state release, memory/assembly count across repeated runs. Do not launch live trackers as a substitute for these tests.
