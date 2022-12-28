## Description
Tick Handlers are the section where scripts are written. In addition, the number of times these scripts are run can also be set. Any number of Tick Handlers can be added, with the one added at the beginning running first (order sensitive).

Tick Handlers should be written inside the onTick section.
You can also change the interval of the effect.

```yml
interval: <INTEGER> # In ticks, default=1
onTick:
  exampleTickHandler:
    times: <INTEGER> # Optional, default=1 
    scripts:
      - ...
      - ...
```

## Examples
```yml
effects:
  example-effect:
    displayName: "%example"
    variables: [ 'r', 'x','y' ]
    interval: 10 # in ticks
    onTick:
      tickHandler1:
        times: 32 # how many times will 'do' lines invoke
        scripts:
          - ...
          - ...
      tickHandler2:
        scripts:
          - ...
          - ...
```

```yml
effects:
  rainbow-circle:
    displayName: "Rainbow Circle"
    variables: [ 'r', 'x', 'y' ]
    interval: 1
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