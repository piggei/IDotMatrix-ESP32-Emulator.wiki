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

Classic ESP32 + WS2812 remains architecturally supported and useful for diagnostics, but the iOS-specific profile is not part of the 0.5.1 release gate.

## Hardware catalog

- [[Controller Boards]]
- [[LED Matrices]]
- [[Peripherals]]
- [[Tested Combinations]]

## What qualification means here

A target is not considered supported merely because it compiles or boots. Qualification requires real-hardware exercise of the relevant output path, BLE interaction, storage behavior and representative display modes.

## Reporting another configuration

Successful and unsuccessful reports are both useful. See [[Hardware Compatibility Report]] and include exact board, matrix, power, firmware release/build and PlatformIO environment whenever possible.
