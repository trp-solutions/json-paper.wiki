# Color Palette

The JSON Drawing Protocol uses a fixed indexed color palette for rendering operations.

Colors are represented internally using palette indexes rather than full RGB values.

This approach simplifies rendering implementations and reduces memory requirements for embedded systems.

---

# Palette Table

| Index | Color | Description |
|---|---|---|
| 0 | black | Solid black |
| 1 | white | Solid white |
| 2 | yellow | Solid yellow |
| 3 | red | Solid red |
| 4 | transparent | Reserved transparency value |

---

# Usage

Most drawing commands use color names directly:

```json
{
  "cmd": "draw_line",
  "args": {
    "color": "black"
  }
}
```

Internally, renderers may map these names to palette indexes.

---

# Supported Color Names

The following color identifiers are valid:

| Name |
|---|
| black |
| white |
| yellow |
| red |
| transparent |

---

# Transparency

The `transparent` palette entry is primarily used by:

- [draw_image](draw_image)

Transparent pixels:

- Are skipped during rendering
- Do not overwrite existing framebuffer contents

Example:

```json
{
  "cmd": "draw_image",
  "args": {
    "transparent": 4
  }
}
```

---

# Indexed Rendering

Images use indexed pixel values instead of direct color values.

Example packed pixel values:

| Value | Meaning |
|---|---|
| 0 | black |
| 1 | white |
| 2 | yellow |
| 3 | red |
| 4 | transparent |

See:

- [Image Encoding](Image-Encoding)

---

# Renderer Notes

Renderer implementations may internally:

- Map indexes differently
- Convert colors to display-specific formats
- Dither unsupported colors
- Ignore unsupported palette entries

However, protocol-level color identifiers should remain consistent.

Current protocol version:

```text
1.0
```

---

# Related Pages

- [Protocol Overview](Protocol-Overview)
- [Image Encoding](Image-Encoding)
- [draw_image](draw_image)