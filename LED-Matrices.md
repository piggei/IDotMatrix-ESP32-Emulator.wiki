# LED Matrices

The emulator supports two physical output families: individually addressable WS2812-style matrices and HUB75 RGB panels.

## 64x64 HUB75 RGB panel

![64x64 HUB75 panel](images/hub75-64x64-smd2121.jpg)


> **Project status:** Qualified with MatrixPortal ESP32-S3

Reference characteristics used by the project:

- physical resolution: 64x64;
- interface: HUB75;
- scan: 1/32;
- supply: 5 V;
- output backend: `ESP32-HUB75-MatrixPanel-DMA`;
- native logical profile: 64x64 (`screenType=0x04`).

The emulator has separate qualified HUB75 pin mappings for MatrixPortal S3 and Waveshare ESP32-S3 RGB Matrix, selected by the build profile. Brightness is applied through the HUB75 output-enable/PWM path rather than by destructively modifying framebuffer colors.

## 16x16 WS2812 matrix

![16x16 WS2812 matrix](images/ws2812b-16x16-eco.png)


> **Project status:** Qualified with ESP32-C3

Reference project characteristics:

- physical resolution: 16x16;
- 256 individually addressable RGB LEDs;
- nominal 5 V operation;
- FastLED output backend;
- native logical profile: 16x16 (`screenType=0x01`);
- reference C3 data pin: GPIO4.

## Logical size is not physical size

The app-facing iDotMatrix profile and the connected panel dimensions are independent. A 16x16 logical profile can be upscaled to a 64x64 physical panel, and larger logical profiles can be downscaled where configured.

See [[Display and Resolution Model]].

## Power

LED matrices can draw substantial current at high brightness. The controller board should not be treated as the power source for a large panel. Use a correctly sized supply, appropriate wire gauge and a common ground between controller and matrix.


The Waveshare 64x64 physical panel is hardware-qualified with logical 16x16, 32x32 and 64x64 profiles. See [[Build Profiles]] and [[Display and Resolution Model]].
