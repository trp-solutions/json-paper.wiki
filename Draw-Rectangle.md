# draw_rectangle

Draws a rectangle using two corner coordinates.

---

# Arguments

| Name | Type | Description |
|---|---|---|
| x_start | int | Top-left X coordinate |
| y_start | int | Top-left Y coordinate |
| x_end | int | Bottom-right X coordinate |
| y_end | int | Bottom-right Y coordinate |
| color | string | `white`, `black`, `red`, `yellow` |
| width | string | Border thickness |
| fill | string | `empty`, `full` |

---

# Fill Modes

| Fill | Description |
|---|---|
| empty | Draws border only |
| full | Draws a filled rectangle |

---

# Width Modes

| Width | Description |
|---|---|
| `1x1` | Thin border |
| `2x2` | Medium border |
| `3x3` | Thick border |
| `4x4` | Extra thick border |

---

# Notes

- Coordinates define opposite corners of the rectangle
- Rectangles include both start and end coordinates
- Filled rectangles overwrite all pixels inside the region
- Rendering outside display bounds may be clipped
- Existing pixels may be overwritten

---

# Example

```json
{
  "cmd": "draw_rectangle",
  "args": {
    "x_start": 20,
    "y_start": 70,
    "x_end": 70,
    "y_end": 120,
    "color": "yellow",
    "width": "1x1",
    "fill": "empty"
  }
}
```

---

# Related Pages

- [Command Reference](Command-Reference)
- [Protocol Overview](Protocol-Overview)
- [Color Palette](Color-Palette)