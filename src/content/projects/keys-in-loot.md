---
title: "Keys In Loot"
summary: "SPT 5.0 server mod that makes all 231 tradable Tarkov keys and keycards findable in raid."
url: "https://sp-mod.com/mod/1248/keys-in-loot-kil"
repo: "https://github.com/TerribleTurtle/KeysInLoot"
year: 2026
status: "live"
order: 7
disclaimer: "Unofficial community mod for Single Player Tarkov. Not affiliated with or endorsed by Battlestate Games or the SPT project."
stack: [".NET 10", "C#"]
languages: ["C#"]
---

In vanilla Tarkov, dozens of tradable keys and keycards never spawn in static containers, standard safes drop zero keys and many loose world spawns sit below 0.3%. Building on MusicManiac's original *Keys In Loot (KIL)* mod with permission (and Solethia's SPT 3.11 work), I maintain the SPT 4.1 and 5.0 server port so every tradable key and keycard can be found naturally in raid.

It includes:

- **Adaptive container and world drops**: covers all 231 tradable keys and keycards across 15 playable maps, scaling rarity with PMC level, boosting current-map doors, lifting ultra-low loose spawns and keeping non-Flea story, Terminal and Hideout-crafted keys out of random pools.
- **Presets and per-key config**: ships with `Hardcore`, `Balanced`, `Casual`, `Maniac` and `Custom` presets, plus `config.user.jsonc` overrides for map multipliers, Flea or Fence bans, excluded keys and per-key weights that survive updates.
- **Optional key-hunting helpers**: supports opt-in in-game EFT Wishlist focus and active quest bad-luck protection, while keeping single-copy world spawns and mixed GPU or LedX spots intact.
- **Solo and FIKA co-op**: installs on the server host only, isolates solo profiles automatically and combines active squad members in FIKA co-op sessions.

It runs server-side on .NET 10 and changes loot pools in memory per raid without writing custom data to your save file. Legacy downloads for SPT 4.1 and 3.11 remain available alongside the current SPT 5.0 release on The Forge and GitHub.
