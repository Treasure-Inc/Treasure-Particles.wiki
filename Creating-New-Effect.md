# Example
`effects.yml`
```yml
effects:
  circle:
    displayName: "Rainbow Circle"
    armorColor: "rainbow"
    permission: "trelytra.circle"
    variables: [ 'r', 'x','y' ]
    enableCaching: true
    onTick:
      interval: 1
      times: 32
      do:
        - variable r=2*{PI}*{i}/32
        - variable x=cos({r})
        - variable y=sin({r})
        - particle [effect=redstone,direction=true,x={x},y={y},amount=10,from=head*-1.25,colorScheme={name=rainbow;speed=0.75;revertWhenDone=false}]
```

On the previous page, we've created a new effect. Now you will learn how to spawn particles, play sounds, send action bar messages or add/edit variables.

# Caching

First of all, you need to understand what is caching. For better optimization, we added an option that calculates and caches all mathematical equations when the plugin is loaded. 

```yml
effects:
  circle:
    displayName: "Rainbow Circle"
    armorColor: "rainbow"
    enableCaching: true # add this for enable cache
```

**Caution!**
* This feature may break your effect.
  * If the effect stops working properly when you enabled caching, just disable it.

# Permission

Adding permission to effect can be done in 2 ways

1. Using hardcoded permission
```yml
effects:
  circle:
    displayName: "Rainbow Circle"
    armorColor: "rainbow"
    permission: "trelytra.rainbow-circle"
```

2. Getting permission by key from config.yml
```yml
effects:
  circle:
    displayName: "Rainbow Circle"
    armorColor: "rainbow"
    permission: "%rainbow" # It will be replaced with the permission "rainbow" that is defined in the permissions section in `config.yml`
```

# Variables

TrElytra lets you add your effects easily and the most important part of adding effects is using variables. You must list your variables first for the plugin to define them.

```yml
effects:
  circle:
    displayName: "Rainbow Circle"
    variables: [ 'r', 'x', 'y' ] # put your variables in here
```

* Never use space or special characters.
* You may use numbers.

**Note:**
* The plugin will automatically add the `i` variable if you set the `times` option greater than 1. It represents the loop timer.

## Pre-defined Variables
  * `PI` = 3,14...
  * `RANDOM` = random decimal between 0-1
  * `TICK` = game tick
  * `playerYaw` = player's yaw
  * `playerPitch` = player's pitch
  * `playerX`, `playerY`, `playerZ` = player's x,y,z locations 

# On Tick

This is the part where we spawn particles, play sounds, send messages or update our variables.

```yml
effects:
  circle:
    displayName: "Rainbow Circle"
    variables: [ 'r', 'x','y' ]
    onTick:
      interval: 1 # in ticks
      times: 32 # how many times will 'do' lines invoke per tick (default=1)
      postTimes: 1 # how many times will 'doPost' lines invoke per tick (default=1)
      do:
        - variable r=2*{PI}*{i}/32
        - variable x=cos({r})
        - variable y=sin({r})
        - particle [effect=redstone,direction=true,x={x},y={y},amount=10,from=head*-1.25,colorScheme={name=rainbow;speed=0.75;revertWhenDone=false}]
      doPost:
        - sound [name=entity.arrow.hit_player,clientSide=true,volume=0.1,pitch=1]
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

* Required args:
  * `effect`: particle name (see [ParticleEffect](https://github.com/ByteZ1337/ParticleLib/blob/master/src/main/java/xyz/xenondevs/particle/ParticleEffect.java))
  * `from`: where the particle spawn from (values: head, feet)
    * you can multiply the origin by adding *. For instance: `from=head*3` will multiply the location by 3.
* Optional args:
  * `offset`: particle offset (example: `offset=[x={x},y={y},z={z}]`)
    * as you can see from the example, you must put the variable between `{}`
  * `colorScheme`: select a color scheme from colors.yml or write rainbow for rainbow colors.
    * `name` color scheme name
    * `speed` color cycle speed (default = 1)
    * `revertWhenDone` revert color cycle when it reaches the end (default = false)
  * `speed`: particle speed (default = 1)
  * `amount`: particle amount (default = 0)
  * `direction`: use true if you want your effects rotate to player's direction (default = false)
  * `x,y,z`: example: `particle [effect=totem,x={x},y={y},z={z},direction=true]`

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

***

### Presets
> **preset unique-key**

* `unique-key`: preset key (defined in presets.yml) 

***

### Play Sound
> **sound [...]**

* `name`: sound name (example = `entity.arrow.hit_player`) 
* `clientSide`: plays sound for only the player if true (default = true)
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