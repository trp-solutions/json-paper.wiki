# draw_image

Draw a packed, indexed image. The payload is raw palette data encoded as Base64, not a PNG, JPEG, or SVG file.

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `x`, `y` | integer | Yes | Nonnegative image origin |
| `width`, `height` | integer | Yes | Positive pixel dimensions |
| `data` | string | Yes | Base64-encoded packed pixels |
| `transparent` | integer | No | Index to skip; default 4; -1 disables skipping |

## Example

```json
{
  "cmd": "draw_image",
  "args": {
    "x": 20,
    "y": 20,
    "width": 2,
    "height": 2,
    "data": "ASQ=",
    "transparent": 4
  }
}
```

The decoded bytes are `0x01 0x24`: black and white on the first row, yellow and transparent on the second. See [Image Encoding](Image-Encoding) for byte packing and odd pixel counts.

The decoded length must equal `ceil(width * height / 2)` or the image is skipped. Use indices 0–3 for visible pixels. Setting `transparent` to another palette index skips that color instead; using -1 does not make index 4 a valid visible color.

The current canvas point path places image pixels one pixel above and left of the nominal origin. Keep images within bounds and account for this when aligning to other primitives; see [Renderer Notes](Renderer-Notes).

## Implementation references

- [Arduino/src/core/command/draw_image.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/core/command/draw_image.cpp)
- [Arduino/src/canvas/gui_paint.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/canvas/gui_paint.cpp)
