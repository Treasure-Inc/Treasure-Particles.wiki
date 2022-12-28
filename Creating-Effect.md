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
### [Script Types](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Script-Types)