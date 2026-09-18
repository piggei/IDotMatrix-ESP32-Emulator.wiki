# Testing and Qualification

Release 0.5.0 / build 162 was closed only after the main runtime paths and both primary hardware targets were exercised on real hardware.

## Hardware-qualified targets

### MatrixPortal ESP32-S3 + 64x64 HUB75

Validated with the official iDotMatrix app across representative BLE control, storage and display paths.

### ESP32-C3 + 16x16 WS2812

Validated for the native 16x16 profile and WS2812 output path.

## Functional qualification

The 0.5.0 release considers the following areas qualified:

- BLE advertising/services and Device Info;
- time synchronization;
- screen power and brightness;
- 180-degree rotation;
- Clock, Countdown, Stopwatch and Scoreboard;
- TEXT rendering and motion modes;
- Solid, Graffiti/DIY, static images and GIFs;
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
- hardware operation on both MatrixPortal S3 and ESP32-C3.

## Release exclusions

The following are not release blockers because they are outside the supported 0.5.0 runtime scope:

- complete iOS/RCSP compatibility on the diagnostic classic ESP32 path;
- password SET/VERIFY;
- accelerometer-based automatic rotation.

## Packaging policy

A final release package should contain no `.pio` output, cache directory, temporary diagnostics or pre-release version identifier. Public documentation is maintained in English.
