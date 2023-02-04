## Description
The most important part of creating an effect with *TreasureElytra* is variables, as they allow you to create any desired type of effect. To use variables, it is necessary to first list all variables beforehand. Unlisted variables will result in errors.

When naming your variables, make sure that each variable has a unique name, does not contain special characters, and does not contain spaces. Variable names are case-sensitive.

## Example
```yml
effects:
  rainbow-circle:
    displayName: "%rainbow-circle"
    armorColor: "rainbow"
    permission: "%rainbow-effects"
    variables: [ 'r', 'x', 'y' ] # (*)
```
*As seen in the example, we listed and defined the "r", "x", and "y" variables.*

## Pre-defined Variables
Some variables are predefined by the plugin. A variable with the same name as these predefined variables should not be used.

| Variable            | Description                                                      | Aliases  |
|---------------------|------------------------------------------------------------------|----------|
| `i`                 | Loop timer                                                       | *        |
| `PI`                | 3,14...                                                          | `pi`     | 
| `RANDOM`            | Random decimal between 0-1                                       | `random` | 
| `TICK`              | Game tick                                                        | `tick`   |
| `currentTimeMillis` | Current time in milliseconds                                     | `CTM`    |
| `lastBoostMillis`   | Last elytra boost time in milliseconds (Paper 1.17+ is required) | `LBM`    |

### Player-related variables
| Variable         | Description                | Aliases  |
|------------------|----------------------------|----------|
| `playerYaw`      | Player's yaw (y-rot)       | *        |
| `playerPitch`    | Player's pitch (x-rot)     | *        | 
| `playerX`        | Player's x location        | *        | 
| `playerY`        | Player's y location        | *        |
| `playerZ`        | Player's z location        | *        |
| `velocityX`      | Player's x vector          | *        |
| `velocityY`      | Player's y vector          | *        |
| `velocityZ`      | Player's z vector          | *        |
| `veloticyLength` | Player's vector length     | *        |

*[veloticyLength](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/util/Vector.html#lengthSquared()): magnitude of the vector squared*
