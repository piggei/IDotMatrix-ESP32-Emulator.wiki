# Peripherals

Optional peripherals are separate from the core BLE/display compatibility layer.

## DS3231 RTC

The physically tested RTC board is a combined **DS3231 + AT24C32** module. See [[Hardware Modules]] for the supplied photos and board-specific vendor notes. The firmware currently uses only the DS3231 RTC portion; the AT24C32 EEPROM is not used.


The DS3231 is a hardware-qualified persistent time source. The ESP32-C3 reference profile enables the RTC at address `0x68` on the shared I2C bus, with SDA on GPIO1 and SCL on GPIO2.

The firmware initializes `Wire` once and the RTC driver reuses that bus directly; it does not call `Wire.begin()` internally. This allows the RTC to coexist with the gesture sensor and an external accelerometer on the same physical bus, subject to normal I2C address rules.

A DS3231 is accepted as a valid clock source only when its stored date/time is valid and the oscillator-stop flag is clear. If power-loss/oscillator-stop is detected, the RTC is ignored until the official app sends a valid time-sync command. With BLE-to-RTC synchronization enabled, that command writes the DS3231 and clears the invalid condition. If the RTC is unavailable, the firmware retries it every 60 seconds by default and can recover it without rebooting. A valid RTC also seeds the software clock, providing a fallback during a later temporary I2C failure.

A stored Carousel has boot priority; valid RTC starts Clock only when no Carousel can start and supplies time for Clock, Alarm, Program/Schedule and ECO timing after MCU reboot. This persistent RTC behavior is an emulator extension; the original 64x64 unit used as a protocol reference did not retain valid time across power loss.

Clock appearance is persisted separately in NVS. Style, 12/24-hour mode, date visibility and RGB text colour are restored before the boot policy renders the RTC-backed Clock, so RTC-backed Clock fallback preserves both time and presentation.

DS3231 uses fixed address `0x68`. An ICM-20689/MPU-family accelerometer sharing the bus must therefore use `0x69`; the firmware rejects an explicit conflicting accelerometer `0x68` configuration.

## Buzzer

The physically tested buzzer board is the three-wire S9012-based module marked `low level trigger`. See [[Hardware Modules]] for the supplied reference photo and seller specifications.


Both active and passive buzzer backends are available. The physically qualified ESP32-C3 configuration is a three-wire transistor-driven passive module on GPIO3 at 2000 Hz, marked `low level trigger`.

- **Active**: intended for self-oscillating buzzer modules and driven with a static GPIO level.
- **Passive**: driven by the ESP32 LEDC peripheral with a hardware-generated 50% square wave.

The ESP32-C3 16x16 reference profile defaults to a passive buzzer module on **GPIO3 at 2000 Hz** with low-level triggering. The qualified wiring powers the module from 3.3 V and uses VCC, GND and I/O; GPIO3 is held HIGH while silent so the onboard transistor is off, and LEDC supplies the square wave during sound. Alarm, Program/Schedule, Countdown completion and BLE connection feedback can be enabled independently. The existing non-blocking cadence is retained, so BLE and display rendering continue normally while sound is generated.

Local overrides are available for buzzer type, GPIO, frequency, active polarity and each notification policy through `IDotMatrixUserConfig.h`. Selecting `IDOTMATRIX_BUZZER_NONE` disables the profile defaults.

Electrical drive requirements depend on the buzzer module. Do not assume a GPIO can safely drive a 5 V buzzer directly; use an appropriate transistor/MOSFET stage when required.

The emulator intentionally differs from the original hardware in some sound policies. See [[Original Hardware Reference]].

## MatrixPortal S3 accelerometer

The MatrixPortal S3 contains an onboard LIS3DH accelerometer.

Release 0.5.1 uses this LIS3DH for hardware-qualified automatic orientation. Sensor-specific acquisition is separated from the common orientation engine, and rotation is applied only at the final logical-framebuffer to physical-output mapping stage. `IDOTMATRIX_ACCEL_MOUNT_ROTATION=0|90|180|270` compensates for planar sensor mounting on custom hardware.

The external ICM-20689 backend is hardware-qualified on the tested ESP32-C3 shared-I2C configuration. The MPU-6050 compatibility path is implemented but remains unqualified. See [[Orientation Sensor]].

## Audio input hardware

No microphone is required for the emulator's Audio/Rhythm display modes. The official app sends already-derived LEVEL or FFT visualization data over BLE.

See [[Audio and Rhythm]].

The passive trigger polarity can be overridden with `IDOTMATRIX_BUZZER_PASSIVE_TRIGGER_LOW` in `IDotMatrixUserConfig.h`; direct passive buzzers normally use `0`, while low-level-trigger transistor modules use `1`.
