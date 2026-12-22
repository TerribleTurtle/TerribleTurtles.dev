---
title: "SPT BOOBS"
summary: "SPT 5.0 server mod (Balanced Overhaul Of Bullet Spawns) for world loose-loot ammo and ordnance."
url: "https://github.com/TerribleTurtle/SPT-BOOBS/releases/latest"
repo: "https://github.com/TerribleTurtle/SPT-BOOBS"
year: 2026
status: "live"
order: 8
disclaimer: "Unofficial community mod for Single Player Tarkov. Not affiliated with or endorsed by Battlestate Games or the SPT project."
stack: [".NET 10", "C#"]
languages: ["C#"]
---

Vanilla Tarkov loose-loot ammo spawns cycle through the same small handful of packs raid after raid. Built on Jehree's MIT-licensed *BOOBS (Balanced Overhaul Of Bullet Spawns)* mod (`v3.2.1`), I ported it to SPT 5.0 on .NET 10 so loose ammo spots draw from balanced custom boxes across every playable caliber, plus grenades, 40mm UGL shells and signal flares.

It includes:

- **Curated and auto-discovered ammo**: keeps all 173 of Jehree's original box IDs across 186 curated boxes and automatically discovers playable calibers, grenades, UGL shells and flares from SPT updates or weapon mods.
- **Level-scaled and Classic presets**: includes `Balanced`, `Hardcore`, `Abundant`, `Custom` and Jehree's flat-weight `Classic` preset, scaling AP ammo and high-tier ordnance with PMC or active FIKA squad level.
- **Safe world-loot boundaries**: edits loose-loot ammo spawnpoints only, leaving static containers, key and keycard spots, gun racks, bot loadouts, traders, quests and hideout crafts untouched.
- **Update-safe config**: generates a commented `config.user.jsonc` with JSON schemas for per-map, per-caliber and per-item overrides, and keeps registered box templates active if disabled mid-wipe so stash items stay safe.

All credit for the original mod, curated catalog and `Classic` preset weights belongs to Jehree. Because I have not heard back from the original author about reposting on The Forge, I host this SPT 5.0 port on GitHub only.
