![](https://i.hizliresim.com/s8h5fga.png)
# Permissions
`config.yml`
```yml
permissions:
  # General
  menu: "trelytra.menu" # Base command permission
  admin: "trelytra.admin" # Admin commands permission
  changelog: "trelytra.changelog" # Changelog command permission
  notification: "trelytra.notification" # Notification (and notification command) permission
  debug: "trelytra.debug" # Debug command permission

  # Effects Visibility
  # You can show TrElytra effects for the players who have permission, just set the "effects_visibility_permission" to true
  # If this enabled, give the "can_see_effects" permission to players
  effects_visibility_permission: false
  can_see_effects: "trelytra.can_see_effects"

  # Effects Permissions
  # Only some effects have permission by default
  # Please check the effects.yml file if you want to add permissions to effects
  # You can read the wiki page for detailed information: https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Permissions
  rainbow-effects: "trelytra.rainbow" # Permission for rainbow effects group
  tail-effects: "trelytra.tail" # Permission for tail effects group
  sonic: "trelytra.sonic" # Permission for sonic effect
  christmas: "trelytra.effects.christmas" # Permission for Christmas effects group
```

## Notes
1. Base command must have permission. 
2. You can define your permissions in config.yml and use them in your effects
    - In `config.yml`, put your permission into the permissions section with a unique key
    - Then, in `effects.yml`, set the permission value to "%key"
    - **Recommended if you want to give the same permission to several effects**