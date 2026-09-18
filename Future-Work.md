# Future Work

Release 0.5.0 is feature-complete for its qualified targets. The items below are non-blocking research or possible future extensions.

## Automatic rotation

Evaluate the MatrixPortal S3 onboard LIS3DH accelerometer for smartphone-style automatic display rotation.

A future implementation should operate at the final framebuffer/physical mapping stage so existing Clock, TEXT, GIF, Carousel, Preset and Audio renderers do not need separate rotation logic.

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
- revisit PSRAM placement only if a real future workload requires it.

## Documentation discipline

- keep public documentation in English;
- keep release and build identifiers separate;
- preserve raw captures as evidence;
- distinguish original-device observations, emulator policy and inference.
