# JSON Paper wiki

JSON Paper displays server-generated JSON on a four-color, 792 × 272 e-paper display. The firmware and desktop emulator share drawing handlers; PHP and Java libraries build the JSON documents.

This wiki documents **protocol 2.0**, checked against repository commit `09a375c` (October 4, 2026). Uncommitted local changes are outside this documentation baseline.

## Start here

1. Follow [Hardware and Setup](Hardware-and-Setup) to wire and flash the ESP32-C5.
2. Configure WiFi, the JSON endpoint, and a refresh schedule using [Arduino Overview](Arduino-Overview).
3. Serve a document from [Examples](Examples), or generate one with the [PHP Library](PHP-Library) or [Java Library](Java-Library).
4. Preview an endpoint with the [Emulator](Emulator).

## Protocol reference

- [Protocol Overview](Protocol-Overview) and [Protocol Structure](Protocol-Structure)
- [Command Reference](Command-Reference)
- [Draw Text](Draw-Text) and [Fonts](Fonts)
- [Color Palette](Color-Palette) and [Image Encoding](Image-Encoding)
- [Renderer Notes](Renderer-Notes)
- [Versioning and migration](Versioning)

Version 1.0 documents and `draw_string` are no longer supported. Start with the v2 examples and review the renderer limitations before relying on exact pixel alignment.

## Implementation references

- [Arduino/src/e-paper/paper_command.cpp](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/e-paper/paper_command.cpp)
- [Server/hello-world.json](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Server/hello-world.json)
