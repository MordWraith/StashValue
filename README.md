# StashValue — GameHelper2 Plugin

**Pricing overlay plugin for Path of Exile 2.** Automatically evaluates and displays the market value of items inside your Stash and Inventory using real-time pricing data.

## What it does

- 💸 **Live Pricing**: Fetches background market prices using **poe2scout.com** or **poe.ninja**.
- 🎨 **Visual Overlay**: Draws clean pill-chip overlays directly on top of item slots.
- 📦 **Stash & Inventory pricing**: Separate configurable toggles to display prices on Stash slots, Inventory slots, or both.
- ⚙️ **Aesthetic Customization**: Easily configure font scale, color, display currency (Divine, Exalted, Chaos), and positional offsets.
- 🛡️ **Zero-Sync Lag**: Locates slots by walking the visible UI panel tree directly, ensuring pricing overlays update immediately without relying on slow or out-of-sync ServerData mappings.
- 🛠️ **Diagnostics**: Includes a debug diagnostic window and bounding box outlines to audit item entity addresses.

## Compatibility

| Attribute | Detail |
|---|---|
| **Game** | Path of Exile 2 (1.0) |
| **GameHelper** | Gordin 3.0.9+ / MordWraith Fork (.NET 10.0-windows) |
| **Tag** | `community`, `wip` |

## Install

**Recommended (GameHelper plugin updater, Gordin 3.0.9+):** open GameHelper > Settings > Plugins > **Add from GitHub** and enter `MordWraith/StashValue`. The updater installs the latest release and keeps it up to date.

**Build from source:** clone this repository into `Plugins\StashValueByZx0` of a GameHelper checkout and run `dotnet build -c Release`. The build writes `bin/PluginRelease/StashValueByZx0.zip` and `plugin.json`; attach both to a GitHub release tagged `v<Version>`.

## Changes in this fork (1.2.0)

- Works with PoE2 1.0 again: the item pointer of UI elements moved (`+0x4F8` -> `+0x4E0`).
- poe2scout moved to `api.poe2scout.com`; the league is now picked from poe2scout's league list and an ended league falls back to the current one.
- Stash labels stay on their items while scrolling and items scrolled out of view get no label.
- Option to price only the inventory backpack, not equipped items.
- Debug view boxes unpriced items too and shows an offset probe for the stash panel.
- Packaged for the GameHelper plugin updater (version, `plugin.json`, release ZIP).

## Configuration & Saving

Open GameHelper → Plugins → StashValue:
- Settings are saved automatically to `config/settings.txt` inside the plugin directory whenever you adjust a toggle or slider in the UI.

## Credits & Upstream Attribution

This plugin was developed by **zx0CF1** through collaborative AI assistance (vibe-coding / prompt engineering) with acknowledgments to:
- **LootValue** (by **Gordin**, GameHelper2 upstream) for the overlay concept and visual reference.
- **RitualHelper** (originally by **caio** / *AutoRitualPricer*) for the mod parsing and price fetcher architecture.
