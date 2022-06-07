![](https://i.hizliresim.com/h2a0gqc.png)
# Example
`presets.yml`
```yml
play-sound: "sound [name=entity.arrow.hit_player,clientSide=true]"
quadhelix-reverse:
  - "variable stepY+=1"
  - "conditional (stepY>60) ? variable reverse=0 : none"
quadhelix-normal:
  - "variable stepY-=1"
  - "conditional (stepY<-60) ? variable reverse=1 : none"
```



