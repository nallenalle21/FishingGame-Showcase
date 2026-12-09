# Idle Fishing Game

**A mobile idle fishing game I'm building solo in Unity 6 and C#, with Claude Code as an AI pair programmer.**

> The source code is private because the game is headed for the App Store.

<p align="center">
  <img src="media/gameplay.gif" width="280" alt="Gameplay: early fishing, late-game mass catches, the five biomes, the completed collection and colour variants">
</p>
<p align="center">
  <sub>The choppiness comes from the screen recording and GIF compression. The game itself runs smoothly at 60 fps.</sub>
</p>

## The game

You drag a catch area over a living sea to reel in fish. Each catch feeds an economy of upgrades, crafting and
collection goals, and the boat keeps fishing while you're away. You start in the reef biome and work your way out
through a lake, a river and the Pacific Ocean down to the deep sea, each with its own fish, items and
skill tree. Most UI elements are placeholders for now and will be replaced before launch.

**Systems I designed:**

- **Fishing:** fish schools, rarities and variants, fish HP, lures, bait quality, magnet upgrades and critical catches
- **Economy:** wallet, shop, selling, per-minute income, offline earnings and "welcome back" rewards
- **Progression:** a skill tree map, upgrades with a Buy Max option, mastery, feature unlocks and biome travel
- **Crafting:** per-biome recipes, a transmuter, auto-crafting and placeable timed nets
- **Collection:** a fish and creature collection with trophies, income boosts and special quest fish
- **Side systems:** frog breeding with a pity meter, a mine with ores, gems and fossils, dinosaurs, and an altar with 50 offerings
- **Quests:** daily objectives and a guided quest chain for new players
- **Cosmetics:** boat and animal skins with gameplay bonuses
- **Mobile UI:** themed biome UIs, safe-area handling for notched phones, a pop-up queue and number formatting for idle-game-sized numbers

## Engineering highlights

| | |
|---|---|
| **Scale** | About 40k lines of C# in about 240 files, 67 commits |
| **Tests** | 241 NUnit edit-mode tests across 30 test suites, one per gameplay system |
| **Architecture** | 8 assembly definitions (Core, Data, Gameplay, Persistence, Platform, UI, Bootstrap, Editor) with one-way dependencies |
| **Tooling** | A Python balancing simulator that reads the Unity assets directly and writes tuned prices back (a generalized version is public: [idle-balance-sim](https://github.com/nallenalle21/idle-balance-sim)) |

### Layered architecture with a composition root

The gameplay code depends only on interfaces. A single composition root, which runs before the first scene loads,
decides which implementation backs each service, so any scene can be played straight from the Editor and every
system can be unit tested without a scene.

```
Bootstrap ──► Gameplay ──► Data ──► Core
    │            ▲
    ├──► Persistence
    └──► UI ─────┘        Platform (safe area, device specifics)
```

- **Core:** a minimal service registry and an event bus, so systems talk through events instead of direct references
- **Data:** all content (fish, biomes, upgrades, quests, recipes) lives in ScriptableObjects, so adding a fish needs no code
- **Persistence:** a versioned JSON save with a dirty-flag save coordinator and migrations for old saves
- **Gameplay:** almost 30 services (wallet, shop, collection, skill tree, crafting, frogs, mine and more), each behind an interface

```csharp
// The composition root: the only place that knows which implementation backs each service.
var wallet = new WalletService(save.Wallet, events);
Services.Register<IWalletService>(wallet);
Services.Register<IItemSellService>(new ItemSellService(inventory, wallet));

var shop = new ShopService(save.Shop, database.Shop, wallet, events);
Services.Register<IShopService>(shop);
```

### Balancing with simulation instead of guesswork

Idle games stand or fall on their pacing, so I wrote a balancing simulator in Python (standard library only):

- It parses Unity's YAML assets for every species, upgrade price and config value.
- It simulates a player through each progression phase over many random seeds in parallel. The model covers
  fishing, crafting, nets, offline time and purchase decisions.
- It reports when milestones are actually reached compared with the target hour for each phase.
- It writes tuned prices back into the assets in place and checks that they read back identically.

A full 96-hour playthrough simulates in about 2.5 minutes per seed. Saved snapshots let a phase be re-tuned
without replaying the phases before it.

## How I build it

I design the game: its systems, economy and progression, including the balancing targets for each phase. I also
direct, review and playtest every change. The code is written together with
[Claude Code](https://claude.com/claude-code) (Anthropic's AI coding assistant) as a pair programmer. Working this
way lets one person build a game of this size, with the architecture and test coverage above.

## Tech

Unity 6 (URP 2D) · C# · New Input System · TextMesh Pro · NUnit / Unity Test Framework · Python · WebGL & mobile builds

## About

Built by **Kalle Schylander** · [GitHub profile](https://github.com/nallenalle21)
