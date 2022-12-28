![](https://i.hizliresim.com/h2a0gqc.png)
# Description
You can add scripts that you frequently use in effects to the presets.yml file and use them as presets. Additionally, you must use presets to add nested conditions in conditional scripts.

* *see [Preset Script](https://github.com/Treasure-Inc/Treasure-Elytra/wiki/Script-Types#Presets)*

# Example
`presets.yml`
```yml
quadhelix-reverse:
  - "variable stepY+=1"
  - "conditional (stepY>60) ? variable reverse=0 : none"
quadhelix-normal:
  - "variable stepY-=1"
  - "conditional (stepY<-60) ? variable reverse=1 : none"
swap-y-z:
  - "variable temp={y}"
  - "variable y={z}"
  - "variable z={temp}"
swap-x-y:
  - "variable temp={x}"
  - "variable x={y}"
  - "variable y={temp}"
swap-x-z:
  - "variable temp={x}"
  - "variable x={z}"
  - "variable z={temp}"
elytra-boost-1s: "conditional ({CTM} - {LBM} > 1000) ? return : none"
elytra-boost-3s: "conditional ({CTM} - {LBM} > 3000) ? return : none"
elytra-boost-5s: "conditional ({CTM} - {LBM} > 5000) ? return : none"
```



