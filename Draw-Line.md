# draw_line

Draws a line between two points.

---

# Arguments

| Name | Type | Description |
|---|---|---|
| x_start | int | Start X coordinate |
| y_start | int | Start Y coordinate |
| x_end | int | End X coordinate |
| y_end | int | End Y coordinate |
| color | string | `white`, `black`, `red`, `yellow` |
| width | string | Line thickness |
| style | string | `solid`, `dotted` |

---

# Styles

| Style | Description |
|---|---|
| solid | Continuous line |
| dotted | Repeated dotted pattern |

---

# Width Modes

| Width | Description |
|---|---|
| `1x1` | Thin line |
| `2x2` | Medium thickness |
| `3x3` | Thick line |
| `4x4` | Extra thick line |

---

# Notes

- Lines are rendered from the start coordinate to the end coordinate
- Dotted spacing is renderer-defined
- Drawing outside display bounds may be clipped
- Existing pixels may be overwritten

---

# Example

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

---

# Related Pages

- [Command Reference](Command-Reference)
- [Protocol Overview](Protocol-Overview)
- [Color Palette](Color-Palette)