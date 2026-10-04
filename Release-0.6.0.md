# Release 0.6.0

`0.6.0` is the stable release of the Waveshare expansion and media-hardening cycle.

Firmware signature:

```text
IDOTMATRIX_FW=0.6.0
```

## Main additions

- Waveshare ESP32-S3 RGB Matrix support with 32 MB flash and 16 MB PSRAM.
- Logical 16x16, 32x32 and 64x64 profiles on one physical 64x64 HUB75 panel.
- Dual-slot, physically triggered maintenance OTA.
- BOOT short press for software reboot; BOOT hold >=2 seconds for OTA maintenance mode.
- Guarded whole-GIF PSRAM staging.
- Bounded compressed GIF source cache.
- One-item Carousel look-ahead prefetch.
- Crash-recoverable transactional Carousel bank replacement.
- Invocation-atomic Preset/Default replacement.
- Static Device Assets images using RGB24 or PNG.
- Mixed PNG/GIF/TEXT Carousel playback.
- Automatic display-ownership transfer from active Preset/Default to the newly committed Carousel after a Device Assets upload.
- PSRAM-buffered persistent Carousel receive on Waveshare so LittleFS publication runs on `loopTask`, not `nimble_host`.
- 8 KiB Waveshare NimBLE host-task stack retained as additional headroom.
- Synthesized ES8311/I2S notification audio with no WAV/PCM assets.

## Carousel qualification

The final receive path was stress-tested with three consecutive complete Carousel replacements. Each bank reached commit and became usable; no spontaneous reboot, Guru Meditation or `nimble_host` stack-canary occurred. Static PNG playback and following GIF playback were also observed after commit. Device Assets bank setup also establishes Carousel view intent so the completed bank can take display ownership from Preset/Default without relying on a second Assets-view command.

## Waveshare notification audio

- ES8311 control on I2C1, address `0x18`, SDA47/SCL48.
- I2S1 TX at 48 kHz, 16-bit stereo.
- MCLK12, BCLK43, WS/LRCK38, DOUT21, PA GPIO11.
- 2 kHz square wave synthesized at runtime.
- Default codec volume 100%, configurable at compile time.
- Hardware-qualified event paths: BLE connection, Countdown, Program/Schedule and repeating Alarm.

## Preserved functionality

The release retains Clock, TEXT, images/GIFs, Graffiti, Preset, Alarm, Program/Schedule, Countdown, Stopwatch, Scoreboard, Audio/Rhythm visualization, DS3231 RTC, GPIO buzzer and orientation behavior from the previously qualified standalone line.

## Deliberate exclusions

The following remain outside the 0.6.0 scope:

- password SET/VERIFY runtime support;
- complete iOS/RCSP compatibility;
- automatic rollback after a fully written but non-bootable OTA image;
- exact supplied GY-521 / MPU-6050 board qualification;
- MatrixPortal with external ICM-20689 qualification;
- Waveshare on-board PCF85063, QMI8658, SHTC3 and MicroSD support.

See [[0.6.0 Engineering Notes]] for the problems discovered during qualification and the final design decisions, and [[Testing and Qualification]] for the release gates.
