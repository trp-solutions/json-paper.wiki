# set_pixel

Set one pixel.

## Arguments

All listed arguments are required.

| Name | Type | Meaning |
|---|---|---|
| `x, y` | integer | Position inside the display |
| `color` | string | Opaque palette color |

## Example

```json
{
  "cmd": "set_pixel",
  "args": {
    "x": 10,
    "y": 10,
    "color": "black"
  }
}
```

## Behavior

The current handler forwards `(x + 1, y + 1)` to the canvas. This example therefore paints (11, 11) before transforms. At the last row or column the shifted pixel is clipped. For a point at the given coordinates, use `draw_point` with `1x1` and `around`.

See [Command Reference](Command-Reference), [Color Palette](Color-Palette), and [Renderer Notes](Renderer-Notes).

## Implementation references

- [Arduino/src/core/command/set_pixel.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/core/command/set_pixel.cpp)
- [Arduino/src/canvas/gui_paint.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/canvas/gui_paint.cpp)
