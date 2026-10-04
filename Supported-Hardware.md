# Supported Hardware

## Qualification terminology

| Status | Meaning |
| --- | --- |
| **Hardware-qualified** | Explicitly tested on physical hardware for the documented path. |
| **Implemented** | Code exists and host/static tests may pass, but the exact hardware combination is not claimed as qualified. |
| **Deferred** | Deliberately outside the current release scope. |

## Waveshare ESP32-S3 RGB Matrix

Primary high-memory target:

- ESP32-S3-N32R16;
- 32 MB flash;
- 16 MB PSRAM;
- physical 64x64 HUB75 panel;
- logical 16x16, 32x32 and 64x64 profiles;
- NimBLE-Arduino with 8 KiB host-task stack;
- dual-slot maintenance OTA;
- LittleFS media storage;
- guarded PSRAM GIF staging/cache/prefetch;
- synthesized ES8311/I2S notification audio.

Reference HUB75 mapping:

```text
R1=4   G1=5   B1=6
R2=7   G2=15  B2=16
A=18   B=8    C=3    D=42   E=9
LAT=40 OE=2   CLK=41
```

Hardware qualification includes:

- stable HUB75 and BLE operation;
- 16→64, 32→64 and 64→64 logical scaling;
- maintenance OTA and interrupted-upload recovery;
- GIF PSRAM staging, cache and one-item prefetch;
- transactional Carousel replacement and boot rollback;
- atomic Preset replacement and disconnect recovery;
- static Device Assets image support, including 64x64 RGBA PNG;
- mixed PNG/GIF/TEXT Carousel playback;
- 8 KiB NimBLE stack retained as headroom; persistent Carousel GIF/IMAGE/TEXT filesystem receive work is moved off `nimble_host`; repeated-replacement hardware qualification passed;
- short BOOT press software reboot;
- ES8311 speaker initialization and synthesized connection/Countdown/Schedule/Alarm notifications.

The on-board PCF85063 RTC, QMI8658 IMU, SHTC3 and MicroSD are **deferred** in 0.6.0.

## Adafruit MatrixPortal ESP32-S3 + 64x64 HUB75

Established qualified large-panel target:

- ESP32-S3;
- 8 MB flash / 2 MB PSRAM;
- physical and logical 64x64;
- LittleFS;
- `ESP32-HUB75-MatrixPanel-DMA`;
- on-board LIS3DH automatic orientation.

Reference environment: `matrixportal_s3_hub75_64`.

## ESP32-C3 + 16x16 WS2812

Hardware-qualified native 16x16 target:

- ESP32-C3 SuperMini/reference C3 board;
- WS2812 data GPIO4;
- passive low-level-trigger buzzer GPIO3 / 2000 Hz;
- shared I2C SDA GPIO1 / SCL GPIO2;
- DS3231 at `0x68` with BLE time writeback and runtime recovery;
- Alarm and Program/Schedule persistence after app disconnect/reset;
- Carousel boot priority and RTC Clock fallback;
- ICM-20689 orientation backend validated on the controller family.

Reference environment: `esp32c3_ws2812_16`.

## MatrixPortal + external ICM-20689

Environment `matrixportal_s3_hub75_64_icm20689` is provided. The ICM-20689 backend is qualified on ESP32-C3, but this exact MatrixPortal + external sensor combination is **implemented, not separately hardware-qualified**.

## Classic ESP32 + WS2812

The architecture retains classic ESP32/WS2812 support. `ios_compat_esp32_ws2812_32` is a diagnostic compatibility profile and not part of the main physical gate.

See [[Hardware Modules]], [[Tested Combinations]], [[Build Profiles]] and [[Compile Time Configuration]].
