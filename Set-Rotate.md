# set_rotate

Set rotation for subsequent drawing.

## Arguments

All listed arguments are required.

| Name | Type | Meaning |
|---|---|---|
| `rotate` | integer | 0, 90, 180, or 270 degrees |

## Example

```json
{
  "cmd": "set_rotate",
  "args": {
    "rotate": 180
  }
}
```

## Behavior

Changes subsequent pixel mapping, not pixels already drawn. Invalid angles leave the prior rotation unchanged. The setter does not swap the logical width and height; on this rectangular canvas, 90° and 270° can clip unexpectedly. Use the emulator to check the result. Set 0 to restore normal rotation.

See [Command Reference](Command-Reference), [Color Palette](Color-Palette), and [Renderer Notes](Renderer-Notes).

## Implementation references

- [Arduino/src/core/command/set_rotate.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/core/command/set_rotate.cpp)
- [Arduino/src/canvas/gui_paint.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/canvas/gui_paint.cpp)
