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

On the previous page, we've created a new effect. Now you will learn how to spawn particles, play sounds, send action bar messages or add/edit variables.

# Permission

Adding permission to effect can be done in 2 ways

1. Using hardcoded permission
```yml
effects:
  rainbow-circle:
    displayName: "Rainbow Circle"
    armorColor: "rainbow"
    permission: "trelytra.rainbow-circle"
```

2. Getting permission by key from config.yml
```yml
effects:
  rainbow-circle:
    displayName: "Rainbow Circle"
    armorColor: "rainbow"
    permission: "%rainbow" # It will be replaced with the permission "rainbow" that is defined in the permissions section in `config.yml`
```

# Caching

For better optimization, we added an option that calculates and caches all mathematical equations when the plugin is loaded. 

```yml
effects:
  rainbow-circle:
    displayName: "Rainbow Circle"
    armorColor: "rainbow"
    enableCaching: true # add this for enable cache
```

**Caution!**
* This feature may break your effect.
* If the effect stops working correctly when you enabled caching, just disable it.

# Variables

TreasureElytra lets you add your effects easily and the most important part of adding effects is using variables. You must list your variables first for the plugin to define them.

```yml
effects:
  rainbow-circle:
    displayName: "Rainbow Circle"
    variables: [ 'r', 'x', 'y' ] # put your variables in here
```

* Never use space or special characters.
* You may use numbers.

**Note:**
* The plugin will automatically add the `i` variable. It represents the loop timer.

## Pre-defined Variables
  * `PI` = 3,14...
  * `RANDOM` = random decimal between 0-1
  * `TICK` = game tick
  * `playerYaw` = player's yaw
  * `playerPitch` = player's pitch
  * `playerX`, `playerY`, `playerZ` = player's x,y,z locations 

# On Tick

This is where we spawn particles, play sounds, send messages or update our variables.

```yml
effects:
  rainbow-circle:
    displayName: "Rainbow Circle"
    variables: [ 'r', 'x','y' ]
    interval: 1 # in ticks
    onTick:
      do:
        times: 32 # how many times will 'do' lines invoke per tick (default=1)
        scripts:
          - variable r=2*{PI}*{i}/32
          - variable x=cos({r})
          - variable y=sin({r})
          - particle [effect=redstone,direction=true,x={x},y={y},amount=10,origin=head*-1.25,colorScheme={name=rainbow;speed=0.75;revertWhenDone=false}]
      doPost:
        scripts:
          - sound [name=entity.arrow.hit_player,clientSide=true,volume=0.1,pitch=1]
```

## Tick Handlers

* You can create as many tick handlers as you want.
* You can use any word for naming the tick handlers 
* Example:

```yml
effects:
  rainbow-circle:
    displayName: "Rainbow Circle"
    variables: [ 'r', 'x', 'y' ]
    interval: 1 # in ticks
    onTick:
      spawnParticle:
        times: 32
        scripts:
          - variable r=2*{PI}*{i}/32
          - variable x=cos({r})
          - variable y=sin({r})
          - particle [effect=redstone,direction=true,x={x},y={y},amount=10,origin=head*-1.25,colorScheme={name=rainbow;speed=0.75;revertWhenDone=false}]
      playSound:
        scripts:
          - sound [name=entity.arrow.hit_player,clientSide=true,volume=0.1,pitch=1]
      sendActionBar:
        scripts:
          - actionbar <rainbow><b>COOL RAINBOW EFFECT!
```

## Script Types

