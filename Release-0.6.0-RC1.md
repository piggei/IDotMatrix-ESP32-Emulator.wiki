# Release 0.6.0 RC1

`0.6.0-rc.1` is the first publication candidate for the 0.6.0 line. It consolidates the already-qualified protocol, display, storage, OTA, PSRAM and Waveshare audio work into a release candidate without intentionally adding experimental runtime behavior.

Public firmware signature:

```text
IDOTMATRIX_FW=0.6.0-rc.1
```

## Main additions

### Waveshare ESP32-S3 RGB Matrix

- ESP32-S3-N32R16, 32 MB flash, 16 MB PSRAM.
- Physical 64x64 HUB75 output.
- Logical 16x16, 32x32 and 64x64 profiles.
- WLED-qualified HUB75 mapping and board/toolchain baseline.
- NimBLE-Arduino 2.5.1 on this target only.
- 8 KiB NimBLE host-task stack after repeated-Carousel stress qualification.

### Media pipeline

- Whole compressed GIF staging in PSRAM with a 2 MiB cap and 4 MiB reserve.
- 1 MiB persistent compressed-source GIF cache, 512 KiB per entry, up to 12 entries.
- One-item Carousel GIF prefetch.
- Crash-recoverable Carousel bank replacement with boot rollback after interrupted updates.
- Invocation-atomic volatile Preset/Default replacement.
- Static Device Assets type `0x02` support for exact RGB24 and the app-observed PNG form.
- Mixed PNG/GIF/TEXT Carousel playback.
- 8-second bank settle window, chosen after a valid official-app push showed an inter-item pause of about 3.8 seconds.

### OTA maintenance

- Two 3 MiB application slots.
- 25.875 MiB LittleFS partition.
- 64 KiB coredump partition.
- Wi-Fi disabled in normal operation.
- Short BOOT/GPIO0 press after startup: software reboot.
- BOOT hold for at least two seconds: temporary maintenance AP and HTTP firmware upload.
- Interrupted OTA upload preserves the previously selected firmware.

### Waveshare notification audio

The on-board ES8311 path is supported without WAV/PCM assets. Notification tones are synthesized at runtime using the same non-blocking event state machine as the buzzer backend.

Qualified 64x64 mapping:

```text
ES8311 address  0x18
I2C1 SDA/SCL    GPIO47 / GPIO48
I2S1 MCLK       GPIO12
I2S1 BCLK       GPIO43
I2S1 WS/LRCK    GPIO38
I2S1 DOUT       GPIO21
PA enable       GPIO11
sample format   48 kHz / 16-bit stereo
codec volume    100% default
```

Hardware-qualified notification paths: BLE connection, Countdown completion, Program/Schedule and repeating Alarm.

## Preserved functionality

RC1 retains Clock, TEXT, images/GIFs, Graffiti, Preset, Alarm, Program/Schedule, Countdown, Stopwatch, Scoreboard, Audio/Rhythm visualization, DS3231 RTC, GPIO buzzer and orientation behavior from the previously qualified standalone line.

## Deliberate exclusions

The RC does not claim:

- password SET/VERIFY runtime completion;
- complete iOS/RCSP compatibility;
- automatic post-boot rollback after a fully written but non-bootable OTA image;
- qualification of the exact supplied GY-521 / MPU-6050 module;
- qualification of MatrixPortal plus external ICM-20689 as a combination;
- Waveshare PCF85063, QMI8658, SHTC3 or MicroSD support.

## Before final 0.6.0

Run the complete gate in [[Testing and Qualification]]. Final promotion should change only the public version from `0.6.0-rc.1` to `0.6.0`, without changing qualified runtime behavior.
