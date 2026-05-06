# draw_point

Draws a single pixel or a multi-pixel block.

---

# Arguments

| Name | Type | Description |
|---|---|---|
| x | int | X position |
| y | int | Y position |
| color | string | `white`, `black`, `red`, `yellow` |
| width | string | `1x1`, `2x2`, `3x3`, `4x4` |
| style | string | `around`, `rightup` |

---

# Styles

| Style | Description |
|---|---|
| around | Centered / symmetric block |
| rightup | Biased toward the top right |

---

# Width Modes

| Width | Description |
|---|---|
| `1x1` | Single pixel |
| `2x2` | 2×2 block |
| `3x3` | 3×3 block |
| `4x4` | 4×4 block |

---

# Notes

- The rendered shape depends on the selected `style`
- Larger widths expand the rendered area around the target coordinate
- Rendering outside display bounds may be clipped
- Existing pixels may be overwritten

---

# Example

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

---

# Related Pages

- [Command Reference](Command-Reference)
- [Protocol Overview](Protocol-Overview)
- [Color Palette](Color-Palette)