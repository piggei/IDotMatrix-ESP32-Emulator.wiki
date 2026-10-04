# iDotMatrix ESP32 Emulator 0.6.0-rc.1

Welcome to the Wiki for the **iDotMatrix ESP32 Emulator**.

The project is standalone ESP32 firmware that emulates an iDotMatrix BLE display and communicates directly with the official iDotMatrix mobile application. It reproduces the observed BLE protocol, renders app content locally and supports both WS2812 and HUB75 display hardware.

<p align="center">
  <img src="images/idotmatrix-esp32-demo.jpg" alt="iDotMatrix ESP32 Emulator" width="700">
</p>

Current publication candidate:

```text
Release: 0.6.0-rc.1
Firmware signature: IDOTMATRIX_FW=0.6.0-rc.1
Primary target: Waveshare ESP32-S3 RGB Matrix / 64x64 HUB75
```

## What is new in 0.6.0

The 0.6.0 line extends the mature standalone emulator with:

- Waveshare ESP32-S3 RGB Matrix support on ESP32-S3-N32R16 with 32 MB flash and 16 MB PSRAM;
- logical 16x16, 32x32 and 64x64 iDotMatrix profiles on one physical 64x64 HUB75 panel;
- BOOT-button maintenance OTA with two 3 MiB application slots and a 25.875 MiB LittleFS partition;
- guarded whole-GIF PSRAM staging, bounded compressed-source cache and one-item Carousel prefetch;
- crash-recoverable transactional Carousel replacement;
- invocation-atomic Preset/Default replacement with disconnect rollback/resume;
- static Device Assets images, including the official-app-observed 64x64 RGBA PNG representation;
- hardware-qualified mixed PNG/GIF/TEXT Carousel playback;
- an 8-second Device Assets settle window for the long inter-item pauses observed from the official app;
- an 8 KiB NimBLE host-task stack on Waveshare for repeated Carousel replacement stability;
- short BOOT press = software reboot, long BOOT hold = OTA maintenance;
- synthesized ES8311/I2S speaker notifications on Waveshare, with no stored WAV/PCM samples.

See [[Release 0.6.0 RC1]] for the RC summary and [[0.6.0 Engineering Notes]] for the problems encountered and the final design decisions.

## Start here

- [[Getting Started]] — build, flash and connect the official app.
- [[Release 0.6.0 RC1]] — release highlights, qualification state and exclusions.
- [[0.6.0 Engineering Notes]] — major problems found during development and how they were resolved.
- [[Supported Hardware]] — boards, displays and qualification policy.
- [[Build Profiles]] — checked-in PlatformIO environments and toolchains.
- [[Compile Time Configuration]] — complete compile-time configuration reference.
- [[Hardware Configuration]] — persistent local override file and wiring examples.
- [[Media Storage]] — LittleFS, PSRAM media policy and transactional replacement.
- [[OTA Firmware Update]] — Waveshare BOOT-triggered maintenance OTA.
- [[Notification Audio]] — GPIO buzzer and Waveshare ES8311/I2S notification backends.
- [[Testing and Qualification]] — RC validation and physical smoke gates.
- [[Protocol Reference]] — implemented protocol families and current confidence boundaries.
- [[Future Work]] — non-blocking work outside the 0.6.0 release boundary.

## Release status

`0.6.0-rc.1` is a release candidate, not a development snapshot. The public Wiki describes the RC behavior and consolidated engineering lessons rather than listing every internal development build.
