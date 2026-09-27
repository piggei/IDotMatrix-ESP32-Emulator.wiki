## 0.5.2 / Build 190

Stable tooling/package correction that supersedes Build 189. Firmware runtime behavior is unchanged apart from the build identifier.

- Stable 0.5.2 release identity: `IDOTMATRIX_FW=0.5.2-B190`.
- Repository update tests now run through the checked-in standard-library-only `tests/run_tests.py` runner.
- `pytest` is no longer required in the PlatformIO Python environment.
- Regression coverage locks the dependency-free updater behavior.
- Complete controller, matrix and peripheral image catalog preserved.

## 0.5.2 / Build 189

Stable release promoted from the hardware-smoke-tested Build 188 baseline. Runtime behavior is unchanged from Build 188 apart from the release/build identity. Current documentation is consolidated around the stable release, while the release-candidate and development chronology remains below for historical traceability.

- Stable 0.5.2 release identity: `IDOTMATRIX_FW=0.5.2-B189`.
- External-audit code/documentation findings completed before promotion.
- ESP32-C3 post-hardening smoke tests passed for TEXT, Alarm, Carousel and Clock.
- Complete controller, matrix and peripheral image catalog preserved.

# Release Candidate History

## 0.5.2-rc.5 / Build 188

Hardening candidate following RC4/B187.

- Fixed the malformed-TEXT minimum-length out-of-bounds read.
- Replaced the software fallback clock `millis()` epoch with a 64-bit ESP timer timebase.
- Added explicit `IDOTMATRIX_ACCEL_DRIVER_NONE` profile override.
- Pinned Adafruit LIS3DH to version 1.3.0.
- Hardened repository update/build cache handling and added host regression coverage.
- Closed the passive low-trigger buzzer electrical-idle qualification on ESP32-C3: correct operation and no idle heating.
- Confirmed Alarm and Program/Schedule persistence after app disconnect/reset, Carousel-first boot, Countdown and connection buzzer behavior, RTC hot recovery, and screen-off fallback without Carousel/RTC.
- Preserved all controller, matrix and peripheral reference images.

# Development History

## 0.5.2-rc.4 / Build 187

Build 187 corrects RC4 packaging/documentation only. It restores the controller-board and LED-matrix reference photographs accidentally omitted from Build 186 while retaining the new peripheral-module catalog. Runtime behavior is unchanged apart from the build signature.

## 0.5.2-rc.4 / Build 186

- Documentation-focused release candidate built on the RC3/B185 runtime.
- Added exact reference photos and a hardware-module catalog for the qualified passive low-level-trigger buzzer and DS3231 + AT24C32 board.
- Added the vendor-described GY-521 / MPU-6050 module as an implemented but not yet hardware-qualified orientation candidate.
- Clarified that runtime `WHO_AM_I` is authoritative for MPU-6050 vs ICM-20689 identification.
- No intended runtime behavior change beyond the release/build signature.

## 0.5.2-rc.3 / Build 185

- Added configurable passive-buzzer trigger polarity.
- The qualified ESP32-C3 three-wire module is explicitly configured as **low level trigger** on GPIO3 at 2000 Hz.
- Silent passive output now uses the module inactive level; for the C3 reference module GPIO3 is held HIGH so its transistor and buzzer are not DC-biased at rest.
- Existing notification cadence and LEDC tone generation are unchanged.
- RTC, Carousel boot priority, Clock persistence, BLE, Graffiti, media, Audio/Rhythm and orientation behavior are unchanged from RC2.

## 0.5.2-rc.2 / Build 184

RC2 corrects the boot-display selection order discovered during RC1 validation: a valid persisted Device Assets/Carousel now resumes before the optional RTC-backed Clock. With no stored Carousel, a valid RTC starts Clock; otherwise the screen remains off. No other runtime behavior is intentionally changed from RC1/B183.

## 0.5.2-rc.1 / Build 183

First release candidate for the 0.5.2 line. It promotes the hardware-tested Build 182 baseline without new user-facing features, consolidates current documentation, updates the release-validation gate and removes temporary per-build note/audit files from the public source package.

