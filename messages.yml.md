```yaml
# ------------------------------------------------------------------------------------
#  XPrisonArmors 2.0 - messages (MiniMessage). %prefix% inserts the prefix below.
#  A message may be a single line or a list of lines.
# ------------------------------------------------------------------------------------
prefix: "<gradient:#FFD700:#FFA500><bold>ARMORS</bold></gradient> <dark_gray>»</dark_gray> "

messages:
  no-permission: "%prefix%<red>You don't have permission to do that."
  players-only: "%prefix%<red>Only players can use this command."
  player-not-online: "%prefix%<red>%player% <gray>is not online."
  reloaded: "%prefix%<green>Configuration reloaded."
  help:
    - ""
    - "%prefix%<white>Armor commands"
    - "<gold>/armors <dark_gray>- <gray>open your armor menu"
    - "<gold>/armors skins <dark_gray>- <gray>choose an armor skin"
    - "<gold>/armors claim <dark_gray>- <gray>get your missing pieces back"
    - ""
  admin-help:
    - ""
    - "%prefix%<white>Admin commands"
    - "<gold>/armorsadmin give <yellow><player> <tier> [level] [piece] <dark_gray>- <gray>give a set or one piece"
    - "<gold>/armorsadmin set <yellow><player> <tier> [level] <dark_gray>- <gray>set the worn set's tier and level"
    - "<gold>/armorsadmin addxp <yellow><player> <amount> <dark_gray>- <gray>add armor XP"
    - "<gold>/armorsadmin skin <yellow><player> <skin|none> <dark_gray>- <gray>apply a skin"
    - "<gold>/armorsadmin info <yellow><player> <dark_gray>- <gray>show a player's armor"
    - "<gold>/armorsadmin reload <dark_gray>- <gray>reload every config"
    - ""

  set-received: "%prefix%<green>You received your armor set! <gray>Mine to level it up - open <white>/armors <gray>to see your progress."
  legacy-converted: "%prefix%<gray>Your old armor was upgraded to the new progression system (<white>%amount% <gray>pieces)."
  no-set: "%prefix%<red>You are not wearing an armor set."
  mixed-set: "%prefix%<red>You are wearing pieces of different sets - <gray>only one complete set earns XP and boosts."

  soulbound-cannot-drop: "%prefix%<red>Your armor is soulbound and cannot be dropped."
  soulbound-cannot-store: "%prefix%<red>Your armor is soulbound and cannot be stored or traded."
  soulbound-cannot-unequip: "%prefix%<red>Your armor stays on - <gray>it levels up while you mine."

  claim-new: "%prefix%<green>You received a fresh armor set."
  claim-missing: "%prefix%<green>Your missing armor pieces were returned to you."
  claim-complete: "%prefix%<gray>You already wear your complete set."
  claim-owns-elsewhere: "%prefix%<red>You still own armor pieces - <gray>check your inventory and ender chest."
  claim-cooldown: "%prefix%<red>You can claim again in <white>%seconds%s<red>."
  claim-disabled: "%prefix%<red>Claiming armor is disabled."

  skin-default-name: "<gray>Default look"
  skin-applied: "%prefix%<green>Skin applied: <reset>%skin_name%"
  skin-unknown: "%prefix%<red>There is no skin called <white>%skin%<red>."
  skin-locked: "%prefix%<red>You have not unlocked <reset>%skin_name%<red>."
  skin-already-applied: "%prefix%<gray>%skin_name% <gray>is already applied."
  skin-cancelled: "%prefix%<red>The skin could not be applied."

  admin-given: "%prefix%<green>Gave <white>%player% <green>a %tier_name% <green>set <gray>(Lv %level%)."
  admin-set: "%prefix%<green>Set <white>%player%<green>'s armor to %tier_name% <white>Lv %level%<green>."
  admin-xp-added: "%prefix%<green>Added <white>%amount% <green>armor XP to <white>%player% <gray>- now %tier_name% <white>Lv %level%<gray>."
  admin-invalid-piece: "%prefix%<red>Unknown piece <white>%piece%<red>. Use helmet, chestplate, leggings or boots."
  admin-invalid-number: "%prefix%<red><white>%value% <red>is not a valid amount."
  admin-unknown-tier: "%prefix%<red>Unknown tier <white>%tier%<red>."
  admin-target-no-set: "%prefix%<red>%player% <gray>is not wearing an armor set."
  admin-target-mixed: "%prefix%<red>%player% <gray>wears pieces of different sets."
  admin-info-none: "%prefix%<gray>%player% wears no armor set <dark_gray>(%status%)<gray>."
  admin-info-status-mixed: "<red>mixed sets"
  admin-info-status-none: "<gray>no pieces"
  admin-info-boost-separator: "<gray>, "
  admin-info-no-boosts: "<gray>none"
  admin-info: "%prefix%<white>%player% <dark_gray>» %tier_name% <white>Lv %level%<dark_gray>/<white>%max_level% <dark_gray>| <gray>XP <white>%xp%<dark_gray>/<white>%xp_required% <dark_gray>| <gray>skin <white>%skin% <dark_gray>| <gray>worn <white>%worn% <dark_gray>| <gray>boosts: %boosts%"
```
