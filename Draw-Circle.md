# draw_circle

Draws a circle using a center coordinate and radius.

---

# Arguments

| Name | Type | Description |
|---|---|---|
| x | int | Center X coordinate |
| y | int | Center Y coordinate |
| radius | int | Circle radius |
| color | string | `white`, `black`, `red`, `yellow` |
| width | string | Border thickness |
| fill | string | `empty`, `full` |

---

# Fill Modes

| Fill | Description |
|---|---|
| empty | Draws border only |
| full | Draws a filled circle |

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

- The circle is rendered from the center coordinate
- Radius is measured outward from the center point
- Filled circles overwrite all pixels inside the circle
- Rendering outside display bounds may be clipped
- Existing pixels may be overwritten

---

# Example

```json
{
  "cmd": "draw_circle",
  "args": {
    "x": 45,
    "y": 95,
    "radius": 20,
    "color": "red",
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