## Build 182 — Clock presentation persistence fix

- persists Clock style, 12/24-hour mode, date visibility and RGB text colour in NVS;
- loads Clock presentation before RTC boot rendering;
- coalesces repeated app Clock commands with a one-second deferred save;
- retains Build 181 RTC recovery, USB, BLE, buzzer, orientation and protocol behavior unchanged.

Status: **replacement pre-RC baseline for the final `0.5.2-rc.1` physical regression.**

## Build 181 — pre-RC consolidation and RTC recovery

- records DS3231 hardware qualification on ESP32-C3 shared GPIO1/GPIO2 I2C;
- validates battery-backed retention, BLE writeback and cold boot directly into Clock;
- retries an unavailable configured RTC every 60 seconds by default and requests an immediate retry after BLE time sync;
- automatically writes synchronized software time to a recovered invalid RTC;
- reduces temporary Build 180 serial diagnostics to one startup summary;
- removes deprecated manual `BLE2902` descriptors under Arduino-ESP32 3.3.11/NimBLE;
- audits documentation in preparation for `0.5.2-rc.1`.

Status: **candidate baseline for `0.5.2-rc.1` after final physical regression.**

## Build 180 — ESP32-C3 USB serial / RTC boot diagnostics

- enabled native USB CDC/JTAG routing for `Serial` in the C3 PlatformIO profile;
- added late repeated startup summaries for RTC readiness, validity and boot display selection;
- documented the Arduino IDE distinction: PlatformIO hardware defaults are not inherited outside PlatformIO;
- left DS3231 register access and boot policy unchanged.

# Development History

## 0.5.2-dev / Build 179

Build 179 is a narrow compile-fix successor to Build 178. It closes the RTC preprocessor conditional correctly and adds a regression check for balanced `#if/#endif` directives. No intended runtime behavior changed. DS3231 physical qualification was still pending at that build and was completed later in Build 181.

## 0.5.2-dev / Build 178

- added direct DS3231 RTC support on the shared I2C bus;
- ESP32-C3 profile defaults to SDA GPIO1 / SCL GPIO2 and DS3231 address `0x68`;
- valid RTC time survives MCU reboot and can drive Clock, Alarm, Schedule and ECO timing without BLE when no stored Carousel takes boot-display priority;
- invalid/lost-power RTC state is repaired by the normal app time-sync command;
- direct register access avoids hidden `Wire.begin()` calls from third-party RTC abstractions;
- MPU-family auto-probe prefers `0x69` when DS3231 is enabled and explicit `0x68` conflicts are rejected.

Status at Build 178: **implemented and statically validated; physical DS3231 emulator qualification pending at that time.** Qualification was completed in Build 181.

## 0.5.2-dev / Build 177

- added generic `NONE` / `ACTIVE` / `PASSIVE` buzzer backends;
- passive buzzer generation uses the ESP32 LEDC hardware peripheral;
- the ESP32-C3 16x16 profile defaults to a passive buzzer on GPIO3 at 2000 Hz;
- buzzer type, pin, frequency, polarity and per-event policies can be overridden in `IDotMatrixUserConfig.h`;
- BLE, display, media and orientation behavior remain unchanged.

Status: **passive buzzer subsequently hardware-qualified on ESP32-C3 GPIO3.**

## 0.5.2-dev / Build 176

- records successful ICM-20689 qualification on ESP32-C3 with a shared I2C bus;
- returns verbose sensor diagnostics to opt-in operation while keeping one concise initialization error on failure;
- keeps ICM-20689 register programming, auto-probe and orientation behavior unchanged from the physically successful Build 175 test;
- aligns repository/Wiki qualification status;
- keeps MPU-6050 implemented but unqualified.

Status: **ICM-20689 hardware-qualified on the tested ESP32-C3 shared-I2C configuration.**

## 0.5.2-dev / Build 175

