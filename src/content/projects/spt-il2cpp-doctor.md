---
title: "SPT IL2CPP Doctor"
summary: "Offline companion CLI and optional Roslyn analyzers for SPT 5.0 IL2CPP client mods."
url: "https://www.nuget.org/packages/SptIl2CppDoctor.Cli"
repo: "https://github.com/TerribleTurtle/spt-il2cpp-doctor"
year: 2026
status: "experimental"
order: 6
disclaimer: "Unofficial community companion tool for Single Player Tarkov modders. Not affiliated with or endorsed by Battlestate Games, the SPT project, or SP-Tushonka."
stack: [".NET 10", "C#", "Roslyn"]
languages: ["C#"]
---

SPT 5.0 client mods run on `BepInXDX` and `Il2CppInterop`, and the official `SPTushonka.Analyzers.IL2CPP` package already provides source generation and compile-time checks. I built SPT IL2CPP Doctor as an offline, read-only companion alongside that official stack to catch native IL2CPP detour and migration traps before launching the game.

It includes:

- **Offline target inspection**: reads local SPT 5.0 interop assemblies, `MethodAddressToToken.db` and `GameAssembly.dll` `.pdata` tables to report native RVA sharers, `SharedBodyGuard` coverage, leaf status and one-hop inlined callers before writing a patch.
- **Binary, manifest and source scans**: checks `.csproj` and `nuget.config` manifests, compiled mod DLLs and C# source in one pass, with text, Markdown, JSON and SARIF 2.1.0 output.
- **SPT 4.1 to 5.0 migration**: compares API surfaces across versions and suggests rename candidates for obfuscated `method_N` symbols using neighbor anchoring.
- **Optional Roslyn IDE add-on**: `SptIl2CppDoctor.Analyzers` adds gap-filling C# rules, suppressors and opt-in `Alt+Enter` CodeFixes, and automatically defers overlapping rules whenever official `SPTushonka.Analyzers.IL2CPP` is active.

Start with the official `SPTushonka.Analyzers.IL2CPP` toolchain first; this tool is meant to complement it, not replace it. The CLI is read-only and never launches the game, and because SPT 5.0 is still evolving, the tool remains in preview and does not replace live testing under `BepInXDX`.
