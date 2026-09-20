# Development History

This Wiki focuses on public release milestones rather than internal development builds.

## 0.5.1 / Build 172

Focused release extending the qualified 0.5.0 baseline.

Major additions:

- hardware-qualified MatrixPortal S3 LIS3DH automatic orientation;
- generic `IDOTMATRIX_ACCEL_MOUNT_ROTATION=0|90|180|270` sensor mounting compensation;
- original-hardware reconstruction of the 64x64 Graffiti full-raster transport from Android Bluetooth HCI evidence;
- dedicated 9-byte Graffiti type-`0x00` receiver using three 4096-byte RGB chunks for the captured 64x64 case;
- original-device ACK semantics (`0x02` while incomplete, `0x01` when complete);
- strict isolation of Graffiti type `0x00` from normal 16-byte GIF/RAW/TEXT Bulk `0x01..0x03`;
- release documentation and PlatformIO defaults aligned with the primary MatrixPortal 64x64 target.

The MPU-6050 / GY-521 backend remains planned and is not part of 0.5.1.

## 0.4.0 / Build 118

Previous stable standalone emulator release.

It established the original WS2812-focused baseline before the large-display, multipart-media, Preset and MatrixPortal/HUB75 work included in 0.5.0.

## 0.5.0 / Build 162

First consolidated stable release of the current multi-target emulator architecture.

Major additions and qualifications include:

- MatrixPortal ESP32-S3 + 64x64 HUB75 support;
- ESP32-C3 + 16x16 WS2812 qualification;
- logical 16x16, 32x32 and 64x64 profiles;
- resolution-independent physical scaling;
- 16/32/64-pixel TEXT support and multiline static layouts;
- persistent mixed-content Device Assets Carousel;
- volatile Preset/Default bank;
- multipart Alarm and Program/Schedule transfers with CRC32;
- updated Clock, Countdown, Stopwatch and Scoreboard rendering;
- five LEVEL and five FFT Audio/Rhythm effects;
- dedicated audio stream framing;
- explicit TEXT/Preset/Carousel display ownership;
- LittleFS-backed media storage and transactional publication paths;
- cleaned release documentation with separate release/build identifiers.

The 16x16 Stopwatch animation was revalidated against an original-device reference video before release and required no further geometry change.