- added repeatable ICM-20689 / MPU-family probe diagnostics for ESP32-C3 qualification;
- records `0x68` and `0x69` ACK, `WHO_AM_I`, backend match and configuration state separately;
- repeats the orientation summary near the end of `setup()` so late USB/CDC monitor attachment does not hide the early probe;
- exposes one-shot and continuous orientation diagnostics through the local hardware configuration template;
- no intended changes to I2C initialization, accelerometer register programming, orientation classification, BLE, Graffiti, media, audio or display rendering.

Status at creation: **diagnostic qualification build**. Subsequent physical testing succeeded; Build 176 records the ICM-20689 qualification result.

## 0.5.2-dev / Build 174

Local hardware-configuration build for external orientation-sensor qualification.

- added optional `src/IDotMatrixUserConfig.h` based on a tracked example template;
- local configuration can select accelerometer backend, SDA/SCL pins, sensor address and mount rotation;
- PlatformIO sensor settings now act as `IDOTMATRIX_DEFAULT_*` fallbacks;
- repository update helper preserves the local hardware file across `rsync --delete`;
- no intended runtime changes to the Build 173 sensor driver or existing BLE/display paths.

## 0.5.2-dev / Build 173

First hardware-compatibility build after the 0.5.1 release.

- added external ICM-20689 support (`WHO_AM_I=0x98`);
- added shared MPU-6050 compatibility code (`WHO_AM_I=0x68/0x69`);
- added I2C address auto-probe and optional SDA/SCL pin overrides;
- added a dedicated MatrixPortal ICM-20689 qualification profile;
- preserved the qualified LIS3DH/common-orientation behavior and all BLE/display paths.

At Build 173, ICM-20689 and MPU-6050 were implemented but not yet hardware-qualified. ICM-20689 was subsequently qualified on ESP32-C3 and is recorded in Build 176; MPU-6050 remains unqualified.

This Wiki focuses on public release milestones rather than internal development builds.

## 0.5.1 / Build 172

Focused release extending the qualified 0.5.0 baseline.

Major additions:

- hardware-qualified MatrixPortal S3 LIS3DH automatic orientation;
- generic `IDOTMATRIX_ACCEL_MOUNT_ROTATION=0|90|180|270` sensor mounting compensation;
- original-hardware reconstruction of the 64x64 Graffiti full-raster transport from Android Bluetooth HCI evidence;
- dedicated 9-byte Graffiti type-`0x00` receiver using three 4096-byte RGB chunks for the captured 64x64 case;
- original-device ACK semantics (`0x02` while incomplete, `0x01` when complete);
- strict isolation of Graffiti type `0x00` from normal 16-byte GIF/RAW/TEXT Bulk `0x01..0x03`;
- release documentation and PlatformIO defaults aligned with the primary MatrixPortal 64x64 target.

At the 0.5.1 release boundary the external MPU-family backend was still planned; Build 173 implements it for ICM-20689 qualification and MPU-6050 compatibility testing.

## 0.4.0 / Build 118

Previous stable standalone emulator release.

It established the original WS2812-focused baseline before the large-display, multipart-media, Preset and MatrixPortal/HUB75 work included in 0.5.0.

## 0.5.0 / Build 162

First consolidated stable release of the current multi-target emulator architecture.

Major additions and qualifications include:

- MatrixPortal ESP32-S3 + 64x64 HUB75 support;
- ESP32-C3 + 16x16 WS2812 qualification;
- logical 16x16, 32x32 and 64x64 profiles;
- resolution-independent physical scaling;
- 16/32/64-pixel TEXT support and multiline static layouts;
- persistent mixed-content Device Assets Carousel;
- volatile Preset/Default bank;
- multipart Alarm and Program/Schedule transfers with CRC32;
- updated Clock, Countdown, Stopwatch and Scoreboard rendering;
- five LEVEL and five FFT Audio/Rhythm effects;
- dedicated audio stream framing;
- explicit TEXT/Preset/Carousel display ownership;
- LittleFS-backed media storage and transactional publication paths;
- cleaned release documentation with separate release/build identifiers.

The 16x16 Stopwatch animation was revalidated against an original-device reference video before release and required no further geometry change.
