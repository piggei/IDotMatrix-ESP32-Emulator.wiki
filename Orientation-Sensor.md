# Orientation Sensor

Automatic display orientation is hardware-qualified on the Adafruit MatrixPortal ESP32-S3 using its onboard LIS3DH and on the tested ESP32-C3 shared-I2C configuration using an external ICM-20689. MPU-6050 support is implemented through the same MPU-family backend but remains unqualified.

## Architecture

The sensor subsystem is intentionally generic:

```text
IDOTMATRIX_ACCEL_DRIVER_<CHIP>
        |
        v
normalized X/Y/Z acceleration
        |
        v
common orientation engine
        |
        +-- dominant gravity axis
        +-- hysteresis
        +-- stability timer
        +-- mount compensation
        |
        v
final logical-framebuffer -> physical-output rotation
```

Drivers only initialize the sensor, acquire raw measurements and normalize X/Y/Z. The common layer owns orientation classification, stability and display rotation. Individual renderers are not modified, so Clock, TEXT, GIF, Carousel, Preset, Audio/Rhythm, timers and static images inherit the same rotation behavior.

## MatrixPortal S3 / LIS3DH

The hardware-qualified clockwise mapping is:

```text
0 deg   -> +Y
90 deg  -> +X
180 deg -> -Y
270 deg -> -X
```

The complete measured sequence is:

```text
+Y -> +X -> -Y -> -X -> +Y
```

The validated parameters are approximately:

```text
sampling interval  100 ms
stability time      600 ms
minimum axis        0.55 g
hysteresis          0.12 g
```

When the panel is too flat for a reliable X/Y dominant axis, the engine preserves the last stable orientation.

## Sensor mounting compensation

Custom boards or external sensors can compensate for a planar mounting offset at compile time:

```ini
-DIDOTMATRIX_ACCEL_MOUNT_ROTATION=0
```

Supported values are `0`, `90`, `180` and `270` degrees clockwise. Invalid values are rejected at compile time. The MatrixPortal S3 profile uses `0`.

## Interaction with app-controlled flip

Automatic orientation and the BLE 180-degree flip command are separate transforms. Automatic orientation compensates the physical panel orientation; the app-controlled flip remains available independently.

## ICM-20689 external backend

The `IDOTMATRIX_ACCEL_DRIVER_ICM20689` backend is now **hardware-qualified on ESP32-C3 with the I2C bus shared with the gesture sensor**. It uses the same register path originally ported from the working WLED implementation.

The backend:

- auto-probes I2C `0x68` and `0x69` when `IDOTMATRIX_ACCEL_I2C_ADDRESS=0`;
- requires `WHO_AM_I=0x98`;
- configures 50 Hz sampling and +/-2 g acceleration;
- configures the ICM-20689 accelerometer DLPF through register `0x1D`;
- verifies critical configuration registers after initialization;
- returns normalized X/Y/Z acceleration in `g`.

A MatrixPortal external-sensor profile is also available:

```text
matrixportal_s3_hub75_64_icm20689
```

This profile selects the ICM-20689 and auto-probes `0x68/0x69`; that specific MatrixPortal/external-ICM combination is not separately qualified. Verbose/XYZ diagnostics are opt-in.

## MPU-6050 compatibility path

The shared driver also implements `IDOTMATRIX_ACCEL_DRIVER_MPU6050` for devices reporting `WHO_AM_I=0x68/0x69`. This path is implemented but not yet hardware-qualified.

## External I2C pins

If board defaults are not suitable, define both `IDOTMATRIX_I2C_SDA_PIN` and `IDOTMATRIX_I2C_SCL_PIN`. Defining only one is rejected at compile time.

## Local hardware configuration

Copy `src/IDotMatrixUserConfig.example.h` to `src/IDotMatrixUserConfig.h` in the source repository. The local file can define the accelerometer backend, SDA/SCL pins, sensor I2C address and mount rotation.

Explicit local values take precedence over PlatformIO `IDOTMATRIX_DEFAULT_*` profile values. The local file is ignored by Git and preserved by the repository update helper. See [[Hardware Configuration]].


## Optional qualification diagnostics

The detailed probe/configuration report is retained but disabled by default. Set `IDOTMATRIX_ORIENTATION_DIAGNOSTICS=1` to report independent `0x68`/`0x69` probe results, ACK state, `WHO_AM_I`, backend match, active address and configuration result.

When enabled, the summary is printed again near the end of `setup()` for ESP32-C3 native USB/CDC visibility. Continuous XYZ logging remains separately opt-in through `IDOTMATRIX_ORIENTATION_SAMPLE_DIAGNOSTICS`.
