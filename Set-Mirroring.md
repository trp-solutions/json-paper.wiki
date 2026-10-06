# set_mirroring

Set mirroring for subsequent drawing.

## Arguments

All listed arguments are required.

| Name | Type | Meaning |
|---|---|---|
| `mirror` | integer | 0 none; 1 horizontal; 2 vertical; 3 both axes |

## Example

```json
{
  "cmd": "set_mirroring",
  "args": {
    "mirror": 1
  }
}
```

## Behavior

Changes subsequent pixel mapping, not existing pixels. Mirroring is applied after rotation. Set 0 to disable it. Invalid modes leave the prior setting unchanged.

See [Command Reference](Command-Reference), [Color Palette](Color-Palette), and [Renderer Notes](Renderer-Notes).

## Implementation references

- [Arduino/src/core/command/set_mirroring.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/core/command/set_mirroring.cpp)
- [Arduino/src/canvas/gui_paint.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/canvas/gui_paint.cpp)
