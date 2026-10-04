# Peripherals

## RTC

DS3231 is the current hardware-qualified external RTC backend. On the ESP32-C3 reference profile it shares SDA GPIO1 / SCL GPIO2, uses fixed address `0x68`, accepts BLE time writeback and retries detection at runtime.

The Waveshare on-board PCF85063 is deliberately **not** enabled or claimed in 0.6.0.

## Orientation sensors

- MatrixPortal on-board LIS3DH: hardware-qualified.
- External ICM-20689 backend: hardware-qualified on ESP32-C3.
- MPU-6050-compatible path: implemented; exact supplied GY-521 module still awaiting physical qualification.
- Waveshare on-board QMI8658: deferred.

See [[Orientation Sensor]].

## Buzzer

Active and passive GPIO backends are supported. The ESP32-C3 reference profile qualifies a passive three-wire low-level-trigger module on GPIO3 at 2000 Hz.

## Waveshare speaker

The on-board ES8311 + amplifier path is hardware-qualified for synthesized notification audio. See [[Notification Audio]].

## Deferred Waveshare peripherals

The following onboard devices are outside the 0.6.0 scope:

- PCF85063 RTC;
- QMI8658 IMU;
- SHTC3 temperature/humidity sensor;
- MicroSD.

They are intentionally not enabled merely because the board contains them.
