# GUI Options
```yml
gui:
  animation: # GUI animations
    enabled: true
    interval: 2 # in ticks
    color-cycle-speed: 0.85 # in decimal
  sounds: # GUI sounds (SOUND VOLUME PITCH) (Leave it blank if you don't want it to play sound)
    next-page: "minecraft:item.book.page_turn 1 1"
    previous-page: "minecraft:item.book.page_turn 1 1"
    reset: ""
    select: "minecraft:block.note_block.pling 1 2"
  elements:
    next-page: # Next page button item
      slot: 53
      item:
        material: ENDER_PEARL
    previous-page: # Previous page button item
      slot: 45
      item:
        material: ENDER_EYE
    close: # Close button item
      slot: 49
      item:
        material: BARRIER
    reset: # Reset effects button item
      slot: 50
      item:
        material: RED_STAINED_GLASS_PANE
    borders: # Borders item
      material: BLACK_STAINED_GLASS_PANE
    default-icon: # Default effect icon item
      material: LEATHER_BOOTS
``` 