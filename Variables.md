## Description
The most important part of creating an effect with *TreasureElytra* is variables, as they allow you to create any desired type of effect. To use variables, it is necessary to first list all variables beforehand. Unlisted variables will result in errors.

When naming your variables, make sure that each variable has a unique name, does not contain special characters, and does not contain spaces.

## Example
```yml
effects:
  rainbow-circle:
    displayName: "%rainbow-circle"
    armorColor: "rainbow"
    permission: "%rainbow-effects"
    variables: [ 'r', 'x', 'y' ]
...
```

## Pre-defined Variables
Some variables are predefined by the plugin. A variable with the same name as these predefined variables should not be used.
