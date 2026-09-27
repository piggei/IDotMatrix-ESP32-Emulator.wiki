# iDotMatrix ESP32 Emulator 0.5.2

Welcome to the Wiki for the **iDotMatrix ESP32 Emulator**.

The project is standalone ESP32 firmware that emulates an iDotMatrix BLE display and communicates directly with the official iDotMatrix mobile application. It reproduces the observed BLE protocol, renders the received content locally and provides a documented compatibility layer for common ESP32-driven LED matrices.

<p align="center">
  <img src="images/idotmatrix-esp32-demo.jpg" alt="iDotMatrix ESP32 Emulator" width="700">
</p>

The current stable release is:

```text
Release: 0.5.2
Build:   189
Firmware signature: IDOTMATRIX_FW=0.5.2-B190
```

`0.5.2 / Build 190` is the current stable public release.

## Start here

- [[Getting Started]] — build and flash the emulator.
- [[Supported Hardware]] — support policy and hardware overview.
- [[Controller Boards]] — ESP32 boards used by the project.
- [[LED Matrices]] — WS2812 and HUB75 display hardware.
- [[Peripherals]] — optional RTC, buzzer and onboard sensors.
- [[Hardware Modules]] — exact peripheral boards, supplied photos and qualification state.
- [[Tested Combinations]] — combinations exercised on real hardware.
- [[Hardware Compatibility Report]] — template for reporting another configuration.
- [[Display and Resolution Model]] — logical profiles, physical panels, scaling and rotation.
- [[Orientation Sensor]] — automatic orientation architecture, LIS3DH, ICM-20689 and sensor mounting.
- [[Hardware Configuration]] — optional local sensor, I2C, RTC and buzzer override layer.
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

## Current release-candidate status

Release `0.5.2 / Build 190` is the current stable package. It preserves the hardware-qualified runtime established before final promotion and supersedes Build 189 only to make the repository update test gate dependency-free: the updater now runs the checked-in standard-library-only regression runner and no longer requires pytest. The 0.5.2 line fixes the TEXT minimum-length parser guard, moves the software fallback clock to a 64-bit monotonic timebase, adds an explicit accelerometer-disable override, pins the LIS3DH dependency, hardens the update workflow, and records the completed ESP32-C3 hardware qualification checks. The controller-board, LED-matrix and peripheral-module image catalog is preserved.

The two main hardware-qualified targets are:

- **Adafruit MatrixPortal ESP32-S3 + 64x64 HUB75**;
- **ESP32-C3 + 16x16 WS2812**.

## Release and build identifiers

The project deliberately uses two version values:

- **release** — the public software version, for example `0.5.2`;
- **build** — the exact internal source state, for example `189`.

This makes hardware reports and protocol captures traceable to an exact firmware state without turning every internal build into a public release.

## Evidence policy

The emulator is based on official-app BLE captures, direct comparison with an original 64x64 iDotMatrix and differential testing. Documentation distinguishes between:

- **observed original-device behavior**;
- **confirmed app/emulator protocol behavior**;
- **emulator policy**;
- **inference or third-party corroboration**.

Raw packet captures take precedence over later interpretation.

## Security note

The iDotMatrix BLE profile does not require mandatory BLE pairing for the supported compatibility path. A nearby BLE peer capable of writing the exposed characteristics may therefore issue supported commands. CRC32 protects media integrity; it is not an authentication mechanism. Password SET/VERIFY is documented as partially reverse-engineered but is intentionally not implemented in the supported runtime.


## ESP32-C3 RTC and serial note

The ESP32-C3 reference profile enables native USB CDC/JTAG for firmware `Serial` output. The firmware keeps one end-of-setup RTC/boot summary, retries a configured but unavailable DS3231 every 60 seconds by default, and persists Clock style, 12/24-hour mode, date visibility and RGB colour across reboot. Arduino IDE builds must explicitly enable **USB CDC On Boot** and **Hardware CDC and JTAG** when using the native USB connector.
