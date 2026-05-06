# clear_window

Fills a rectangular region with a solid color.

---

# Arguments

| Name | Type | Description |
|---|---|---|
| x_start | int | Left coordinate |
| y_start | int | Top coordinate |
| x_end | int | Right coordinate |
| y_end | int | Bottom coordinate |
| color | string | `white`, `black`, `red`, `yellow` |

---

# Notes

- The rectangle includes both start and end coordinates
- Coordinates are relative to the top-left origin `(0,0)`
- Pixels outside display bounds may be clipped
- Existing pixels inside the region are overwritten

---

# Example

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

---

# Related Pages

- [Command Reference](Command-Reference)
- [Protocol Overview](Protocol-Overview)
- [Color Palette](Color-Palette)