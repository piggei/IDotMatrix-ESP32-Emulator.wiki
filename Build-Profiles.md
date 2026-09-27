# Build Profiles

PlatformIO is the recommended reproducible build system for the standalone emulator.

## Reference toolchain

```text
Arduino-ESP32  3.3.11
ESP-IDF        5.5.5
pioarduino     platform-espressif32 55.03.311
FastLED        3.10.3
AnimatedGIF    2.2.3
HUB75 DMA      pinned commit f17fb7fe9d487e9643f919eb5aeedea8d9d1f8d7
```

## `matrixportal_s3_hub75_64`

Primary qualified target.

```text
board = adafruit_matrixportal_esp32s3
logical = 64x64
physical = 64x64 HUB75
flash = 8 MB
PSRAM = 2 MB
filesystem = LittleFS
```

Important build flags include:

```text
DISPLAY_BACKEND=DISPLAY_BACKEND_HUB75
IDOTMATRIX_SCREEN_TYPE=4
PHYSICAL_MATRIX_WIDTH=64
PHYSICAL_MATRIX_HEIGHT=64
BOARD_HAS_PSRAM
```

Build:

```bash
pio run -e matrixportal_s3_hub75_64
```

## `matrixportal_s3_hub75_64_icm20689`

External ICM-20689 profile for the MatrixPortal I2C bus. The backend is qualified on ESP32-C3; this specific MatrixPortal/external-sensor combination is not separately qualified.

```text
board = adafruit_matrixportal_esp32s3
logical = 64x64
physical = 64x64 HUB75
accelerometer = external ICM-20689
I2C address = auto-probe 0x68 / 0x69
orientation diagnostics = opt-in
```

Build:

```bash
pio run -e matrixportal_s3_hub75_64_icm20689
```

This specific MatrixPortal + external-ICM combination is not yet part of the hardware-qualified set; the sensor backend itself is qualified on ESP32-C3.

## `esp32c3_ws2812_16`

Qualified native 16x16 target.

```text
board = esp32-c3-devkitm-1
logical = 16x16
physical = 16x16 WS2812
LED GPIO = 4
passive buzzer module = GPIO3 / 2000 Hz / low-level trigger (hardware-qualified)
shared I2C = SDA GPIO1 / SCL GPIO2
RTC = DS3231 / 0x68 / BLE sync enabled / 60 s recovery retry
filesystem = LittleFS
```

This environment overrides `lib_deps` and intentionally does not include the HUB75 library. The profile supplies passive-buzzer fallbacks for GPIO3, 2000 Hz and the Alarm/Countdown/Schedule/connection notification policies. The profile also supplies shared-I2C GPIO1/GPIO2, hardware-qualified DS3231 RTC and 60-second RTC recovery fallbacks. These values can be overridden in `IDotMatrixUserConfig.h`.

Build:

```bash
pio run -e esp32c3_ws2812_16
```

## `ios_compat_esp32_ws2812_32`

Diagnostic classic ESP32 profile.

```text
board = esp32dev
logical = 32x32
physical = 16x16 WS2812
GPIO = 17
IOS_HANDSHAKE_EXPERIMENT=1
```

It is not part of the main stable-release qualification.

## Default environment

The checked-in `default_envs` remains `matrixportal_s3_hub75_64`, the primary stable qualification target. Use `-e <environment>` explicitly for the external ICM-20689 profile or another target.

## MatrixPortal partition layout

The project-local 8 MB partition table provides:

| Region | Offset | Size | Purpose |
|---|---:|---:|---|
| NVS | `0x009000` | 20 KB | Preferences/NVS |
| factory app | `0x010000` | 4 MB | firmware |
| TinyUF2 reserved | `0x410000` | 1 MB | Adafruit tooling |
| data (`spiffs` subtype) | `0x510000` | 2.9375 MB | mounted by Arduino LittleFS |

The partition subtype remains `spiffs` because that is the Arduino-core convention used by `LittleFS.begin()`; PlatformIO still uses `board_build.filesystem = littlefs` for filesystem tooling.

## USB identities on MatrixPortal S3

Programming and runtime expose different USB identities. Start the PlatformIO upload directly; do not wait for the JTAG identity before invoking `pio`, because that identity appears only after the programming transition begins.

## Repository update helper

The repository includes `update_idotmatrix_emulator.sh`, which can synchronize a source archive into a local checkout, invoke the selected PlatformIO upload environment and wait for the normal runtime serial endpoint before opening the monitor.

On MatrixPortal S3 it intentionally does **not** wait for the Espressif JTAG identity before starting the upload, because that USB identity appears only after the programming transition has begun.

Before source synchronization, the helper runs the checked-in `tests/run_tests.py` regression gate. It uses only the Python standard library; `pytest` is optional and is not required in the PlatformIO Python environment.

## Local hardware override layer

Sensor-related profile flags use `IDOTMATRIX_DEFAULT_*` fallbacks. If `src/IDotMatrixUserConfig.h` is present, its explicit backend, address and mount-rotation values take precedence. SDA/SCL can also be defined there.

Create it from the tracked template:

```bash
cp src/IDotMatrixUserConfig.example.h src/IDotMatrixUserConfig.h
```

The update helper preserves this local file during source synchronization. See [[Hardware Configuration]].


## ESP32-C3 native USB serial

The `esp32c3_ws2812_16` profile defines:

```text
ARDUINO_USB_MODE=1
ARDUINO_USB_CDC_ON_BOOT=1
```

This routes Arduino `Serial` diagnostics to the ESP32-C3 native USB CDC/JTAG connection.
