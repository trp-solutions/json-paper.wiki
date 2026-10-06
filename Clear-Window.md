# clear_window

Fill a rectangular region.

## Arguments

All listed arguments are required.

| Name | Type | Meaning |
|---|---|---|
| `x_start, y_start` | integer | Start coordinates |
| `x_end, y_end` | integer | End coordinates |
| `color` | string | Opaque palette color |

## Example

```json
{
  "cmd": "clear_window",
  "args": {
    "x_start": 10,
    "y_start": 10,
    "x_end": 40,
    "y_end": 60,
    "color": "red"
  }
}
```

## Behavior

All supplied coordinates must be inside the display. Use ordered corners. The current handler adds 1 to both corners, and the canvas uses exclusive end bounds: this example paints X 11–40 and Y 11–60 before transforms. The painted size is `x_end - x_start` by `y_end - y_start`. It does not include both protocol endpoints.

See [Command Reference](Command-Reference), [Color Palette](Color-Palette), and [Renderer Notes](Renderer-Notes).

## Implementation references

- [Arduino/src/core/command/clear_window.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/core/command/clear_window.cpp)
- [Arduino/src/canvas/gui_paint.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/canvas/gui_paint.cpp)
