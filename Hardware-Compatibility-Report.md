# Hardware Compatibility Report

Thank you for testing iDotMatrix WLED Usermod on additional hardware.

Please open an issue in the project repository and copy the template below. Reports are welcome even when the result is **not successful**.

```text
Title: Hardware compatibility report — <board> / <display>

Usermod release:
Usermod build (if applicable):

Board/controller:
MCU:
Flash size:
PSRAM type/size:

Display type:
Physical resolution:
Panel/controller model (if known):
Wiring/pinout profile:

WLED version:
WLED commit SHA:
PlatformIO environment:
PlatformIO override/profile:

Configured iDotMatrix logical size: 16x16 / 32x32 / 64x64

BLE advertising: PASS / FAIL
Official app connection: PASS / FAIL
Power/brightness: PASS / FAIL / NOT TESTED
Clock: PASS / FAIL / NOT TESTED
Countdown/stopwatch/scoreboard: PASS / FAIL / NOT TESTED
Static image: PASS / FAIL / NOT TESTED
GIF: PASS / FAIL / NOT TESTED
TEXT 16: PASS / FAIL / NOT TESTED
TEXT 32: PASS / FAIL / NOT TESTED
TEXT 64: PASS / FAIL / NOT TESTED
Alarm: PASS / FAIL / NOT TESTED
Program/Schedule: PASS / FAIL / NOT TESTED
Preset: PASS / FAIL / NOT TESTED
Carousel: PASS / FAIL / NOT TESTED
Reset: PASS / FAIL / NOT TESTED
Reboot/reconnect: PASS / FAIL / NOT TESTED
Soak test: PASS / FAIL / NOT TESTED

WLED native effects still work: YES / NO

Problems observed:
<describe symptoms, logs and reproducible steps>

Additional notes:
<heap/PSRAM observations, unusual configuration, photos, logs, etc.>

Overall result:
FULLY WORKING / PARTIALLY WORKING / NOT WORKING
```

## Useful evidence

When possible, attach:

- the complete PlatformIO environment name;
- relevant build log lines showing flash/RAM/PSRAM configuration;
- serial logs around failures;
- WLED `/json/info` diagnostics;
- screenshots or short videos for mapping/rendering issues;
- the exact sequence needed to reproduce a problem.

Please do not report only “works” without the WLED commit and hardware details: future WLED revisions can change framework, Usermod inheritance, partitioning and output backends.
