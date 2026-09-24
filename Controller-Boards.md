# Controller Boards

This page catalogs controller boards independently from the display connected to them.

## Adafruit MatrixPortal ESP32-S3

![Adafruit MatrixPortal S3](images/adafruit-matrixportal-s3.jpg)


> **Project status:** Qualified / primary 64x64 platform

The MatrixPortal S3 is the main reference controller for the large-panel emulator path.

| Item | Project value |
|---|---|
| MCU | ESP32-S3 |
| Flash | 8 MB |
| PSRAM | 2 MB |
| Wireless | Wi-Fi + Bluetooth LE |
| USB | Native USB |
| Matrix interface | HUB75 |
| Primary project display | 64x64 HUB75, 1/32 scan |
| PlatformIO environment | `matrixportal_s3_hub75_64` |
| Project status | Qualified |

### Why it fits the emulator

- native BLE support for direct communication with the official app;
- enough flash for a large firmware image plus LittleFS media storage;
- PSRAM available for larger rendering/media workloads;
- direct HUB75-oriented hardware platform;
- validated 64x64 operation with the project renderer and storage model.

### Onboard accelerometer

The board includes an LIS3DH accelerometer. Release 0.5.1 uses it for hardware-qualified automatic display orientation. The repository also provides `matrixportal_s3_hub75_64_icm20689` for an external ICM-20689 on the MatrixPortal I2C bus; that specific combination is not separately qualified. See [[Orientation Sensor]].

## ESP32-C3

![ESP32-C3 SuperMini](images/esp32-c3-supermini.jpg)


> **Project status:** Qualified for the native 16x16 WS2812 path

The project uses an ESP32-C3 environment for a compact native 16x16 target.

| Item | Project value |
|---|---|
| MCU | ESP32-C3 |
| Wireless | Wi-Fi + Bluetooth LE |
| Primary project display | 16x16 WS2812 |
| Matrix data pin | GPIO4 |
| Logical profile | 16x16 (`screenType=0x01`) |
| PlatformIO environment | `esp32c3_ws2812_16` |
| Project status | Qualified |

The C3 environment intentionally excludes the HUB75 library so the WS2812-only target does not pull unnecessary graphics dependencies.

## Classic ESP32

> **Project status:** Supported architecture / diagnostic profile retained

Classic ESP32 was the original standalone emulator platform and remains useful for WS2812 deployments and protocol experiments.

The repository retains:

```text
ios_compat_esp32_ws2812_32
```

This profile exposes a logical 32x32 iDotMatrix device while driving a physical 16x16 WS2812 matrix on GPIO17 and enables the isolated iOS handshake experiment. It is diagnostic and is not part of the main 0.5.1 qualification gate.