1. [Variables](https://github.com/ItsZypec/Treasure-Elytra/wiki/Creating-New-Effect#Edit-Variable)
2. [Particles](https://github.com/ItsZypec/Treasure-Elytra/wiki/Creating-New-Effect#Spawn-Particle)
3. [Conditions](https://github.com/ItsZypec/Treasure-Elytra/wiki/Creating-New-Effect#Conditions)
4. [Presets](https://github.com/ItsZypec/Treasure-Elytra/wiki/Creating-New-Effect#Presets)
5. [Play Sound](https://github.com/ItsZypec/Treasure-Elytra/wiki/Creating-New-Effect#Play-Sound)
6. [Chat Message](https://github.com/ItsZypec/Treasure-Elytra/wiki/Creating-New-Effect#Chat-Message)
7. [Actionbar Message](https://github.com/ItsZypec/Treasure-Elytra/wiki/Creating-New-Effect#Actionbar)
8. [Title Message](https://github.com/ItsZypec/Treasure-Elytra/wiki/Creating-New-Effect#Title)
9. [None](https://github.com/ItsZypec/Treasure-Elytra/wiki/Creating-New-Effect#None)
10. [Return](https://github.com/ItsZypec/Treasure-Elytra/wiki/Creating-New-Effect#Return)

***

### Edit Variable
> **variable ...**

* Write the name of the variable which you wanna update
* Insert operator like `=`, `+=`, `-=`, `*=` etc.
* Then write the equation you'd like.
  * supports `sin`, `cos`, `tan`, `cot`, `sqrt`, `atan`, `abs`
  * and `*`, `/`, `+`, `-`, `% (remainder)`, `^ (pow)`.
* Examples
  * `variable r=2*{PI}*{i}/32`
  * `variable x=cos({r})`
  * `variable y=sin({r})`

***

### Spawn Particle
> **particle [...]**

* **Required args**:
  * `effect`: particle name (see [ParticleEffect](https://github.com/ByteZ1337/ParticleLib/blob/master/src/main/java/xyz/xenondevs/particle/ParticleEffect.java))
  * `origin`: where the particle spawn from (values: head, feet)
    * you can multiply the origin by adding `*`.
    * for instance, `origin=head*3` will multiply the location by 3

* **Optional args**:
  * `offset`: particle offset
    * Format: `offset={x=...,y=...,z=...}`
    * Example: `particle [effect=flame,origin=feet,offset={x={x},y={y},z={z}}]`
      * _as you can see from the example, you must put the variables between `{}`_

  * `colorScheme`:
    * `name`: color scheme name
      * Format: `name=<STRING>`
        * type a color scheme key from colors.yml
        * pre-defined color schemes:
        1. `rainbow`
        2. `random-note`
    * `speed`: color cycle speed
      * Default: `1`
      * Format: `speed=<FLOAT>`
      * Example: `speed=0.1`
    * `revertWhenDone`: revert color cycle when it reaches the end
      * Default: `false`
      * Format: `revertWhenDone=<BOOLEAN>`
      * Example: `revertWhenDone=true`
    * `note`: determines note color if the particle effect is `note`
      * Default: `false`
      * Format: `note=<BOOLEAN>`
      * Example: `note=true`
    * `size`: color size
      * Default: `0..24`
      * works only when `note` is true
      * you can define range like `size=3..19` 

  * `speed`: particle speed
    * Default: `1`
    * Format: `speed=<FLOAT>`
    * Example: `speed=2.5`

  * `size`: particle size
    * Default: `1`
    * Format: `size=<FLOAT>`
    * Example: `size=1.5`

  * `amount`: particle amount
    * Default: `0`
    * Format: `amount=<INTEGER>`
    * Example: `amount=10`

  * `direction`: use true if you want your effects to rotate to the player's direction
    * Default: `false`
    * Format: `direction=<BOOLEAN>`
    * Example: `direction=true`
    * _this will apply to offset too_

  * `x`: example: `particle [effect=totem,x={x},y={y},z={z},direction=true]`
  * `y`: example: `particle [effect=totem,x=-{x},y={y},z=-{z},direction=true]`
  * `z`: example: `particle [effect=totem,x={x},y=2,z={z},direction=true]`

  * `block`:
    * Format: `block={material=<MATERIAL>,data=<BYTE>}` (see [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html))
    * Example: `particle [effect=block_marker,origin=feet,block={material=red_wool}]`

  * `item`:
    * Format: `item={material=<MATERIAL>,data=<INTEGER>}` (see [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html))
    * Example: `particle [effect=item_crack,origin=feet,block={material=golden_apple}]`    
    * Example (CustomModelData): `particle [effect=item_crack,origin=feet,block={material=paper;data=1}]`    

  * `roll`:
    * **Only works with the `sculk_charge` effect [1.19+]**
    * Format: `roll=<FLOAT>`
    * Example: `roll=0.1`
  
  * `delay`:
    * **Only works with `shriek` effect [1.19+]**
    * Format: `delay=<INTEGER>`
    * Example: `delay=10`

***

### Conditions
> **conditional (condition) ? execute-if-condition-is-true : execute-if-condition-is-false**

__Examples:__
* conditional (timer>=20) ? variable timer=0 : variable timer+=1
  * Set `timer` to 0 when `timer` is greater than or equal to 20
  * Add 1 to `timer` when `timer` is less than 20
* conditional (reverse==1 && x>90) ? variable reverse=0 : none
  * Set `reverse` to 0 when `reverse` is equal to 1 and `x` is greater than 90
  * Otherwise, do nothing
* conditional ((reverse==1 && x>90) || (reverse!=1 && x<0)) ? preset play-sound : none
  * Play sound when (`reverse` is equal to 1 and `x` is greater than 90) or (`reverse` is not equal to 1 and `x` is less than 0)
  * Otherwise, do nothing

__Note:__
* You must put the conditions between `()`
* You cannot put a condition inside a condition but you can define a preset for that.
  * Create a preset in `presets.yml` (see [Creating Presets](https://github.com/ItsZypec/Treasure-Elytra/wiki/Presets))
  * In your condition, put the preset into the correct place
  * Example

`presets.yml`
```yml
reverse: "conditional (stepY>60) ? variable reverse=0 : none"
```
`effects.yml`
```yml
..
scripts:
  - "conditional (reverse==1) ? preset reverse : none"
..
```
***

### Presets
> **preset unique-key**

* `unique-key`: preset key (defined in presets.yml) 

***

### Play Sound
> **sound [...]**

* `name`: sound name (example = `entity.arrow.hit_player`) 
* `clientSide`: plays sound only for the player if true (default = true)
* `volume`: sound volume (default = 1)
* `pitch`: sound pitch (default = 1)
* Example: `sound [name=entity.arrow.hit_player,clientSide=true,volume=0.1,pitch=2]`

***

### Chat Message
> **chat (message)**

* Examples
  * `chat <green><b>DEBUG:</b> x={x} y={y}, z={z}`

***

### Actionbar
> **actionbar (message)**

* Examples
  * `actionbar <green><b>DEBUG:</b> x={x} y={y}, z={z}`

***

### Title
> **title title=(title) &&& subtitle=(subtitle) &&& fadeIn=(fadeIn) &&& stay=(stay) && fadeOut=(fadeOut)**

* Examples
  * `title title=Active Effect &&& subtitle=<rainbow><b>Rainbow Circle &&& stay=20`
  * `title subtitle=<b>PARKOUR! &&& fadeIn=10 &&& stay=60 &&& fadeOut=10`

***

### None
> **none**

* Does nothing

***

### Return
> **return**

* When `return` is executed, further lines won't be executed