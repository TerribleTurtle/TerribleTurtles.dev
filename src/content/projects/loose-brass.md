---
title: "Loose Brass"
summary: "SPT 4.1 and 5.0 server mod that overhauls world loose-loot ammo and ordnance spawns."
url: "https://sp-mod.com/mod/3686/loose-brass"
repo: "https://github.com/TerribleTurtle/loose-brass"
year: 2026
status: "live"
order: 8
disclaimer: "Unofficial community mod for Single Player Tarkov. Not affiliated with or endorsed by Battlestate Games or the SPT project."
stack: [".NET 10", "C#", "Razor"]
languages: ["C#"]
---

Vanilla Tarkov loose-loot ammo spawns cycle through the same small handful of packs raid after raid. Built on Jehree's MIT-licensed *BOOBS (Balanced Overhaul Of Bullet Spawns)* mod (`v3.2.1`) with permission, I publish Loose Brass as a standalone continuation for SPT 4.1 and 5.0 on .NET 10 so loose ammo spots pull from balanced custom packs across every playable caliber, plus grenades, 40mm UGL shells and signal flares.

It includes:

- **Curated and auto-discovered packs**: ships 186 curated packs across 28 calibers on SPT 5.0 (173 across 25 calibers on SPT 4.1) with fresh deterministic save-safe IDs, and automatically discovers playable calibers, grenades, UGL shells and flares from SPT updates or weapon mods.
- **Level-scaled and Classic presets**: includes `Balanced`, `Hardcore`, `Abundant`, `Custom` and Jehree's flat-weight `Classic` preset, scaling AP ammo and high-tier ordnance with solo PMC or active FIKA squad level.
- **Safe world-loot boundaries**: edits loose-loot ammo spawnpoints only, leaving static containers, key and keycard spots, gun racks, bot loadouts, traders, quests and hideout crafts untouched, while excluding custom packs from the Flea Market.
- **Web UI and update-safe config**: includes a Server Information Center web UI (`/loose-brass`) with live reload on SPT 5.0, saves personal overrides to `config.user.jsonc` with JSON schemas, and keeps pack templates registered if disabled mid-wipe so stash items stay safe.

All credit for the original mod, 173-pack base catalog and `Classic` preset weights belongs to Jehree. Current releases for SPT 5.0 (`2.0.0`) and SPT 4.1 (`1.0.0`) are hosted on The Forge and GitHub; SPT 4.0 players should stay on Jehree's original BOOBS `v3.2.1` release.
