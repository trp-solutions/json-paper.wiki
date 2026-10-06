# Hardware and setup

## Hardware

| Component | Model |
|---|---|
| Controller | Espressif ESP32-C5-DevKitC-1 v1.2 with 8 MB PSRAM |
| Display | Waveshare 5.79inch e-Paper Module (G), SKU 27846 |
| Resolution | 792 × 272 pixels |
| Colors | Black, white, red, yellow |

## Wiring

| Display connection | ESP32-C5 connection |
|---|---|
| PWR | GPIO5 |
| BUSY | GPIO9 |
| RST | GPIO8 |
| DC | GPIO4 |
| CS | GPIO10 |
| CLK | GPIO6 |
| DIN | GPIO7 |
| GND | GND |
| VCC | 5V |

Connect the setup button between GPIO0 and GND. Firmware configures the input with a pull-up and uses a low level on GPIO0 to wake from deep sleep into configuration mode.

## Build and flash

From the repository root, use the checked-in PlatformIO environment:

```sh
pio run -d Arduino -e esp32_c5_devkitc_1
pio run -d Arduino -e esp32_c5_devkitc_1 -t upload
pio device monitor -b 115200
```

The project pins its pioarduino platform URL in `Arduino/platformio.ini`, uses ArduinoJson, custom partitions, and a font-generation prebuild script. It configures 8 MB flash and enables PSRAM support. Keep these settings with the project.

Configure `CONFIG_AP_SSID` and `CONFIG_AP_PASSWORD` in `Arduino/arduino_secrets.h` for the provisioning access point. That header also controls optional hardcoded WiFi fallback through `USE_HARDCODED_WIFI`, `WIFI_SSID`, and `WIFI_PASSWORD`. Use your own configuration; credentials are not reproduced here.

At startup, serial output reports detected PSRAM and available memory. The framebuffer uses PSRAM when available and otherwise falls back to internal RAM.

Continue with [Arduino Overview](Arduino-Overview) to provision the endpoint and schedule. See [Fonts](Fonts) before adding custom font assets.

## Implementation references

- [README.md](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/README.md)
- [Arduino/platformio.ini](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/platformio.ini)
- [Arduino/src/config/dev_config.h](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/src/config/dev_config.h)
- [Arduino/Arduino.ino](https://github.com/trp-solutions/json-paper/blob/09a375cfbe746bca7eabb3b9f5c135ccd0ab1169/Arduino/Arduino.ino)
