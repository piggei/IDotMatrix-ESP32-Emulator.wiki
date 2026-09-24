# Tested Combinations

This page lists complete hardware combinations actually exercised by the project.

## MatrixPortal ESP32-S3 + 64x64 HUB75

| Item | Value |
|---|---|
| Controller | Adafruit MatrixPortal ESP32-S3 |
| MCU | ESP32-S3 |
| Flash / PSRAM | 8 MB / 2 MB |
| Matrix | 64x64 RGB HUB75 |
| Scan | 1/32 |
| Logical profile | 64x64 (`screenType=0x04`) |
| Physical output | 64x64 HUB75 |
| PlatformIO environment | `matrixportal_s3_hub75_64` |
| Status | **Qualified** |

Validated representative areas include BLE connection, Device Info, brightness/power/rotation, Clock, TEXT, images/GIF, Carousel, Preset, Alarm, Program/Schedule, Countdown, Stopwatch, Scoreboard and LEVEL/FFT Audio/Rhythm.

## ESP32-C3 + 16x16 WS2812

| Item | Value |
|---|---|
| Controller | ESP32-C3 development board |
| Matrix | 16x16 WS2812 |
| Logical profile | 16x16 (`screenType=0x01`) |
| Physical output | 16x16 WS2812 |
| Data pin | GPIO4 |
| Buzzer | Three-wire passive low-level-trigger module, GPIO3 / 2000 Hz — hardware-qualified |
| RTC | DS3231 + AT24C32 board on shared GPIO1/GPIO2 bus — DS3231 RTC path hardware-qualified; EEPROM unused |
| PlatformIO environment | `esp32c3_ws2812_16` |
| Status | **Qualified** |

This target validates the compact native 16x16 path without requiring PSRAM or HUB75 support.

### ESP32-C3 + external ICM-20689 on shared I2C

The same ESP32-C3 target has also been physically validated with the external ICM-20689 orientation sensor while the I2C bus is shared with the gesture sensor. The ICM-20689 was selected through the local hardware configuration, auto-probed at `0x68/0x69`, and automatic rotation operated correctly. This qualifies the **ICM-20689 backend on the tested ESP32-C3 shared-bus configuration**; it does not automatically qualify every board/wiring combination using the same sensor.

## Classic ESP32 + WS2812 diagnostic target

| Item | Value |
|---|---|
| Controller | Classic ESP32 |
| Logical profile | 32x32 |
| Physical output | 16x16 WS2812 |
| Data pin | GPIO17 |
| Environment | `ios_compat_esp32_ws2812_32` |
| Status | **Experimental / diagnostic** |

The profile is retained primarily for isolated iOS/RCSP research and is not a release-qualification target.

## Other scaling combinations

The renderer supports 16x16, 32x32 and 64x64 logical canvases independently from physical panel size. Not every possible logical/physical combination has been separately hardware-qualified.

A combination should not be promoted to **Qualified** solely because the scaler is known to work on another target.
