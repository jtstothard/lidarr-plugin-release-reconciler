# Lidarr Plugin Release Reconciler

Release Reconciler is a Lidarr plugin that captures release mismatch evidence, evaluates candidate releases, and offers guarded operator-approved switching flows.

## Build

This repository uses the Lidarr source tree as a submodule under `ext/Lidarr`.

```bash
git submodule update --init --recursive
./scripts/prepare-lidarr-3x-host-compat.sh
dotnet build Lidarr.Plugin.ReleaseReconciler.csproj -c Release /p:NuGetAudit=false /p:RunAnalyzers=false /p:RunAnalyzersDuringBuild=false /p:EnableNETAnalyzers=false /p:EnforceCodeStyleInBuild=false /p:TreatWarningsAsErrors=false /p:NoWarn=SA1200%3BNU1902
```

## Test

The xUnit suite builds against the same `ext/Lidarr` submodule:

```bash
dotnet test tests/Lidarr.Plugin.ReleaseReconciler.Test/Lidarr.Plugin.ReleaseReconciler.Test.csproj /p:NuGetAudit=false /p:RunAnalyzers=false /p:TreatWarningsAsErrors=false /p:NoWarn=SA1200%3BNU1902%3BCS1591
```

## Install

In Lidarr, go to **System → Plugins**, paste `https://github.com/jtstothard/lidarr-plugin-release-reconciler`, install, and restart.

Lidarr's installer picks the release asset named after its runtime: Lidarr 3 (.NET 8) takes `Lidarr.Plugin.ReleaseReconciler.net8.0.zip`, Lidarr 4 (.NET 10) takes `Lidarr.Plugin.ReleaseReconciler.net10.0.zip`. Every release must carry both; they hold the same build. Create releases from `main` (`--target main`), not a commit SHA: Lidarr's installer skips releases whose target isn't a default branch name, which hid v0.1.3 until its target was changed to `main`. v0.1.3's DLL resolves every Lidarr type and member it references on Lidarr 4.0.0.5236 and 4.0.0.5292 (ABI scan, 2026-12-10).

To install by hand, unzip the release into the folder the installer uses, `plugins/jtstothard/lidarr-plugin-release-reconciler/` under Lidarr's config directory, and restart. Don't use another folder name: the installer would add a second copy beside it.


## Compatibility Note

This plugin is built against a patched Lidarr source submodule that emits `AssemblyVersion` `3.0.0.*` for host assemblies. That matches the proven compatibility pattern used by the working Bandcamp/Deezer plugin builds on Lidarr 3.x plugin hosts.
