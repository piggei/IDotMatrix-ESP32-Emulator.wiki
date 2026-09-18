# Development History

This Wiki focuses on public release milestones rather than internal development builds.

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
