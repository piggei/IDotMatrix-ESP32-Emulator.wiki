# Future Work

Release `0.5.2 / Build 190` is the current stable baseline. The items below are non-blocking research or possible future extensions.

## Additional orientation sensors

The common automatic-orientation engine, MatrixPortal S3 LIS3DH backend and the tested ESP32-C3 / ICM-20689 shared-I2C path are hardware-qualified. The MPU-6050 compatibility path remains implemented but unqualified. Future sensors should reuse the same normalized X/Y/Z interface, stability logic and `IDOTMATRIX_ACCEL_MOUNT_ROTATION` compensation.

## iOS compatibility research

Continue the isolated classic ESP32 RCSP/handshake investigation only with stronger evidence. If the official iOS app still produces no AE01/RCSP traffic, prefer a BLE capture from an original iDotMatrix connected to an iPhone over further blind probing.

## Password protocol

Password support remains intentionally disabled until the complete SET/VERIFY transaction and enforcement semantics are established by direct evidence.

## Original hardware research

Useful future work includes:

- PCB/enclosure photographs and component identification;
- exact dimensions and power-path documentation;
- additional reset-persistence tests;
- more original-device captures for 64-pixel TEXT variants;
- more precise sound timing where strict behavioral fidelity is useful.

## Additional hardware

- qualify more logical/physical scaling combinations;
- validate additional ESP32 boards and panels;
- qualify additional ICM-20689 board/wiring combinations only where they materially differ from the tested ESP32-C3 shared-I2C setup;
- evaluate additional RTC backends only when real hardware is available; keep the qualified DS3231 path stable;
- qualify the supplied GY-521 / MPU-6050 candidate by confirming its runtime `WHO_AM_I` and exercising the implemented MPU-6050 path;
- add additional sensor backends through the existing abstraction.
- revisit PSRAM placement only if a real future workload requires it.

## Documentation discipline

- keep public documentation in English;
- keep release and build identifiers separate;
- preserve raw captures as evidence;
- distinguish original-device observations, emulator policy and inference.
