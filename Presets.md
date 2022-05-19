# Example
`presets.yml`
```yml
play-sound: "sound [name=entity.arrow.hit_player,clientSide=True]"
quadhelix-reverse:
  - "variable stepY+=1"
  - "conditional (stepY>60) ? variable reverse=0 : none"
quadhelix-normal:
  - "variable stepY-=1"
  - "conditional (stepY<-60) ? variable reverse=1 : none"
```



