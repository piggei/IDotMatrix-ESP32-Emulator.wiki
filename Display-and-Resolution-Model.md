# Display and Resolution Model

The emulator deliberately separates the **logical iDotMatrix display profile** from the **physical LED panel** attached to the ESP32.

## Logical profiles

The official app-facing profiles currently implemented are:

| Screen type | Logical size |
|---:|---:|
| `0x01` | 16x16 |
| `0x03` | 32x32 |
| `0x04` | 64x64 |

The logical size controls protocol-facing coordinates, image dimensions, text layout and renderer geometry.

## Physical output families

The current firmware supports:

- WS2812/FastLED output;
- HUB75 DMA output on the ESP32-S3 reference target.

## Scaling

The final output stage performs one of three operations:

```text
logical framebuffer
        |
        +--> same dimensions --------> direct copy
        +--> smaller than physical --> nearest-neighbor upscaling
        +--> larger than physical --> box-average downscaling
        |
        v
physical output
```

This architecture prevents protocol parsing and individual visual features from needing to know how the final LEDs are wired.

## Why this matters

A 16x16 app profile can be displayed on a 64x64 HUB75 panel without rewriting each effect. Conversely, larger logical content can be reduced for a smaller test panel.

The strongest release qualification covers native 64x64 on HUB75 and native 16x16 on WS2812. Other combinations are supported by the architecture but are not all separately hardware-qualified.

## Rotation

The protocol exposes a 180-degree flip function, which is implemented by the emulator.

Automatic orientation is hardware-qualified through the MatrixPortal S3 onboard LIS3DH and through the external ICM-20689 on the tested ESP32-C3 shared-I2C configuration. The orientation engine classifies the stable gravity direction and applies rotation only at the final logical-to-physical output mapping stage, so individual renderers remain unchanged. The app-controlled 180-degree flip remains a separate transform. See [[Orientation Sensor]].

## Brightness

WS2812 and HUB75 use backend-appropriate brightness handling. On HUB75, brightness is applied through the output-enable/PWM path instead of permanently scaling stored framebuffer RGB values.
