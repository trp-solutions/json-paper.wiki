# Color palette

| Image index | Name | Meaning |
|---|---|---|
| 0 | `black` | Black |
| 1 | `white` | White |
| 2 | `yellow` | Yellow |
| 3 | `red` | Red |
| 4 | `transparent` | Default image skip index |

Primitive color arguments accept only `black`, `white`, `yellow`, and `red`. `transparent` is not registered by the primitive color parser.

For [Draw Text](Draw-Text), the background can be `transparent`; span colors should be one of the four opaque colors. For [Draw Image](Draw-Image), transparency is selected by an integer palette index, default 4. A skipped pixel preserves existing framebuffer content. There is no partial alpha blending on the device.

Indices 5–15 are not defined drawing colors. Four-bit storage capacity does not mean the display has 16 colors. Do not use undefined indices as visible pixels.

## Implementation references

- [Arduino/src/e-paper/paper_command.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/e-paper/paper_command.cpp)
- [Arduino/src/core/command/draw_image.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/core/command/draw_image.cpp)
