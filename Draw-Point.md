# draw_point

Draw a point or block.

## Arguments

All listed arguments are required.

| Name | Type | Meaning |
|---|---|---|
| `x, y` | integer | Position inside the display |
| `color` | string | Opaque palette color |
| `width` | string | 1x1, 2x2, 3x3, or 4x4 |
| `style` | string | around or rightup |

## Example

```json
{
  "cmd": "draw_point",
  "args": {
    "x": 10,
    "y": 80,
    "color": "black",
    "width": "1x1",
    "style": "around"
  }
}
```

## Behavior

The width names select renderer modes. With width number N, `around` draws a centered square of side `2N - 1` (1, 3, 5, or 7 pixels). `rightup` draws an N × N block starting at the supplied coordinate and extending right and down in the current renderer, despite its name. The anchor must be inside the display.

See [Command Reference](Command-Reference), [Color Palette](Color-Palette), and [Renderer Notes](Renderer-Notes).

## Implementation references

- [Arduino/src/core/command/draw_point.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/core/command/draw_point.cpp)
- [Arduino/src/canvas/gui_paint.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/canvas/gui_paint.cpp)
