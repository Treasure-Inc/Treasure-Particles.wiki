![](https://i.hizliresim.com/s8h5fga.png)
# Permissions
## Example
`config.yml`
```yml
permissions:
  menu: "trelytra.menu" # Permission for base command (1)
  admin: "trelytra.admin" # Permission for admin commands (e.g. /trelytra reload)
  rainbow: "trelytra.rainbow" # Permission for rainbow effects (2)
```

## Notes
1. Base command must have a permission.
2. You can define your permissions in config.yml and use them in your effects
    - In `config.yml`, put your permission into the permissions section with a unique key
    - Then, in `effects.yml`, set the permission value to "%key"