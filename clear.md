# clear

Clears the entire display with a solid color.

---

# Arguments

| Name | Type | Description |
|---|---|---|
| color | string | `black`, `white`, `yellow`, `red` |

---

# Example

```json
{
  "cmd": "clear",
  "args": {
    "color": "white"
  }
}
```

---

# Notes

- Clears the entire framebuffer
- Existing pixels are overwritten
- Color must be a valid palette color

See:

- [Color Palette](Color-Palette)

---

# Related Pages

- [Command Reference](Command-Reference)
- [Protocol Overview](Protocol-Overview)