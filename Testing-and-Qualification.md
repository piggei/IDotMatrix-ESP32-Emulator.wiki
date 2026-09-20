# Testing and Qualification

Release 0.5.1 / build 172 extends the hardware-qualified 0.5.0 / build 162 baseline. The LIS3DH automatic-orientation path was qualified on the MatrixPortal S3, and the 64x64 Graffiti full-raster transport was reconstructed from an Android Bluetooth HCI capture against original iDotMatrix hardware.

## Hardware-qualified targets

### MatrixPortal ESP32-S3 + 64x64 HUB75

Validated with the official iDotMatrix app across representative BLE control, storage and display paths.

### ESP32-C3 + 16x16 WS2812

Validated for the native 16x16 profile and WS2812 output path.

## Functional qualification

The 0.5.1 release carries forward the qualified 0.5.0 behavior and adds the following release-scoped paths:

- BLE advertising/services and Device Info;
- time synchronization;
- screen power and brightness;
- app-controlled 180-degree rotation;
- LIS3DH automatic orientation at 0/90/180/270 degrees on MatrixPortal S3;
- Clock, Countdown, Stopwatch and Scoreboard;
- TEXT rendering and motion modes;
- Solid, live Graffiti/DIY, hardware-confirmed 64x64 full-raster Graffiti, static images and GIFs;
- persistent Device Assets Carousel;
- volatile Preset/Default playback;
- Alarm and Program/Schedule multipart media transfers;
- LEVEL and FFT Audio/Rhythm effects;
- dedicated audio stream framing;
- recovery from Audio/Rhythm to normal FA02 commands;
- TEXT/Preset/Carousel ownership isolation;
- LittleFS-backed media behavior.

## Regression points closed before release

Particular late-stage checks included:

- FFT stream fragmentation and concatenation;
- transition from FFT back to Clock/GIF/Carousel/Preset/normal commands;
- live TEXT not being overwritten by Preset or Carousel playback;
- 16x16 Stopwatch frame geometry against an original-device reference video;
- hardware operation on both MatrixPortal S3 and ESP32-C3;
- original-hardware HCI confirmation of the dedicated 9-byte full-raster Graffiti framing and ACK sequence;
- isolation of Graffiti type `0x00` from normal GIF/RAW/TEXT Bulk `0x01..0x03`.

## Release exclusions

The following are not release blockers because they are outside the supported 0.5.1 runtime scope:

- complete iOS/RCSP compatibility on the diagnostic classic ESP32 path;
- password SET/VERIFY;
- MPU-6050 / GY-521 orientation backend (planned, not implemented).

## Packaging policy

A final release package should contain no `.pio` output, cache directory, temporary diagnostics or pre-release version identifier. Public documentation is maintained in English.

## Final binary publication gate

Repository-level static checks and protocol verification do not replace an on-device smoke test. Before publishing prebuilt firmware, exercise the functional paths above on the intended hardware, with particular attention to full-raster Graffiti, normal RAW/GIF/TEXT Bulk routing and 0/90/180/270-degree orientation transitions.
