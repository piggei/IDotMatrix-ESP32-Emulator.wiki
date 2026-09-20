# Orientation Sensor

Release 0.5.1 adds hardware-qualified automatic display orientation on the Adafruit MatrixPortal ESP32-S3 using its onboard LIS3DH accelerometer.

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

## Future backends

MPU-6050 / GY-521 support is planned under `IDOTMATRIX_ACCEL_DRIVER_MPU6050` but is **not implemented or qualified in 0.5.1**. A future backend should feed the same normalized coordinate convention and reuse the common orientation engine unchanged.
