# draw_string

Draws a text string at a specified position.

---

# Arguments

| Name | Type | Description |
|---|---|---|
| x | int | X position |
| y | int | Y position |
| text | string | Text content |
| font | string | `font8`, `font12`,`font16`, `font20`, `font24` |
| foreground | string | `white`, `black`, `red`, `yellow` |
| background | string | `white`, `black`, `red`, `yellow`, `transparent` |

---

# Supported Fonts

| Font | Description |
|---|---|
| `font8` | Extra small font |
| `font12` | Small font |
| `font16` | Medium font |
| `font20` | Large font |
| `font24` | Extra large font |

---

# Color Behavior

| Field | Description |
|---|---|
| foreground | Text color |
| background | Background fill color |

When `background` is set to `transparent`, existing pixels behind the text are preserved.

---

# Notes

- Text rendering begins at the specified coordinate
- Character spacing and glyph rendering are renderer-defined
- Unsupported characters may be ignored or replaced
- Rendering outside display bounds may be clipped
- Existing pixels may be overwritten depending on background mode

---

# Example

```json
{
  "cmd": "draw_string",
  "args": {
    "x": 10,
    "y": 10,
    "text": "Red, yellow, white and black",
    "font": "font16",
    "foreground": "black",
    "background": "transparent"
  }
}
```

---

# Related Pages

- [Command Reference](Command-Reference)
- [Protocol Overview](Protocol-Overview)
- [Color Palette](Color-Palette)