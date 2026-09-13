```yaml
# ------------------------------------------------------------------------------------
#  XPrisonArmors 2.0 - armor skins
#
#  A skin changes how a player's set looks and boosts its progression on top of the tier:
#    permission     who may select it (omit for everyone). Grant e.g. via LuckPerms.
#    priority       order in the menu; with skins.auto-apply-best the highest permitted skin is
#                   applied to new sets automatically (off by default - players pick one in /armors skins).
#    xp-multiplier  armor XP multiplier while the skin is worn (1.25 = +25 %).
#    boosts         optional extra percent on top of the tier boosts.
#    description    lore lines shown in the skins menu.
#    color          hex shown as "Color:" in the menu (defaults to the chestplate colour).
#    icon           the item shown in the skins menu (defaults to the skinned chestplate).
#    pieces         appearance override per piece: material, color (leather), custom-model-data,
#                   name, lore. Anything omitted keeps the tier's own look.
#    per-tier       the same override keyed by tier id, applied on top of `pieces`.
#
#  The four bundled skins mirror the XPrisonArmors 1.x tiers and keep their permission
#  nodes, so existing permission setups keep working after the upgrade.
# ------------------------------------------------------------------------------------
skins:
  auto-apply-best: false
  entries:
    common:
      display-name: "<gray><bold>Common</bold></gray>"
      permission: "xprisonarmor.common"
      priority: 10
      xp-multiplier: 1.05
      color: "#8C7B6B"
      description:
        - "<gray>The classic leather look with a small,"
        - "<gray>permanent boost to all <white>major currencies<gray>."
      boosts:
        currency:
          money: 5
          tokens: 5
          gems: 5
      icon:
        material: LEATHER_CHESTPLATE
        color: "#8C7B6B"
      pieces:
        helmet: { material: LEATHER_HELMET, color: "#8C7B6B" }
        chestplate: { material: LEATHER_CHESTPLATE, color: "#8C7B6B" }
        leggings: { material: LEATHER_LEGGINGS, color: "#8C7B6B" }
        boots: { material: LEATHER_BOOTS, color: "#8C7B6B" }
    rare:
      display-name: "<gradient:#6dd6ff:#3aaed8><bold>Rare</bold></gradient>"
      permission: "xprisonarmor.rare"
      priority: 20
      xp-multiplier: 1.10
      color: "#3AAED8"
      description:
        - "<gray>Sturdy iron plating that gives a permanent"
        - "<gray>boost to all <white>major currencies <gray>while mining."
      boosts:
        currency:
          money: 15
          tokens: 15
          gems: 15
      icon:
        material: IRON_CHESTPLATE
      pieces:
        helmet: { material: IRON_HELMET }
        chestplate: { material: IRON_CHESTPLATE }
        leggings: { material: IRON_LEGGINGS }
        boots: { material: IRON_BOOTS }
    legendary:
      display-name: "<gradient:#ffea00:#ff9f00><bold>Legendary</bold></gradient>"
      permission: "xprisonarmor.legendary"
      priority: 30
      xp-multiplier: 1.15
      color: "#FFD700"
      description:
        - "<gray>Gleaming diamond armor with a strong"
        - "<gray>permanent boost to all <white>major currencies<gray>."
      boosts:
        currency:
          money: 25
          tokens: 25
          gems: 25
      icon:
        material: DIAMOND_CHESTPLATE
      pieces:
        helmet: { material: DIAMOND_HELMET }
        chestplate: { material: DIAMOND_CHESTPLATE }
        leggings: { material: DIAMOND_LEGGINGS }
        boots: { material: DIAMOND_BOOTS }
    mythical:
      display-name: "<gradient:#d17bff:#9b00ff><bold>Mythical</bold></gradient>"
      permission: "xprisonarmor.mythical"
      priority: 40
      xp-multiplier: 1.25
      color: "#9B00FF"
      description:
        - "<gray>Netherite forged for the elite - the biggest"
        - "<gray>permanent boost to all <white>major currencies<gray>."
      boosts:
        currency:
          money: 50
          tokens: 50
          gems: 50
      icon:
        material: NETHERITE_CHESTPLATE
      pieces:
        helmet: { material: NETHERITE_HELMET }
        chestplate: { material: NETHERITE_CHESTPLATE }
        leggings: { material: NETHERITE_LEGGINGS }
        boots: { material: NETHERITE_BOOTS }
```
