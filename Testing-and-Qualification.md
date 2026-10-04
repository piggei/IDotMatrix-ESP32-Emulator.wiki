# Testing and Qualification

## RC1 automated gate

From the repository root:

```bash
python3 tests/run_tests.py
bash -n update_idotmatrix_emulator.sh
```

The final RC1 audit reports **143/143 host regression tests passing** on the supplied source tree.

The release archive must not contain `.pio`, `.pytest_cache`, `__pycache__`, `.pyc`, generated firmware images, or a local `src/IDotMatrixUserConfig.h`.

## PlatformIO build gate

Primary publication target:

```bash
pio run -e waveshare_s3_rgbmatrix_64x64
```

Full checked-in compile matrix before final promotion:

```bash
pio run -e waveshare_s3_rgbmatrix_16x16
pio run -e waveshare_s3_rgbmatrix_32x32
pio run -e waveshare_s3_rgbmatrix_64x64
pio run -e matrixportal_s3_hub75_64
pio run -e matrixportal_s3_hub75_64_icm20689
pio run -e esp32c3_ws2812_16
pio run -e ios_compat_esp32_ws2812_32
```

The iOS profile is diagnostic rather than a main physical-release target, but compiling it protects the checked-in branch from source regressions.

## Waveshare physical smoke gate

1. Confirm BLE discovery and connection from the official app.
2. Confirm the connection notification sound.
3. Run Countdown and confirm the completion trill.
4. Exercise Program/Schedule notification.
5. Exercise a repeating Alarm and verify stop behavior.
6. Confirm mixed PNG/GIF/TEXT Carousel playback, including TEXT returning to the next slot.
7. Replace a Carousel repeatedly and verify there is no spontaneous reboot or `nimble_host` stack-canary.
8. Interrupt a Carousel replacement before commit and confirm the previous complete bank is recovered after reboot.
9. Interrupt a Preset replacement by disconnecting BLE and confirm the previous Preset resumes intact.
10. Short-press BOOT and confirm software reboot.
11. Hold BOOT >=2 seconds and confirm OTA mode starts only when intentionally requested.

## Hardware-qualified RC1 additions

The 0.6.0 development cycle produced explicit hardware PASS evidence for:

- Waveshare native HUB75 bring-up;
- logical 16/32/64 scaling;
- OTA success and interrupted-upload recovery;
- GIF staging/cache/prefetch;
- Carousel transactional recovery;
- Preset disconnect rollback/resume;
- static PNG Device Assets and mixed PNG/GIF/TEXT playback;
- repeated Carousel replacement with 8 KiB NimBLE stack;
- BOOT short reboot / long OTA behavior;
- ES8311/I2S speaker notifications.

## Final promotion

After automated, compile and physical gates pass:

1. change public identity `0.6.0-rc.1` → `0.6.0` only;
2. do not change qualified runtime behavior;
3. rerun automated tests;
4. rebuild the publication target;
5. tag the final tree `v0.6.0`.
