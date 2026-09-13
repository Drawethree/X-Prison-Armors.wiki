# Skins

A **skin** changes how a player's set looks and boosts its progression. Skins are unlocked by permission, so they are the natural thing to sell in a store, attach to a rank or hand out at events. They are defined in `skins.yml` — the full default file is on the [skins.yml](https://github.com/Drawethree/X-Prison-Armors/wiki/skins.yml) page.

Skins replace the permission-based armor of XPrisonArmors 1.x: the four bundled skins mirror the old tiers and keep their permission nodes, so an existing LuckPerms setup keeps working after the upgrade.

---

## What a skin does

| Part | Effect |
|---|---|
| **Look** | Overrides the tier's look per piece: material, leather colour, custom model data, name, lore — optionally different per tier |
| **Armor XP multiplier** | `xp-multiplier: 1.25` = +25 % armor XP while the skin is applied |
| **Extra boosts** | Optional flat percent added on top of whatever the tier grants (currencies, pickaxe XP, enchant proc) |

The extra boosts and the XP multiplier only apply while the player **still holds the skin's permission**. Revoke it and they stop immediately; the look stays until the player picks another skin.

---

## Applying a skin

- Players open `/armors skins` (or the **Armor Skins** button in `/armors`) and click a skin they have permission for. **Default Look** removes the skin.
- `/armorsadmin skin <player> <skin|none>` applies a skin ignoring its permission — handy for crates and vouchers.
- `skins.auto-apply-best: true` makes new sets start with the highest-priority skin the player is allowed to use. It is **off** by default so a fresh Common set looks like Common until the player chooses.

Applying a skin rewrites the four worn pieces with the new look. Tier, level and XP are untouched.

---

## Defining a skin

```yaml
skins:
  auto-apply-best: false
  entries:
    crimson:
      display-name: "<gradient:#ff416c:#ff4b2b><bold>Crimson</bold></gradient>"
      permission: "xprisonarmors.skin.crimson"   # omit for a free skin
      priority: 50                                # order in the menu, and auto-apply preference
      xp-multiplier: 1.25                         # +25 % armor XP
      color: "#FF416C"                            # shown as "Color:" in the menu (defaults to the chestplate colour)
      description:
        - "<gray>Forged in the deepest mine."
        - "<gray>A permanent boost to all <white>major currencies<gray>."
      boosts:                                     # optional, percent on top of the tier
        currency: { money: 5, tokens: 5, gems: 5 }
        pickaxe-xp: 2
        enchant-proc: 0
      icon: { material: RED_DYE, custom-model-data: 0 }   # optional; defaults to the skinned chestplate
      pieces:                                     # look override per piece; anything omitted keeps the tier's look
        helmet:     { material: LEATHER_HELMET,     color: "#FF416C", custom-model-data: 0 }
        chestplate: { material: LEATHER_CHESTPLATE, color: "#FF416C" }
        leggings:   { material: LEATHER_LEGGINGS,   color: "#FF416C" }
        boots:      { material: LEATHER_BOOTS,      color: "#FF416C" }
      per-tier:                                   # optional, keyed by tier id, layered on top of `pieces`
        insanity:
          helmet: { material: NETHERITE_HELMET, custom-model-data: 7 }
```

Resolution order for a piece's look: tier `set` defaults → tier per-piece block → skin `pieces` → skin `per-tier.<tier>`. Later layers only override the fields they set, so a skin that only sets a colour keeps the tier's materials.

---

## The bundled skins

| Skin | Permission | Look | Armor XP | Extra boosts |
|---|---|---|---|---|
| Common | `xprisonarmor.common` | grey leather | ×1.05 | +5 % money / tokens / gems |
| Rare | `xprisonarmor.rare` | iron | ×1.10 | +15 % |
| Legendary | `xprisonarmor.legendary` | diamond | ×1.15 | +25 % |
| Mythical | `xprisonarmor.mythical` | netherite | ×1.25 | +50 % |

These numbers are the 1.x tier multipliers, kept so a 1.x server's economy does not change on upgrade. They are meant to be edited.

---

## Selling skins

Grant the permission — that is the whole sale:

```
lp user %player% permission set xprisonarmor.mythical true
```

The skin shows as **(Available)** in `/armors skins` and the player equips it themselves. To apply it for them (a voucher, a crate), use `armorsadmin skin %player% mythical` from the console.
