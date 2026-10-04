# Testing and Qualification

## Automated gate

From the repository root:

```bash
python3 tests/run_tests.py
bash -n update_idotmatrix_emulator.sh
```

The release archive must not contain `.pio`, `.pytest_cache`, `__pycache__`, `.pyc`, generated firmware images, or a local `src/IDotMatrixUserConfig.h`.

## PlatformIO build gate

Primary publication target:

```bash
pio run -e waveshare_s3_rgbmatrix_64x64
```

Full checked-in compile matrix:

```bash
pio run -e waveshare_s3_rgbmatrix_16x16
pio run -e waveshare_s3_rgbmatrix_32x32
pio run -e waveshare_s3_rgbmatrix_64x64
pio run -e matrixportal_s3_hub75_64
pio run -e matrixportal_s3_hub75_64_icm20689
pio run -e esp32c3_ws2812_16
pio run -e ios_compat_esp32_ws2812_32
```

The iOS profile is diagnostic rather than a main physical-release target, but compiling it protects the checked-in compatibility branch from source regressions.

## Waveshare physical smoke gate

1. Confirm BLE discovery and connection from the official app.
2. Confirm the connection notification sound.
3. Run Countdown and confirm the completion trill.
4. Exercise Program/Schedule notification.
5. Exercise a repeating Alarm and verify stop behavior.
6. Confirm mixed PNG/GIF/TEXT Carousel playback, including TEXT returning to the next slot.
7. Send complete Carousel banks consecutively. Every bank must reach commit/become usable and there must be no reboot or `nimble_host` stack-canary.
8. While Preset/Default playback is active, send a new Carousel bank. After commit/settle, confirm the new Carousel starts automatically and Preset/Default no longer owns the display.
9. Include a mixed PNG/GIF/TEXT bank so all persistent receive types exercise the PSRAM-buffered path.
10. Interrupt a Carousel replacement before commit and confirm the previous complete bank is recovered after reboot.
11. Interrupt a Preset replacement by disconnecting BLE and confirm the previous Preset resumes intact.
12. Short-press BOOT and confirm software reboot.
13. Hold BOOT >=2 seconds and confirm OTA mode starts only when intentionally requested.

## Recorded hardware qualification

The 0.6.0 development cycle produced explicit hardware PASS evidence for:

- Waveshare native HUB75 bring-up;
- logical 16/32/64 scaling;
- OTA success and interrupted-upload recovery;
- GIF staging/cache/prefetch;
- Carousel transactional recovery;
- Preset disconnect rollback/resume;
- static PNG Device Assets and mixed PNG/GIF/TEXT playback;
- three consecutive complete Carousel replacements with commit/playback after each and no reboot, Guru Meditation or `nimble_host` stack-canary;
- Device Assets upload from an active Preset/Default state is an explicit final gate: after commit/settle the first valid Carousel slot must take display ownership automatically;
- BOOT short reboot / long OTA behavior;
- ES8311/I2S speaker notifications.

## Publication rule

Do not change qualified runtime behavior during release packaging. Tag the final tree as `v0.6.0` after the release workstation build gate succeeds.
