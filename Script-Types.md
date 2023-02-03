# OUTDATED!

# Contents

1. [Variables](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Script-Types#Edit-Variable)
2. [Particles](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Script-Types#Spawn-Particle)
3. [Conditions](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Script-Types#Conditions)
4. [Presets](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Script-Types#Presets)
5. [Play Sound](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Script-Types#Play-Sound)
6. [Chat Message](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Script-Types#Chat-Message)
7. [Actionbar Message](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Script-Types#Actionbar)
8. [Title Message](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Script-Types#Title)
9. [None](https://github.com/ItsZypec/Treasure-Elytra/wiki/Script-Types#None)
10. [Return](https://github.com/ItsZypec/Treasure-Elytra/wiki/Script-Types#Return)

## Edit Variable
> **variable ...**

1. Write the name of the variable which you wanna update.
2. Insert operator like `=`, `+=`, `-=`, `*=` etc.
3. Then write the equation you'd like

* Supported functions
  * Trigonometric functions: `sin(x)`, `cos(x)`, `tan(x)`, `cot(x)`, `sec(x)`, `cosec(x)`, `asin(x)`, `acos(x)`
  * Square root: `sqrt(x)`
  * Power: `^`
  * [atan2](https://en.wikipedia.org/wiki/Atan2): `atan(x,y)`, 
  * Absolute value: `abs(x)`
  * Others: `*`, `/`, `+`, `-`, `% (remainder)`

* Examples
  * `variable r=2*{PI}*{i}/32`
  * `variable x=cos({r})`
  * `variable y=sin({r})`
  * `variable z=sqrt({x}^2 + 5*{x} - 3) % abs({x})`

***

## Spawn Particle 
> **particle [args]**

| Arg | Description | Format | Example | Required/Optional(default value) | Exclusive |
|-----------|---------------------------------------------|------------------------------|--------------------------------|-------------------|-|
| effect    | [particle](https://github.com/ByteZ1337/ParticleLib/blob/master/src/main/java/xyz/xenondevs/particle/ParticleEffect.java) name                               | `effect=<PARTICLE>`          | `effect=redstone`              | **Required**      |*|
| origin    | where the particle spawns from              | `origin=<HEAD/FEET/WORLD>` (*)           | `origin=feet`                  | **Required**      |*|
| x         | particle location | `x=<DECIMAL>` *or* `x=<VARIABLE>` | `x={x}` | Optional *(default: 0)* |*|
| y         | particle location | `y=<DECIMAL>` *or* `y=<VARIABLE>` | `y=-1`  | Optional *(default: 0)* |*|
| z         | particle location | `z=<DECIMAL>` *or* `z=<VARIABLE>` | `z=1`   | Optional *(default: 0)* |*|
| offset    | particle offset                             | `offset={x=...;y=...;z=...}` | `offset={x={x};y={y};z={z}}`   | Optional          |*|
| direction | rotate the effect to the player's direction | `direction=<BOOLEAN>`        | `direction=true` | Optional *(default: false)*     |*|
| color     | color scheme name or hex color code         | *see below*                  | *see below*                    | Optional          |*|
| speed     | particle speed                              | `speed=<FLOAT>`              | `speed=2.5`      | Optional *(default: 1)*         |*|
| size      | particle size                               | `size=<FLOAT>`               | `size=1.5`       | Optional *(default: 1)*         |*|
| amount    | particle amount                             | `amount=<INTEGER>`           | `amount=10`      | Optional *(default: 0)*         |*|
| block     | block data | `block={material=<MATERIAL>;data=<BYTE>}` (**) | `block={material=red_wool}` | Optional |*block_crack*, *block_dust* *block_marker*, *falling_dust* |
| item      | item data | `item={material=<MATERIAL>;data=<INTEGER>}` (**) | `block={material=paper;data=1}` (CustomModelData=1) | Optional | *item_crack* |
| roll      | roll data | `roll=<FLOAT>` | `roll=0.1` | Optional | *sculk_charge* |
| delay     | delay data | `delay=<INTEGER>` | `delay=10` | Optional | *shriek* |

(*) *you can multiply the origin by adding `*`*
* for instance, `origin=head*3` will multiply the location by 3

(**) *see [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)*

**Color format/examples:**
* Format (Hex Color): `color=<HEX>` *(without #)*
* Format (Color Scheme): `color={name=<STRING>;speed=<FLOAT>;revertWhenDone=<BOOLEAN>;size=<BOOLEAN>}`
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
* Format (Note): : `color={name=<STRING>;speed=<FLOAT>;revertWhenDone=<BOOLEAN>;size=<BOOLEAN>;note=true}`

***

## Conditions
> **conditional (condition) ? execute-if-condition-is-true : execute-if-condition-is-false**

__Examples:__
* `conditional (timer>=20) ? variable timer=0 : variable timer+=1`
  * Set *timer* to 0 when *timer* is greater than or equal to 20
  * Add 1 to *timer* when *timer* is less than 20
* `conditional (reverse==1 && x>90) ? variable reverse=0 : none`
  * Set *reverse* to 0 when *reverse* is equal to 1 and *x* is greater than 90
  * Otherwise, do nothing
* `conditional ((reverse==1 && x>90) || (reverse!=1 && x<0)) ? preset play-sound : none`
  * Play sound when (*reverse* is equal to 1 and *x* is greater than 90) or (*reverse* is not equal to 1 and *x* is less than 0)
  * Otherwise, do nothing

__Note:__
* You must put the conditions between `()`
* You cannot put a condition inside a condition but you can define a preset for that.
  * Create a preset in *presets.yml* (see [Presets](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Presets))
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

## Presets
> **preset (key)**

* `key`: preset key (defined in presets.yml) 
* Example: `preset play-sound`

***

## Play Sound
> **sound [...]**

* `name`: sound name (example = `entity.arrow.hit_player`) 
* `clientSide`: plays sound only for the player if true (default = true)
* `volume`: sound volume (default = 1)
* `pitch`: sound pitch (default = 1)
* Example: `sound [name=entity.arrow.hit_player,clientSide=true,volume=0.1,pitch=2]`

***

## Chat Message
> **chat (message)**

* Example: `chat <green><b>DEBUG:</b> x={x} y={y}, z={z}`

***

## Actionbar
> **actionbar (message)**

* Example: `actionbar <green><b>DEBUG:</b> x={x} y={y}, z={z}`

***

## Title
> **title title=(title) &&& subtitle=(subtitle) &&& fadeIn=(fadeIn) &&& stay=(stay) && fadeOut=(fadeOut)**

* Examples
  * `title title=Active Effect &&& subtitle=<rainbow><b>Rainbow Circle &&& stay=20`
  * `title subtitle=<b>PARKOUR! &&& fadeIn=10 &&& stay=60 &&& fadeOut=10`

***

## None
> **none**

* Does nothing

***

## Return
> **return**

* When `return` is executed, further lines won't be executed