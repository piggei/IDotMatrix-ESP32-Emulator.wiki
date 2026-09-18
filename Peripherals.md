# Peripherals

Optional peripherals are separate from the core BLE/display compatibility layer.

## DS3231 RTC

The source supports optional DS3231 RTC integration.

The RTC is not required for normal operation because the official app can synchronize time over BLE. When RTC support is compiled in, a device reporting `lostPower()` is not accepted as a trustworthy clock source until BLE synchronization updates it.

The original 64x64 iDotMatrix used as a reference does not appear to retain valid clock time across power loss, so RTC support is an emulator extension rather than a claim about the original device.

## Buzzer

Alarm, Program/Schedule and optional completion feedback can use a buzzer output in emulator policy.

Electrical drive requirements depend on the buzzer module. Do not assume a GPIO can safely drive a 5 V buzzer directly; use an appropriate transistor/MOSFET stage when required.

The emulator intentionally differs from the original hardware in some sound policies. See [[Original Hardware Reference]].

## MatrixPortal S3 accelerometer

The MatrixPortal S3 contains an onboard LIS3DH accelerometer.

Release 0.5.0 does not consume accelerometer data. Automatic orientation/rotation based on gravity is deferred to a future release so that the 0.5.0 renderer and hardware qualification remain frozen.

## Audio input hardware

No microphone is required for the emulator's Audio/Rhythm display modes. The official app sends already-derived LEVEL or FFT visualization data over BLE.

See [[Audio and Rhythm]].
