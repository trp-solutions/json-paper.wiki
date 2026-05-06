# Protocol Overview

The JSON Drawing Protocol is a lightweight sequential rendering protocol designed for embedded displays and indexed-color graphics systems.

The protocol represents drawing operations as ordered JSON commands executed by a renderer.

---

# Core Concepts

## Sequential Rendering

Commands execute in order.

Later commands overwrite pixels drawn by earlier commands.

Example:

```json
{
  "version": "1.0",
  "commands": [
    {
      "cmd": "clear",
      "args": {
        "color": "white"
      }
    }
  ]
}
```

---

# Protocol Structure

A payload consists of:

```json
{
  "version": "1.0",
  "commands": []
}
```

| Field | Description |
|---|---|
| version | Protocol version |
| commands | Ordered list of drawing commands |

See:

- [Protocol Structure](Protocol-Structure)

---

# Coordinate System

The renderer uses a top-left origin coordinate system.

```text
(0,0) ─────────► X
  │
  ▼
  Y
```

---

# Color System

The protocol uses indexed colors internally.

| Index | Color |
|---|---|
| 0 | black |
| 1 | white |
| 2 | yellow |
| 3 | red |
| 4 | transparent |

See:

- [Color Palette](Color-Palette)

---

# Supported Commands

## Display

- [clear](clear)
- [clear_window](clear_window)

## Primitives

- [draw_point](draw_point)
- [draw_line](draw_line)
- [draw_rectangle](draw_rectangle)
- [draw_circle](draw_circle)

## Text

- [draw_string](draw_string)
- [draw_num](draw_num)

## Images

- [draw_image](draw_image)

---

# Image Encoding

Images use packed indexed pixel data with Base64 transport encoding.

See:

- [Image Encoding](Image-Encoding)

---

# Renderer Notes

Renderer behavior may vary slightly between implementations.

See:

- [Renderer Notes](Renderer-Notes)

---

# Related Pages

- [Command Reference](Command-Reference)
- [Examples](Examples)
- [Versioning](Versioning)