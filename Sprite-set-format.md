## Sprite
A sprite is a collection of images that make up an animated image or a still image. Each image in a sprite is called a frame. The sprite spec file (with extension `.spr.yaml`) describes the following information:

+ Number of frames
+ Frame rate
+ Hotspot for each frame

`frames` field can be replaced with `numFrames`, `hx` and `hy` if all the frames have same hotspot. If `numFrames` is skipped in this case, it defaults to `1`.

**Example: example.spr.yaml**

```yaml
rate: 0.2
frames:
  - hx: 120
    hy: 120
  - hx: 122
    hy: 120
```

## Frame
A frame is a png image that make up a sprite. The alpha channel of the png image is manipulated to represent **player color** and **outline**. 

Player color:
If the alpha channel's value is `254`, the other channels contain the SV components in RGB for player color. This shall be mixed with the player color to get the actual pixel color.

Outline:
If the alpha channel's value is `253`, the pixel shall display the outline. In normal rendering, this pixel shall be considered as transparent.