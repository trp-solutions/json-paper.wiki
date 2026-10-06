# Command reference

These are all 12 commands registered in the current shared renderer. Each command uses `{"cmd": "name", "args": {...}}` inside a protocol 2.0 document.

| Command | Purpose |
|---|---|
| [clear](Clear) | Fill the entire framebuffer |
| [clear_window](Clear-Window) | Fill a rectangular region |
| [set_rotate](Set-Rotate) | Set rotation for subsequent drawing |
| [set_mirroring](Set-Mirroring) | Set mirroring for subsequent drawing |
| [set_pixel](Set-Pixel) | Set one pixel |
| [draw_point](Draw-Point) | Draw a point or block |
| [draw_line](Draw-Line) | Draw a line between two points |
| [draw_rectangle](Draw-Rectangle) | Draw a rectangle |
| [draw_circle](Draw-Circle) | Draw a circle |
| [draw_pie_slice](Draw-Pie-Slice) | Draw a filled circular sector |
| [draw_image](Draw-Image) | Draw Base64-packed indexed pixels |
| [draw_text](Draw-Text) | Draw bounded UTF-8 rich text |

`draw_string` is a removed v1 command. See [Versioning](Versioning) for migration.

Commands execute sequentially. Colors, bounds, required fields, and rendering limits are command-specific; helper-library defaults do not make a wire argument optional.

## Implementation references

- [Arduino/src/e-paper/paper_command.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/e-paper/paper_command.cpp)
