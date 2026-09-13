```yaml
# ------------------------------------------------------------------------------------
#  XPrisonArmors 2.0 - menus (MiniMessage). Every slot, material, name, lore and sound is
#  yours to change. Items accept: material, name, lore, glow, custom_model_data.
#  `decorations` works in every menu: decorations.<key>: { material, name, lore, slot|slots }
# ------------------------------------------------------------------------------------

# /armors - every tier as its chestplate, the player's current tier glows.
main:
  title: "<gold>Armors"
  rows: 5
  filler: GRAY_STAINED_GLASS_PANE
  tier-slots: [11, 12, 13, 14, 15, 20, 21, 22, 23, 24, 29, 30, 31, 32, 33]
  status:
    completed: "<gray>Maxed Out Armor"
    current: "<gray>Current Armor"
    locked: "<gray>Locked Armor"
    unowned: "<gray>Not claimed yet"
  # Boost lines inside this menu. %multiplier% = 1.32x, %value% = percent, %currency% / %icon%.
  boost-format:
    currency: "<gold>| <white>%currency% Boost: <gold>%multiplier%"
    pickaxe-xp: "<gold>| <white>Pickaxe XP Boost: <gold>%multiplier%"
    enchant-proc: "<gold>| <white>Enchant Proc Boost: <gold>%multiplier%"
  # Placeholders: %tier_name% %status% %level% %max_level% %levels% %xp% %xp_required% %xp_bar%
  #               %xp_percent% %boost_step% %next_tier% %previous_tier% %previous_max% %xp_total%
  #               %position% %tier_count% and the %boost_lines% expansion.
  tier-item:
    name: "%tier_name%"
    lore-completed:
      - "%status%"
      - ""
      - "<gold><bold>Stats:"
      - "%boost_lines%"
      - ""
      - "<gold><bold>MAXED"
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
    lore-locked:
      - "%status%"
      - ""
      - "<gold><bold>Stats <gray>(level 1)"
      - "%boost_lines%"
      - ""
      - "<gold><bold>Information"
      - "<gold>| <white>Levels: <gold>%levels%"
      - "<gold>| <white>XP to complete: <gold>%xp_total%"
      - ""
      - "<red>Max out %previous_tier% <red>to unlock this armor"
    # Shown on the first tier while the player owns no set at all.
    lore-unowned:
      - "%status%"
      - ""
      - "<gold><bold>Stats <gray>(level 1)"
      - "%boost_lines%"
      - ""
      - "<gold><bold>Information"
      - "<gold>| <white>Levels: <gold>%levels%"
      - "<gold>| <white>XP to complete: <gold>%xp_total%"
      - ""
      - "<yellow>Use the Claim button below to get your set"
  buttons:
    skins:
      slot: 40
      material: BOLT_ARMOR_TRIM_SMITHING_TEMPLATE
      name: "<gradient:#d17bff:#9b00ff><bold>Armor Skins</bold></gradient>"
      lore:
        - "<gray>Change how your armor looks and"
        - "<gray>boost its progression."
        - ""
        - "<yellow>Click to browse"
    claim:
      slot: 42
      material: CHEST
      name: "<gradient:#7bed9f:#2ed573><bold>Claim Armor</bold></gradient>"
      lore:
        - "<gray>You are missing armor pieces."
        - ""
        - "<yellow>Click to get them back"

# /armors skins - every skin as its chestplate, the equipped one glows.
skins:
  title: "<gold>Armor Skins"
  rows: 5
  filler: GRAY_STAINED_GLASS_PANE
  skin-slots: [11, 12, 13, 14, 15, 20, 21, 22, 23, 24, 29, 30, 31, 32, 33]
  status:
    selected: "<green>(Equipped)"
    available: "<yellow>(Available)"
    locked: "<red>(Locked)"
  status-line:
    selected: "<gray><italic>(( This skin is equipped ))"
    available: "<gray><italic>(( Click to equip this skin ))"
    locked: "<gray><italic>(( This skin is locked ))"
  boost-format:
    currency: "<gold>| <white>%currency%: <gold>%multiplier%"
    pickaxe-xp: "<gold>| <white>Pickaxe XP: <gold>%multiplier%"
    enchant-proc: "<gold>| <white>Enchant Proc: <gold>%multiplier%"
  # Placeholders: %skin_name% %status% %status_line% %skin_color% %xp_multiplier% %skin_xp%
  #               %permission% and the %description% / %boost_lines% expansions.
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
  info:
    slot: 4
    material: ENCHANTED_BOOK
    name: "<light_purple><bold>Information"
    lore:
      - ""
      - "<gray>Armor Skins change the look of your set"
      - "<gray>and speed up its progression."
      - ""
      - "<gray>Check them out <light_purple>below"
  none:
    slot: 38
    material: LEATHER_CHESTPLATE
    name: "<gray>Default Look %status%"
    lore:
      - "<gray>Removes your skin and shows"
      - "<gray>each tier's own colours."
  previous-page:
    slot: 36
    material: ARROW
    name: "<gray>« Previous page"
  next-page:
    slot: 44
    material: ARROW
    name: "<gray>Next page »"
  page-info:
    slot: 42
    material: PAPER
    name: "<gray>Page <white>%page%<dark_gray>/<white>%pages%"
  back:
    slot: 40
    material: BARRIER
    name: "<red>Back"
```
