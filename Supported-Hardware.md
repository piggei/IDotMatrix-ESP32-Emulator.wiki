# Supported Hardware

The emulator separates **controller support**, **matrix support** and **tested combinations**.

A board or panel appearing in the catalog does not imply that every possible combination has been hardware-qualified.

## Support states

| Status | Meaning |
|---|---|
| **Qualified** | End-to-end physical validation across representative BLE, display, storage and runtime behavior. |
| **Validated** | Core functionality has been tested successfully on real hardware. |
| **Simulated** | The software/rendering path has been exercised without that exact physical combination. |
| **Experimental** | Expected to work or under investigation, but not release-qualified. |
| **Community reported** | Reported by another user; not yet reproduced by the project. |
| **Unsupported** | Known to be incompatible or intentionally outside the current architecture. |

## Current qualified combinations

- Adafruit MatrixPortal ESP32-S3 + 64x64 HUB75 — **Qualified**
- ESP32-C3 + 16x16 WS2812 — **Qualified**

Classic ESP32 + WS2812 remains architecturally supported and useful for diagnostics, but the iOS-specific profile is not part of the 0.5.2 RC qualification gate.

## Hardware catalog

- [[Controller Boards]]
- [[LED Matrices]]
- [[Peripherals]]
- [[Hardware Modules]]
- [[Tested Combinations]]

## What qualification means here

A target is not considered supported merely because it compiles or boots. Qualification requires real-hardware exercise of the relevant output path, BLE interaction, storage behavior and representative display modes.

## Reporting another configuration

Successful and unsuccessful reports are both useful. See [[Hardware Compatibility Report]] and include exact board, matrix, power, firmware release/build and PlatformIO environment whenever possible.

## External orientation sensor support

The ICM-20689 backend is hardware-qualified on the tested ESP32-C3 configuration with the I2C bus shared with the gesture sensor. The `matrixportal_s3_hub75_64_icm20689` environment provides the same backend on MatrixPortal for external-sensor builds, but that specific board/sensor combination has not been separately qualified. MPU-6050 compatibility is implemented but remains unqualified. A supplied GY-521 seller reference is documented as the current MPU-6050 candidate; runtime `WHO_AM_I` remains authoritative.

## Local hardware overrides

An optional local hardware configuration lets external sensor pins, address, backend and mount rotation be changed without editing tracked source or `platformio.ini`. See [[Hardware Configuration]].

## DS3231 RTC

The ESP32-C3 reference profile supports a DS3231 on the shared GPIO1/GPIO2 I2C bus. The backend is hardware-qualified on the ESP32-C3 reference assembly. Battery-backed retention, BLE time synchronization/writeback and cold boot into Clock when no persisted Carousel starts have been validated. The firmware retries a configured but unavailable RTC every 60 seconds by default.

## Exact module references

Reference photos and vendor-supplied module details are collected in [[Hardware Modules]].
