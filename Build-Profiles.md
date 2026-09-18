# Build Profiles

Build profiles combine two independent choices:

1. the maximum logical iDotMatrix/media profile compiled into the Usermod;
2. the actual WLED hardware environment controlling MCU, flash, PSRAM and physical output.

## Primary 0.9 profile

```text
Override: platformio_override.ini.matrixportal-s3-hub75
Environment: adafruit_matrixportal_esp32s3_idotmatrix_64x64
Logical profiles: 16x16, 32x32, 64x64
Physical output: WLED native HUB75
```

Qualified WLED baseline:

```text
WLED 0.17.0-devV5
06ae26db67107cb3f6a3d107a92340035991a063
```

The MatrixPortal profile deliberately inherits `${common.default_usermods}` from that pinned qualification baseline and then adds iDotMatrix. Therefore WLED commit pinning is part of build reproducibility.

## Legacy qualified profiles

### Classic ESP32 / 16x16

- WLED 16.0.1
- Arduino 2.0.17 / ESP-IDF 4.4.7 class baseline
- I2S LED output path
- NimBLE 1.4.3
- single-app/no-OTA partition policy in supplied overrides

### ESP32-C3 / 16x16

```text
WLED commit: d55037f7510541eddc390c8f3d01afc5787aa44a
Environment: esp32c3dev_idotmatrix_16x16
```

- IDF5/shared-RMT path
- NimBLE 2.x
- 4 MB target used for qualification
- optional AudioReactive-specific profile available

## Generic media profiles

The repository also contains 16x16/32x32/64x64-capable overrides used for testing or additional hardware. Availability of a profile does not automatically mean the corresponding board/display combination is qualified.

## OTA policy

The policies intentionally differ:

- legacy classic/C3 release profiles use single-application/no-OTA layouts;
- the 0.9 MatrixPortal profile retains upstream WLED partitioning and OTA behavior from the pinned qualification commit.

## Reproducibility rule

When reporting or qualifying hardware, always record:

- Usermod release/build;
- WLED version and full commit SHA;
- exact PlatformIO environment;
- override file;
- board/flash/PSRAM details.

See [[Hardware Compatibility Report]].
