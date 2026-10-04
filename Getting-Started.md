# Getting Started

This page describes the recommended installation path for **iDotMatrix ESP32 Emulator 0.6.0-rc.1**.

## Choose a target

### Waveshare ESP32-S3 RGB Matrix + 64x64 HUB75

Primary/default RC1 target:

```text
waveshare_s3_rgbmatrix_64x64
```

Alternative logical profiles on the same physical panel:

```text
waveshare_s3_rgbmatrix_16x16
waveshare_s3_rgbmatrix_32x32
```

### Adafruit MatrixPortal ESP32-S3 + 64x64 HUB75

Established qualified target:

```text
matrixportal_s3_hub75_64
```

### ESP32-C3 + 16x16 WS2812

Qualified compact target:

```text
esp32c3_ws2812_16
```

See [[Supported Hardware]] and [[Tested Combinations]].

## Requirements

Install:

- Git if cloning the repository;
- PlatformIO Core or a PlatformIO-enabled IDE;
- a data-capable USB connection;
- a correctly powered LED matrix.

PlatformIO is recommended because `platformio.ini` pins the required board/toolchain/library policy.

## Build the default RC1 target

```bash
pio run -e waveshare_s3_rgbmatrix_64x64
```

Initial USB flash:

```bash
pio run -e waveshare_s3_rgbmatrix_64x64 -t upload
```

Monitor:

```bash
pio device monitor -e waveshare_s3_rgbmatrix_64x64
```

After the initial flash, the Waveshare target also supports [[OTA Firmware Update]].

## First connection

1. Power the controller and matrix correctly.
2. Let the firmware complete normal startup.
3. Open the official iDotMatrix app.
4. Scan and connect to the emulator.
5. Confirm the logical device profile is the expected 16x16, 32x32 or 64x64 identity.
6. Test brightness and screen power.
7. Send a simple Solid or TEXT command.
8. Test a single image/GIF.
9. Test Carousel/Preset only after the basic path is confirmed.

## Waveshare notes

- The default target uses native USB CDC.
- A short BOOT press after startup performs a software reboot.
- Holding BOOT for at least two seconds starts OTA maintenance.
- Do not hold GPIO0 low during reset unless deliberately entering bootloader mode.
- The board's PCF85063, QMI8658, SHTC3 and MicroSD are outside RC1 scope.

## Power

A 64x64 HUB75 panel can require substantially more current than a controller should source through USB. Use a suitably sized 5 V supply and common ground.

## Local hardware overrides

Create a persistent local configuration with:

```bash
cp src/IDotMatrixUserConfig.example.h src/IDotMatrixUserConfig.h
```

See [[Hardware Configuration]] and [[Compile Time Configuration]].

## Next steps

- [[Build Profiles]]
- [[Display and Resolution Model]]
- [[Media Storage]]
- [[Notification Audio]]
- [[Testing and Qualification]]
- [[Troubleshooting]]
