# FAQ & Troubleshooting

---

## General

**Q: What versions are supported?**

Paper and Spigot from **1.14 to the latest release**, Java 17+. All text is MiniMessage; Spigot downsamples gradients and hex to classic colour codes.

---

**Q: What does it depend on?**

| Dependency | Required | Where |
|---|---|---|
| X-Prison 2026.3.8.7+ | Optional (since 2.1.0) | your purchase platform — without it the plugin runs standalone and the boosts are shown but not applied |
| helper | Yes | [lucko CI](https://ci.lucko.me/job/helper/lastSuccessfulBuild/artifact/helper/target/helper.jar) |
| PlaceholderAPI | Optional | placeholders |
| NBTAPI | Optional | only to convert 1.x armor items |
| X-Prison Events 1.0.3+ | Optional | Armor Training event |

---

**Q: Where is the player data stored?**

On the armor items themselves — tier, level, XP and skin live in each piece's persistent data. There is no database and nothing to migrate.

---

## Progression

**Q: Players are not earning armor XP.**

In order: they must wear **all four pieces** of one set (`xp.require-full-set`); the pieces must belong to the **same set** (`/armorsadmin info` says `worn 4/4`, a mixed set shows the `mixed-set` message in `/armors`); the set must not be **maxed**; the block must be in a world X-Prison is enabled in (`disabled-worlds` in X-Prison's `config.yml`); and the break must be a **manual pickaxe swing** with a pickaxe X-Prison supports (`xp.source: MANUAL`, the default) — blocks broken by area enchants, bombs and the AutoMiner earn nothing. Set `xp.source: ALL` to count area-enchant and bomb blocks as well.

---

**Q: The lore on the pieces lags behind `/armorsadmin info`.**

By design. XP is banked in memory and written to the items every `xp.flush-interval-ticks` (5 s), on level-up, on any inventory change and on logout. `/armors` always flushes first, so the menu is exact.

---

**Q: How do I make the ladder faster / slower?**

`armors.yml` → `xp.per-block`. `1.0` = ~5,000,000 manual blocks to max with the bundled ladder; `0.1` = ~50,000,000. Everything else in the ladder scales with it. `xp.source: ALL` makes area enchants and bombs count too, which is a far bigger speed-up than any `per-block` value on an OP server. Per-tier `base` / `growth` change the shape; see [Armor Progression](https://github.com/Drawethree/X-Prison-Armors/wiki/Armor-Progression).

---

**Q: Do boosts stack with X-Prison multipliers, pets, events?**

Yes, multiplicatively. Armors applies at `HIGH` priority, before X-Prison's rank / global / personal multipliers at `HIGHEST`.

---

**Q: Enchant proc +200 % — is that safe?**

It triples the proc chance of every enchant and the core caps the roll at 100 %. It is what the bundled ladder ships; lower every tier's `enchant-proc` range if your enchant balance cannot take it.

---

## Sets and pieces

**Q: A player lost a piece (`/clear`, a plugin wiped the inventory).**

`/armors claim` (or the Claim button in `/armors`) hands back the missing pieces **of their current set** with the same tier, level and XP. If they own no piece anywhere they get a fresh Common set. `claim.cooldown-seconds` rate-limits it.

---

**Q: Can players trade or store sets?**

Not by default — `soulbound.enabled: true` blocks dropping, containers, armor stands and trading, and `lock-in-slots: true` blocks taking pieces off. Turn either off in `config.yml`. With trading on, pieces of one set that end up with two players make an incomplete set for both.

---

**Q: Two sets at once?**

Impossible by design: the four armor slots hold one set. Pieces from different sets worn together are a **mixed set** and earn nothing.

---

**Q: My own set looks like netherite although it is Common.**

A skin is applied (probably `mythical`, because operators hold every permission). Open `/armors skins` and pick **Default Look**, or `/armorsadmin skin <you> none`. New sets look like their tier unless `skins.auto-apply-best` is on.

---

## Skins

**Q: A player has the permission but the skin shows as locked.**

The permission is checked with `player.hasPermission(<skin permission>)`. Check the exact node in `skins.yml` and that your permission plugin grants it in that world. Permission results are cached for 30 seconds per player; `/armorsadmin reload` clears the cache.

---

**Q: I revoked a skin's permission and the player still looks like it.**

Intended: the look stays, the skin's XP multiplier and extra boosts stop immediately. Use `/armorsadmin skin <player> none` to reset the look.

---

## Menus and text

**Q: The menu button / lore did not change after editing `gui.yml`.**

Run `/armorsadmin reload`. Menus read `gui.yml` every time they open.

---

**Q: `%player%` style placeholders show literally.**

Armor placeholders are `%tier_name%`, `%level%` … as listed on each page; PlaceholderAPI placeholders (`%xprisonarmors_*%`) resolve in messages only when PlaceholderAPI is installed.

---

**Q: `Message 'x' is missing from messages.yml` appears in chat.**

A key was removed from `messages.yml`. Restore it from the [messages.yml](https://github.com/Drawethree/X-Prison-Armors/wiki/messages.yml) page or delete the file to regenerate it.

---

## Upgrading

**Q: My 1.x players' armor did not convert.**

Conversion needs **NBTAPI** installed (1.x wrote its tags with it) and `legacy.convert-old-items: true`. The console says `NBTAPI is not installed - armor items from XPrisonArmors 1.x will not be converted` at startup when it is missing. Old items are inert until then; players still get a Common set on join.

---

**Q: Where did my old configs go?**

`plugins/XPrisonArmors/*.v1.yml`. See [Upgrading from 1.x](https://github.com/Drawethree/X-Prison-Armors/wiki/Upgrading-from-1.x).

---

## Getting help

Open a ticket on [Discord](https://discord.gg/ZeSkmEC6mG) with your `latest.log`, the five config files and the XPrisonArmors / X-Prison versions from `/version`.
