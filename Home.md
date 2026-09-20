# iDotMatrix ESP32 Emulator 0.5.1

Welcome to the Wiki for the **iDotMatrix ESP32 Emulator**.

The project is standalone ESP32 firmware that emulates an iDotMatrix BLE display and communicates directly with the official iDotMatrix mobile application. It reproduces the observed BLE protocol, renders the received content locally and provides a documented compatibility layer for common ESP32-driven LED matrices.

<p align="center">
  <img src="images/idotmatrix-esp32-demo.jpg" alt="iDotMatrix ESP32 Emulator" width="700">
</p>

The current stable release is:

```text
Release: 0.5.1
Build:   172
Firmware signature: IDOTMATRIX_FW=0.5.1-B172
```

## Start here

- [[Getting Started]] — build and flash the emulator.
- [[Supported Hardware]] — support policy and hardware overview.
- [[Controller Boards]] — ESP32 boards used by the project.
- [[LED Matrices]] — WS2812 and HUB75 display hardware.
- [[Peripherals]] — optional RTC, buzzer and onboard sensors.
- [[Tested Combinations]] — combinations exercised on real hardware.
- [[Hardware Compatibility Report]] — template for reporting another configuration.
- [[Display and Resolution Model]] — logical profiles, physical panels, scaling and rotation.
- [[Orientation Sensor]] — automatic orientation architecture, LIS3DH support and sensor mounting.
- [[Display Modes]] — Clock, timers, images, effects and display ownership.
- [[BLE Protocol Overview]] — services, transport and framing architecture.
- [[Protocol Reference]] — implemented command families and media transactions.
- [[Text and Fonts]] — 16/32/64-pixel TEXT behavior.
- [[Media Storage]] — GIF, Carousel, Preset and LittleFS ownership.
- [[Audio and Rhythm]] — LEVEL and FFT protocol/renderer behavior.
- [[Architecture]] — firmware structure and display ownership model.
- [[Build Profiles]] — PlatformIO environments and toolchain.
- [[Original Hardware Reference]] — what is directly known from the physical 64x64 iDotMatrix.
- [[Testing and Qualification]] — current release qualification scope.
- [[Troubleshooting]] — common build, BLE, media and rendering problems.
- [[Development History]] — public release milestones.
- [[Future Work]] — non-blocking research and possible extensions.

## What 0.5.1 supports

The stable release includes BLE advertising and iDotMatrix GATT compatibility, Device Info, time synchronization, screen power and brightness control, 180-degree rotation, Clock, Countdown, Stopwatch, Scoreboard, TEXT, Solid, live Graffiti/DIY, hardware-confirmed 64x64 full-raster Graffiti, static images, animated GIFs, persistent Device Assets Carousel, volatile Preset/Default playback, Alarm, Program/Schedule, LEVEL and FFT Audio/Rhythm effects, LittleFS media storage, independent logical/physical display resolutions and hardware-qualified LIS3DH automatic orientation on MatrixPortal S3.

The two main hardware-qualified targets are:

- **Adafruit MatrixPortal ESP32-S3 + 64x64 HUB75**;
- **ESP32-C3 + 16x16 WS2812**.

## Release and build identifiers

The project deliberately uses two version values:

- **release** — the public software version, for example `0.5.1`;
- **build** — the exact internal source state, for example `172`.

This makes hardware reports and protocol captures traceable to an exact firmware state without turning every internal build into a public release.

## Evidence policy

The emulator is based on official-app BLE captures, direct comparison with an original 64x64 iDotMatrix and differential testing. Documentation distinguishes between:

- **observed original-device behavior**;
- **confirmed app/emulator protocol behavior**;
- **emulator policy**;
- **inference or third-party corroboration**.

Raw packet captures take precedence over later interpretation.

## Security note

The iDotMatrix BLE profile does not require mandatory BLE pairing for the supported compatibility path. A nearby BLE peer capable of writing the exposed characteristics may therefore issue supported commands. CRC32 protects media integrity; it is not an authentication mechanism. Password SET/VERIFY is documented as partially reverse-engineered but is intentionally not implemented in the 0.5.1 runtime.
