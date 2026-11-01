# Setup Guide

---

## Requirements

| Requirement | Notes |
|-------------|-------|
| **Java 17+** | Required |
| **Paper or Spigot** | 1.14 – latest. All text is MiniMessage; Paper renders it natively, Spigot downsamples to classic colour codes |
| **X-Prison 2026.3.8.7+** | Optional since 2.1.0 — with it installed, armor XP follows X-Prison's block events and the boosts apply to its currencies, pickaxe XP and enchants. Without it the plugin runs **standalone**: armor XP comes from every block broken with a pickaxe, and the boosts are computed, shown and exposed through the API and placeholders, but nothing applies them |
| **helper library** | Required — download from the [lucko CI server](https://ci.lucko.me/job/helper/lastSuccessfulBuild/artifact/helper/target/helper.jar) |
| **PlaceholderAPI** | Optional — enables the `%xprisonarmors_*%` placeholders |
| **NBTAPI** | Optional — only needed to convert armor items from XPrisonArmors 1.x (it was a hard dependency of 1.x, so upgraded servers already have it) |
| **X-Prison Events 1.0.3+** | Optional — adds the Armor Training event |

---

## Installation

1. Download `XPrisonArmors-2.1.0.jar` from your purchase platform.
2. Place it in your server's `/plugins` folder next to `helper.jar` (and `X-Prison.jar`, if you run it).
3. Restart the server (do not use `/reload`).
4. The plugin generates its files under `/plugins/XPrisonArmors/`:

| File | Purpose |
|---|---|
| `config.yml` | Commands, first-join behaviour, claiming, soulbound rules, legacy conversion, sounds, level-up effects |
| `armors.yml` | Armor XP, boost hooks, boost formats, lore texts and the **tier ladder** |
| `skins.yml` | Skins |
| `gui.yml` | The `/armors` and `/armors skins` menus |
| `messages.yml` | Every message |

5. Log in — you receive a Common set straight into your armor slots. Mine a few blocks and open `/armors`.

> Upgrading from 1.x? Read [Upgrading from 1.x](https://github.com/Drawethree/X-Prison-Armors/wiki/Upgrading-from-1.x) — your old files are kept and the old permission tiers become skins automatically.

---

## First-Time Configuration

### 1. Decide how fast the ladder should be

`armors.yml` ships with `xp.per-block: 1.0` and a ladder that needs ~5,000,000 raw blocks for a fully upgraded Insanity set. Only the player's own pickaxe swings count by default (`xp.source: MANUAL`), so the number holds on casual and OP servers alike. If you switch to `xp.source: ALL` on an OP prison, where area enchants break blocks by the million, lower `per-block` (for example `0.1`). Run `tools/ladder.py` from the plugin download, or just check the numbers on the [Armor Progression](https://github.com/Drawethree/X-Prison-Armors/wiki/Armor-Progression) page.

### 2. Point the boosts at your currencies

Each tier lists the currencies it boosts under `boosts.currency` — `money`, `tokens` and `gems` by default. Add any other X-Prison currency id (`beacons`, `essence`, …) and it is boosted too. `bonuses.currency-causes` decides which credits count (mining by default, never `/pay` or admin gives).

### 3. Choose the soulbound rules

`config.yml` → `soulbound`: `enabled` (no drop / store / trade), `lock-in-slots` (no unequipping) and `keep-on-death`. All three are on by default; a server that wants tradeable sets turns `enabled` off.

### 4. Set up skins

`skins.yml` ships four skins that mirror the 1.x permission tiers (`xprisonarmor.common` … `xprisonarmor.mythical`). Grant those nodes through LuckPerms, or add your own skins — see [Skins](https://github.com/Drawethree/X-Prison-Armors/wiki/Skins). Skins are opt-in: a set looks like its tier until the player picks one in `/armors skins` (`skins.auto-apply-best` changes that).

### 5. Polish the feedback

`config.yml` → `effects` holds the level-up, tier-up and max-level feedback. Messages, sounds, broadcasts and particles are on; titles and the mining action bar (`armors.yml` → `xp.actionbar`) are off — flip `enabled` where you want them.

### 6. Reload

`/armorsadmin reload` re-reads all five files in place. New keys added by an update are merged into your files without overwriting your edits.

---

## Languages

With **X-Prison 2026.3.15.1** or newer, every message, menu, armor piece, tier and skin name, level-up and tier-up alert and the XP action bar follow each player's
[`/xprison language`](https://github.com/Drawethree/X-Prison/wiki/Translations) choice. German,
Spanish, French and Brazilian Portuguese are included.

- Your own edits always win - a translation only replaces a line you have not changed from the English
  default, and your files stay in English on disk.
- To change a translation, write the line in
  `plugins/X-Prison/lang/addons/XPrisonArmors/<language>/<file>.yml`, under the same keys as the plugin's own
  file. Only the lines you change are needed.
- Without X-Prison, or on an older X-Prison, everything stays exactly as written in your files.

## Setup bundles

The Casual Prison and OP Prison setup bundles include a matching set of XPrisonArmors configs (identical except `xp.per-block`). Drop the bundle's `XPrisonArmors` folder over `/plugins/XPrisonArmors/` and restart.
