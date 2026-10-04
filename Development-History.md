# Development History

This page records public release milestones only. Internal development-build chronology is intentionally excluded; protocol evidence and qualification rationale live in the focused project documentation.

## 0.6.0

- Added the Waveshare ESP32-S3 RGB Matrix target with logical 16x16, 32x32 and 64x64 profiles on a physical 64x64 HUB75 panel.
- Added maintenance OTA, PSRAM media staging/cache/prefetch, transactional Carousel/Preset replacement, static PNG Device Assets and synthesized ES8311/I2S notifications.
- Hardened persistent Waveshare Carousel receive by buffering GIF/IMAGE/TEXT assets in PSRAM and moving filesystem publication to `loopTask`.
- Qualified repeated consecutive Carousel replacement on physical hardware without reboot or `nimble_host` stack-canary.

## 0.5.2

- Added DS3231 RTC support, persistent Clock presentation, passive-buzzer support and MPU-family orientation support.
- Improved boot policy and RTC recovery behavior.
- Hardened release/update tooling and dependency-free regression testing.

## 0.5.1

- Promoted automatic orientation and original-hardware Graffiti protocol reconstruction into the stable line.
- Preserved the existing BLE, display, media, Alarm and Schedule behavior.

## 0.5.0

- Established the standalone emulator baseline used by subsequent releases.
- Included the core BLE protocol, rendering, media, timers, Alarm, Program/Schedule and Audio/Rhythm visualization paths.

## 0.4.0

- Earlier public standalone-emulator milestone retained for historical continuity.
