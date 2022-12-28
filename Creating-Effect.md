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

## [Caching](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Caching)

## [Variables](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Variables)

## [Tick Handlers](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Tick-Handlers)

This is where we spawn particles, play sounds, send messages or update our variables.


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