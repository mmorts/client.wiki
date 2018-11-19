Building graphics composes building graphics by combining several sprites. It specifies graphics for various states of the building including:

+ Construction
+ Normal
+ Under attack
+ Demolished

Multiple sprite are composed using layers. Each layer specifies the sprite it is rendering and the offset at which the sprite shall be rendered. The optional `loop` parameter can be used to loop the animation in the layer.

**Example**

```
constructing:
  layers:
    - sprite: "cnst2x2"
      x: 12
      y: 12
normal:
  layers:
    - sprite: "barrack_shadow"
      x: 12
      y: 12
      # loop: true (defaults to false)
    - sprite: "barrack"
      x: 12
      y: 12
    - sprite: "fire2x2"
      on: attack
      x: 12
      y: 12
dead:
  layers:
    - sprite: "barrack"
      x: 12
      y: 12
```