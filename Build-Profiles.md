# Build Profiles

PlatformIO is the recommended reproducible build system for `0.6.0-rc.1`.

## Checked-in environments

| Environment | Logical display | Physical output | Qualification role |
| --- | --- | --- | --- |
| `waveshare_s3_rgbmatrix_16x16` | 16x16 | Waveshare 64x64 HUB75 | hardware-qualified scaling profile |
| `waveshare_s3_rgbmatrix_32x32` | 32x32 | Waveshare 64x64 HUB75 | hardware-qualified scaling profile |
| `waveshare_s3_rgbmatrix_64x64` | 64x64 | Waveshare 64x64 HUB75 | primary/default RC1 target |
| `matrixportal_s3_hub75_64` | 64x64 | MatrixPortal 64x64 HUB75 | established qualified target |
| `matrixportal_s3_hub75_64_icm20689` | 64x64 | MatrixPortal 64x64 HUB75 | external-sensor variant; combination not separately qualified |
| `esp32c3_ws2812_16` | 16x16 | 16x16 WS2812 | qualified C3/RTC/buzzer target |
| `ios_compat_esp32_ws2812_32` | 32x32 | 16x16 WS2812 | diagnostic iOS compatibility profile |

The checked-in `default_envs` is `waveshare_s3_rgbmatrix_64x64`.

## Waveshare toolchain

All three Waveshare environments use the hardware-qualified board/toolchain baseline:

```text
board                  esp32s3camlcd
MCU/profile            ESP32-S3-N32R16
flash                  32 MB
PSRAM                  16 MB octal
Arduino core           3.3.8
ESP-IDF                5.5.4
platform-espressif32   Tasmota 2026.05.50
NimBLE-Arduino         2.5.1
flash access           DOUT with opi_opi memory type
physical matrix        64x64 HUB75
```

Key Waveshare build flags include:

```text
IDOTMATRIX_USE_NIMBLE=1
MYNEWT_VAL_NIMBLE_HOST_TASK_STACK_SIZE=8192
IDOTMATRIX_MEMORY_TELEMETRY=1
IDOTMATRIX_GIF_PSRAM_STAGE_MAX_BYTES=2097152
IDOTMATRIX_GIF_PSRAM_RESERVE_BYTES=4194304
IDOTMATRIX_GIF_PSRAM_CACHE_MAX_BYTES=1048576
IDOTMATRIX_GIF_PSRAM_CACHE_ENTRY_MAX_BYTES=524288
IDOTMATRIX_GIF_PSRAM_CACHE_MAX_ENTRIES=12
IDOTMATRIX_CAROUSEL_GIF_PREFETCH=1
IDOTMATRIX_DEFAULT_OTA_ENABLED=1
IDOTMATRIX_DEFAULT_AUDIO_CODEC_ENABLED=1
```

The three profiles differ in `IDOTMATRIX_SCREEN_TYPE` only: `1`, `3`, or `4` for logical 16x16, 32x32, or 64x64.

## Waveshare partition layout

| Region | Offset | Size | Purpose |
| --- | ---: | ---: | --- |
| NVS | `0x009000` | 20 KiB | Preferences/NVS |
| OTA metadata | `0x00E000` | 8 KiB | selected OTA slot |
| `ota_0` | `0x010000` | 3 MiB | application slot A |
| `ota_1` | `0x310000` | 3 MiB | application slot B |
| `spiffs` | `0x610000` | 25.875 MiB | Arduino LittleFS media |
| `coredump` | `0x1FF0000` | 64 KiB | ESP32 crash dump |

The partition subtype is named `spiffs` for Arduino-core compatibility, while PlatformIO uses LittleFS tooling.

## Non-Waveshare toolchain

MatrixPortal, ESP32-C3 and classic ESP32 profiles retain the pioarduino baseline:

```text
Arduino-ESP32  3.3.11
ESP-IDF        5.5.5
pioarduino     platform-espressif32 55.03.311
FastLED        3.10.3
AnimatedGIF    2.2.3
HUB75 DMA      pinned commit f17fb7fe9d487e9643f919eb5aeedea8d9d1f8d7
```

## Build commands

```bash
pio run -e waveshare_s3_rgbmatrix_16x16
pio run -e waveshare_s3_rgbmatrix_32x32
pio run -e waveshare_s3_rgbmatrix_64x64
pio run -e matrixportal_s3_hub75_64
pio run -e matrixportal_s3_hub75_64_icm20689
pio run -e esp32c3_ws2812_16
pio run -e ios_compat_esp32_ws2812_32
```

Initial USB upload of the primary target:

```bash
pio run -e waveshare_s3_rgbmatrix_64x64 -t upload
```

After the initial flash, see [[OTA Firmware Update]]. For every compile-time option and the difference between local override and profile-level tuning, see [[Compile Time Configuration]].
