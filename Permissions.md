![](https://i.hizliresim.com/s8h5fga.png)
# Permissions
## Example
`config.yml`
```yml
permissions:
  # General
  menu: "trelytra.menu" # Base command permission
  admin: "trelytra.admin" # Admin commands permission
  changelog: "trelytra.changelog" # Changelog command permission
  notification: "trelytra.notification" # Notification (and notification command) permission
  debug: "trelytra.debug" # Debug command permission
  # Effects
  rainbow: "trelytra.rainbow" # Permission for rainbow effects group
  tail: "trelytra.tail" # Permission for tail effects group
  sonic: "trelytra.sonic" # Permission for sonic effect
```

## Notes
1. Base command must have a permission. 
2. You can define your permissions in config.yml and use them in your effects
    - In `config.yml`, put your permission into the permissions section with a unique key
    - Then, in `effects.yml`, set the permission value to "%key"
    - **Recommended if you want to give same permission to several effects**