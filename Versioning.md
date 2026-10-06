# Versioning and migration

The firmware and emulator require the exact version string `"2.0"`. Missing versions, `"1.0"`, and numeric `2.0` are not valid v2 documents. There is no version negotiation or automatic v1 conversion.

## Migrate a v1 producer

1. Change the root version to `"2.0"`.
2. Replace every `draw_string` with `draw_text`.
3. Add positive box width and height and a nonempty `spans` array.
4. Move text and foreground color into each span as `text` and `color`.
5. Replace bitmap font names with an explicit embedded family, weight, and pixel size. The bundled family is `helvetica`.
6. Check the result in the emulator and on hardware; old font metrics are not preserved.

```json
{
  "version": "2.0",
  "commands": [
    {
      "cmd": "clear",
      "args": {
        "color": "white"
      }
    },
    {
      "cmd": "draw_text",
      "args": {
        "x": 20,
        "y": 20,
        "width": 740,
        "height": 70,
        "spans": [
          {
            "text": "Hello, JSON Paper!",
            "family": "helvetica",
            "weight": "regular",
            "size": 32,
            "color": "black"
          }
        ]
      }
    }
  ]
}
```

The palette and packed image format remain four-bit indexed pixels. Existing primitives still require their documented arguments. See [Draw Text](Draw-Text) and [Renderer Notes](Renderer-Notes) for current limitations.

The protocol version, Java package version (`1.0.0-SNAPSHOT`), and device settings-storage version are separate values. A Java package version of 1.0 does not imply that it emits protocol 1.0.

## Implementation references

- [Arduino/src/network/request.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/network/request.cpp)
- [Emulator/src/network/request.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Emulator/src/network/request.cpp)
- [Server/Java/build.gradle](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Server/Java/build.gradle)
