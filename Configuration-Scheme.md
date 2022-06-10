![](https://i.hizliresim.com/ioib9gu.png)
# Example
`effects.yml`
```yml
effects:
  rainbow-circle:
    displayName: "%rainbow-circle"
    armorColor: "rainbow"
    permission: "%rainbow"
    variables: [ 'r', 'x', 'y' ]
    enableCaching: true
    interval: 1
    onTick:
      do:
        times: 32
        scripts:
          - variable r=2*{PI}*{i}/32
          - variable x=cos({r})
          - variable y=sin({r})
          - particle [effect=redstone,direction=true,x={x},y={y},amount=10,origin=head*-1.25,colorScheme={name=rainbow;speed=0.75;revertWhenDone=false}]
```

# Basics

Read below to understand the basics of creating effects. 

## Creating effect
```yml
effects:
  key:
    displayName: "NAME" # optional
    armorColor: "COLOR" # optional
    permission: "PERMISSION" # optional
    icon: "MATERIAL" # optional
    description: # optional
      - ..
      - ..
``` 
* `key` is unique to effect, it won't be showing up in-game except the */trelytra select* command.
  * Avoid using space or special characters.

* `displayName` is the name that shows up in-game (GUIs). It could be any name, you can write anything you want, and no need to use unique names.
  * If you don't give your effect a display name, it will automatically display the effect's key name. 
  * You can select a display name from the messages file. Just put `%` and type the key from the `effects` section

* `armorColor` represents the color that effect will use in GUI.
  * If you want animation, you can use **rainbow** or select a color scheme from colors.yml.
  * Or just copy a hex color and paste it.
  * Color names like red, green, or blue are not supported.

* `permission` represents the permission needed for this effect.

* `icon` determines which item shows up in the effects GUI. (see [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html))

* `description` represents the description message for this effect.


And that's it! You created a new effect. The next step is on the [Creating New Effect](https://github.com/ItsZypec/Treasure-Elytra/wiki/Creating-New-Effect) page.