---
title: "SPT Data Diff"
summary: "Offline CLI for diffing Single Player Tarkov server data and scanning mods for broken IDs."
url: "https://sp-mod.com/mod/3568/spt-data-diff"
repo: "https://github.com/TerribleTurtle/spt-data-diff"
year: 2026
status: "live"
order: 5
disclaimer: "Unofficial community tool for Single Player Tarkov modders. Not affiliated with or endorsed by Battlestate Games or the SPT project."
stack: [".NET 10", "C#"]
languages: ["C#"]
---

Updating a Single Player Tarkov mod between SPT versions often means hunting through thousands of JSON records to see which item, quest, trader or config IDs changed. I built SPT Data Diff so mod authors can check their source and config files offline before porting.

It includes:

- **Mod impact checks**: scans source and config files against two SPT installs (or saved snapshots) to flag removed, broken, reparented or modified 24-hex MongoIds and config keys with `file:line` locations, English display names and before-and-after values.
- **Compact snapshots**: exports an SPT server database to a `.json.gz` file under 10 MB so older versions can be diffed later without keeping full installs on disk.
- **Nine-section data diffs**: compares items, economy, configs, locations, quests, traders, hideout, globals and bots, with section and parent-category filtering.
- **Watch profiles and CI output**: supports `mod.watch.jsonc` profiles, single-install ID validation and output in Markdown, JSON, SARIF 2.1.0 and GitHub Actions annotations.

It runs completely offline on the .NET 10 base class library with no third-party runtime packages. It focuses on SPT 3.11 through 4.1 server data (with experimental Bleeding Edge support) and checks source and config files rather than compiled DLLs or C# API signatures.
