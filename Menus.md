# Menus

Two menus, both defined in `gui.yml` (full default on the [gui.yml](https://github.com/Drawethree/X-Prison-Armors/wiki/gui.yml) page). Every slot, material, name, lore line, status text and number format is yours to change; all text is MiniMessage.

Items accept `material`, `name`, `lore`, `glow` and `custom_model_data`. Every menu accepts `title`, `rows`, `filler` (`AIR` / `NONE` for no filler) and an optional `decorations` section:

```yaml
decorations:
  divider:
    material: BLACK_STAINED_GLASS_PANE
    name: " "
    slots: [9, 10, 11, 12, 13, 14, 15, 16, 17]
```

---

## `/armors` — the tier ladder (`main`)

Five rows. Every tier is drawn as **its own chestplate** (leather colours, materials and custom model data from the tier's look) into `tier-slots`, in ladder order; the player's current tier glows. Bottom row: the **Armor Skins** button and — only when pieces are missing — the **Claim** button.

Each tier item picks its lore by status:

| Status | Shown when | Lore key | Stats shown at |
|---|---|---|---|
| `completed` | the player's set is past this tier | `tier-item.lore-completed` | the tier's max level |
| `current` | the player's set is on this tier | `tier-item.lore-current` | the set's actual level |
| `locked` | the tier is ahead of the player | `tier-item.lore-locked` | level 1 |
| `unowned` | the player owns no set at all (first tier only) | `tier-item.lore-unowned` | level 1 |

`status.<key>` holds the short label (`Maxed Out Armor`, `Current Armor`, `Locked Armor`, `Not claimed yet`).

**Placeholders:** `%tier_name%` `%tier_id%` `%tier_color%` `%status%` `%level%` `%max_level%` `%levels%` `%xp%` `%xp_required%` `%xp_bar%` `%xp_percent%` `%boost_step%` (boost increase per level as a multiplier, e.g. `0.01x`) `%next_tier%` `%previous_tier%` `%previous_max%` `%xp_total%` (blocks to finish the tier) `%position%` `%tier_count%`, plus the `%boost_lines%` expansion.

`boost-format` renders the stats inside this menu — `%multiplier%` gives `1.32x`, `%value%` gives the percent:

```yaml
boost-format:
  currency: "<gold>| <white>%currency% Boost: <gold>%multiplier%"
  pickaxe-xp: "<gold>| <white>Pickaxe XP Boost: <gold>%multiplier%"
  enchant-proc: "<gold>| <white>Enchant Proc Boost: <gold>%multiplier%"
```

The default `lore-current`:

```yaml
lore-current:
  - "%status%"
  - ""
  - "<gold><bold>Stats"
  - "<gold>| <white>Level: <gold>%level%<white>/<gold>%max_level%"
  - "%boost_lines%"
  - ""
  - "<gold><bold>Information"
  - "<gold>| <white>Boost Increase Per Level: <gold>+%boost_step%"
  - "<gold>| <white>Next Level XP: <gold>%xp%<white>/<gold>%xp_required%"
  - ""
  - "<gold>You're currently at this armor type!"
```

Buttons: `buttons.skins` (a smithing template by default, slot 40) and `buttons.claim` (slot 42, drawn only while a piece is missing and `claim.enabled` is on).

---

## `/armors skins` — the skin picker (`skins`)

Five rows. Every skin is drawn as its skinned chestplate (or its `icon`) into `skin-slots`, highest `priority` first; the equipped skin glows. An **Information** book at the top, the **Default Look** button and a **Back** barrier at the bottom, page arrows when there are more skins than slots.

| Status | Shown when | `status` label | `status-line` |
|---|---|---|---|
| `selected` | the worn set has this skin | `(Equipped)` | `(( This skin is equipped ))` |
| `available` | the player holds the permission | `(Available)` | `(( Click to equip this skin ))` |
| `locked` | the player lacks the permission | `(Locked)` | `(( This skin is locked ))` |

**Placeholders:** `%skin_name%` `%skin_id%` `%status%` `%status_line%` `%skin_color%` `%xp_multiplier%` (`1.25x`) `%skin_xp%` (`25`) `%permission%`, plus the `%description%` and `%boost_lines%` expansions (the skin's `description` lines and its extra boosts in the menu's own `boost-format`).

The default skin item:

```yaml
item:
  name: "%skin_name% %status%"
  lore:
    - "<gray>Color: <white>%skin_color%"
    - ""
    - "%description%"
    - ""
    - "<gold><bold>Boosts"
    - "<gold>| <white>Armor XP: <gold>%xp_multiplier%"
    - "%boost_lines%"
    - ""
    - "%status_line%"
```

Clicking an available skin applies it to the worn set and plays `sounds.skin-applied`; a locked skin plays `sounds.error` and sends `skin-locked`.

---

## Sounds

`config.yml` → `sounds`: `gui-open`, `gui-click`, `success`, `error`, `skin-applied`, each `{ name, volume, pitch }`. `NONE` silences one.
