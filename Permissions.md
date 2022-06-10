![](https://i.hizliresim.com/s8h5fga.png)
# Permissions
## Example
`config.yml`
```yml
permissions:
  # General
  menu: "trelytra.menu"
  admin: "trelytra.admin"
  changelog: "trelytra.changelog"
  debug: "trelytra.debug"
  # Effects
  rainbow: "trelytra.rainbow"
  tail: "trelytra.tail"
  sonic: "trelytra.sonic"
```

## Notes
1. Base command must have a permission.
2. You can define your permissions in config.yml and use them in your effects
    - In `config.yml`, put your permission into the permissions section with a unique key
    - Then, in `effects.yml`, set the permission value to "%key"