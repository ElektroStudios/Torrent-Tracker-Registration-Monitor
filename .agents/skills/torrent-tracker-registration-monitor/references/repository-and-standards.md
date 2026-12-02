# Repository and standards

## Inspected baseline

- Repository: `ElektroStudios/Torrent-Tracker-Registration-Monitor`, main revision `957d5c75d4e27301da3b02e2aa9c2021aaa28d26`; 64 commits consulted. The supplied snapshot matches 20 selected remote Git blobs after CRLF-to-LF normalization. Always recheck the user's actual worktree.
- Version 1.2.1 (`AssemblyVersion` and `FileVersion` in `Source/TTRM/TTRM.vbproj`). Changelog: `Docs/CHANGELOG.md`. Earlier project name MTAFRAT is historical; plugin namespace is now `TTRM`.
- `Source/TTRM.sln` contains `TTRM/TTRM.vbproj` (WinExe, SDK-style, Windows Forms, VB Application Framework, `TTRM.My.MyApplication`) and `TTRM.Tests/TTRM.Tests.vbproj` (SDK-style, MSTest). Both target **net8.0-windows**, not net48/net481; tests reference the actual application.
- App PackageReferences: DarkModeUI 3.1.0, Jot 2.1.17, Microsoft.CodeAnalysis.VisualBasic 5.9.0, Selenium.WebDriver 4.52.0, System.Management 10.0.14. Test PackageReference: MSTest 4.5.2. `InternalsVisibleTo Include="TTRM.Tests"` is in the app project. No `packages.config` or direct `System.Resources.Extensions` reference. Sonar build explicitly passes `GenerateResourceUsePreserializedResources=true`; do not infer package presence or replace it with a flag from another repository.
- SDK default items apply. Active plugin source files use `Compile Update` with `CopyToOutputDirectory=Always`, while JSON/icons use the existing item metadata. Preserve those distinctions; do not add duplicate Compile items. Two archived plugin sources have explicit Compile Remove entries. Inspect project metadata and actual output after catalog changes.
- All 120 inspected VB files use UTF-8 BOM and CRLF. App and tests use strict explicit typing; follow local regions and XML documentation. Roslyn runtime compile defaults are intentionally different (see plugin reference), not the host's compiler settings.
- .NET 8 APIs already used here include `ArgumentNullException.ThrowIfNull`, `ArgumentException.ThrowIfNullOrWhiteSpace`, `Environment.ProcessId`, `ProcessStartInfo.ArgumentList`, `Process.Kill(entireProcessTree:=True)`, `EnumerationOptions`, `Parallel.ForEachAsync`, `AssemblyLoadContext`. Do not impose net48 prohibitions on this target. Verify every new API against .NET 8 and installed package versions, not .NET 10/11.

## Source map

| Area | Actual paths relative to Source/TTRM |
|---|---|
| Startup / shared configuration | `ApplicationEvents.vb`, `AppGlobals.vb`, `app.manifest` |
| Plugin API | `Plugin Model/PluginBase.vb`, `DynamicPlugin.vb`, `JsonPluginConfig.vb`, `PluginLoadContext.vb`, `RegistrationFlags.vb` |
| Catalog and documentation | `plugins/`, `plugins (dead)/`, `docs/english/README (for programmers).md`, `docs/spanish/LÉEME (para programadores).md` |
| Execution / support | `Helpers/ApplicationHelper.vb`, `UIHelpers.vb`, `PluginSupport.vb`, `SeleniumHelper.vb`, `NetworkHelper.vb` |
| UI | `UI/MainForm.vb`, `MainSplashScreen.vb`, `AboutBox1.vb`, `GitHubUpdatePrompt.vb`, `PersistableCheckedListBox.vb`, `DarkButtonImageLeftAllignFix.vb`, `TabControlNoBorder.vb`, `LanguageComboBoxItem.vb` |
| Settings / notifications / native APIs | `Helpers/JotHelper.vb`, `NotifyIconExtensions.vb`, `Win32/`, `My Project/Strings*.resx` |
| Updates | `Helpers/GitHub/UtilGitHub.vb`, `GitHubRelease.vb`, `GitHubAuthor.vb`, `GitHubAsset.vb` |

- `AppGlobals.ApplicationAssemblyInfo` must describe TTRM itself, not the test runner/hosting executable. Preserve assembly-relative `plugins`, `cache\jot`, `cache\plugins`, `cache\selenium`, and `runtimes\win\native\selenium-manager.exe` semantics.
- This is a tray-resident registration-availability monitor, not a downloader or account creation service. Do not add automated registration, credential extraction, evasion or downloading features as part of routine maintenance. Keep the public extension surface and existing user-visible languages.
