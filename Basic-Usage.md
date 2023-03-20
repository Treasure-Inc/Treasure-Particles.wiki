![](https://i.hizliresim.com/ioib9gu.png)
# Example Effect
`effects.yml`
```yml
version: "1.3.0"
effects:
  rainbow-circle:
    displayName: "%rainbow-circle"
    armorColor: "rainbow"
    permission: "%rainbow-effects"
    variables: [ 'r', 'x', 'y' ]
    enableCaching: true
    interval: 1
    onTick:
      handler1:
        times: 32
        scripts:
          - variable r=2*{PI}*{i}/32
          - variable x=cos({r})
          - variable y=sin({r})
          - particle [effect=redstone,direction=true,x={x},y={y},amount=10,origin=head*-1.25,colorScheme={name=rainbow;speed=0.75;revertWhenDone=false}]
```

# Basics
```yml
effects:
  key:
    displayName: "NAME" # optional
    armorColor: "COLOR" # optional
    permission: "PERMISSION" # optional
    icon: # optional
      material: "MATERIAL" # see below
    description: # optional
      - ..
      - ..
``` 

### key
`key` is unique to effect, it won't show up in-game except for the */trelytra select* command.
* Avoid using space or special characters.
---
### displayName
`displayName` is the name that shows up in-game (GUIs). It could be any name, you can write anything you want, and no need to use unique names.
* If you don't give your effect a display name, it will automatically display the effect's key name. 
* You can select a display name from the messages file. Just put `%` and type the key from the `effects` section.
* Example
```yml
displayName: %helix-rainbow # Result: <rainbow>Rainbow Helix (locale: en)
```
---
### armorColor
`armorColor` represents the armor color for leather armor that will be used in GUI.

**Static Armor Color**
* Use hex color codes for static color.
* Color names like *red*, *green*, *blue* are not supported.

**Animated Armor Color**
* Pick a color scheme from colors.yml.
* Or use *rainbow* for rainbow colors
---
### permission
`permission` represents the permission needed for this effect.
* Adding permission to effect can be done in 2 ways

**Using Hardcoded Permission**
```yml
effects:
  rainbow-circle:
    displayName: "Rainbow Circle"
    armorColor: "rainbow"
    permission: "trelytra.rainbow-circle"
```

**Pulling Permission From config.yml**
```yml
effects:
  rainbow-circle:
    displayName: "Rainbow Circle"
    armorColor: "rainbow"
    permission: "%rainbow-effects" # It will be replaced with the permission "trelytra.rainbow" that is defined in the permissions section in `config.yml`
```
---
### icon
`icon` represents the item that shows up in the effects GUI for the effect.
* Properties for item creation: 
  * *customModelData*
  * *amount*
  * *glow*
* Example
```yml
icon:
  material: paper*
  customModelData: 1
  amount: 34
  glow: true
```
\**see [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)*

---
### description
`description` represents the description message for this effect.

**Pulling Descriptions From Translations:**
* Putting the translation keys in `%%` will replace it with the translation for that translation key.
* Example
```yml
description:
  - "%exclusive-version% <gold>1.19" # Result: <dark_gray>Required Version <gold>1.19 (locale: en)
```

---
The next step is on the [Creating Effect](https://github.com/ItsZypec/Treasure-Elytra/wiki/Creating-Effect) page.