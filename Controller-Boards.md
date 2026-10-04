# Controller Boards

## Waveshare ESP32-S3 RGB Matrix

> **Project status:** Primary 0.6.0 target / hardware-qualified

| Item | 0.6.0 value |
| --- | --- |
| MCU | ESP32-S3-N32R16 |
| Flash | 32 MB |
| PSRAM | 16 MB |
| Display interface | HUB75 |
| Physical panel | 64x64 |
| Logical profiles | 16x16 / 32x32 / 64x64 |
| BLE backend | NimBLE-Arduino 2.5.1 |
| OTA | dual 3 MiB slots, BOOT-triggered |
| Audio | on-board ES8311/I2S synthesized notifications |

Three PlatformIO environments are provided; see [[Build Profiles]].

## Adafruit MatrixPortal ESP32-S3

![Adafruit MatrixPortal S3](images/adafruit-matrixportal-s3.jpg)

> **Project status:** Qualified 64x64 reference platform

| Item | Project value |
| --- | --- |
| MCU | ESP32-S3 |
| Flash / PSRAM | 8 MB / 2 MB |
| Matrix | 64x64 HUB75 |
| Environment | `matrixportal_s3_hub75_64` |
| Orientation | on-board LIS3DH |

The repository also provides `matrixportal_s3_hub75_64_icm20689`; the sensor backend is qualified elsewhere, but this exact combination is not separately qualified.

## ESP32-C3

![ESP32-C3 SuperMini](images/esp32-c3-supermini.jpg)

> **Project status:** Qualified native 16x16 WS2812 path

| Item | Project value |
| --- | --- |
| Matrix | 16x16 WS2812 |
| Data GPIO | 4 |
| Buzzer | passive low-level-trigger, GPIO3 |
| Shared I2C | GPIO1 / GPIO2 |
| RTC | DS3231 `0x68` |
| Environment | `esp32c3_ws2812_16` |

## Classic ESP32

Classic ESP32 remains supported by the architecture. `ios_compat_esp32_ws2812_32` is retained for isolated iOS/RCSP research and is not a main physical-release target.
