# Getting Started

This page describes the primary installation path for the standalone **iDotMatrix ESP32 Emulator 0.5.2-rc.4 / Build 186**.

## Choose a qualified target

The easiest starting points are:

### MatrixPortal S3 / HUB75 64x64

- Adafruit MatrixPortal ESP32-S3
- 64x64 RGB HUB75 panel, 1/32 scan
- 8 MB flash / 2 MB PSRAM
- PlatformIO environment: `matrixportal_s3_hub75_64`

### ESP32-C3 / WS2812 16x16

- ESP32-C3 development board
- 16x16 WS2812 matrix
- data pin GPIO4 in the supplied profile
- PlatformIO environment: `esp32c3_ws2812_16`
- shared I2C: SDA GPIO1 / SCL GPIO2
- hardware-qualified DS3231 RTC at `0x68` with 60-second recovery retry

See [[Tested Combinations]] for the configurations actually exercised on real hardware.

## Requirements

Install:

- Git, if you are cloning the repository;
- Python/PlatformIO Core or a PlatformIO-enabled IDE;
- a data-capable USB cable;
- a correctly powered LED matrix.

The reference toolchain is encoded in `platformio.ini`, so PlatformIO is the recommended build method.

## Build the MatrixPortal target

From the repository root:

```bash
pio run -e matrixportal_s3_hub75_64
```

Upload:

```bash
pio run -e matrixportal_s3_hub75_64 -t upload
```

Monitor:

```bash
pio device monitor -e matrixportal_s3_hub75_64
```

## Build with an external ICM-20689 on MatrixPortal

Connect the module to the MatrixPortal I2C bus and build the qualification profile:

```bash
pio run -e matrixportal_s3_hub75_64_icm20689
pio run -e matrixportal_s3_hub75_64_icm20689 -t upload
```

The profile auto-probes sensor addresses `0x68` and `0x69`. The ICM-20689 backend itself is qualified on ESP32-C3; this MatrixPortal/external-sensor combination is not separately qualified. Enable diagnostics locally if needed. See [[Orientation Sensor]] before changing mount rotation or I2C pin overrides.

## Build the ESP32-C3 target

```bash
pio run -e esp32c3_ws2812_16
pio run -e esp32c3_ws2812_16 -t upload
```


### ESP32-C3 RTC note

The C3 profile enables DS3231 support by default. If an ICM-20689/MPU-family accelerometer is also attached to the same GPIO1/GPIO2 bus, that sensor must use address `0x69` because the DS3231 is fixed at `0x68`.

## First connection

After boot:

1. power the matrix and controller correctly;
2. open the official iDotMatrix application;
3. scan for the emulator's BLE device;
4. connect and confirm that Device Info identifies the expected logical display profile;
5. test brightness and screen power;
6. send a simple Solid or TEXT command;
7. test one image/GIF before moving to Carousel, Alarm or Program media.

## MatrixPortal S3 reference pinout

```text
R1=42  G1=41  B1=40
R2=38  G2=39  B2=37
A=45   B=36   C=48   D=35   E=21
LAT=47 OE=14  CLK=2
```

The supplied MatrixPortal build already carries this mapping.

## Important power note

A 64x64 HUB75 panel can draw substantially more current than a controller board should supply through USB alone. Use an appropriately sized 5 V supply for the panel and follow safe common-ground wiring practice.

## Filesystem behavior

The emulator stores received media in LittleFS. The MatrixPortal environment uses a project-local 8 MB partition table with a large factory app partition and a LittleFS-compatible data partition.

Do not upload an empty filesystem image during a routine firmware update unless you intentionally want to erase stored emulator media.

## Next steps

Read:

- [[Display and Resolution Model]] for logical versus physical resolution;
- [[BLE Protocol Overview]] for transport architecture;
- [[Media Storage]] before testing Carousel or Preset;
- [[Troubleshooting]] if the app connects but content is not displayed.
