# Supported Hardware

Hardware support is tracked by **evidence level**, not only by whether a firmware image compiles.

## Status definitions

| Status | Meaning |
|---|---|
| **Qualified** | Extensively tested on real hardware and used as a release qualification target. |
| **Validated** | Core functionality has been tested successfully on real hardware. |
| **Simulated** | The logical profile/path has been exercised without dedicated physical hardware of that exact size. |
| **Experimental** | A build profile exists or the hardware is expected to work, but project-level hardware validation is incomplete. |
| **Unsupported** | Known to be incompatible or intentionally outside the supported architecture. |

## Current hardware matrix

| Controller / board | Display | Logical profiles | WLED base | Status | Notes |
|---|---|---|---|---|---|
| **Adafruit MatrixPortal ESP32-S3** | Native HUB75 RGB 64x64 | 16x16, 32x32, 64x64 | WLED 0.17.0-devV5, qualification commit `06ae26db67107cb3f6a3d107a92340035991a063` | **Qualified** | Primary 0.9 target; PSRAM; native HUB75; automatic logical-to-physical scaling. |
| **ESP32-C3 4 MB** | 16x16 digital matrix | 16x16 | WLED commit `d55037f7510541eddc390c8f3d01afc5787aa44a` | **Qualified (legacy)** | Shared-RMT / IDF5 path; 0.8.2 qualification baseline retained. |
| **Classic ESP32** | 16x16 digital matrix | 16x16 | WLED 16.0.1 | **Qualified (legacy)** | I2S LED output path; no PSRAM required. |
| **MatrixPortal ESP32-S3** | Native HUB75 RGB 64x64 | logical 32x32 -> physical 64x64 | same 0.9 baseline | **Validated** | Automatic 2x nearest-neighbour upscale. |
| **MatrixPortal ESP32-S3** | Native HUB75 RGB 64x64 | logical 16x16 -> physical 64x64 | same 0.9 baseline | **Validated** | Automatic 4x nearest-neighbour upscale. |
| Hardware with physical 32x32 panel | 32x32 | 16x16 / 32x32 | profile-dependent | **Simulated / pending physical validation** | 32x32 logical rendering has been exercised through the 64x64 scaler. |
| Generic WLED HUB75 targets | HUB75 | up to 64x64 | profile-dependent | **Experimental** | Use the WLED environment matching the actual controller/pinout. |

## Important hardware rules

The iDotMatrix logical screen size and the physical WLED matrix size are separate concepts. A logical 16x16, 32x32 or 64x64 iDotMatrix profile can be scaled to a different supported physical matrix size by the 0.9 rendering path.

For HUB75 hardware, **WLED owns the physical panel configuration and pinout**. Do not choose a build environment only because its flash or PSRAM size looks compatible: start from the WLED board/environment designed for the actual controller.

## Help us expand this table

If you use the Usermod on hardware that is not listed above, or on a listed board/display combination that has not yet been physically qualified, **please report your results**.

We are especially interested in both successful and unsuccessful tests. A failure report is just as useful as a success report because it helps identify controller, memory, pinout, BLE, filesystem or rendering limitations.

Please open an issue in the project repository and include the information from [[Hardware Compatibility Report]]. At minimum, report:

- controller/board model;
- MCU;
- flash size;
- PSRAM type and size, if present;
- display technology and exact resolution;
- WLED version and commit SHA;
- PlatformIO environment/profile used;
- iDotMatrix logical profile;
- whether BLE connection worked;
- whether static images, GIF, TEXT, Clock, Preset and Carousel worked;
- any reboot, watchdog, memory, filesystem, colour, mapping or timing problems;
- whether you consider the setup fully working or only partially compatible.

Reports with exact build information and reproducible observations can be used to promote hardware from **Experimental** to **Validated** and eventually **Qualified**.

## What “fully supported” means

For a new hardware combination to be considered fully supported, the project normally expects successful tests covering:

- boot and WLED operation;
- BLE advertising and application connection;
- logical/physical matrix mapping;
- static RGB/image output;
- GIF playback;
- TEXT at the sizes supported by that logical profile;
- Clock and timer rendering;
- Alarm and Program/Schedule;
- Preset and Carousel;
- reset and reboot behavior;
- repeated uploads;
- extended soak operation without watchdog resets or sustained memory failures.
