# Tested Combinations

This page lists complete hardware combinations and feature paths explicitly exercised on physical hardware.

## Waveshare ESP32-S3 RGB Matrix + 64x64 HUB75

| Item | Value |
| --- | --- |
| Controller | Waveshare ESP32-S3 RGB Matrix |
| MCU | ESP32-S3-N32R16 |
| Flash / PSRAM | 32 MB / 16 MB |
| Physical matrix | 64x64 RGB HUB75 |
| Logical profiles | 16x16, 32x32, 64x64 |
| Status | **Qualified** |

Qualified 0.6.0 paths include:

- native HUB75 output and BLE;
- all three logical scaling profiles;
- maintenance OTA and interrupted-upload recovery;
- whole-GIF PSRAM staging, compressed-source cache and one-item prefetch;
- transactional Carousel replacement and boot rollback;
- atomic Preset replacement with disconnect recovery;
- static PNG Device Assets and mixed PNG/GIF/TEXT Carousel playback;
- repeated Carousel replacement: **PASS** with PSRAM-buffered persistent receive; three consecutive complete replacements committed and played without reboot or `nimble_host` stack-canary;
- BOOT short reboot / long OTA behavior;
- ES8311/I2S notification audio.

## Adafruit MatrixPortal ESP32-S3 + 64x64 HUB75

| Item | Value |
| --- | --- |
| Controller | Adafruit MatrixPortal ESP32-S3 |
| Flash / PSRAM | 8 MB / 2 MB |
| Matrix | 64x64 HUB75, 1/32 scan |
| Logical profile | 64x64 |
| Environment | `matrixportal_s3_hub75_64` |
| Status | **Qualified** |

Representative validated areas include BLE connection, Device Info, brightness/power/rotation, Clock, TEXT, image/GIF, Carousel, Preset, Alarm, Program/Schedule, timers and Audio/Rhythm visualization.

## ESP32-C3 + 16x16 WS2812 + DS3231 + passive buzzer

| Item | Value |
| --- | --- |
| Controller | ESP32-C3 |
| Matrix | 16x16 WS2812 |
| Data GPIO | 4 |
| Buzzer | passive low-level-trigger, GPIO3 / 2000 Hz |
| RTC | DS3231 `0x68`, shared GPIO1/GPIO2 I2C |
| Environment | `esp32c3_ws2812_16` |
| Status | **Qualified** |

Physical evidence includes persistent Alarm and Program/Schedule operation after app disconnect/reset, Carousel-first boot priority, RTC Clock fallback, Countdown buzzer, BLE connection beep and RTC hot recovery.

## ESP32-C3 + external ICM-20689

The ICM-20689 backend has been physically validated on ESP32-C3 with the shared I2C bus. This qualifies the backend on that controller family; it does not automatically qualify every board/wiring combination.

## MatrixPortal + external ICM-20689

The environment exists, but the exact combination remains **implemented / not separately qualified**.

## Classic ESP32 iOS diagnostic profile

`ios_compat_esp32_ws2812_32` is retained for protocol research. It is not part of the main physical gate.
