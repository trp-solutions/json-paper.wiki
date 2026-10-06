# draw_line

Draw a line between two points.

## Arguments

All listed arguments are required.

| Name | Type | Meaning |
|---|---|---|
| `x_start, y_start` | integer | Start point |
| `x_end, y_end` | integer | End point |
| `color` | string | Opaque palette color |
| `width` | string | 1x1, 2x2, 3x3, or 4x4 |
| `style` | string | solid or dotted |

## Example

```json
{
  "cmd": "draw_line",
  "args": {
    "x_start": 20,
    "y_start": 70,
    "x_end": 70,
    "y_end": 120,
    "color": "black",
    "width": "1x1",
    "style": "solid"
  }
}
```

## Behavior

Both endpoints must be inside the display; an out-of-bounds endpoint rejects the command instead of clipping the line. Width selects the canvas point-thickness mode. Dotted gaps are painted white by the current canvas, rather than left transparent.

See [Command Reference](Command-Reference), [Color Palette](Color-Palette), and [Renderer Notes](Renderer-Notes).

## Implementation references

- [Arduino/src/core/command/draw_line.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/core/command/draw_line.cpp)
- [Arduino/src/canvas/gui_paint.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/canvas/gui_paint.cpp)
