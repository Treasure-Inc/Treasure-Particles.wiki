## Description
For better optimization, we added an option that calculates and caches all mathematical equations when the effect is loaded.

The best use case for "caching" is when all mathematical equations always yield the same value. For example, if your mathematical equation does not have dynamic variables such as random variables or a player's position, you can enable this feature.

## Examples

```yml
effects:
  rainbow-circle:
    displayName: "%rainbow-circle"
    armorColor: "rainbow"
    permission: "%rainbow-effects"
    variables: [ 'r', 'x', 'y' ]
    enableCaching: true # (*)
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
