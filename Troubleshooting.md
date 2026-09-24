# Troubleshooting

## The official app does not find the emulator

Check:

- that the firmware booted without an early exception;
- BLE advertising is active;
- the intended PlatformIO environment was actually flashed;
- another phone is not already connected;
- the board has not remained in programming/JTAG mode after upload.

## The app connects but the matrix stays black

Check:

- `screenOn` state and brightness;
- physical panel power;
- correct backend/profile build;
- MatrixPortal HUB75 pin mapping or WS2812 data pin;
- logical profile versus expected app content;
- whether a GIF/media transfer failed CRC or filesystem publication.

Start with a Solid command before testing complex media.

## MatrixPortal upload/monitor confusion

Programming and runtime use different USB identities. Run:

```bash
pio run -e matrixportal_s3_hub75_64 -t upload
```

first, then wait for the normal Adafruit runtime serial endpoint before opening the monitor.

## ESP32-C3 tries to compile HUB75/Adafruit_GFX

Use the supplied `esp32c3_ws2812_16` environment. It intentionally overrides `lib_deps` and excludes `ESP32-HUB75-MatrixPanel-DMA`.

## FFT effect freezes the device

This was a historical transport bug fixed before 0.5.0. Release 0.5.1 retains the dedicated 21-byte FFT stream assembler that preserves partial next frames across BLE writes.

If the problem occurs on 0.5.1, confirm the embedded signature:

```text
IDOTMATRIX_FW=0.5.1-B172
```

and capture raw FA02 serial diagnostics.

## Live TEXT is replaced after a few seconds

Release 0.5.1 retains the ownership rule that stops active Preset playback and cancels active/pending Carousel playback when live TEXT takes ownership. If TEXT is still overwritten, verify that build 172 is actually running and capture the mode/packet sequence.

## GIF upload fails

Check:

- free LittleFS space;
- declared payload size;
- CRC32;
- logical GIF dimensions;
- that an empty filesystem image was not accidentally uploaded;
- serial logs for media abort or storage errors.

## Stored Carousel disappeared

A device-state reset intentionally removes emulator-owned Carousel content. A normal reboot should preserve it.

## Preset disappeared after reboot

Expected. Preset/Default is intentionally volatile and is not restored after reboot/reset.

## Clock time is wrong after power cycle

Without optional RTC support, the emulator relies on BLE time synchronization, matching the broad behavior observed on the original 64x64 unit.

## Colors or orientation are wrong

Verify the physical panel mapping and the app-controlled 180-degree flip setting. On MatrixPortal S3, also check LIS3DH initialization and `IDOTMATRIX_ACCEL_MOUNT_ROTATION`. Release 0.5.1 applies automatic orientation only at the final output mapping stage; see [[Orientation Sensor]].

## RTC / shared-I2C conflict

The DS3231 backend uses fixed address `0x68`. If an ICM-20689/MPU-family sensor is physically strapped to `0x68` on the same GPIO1/GPIO2 bus, both devices cannot coexist. Move the accelerometer to `0x69` (AD0 high where supported) or remove one of the conflicting devices. Address auto-probe tries `0x69` first when the DS3231 backend is enabled.
