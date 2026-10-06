# clear

Fill the entire framebuffer.

## Arguments

All listed arguments are required.

| Name | Type | Meaning |
|---|---|---|
| `color` | string | black, white, yellow, or red |

## Example

```json
{
  "cmd": "clear",
  "args": {
    "color": "white"
  }
}
```

## Behavior

Clears all framebuffer pixels. Use this at the start of a document for an explicit background.

See [Command Reference](Command-Reference), [Color Palette](Color-Palette), and [Renderer Notes](Renderer-Notes).

## Implementation references

- [Arduino/src/core/command/clear.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/core/command/clear.cpp)
- [Arduino/src/canvas/gui_paint.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/canvas/gui_paint.cpp)
