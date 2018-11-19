A sprite set is a collection of images that make up an animated image or a still image. Each image in a sprite set is called a frame. The sprite spec file (with extension `.sps.yaml`) describes the following information:

+ Number of frames
+ Frame rate
+ Hotspot for each frame

`frames` field can be replaced with `numFrames`, `hx` and `hy` if all the frames have same hotspot. If `numFrames` is skipped in this case, it defaults to `1`.

**Example: example.sps.yaml**

```yaml
rate: 0.2
frames:
  - hx: 120
    hy: 120
  - hx: 122
    hy: 120
```