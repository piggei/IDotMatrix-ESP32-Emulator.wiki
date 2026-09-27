# Testing and Qualification

Release `0.5.2 / Build 190` is the current stable baseline.

## Hardware-qualified targets

### MatrixPortal ESP32-S3 + 64x64 HUB75

Validated with the official iDotMatrix app across representative BLE control, storage and display paths.

### ESP32-C3 + 16x16 WS2812

Validated for the native 16x16 profile and WS2812 output path. The 0.5.2 line additionally qualifies:

- three-wire passive low-level-trigger buzzer module on GPIO3 using the LEDC backend, with HIGH idle level;
- DS3231 RTC on the shared GPIO1/GPIO2 bus with battery-backed retention, BLE writeback and Clock fallback at cold boot when no persisted Carousel starts;
- Clock presentation persistence across a full power cycle;
- external ICM-20689 automatic orientation on the tested shared-I2C configuration.

The DS3231 + gesture-sensor and ICM-20689 + gesture-sensor shared-bus configurations were exercised separately. Simultaneous DS3231 + MPU-family operation requires the accelerometer at `0x69`; this three-device combination is not separately claimed as qualified.

## Functional qualification

The release carries forward the qualified runtime paths from 0.5.1:

- BLE advertising/services and Device Info;
- time synchronization;
- screen power and brightness;
- app-controlled 180-degree rotation;
- LIS3DH automatic orientation at 0/90/180/270 degrees on MatrixPortal S3;
- Clock, Countdown, Stopwatch and Scoreboard;
- TEXT rendering and motion modes;
- Solid, live Graffiti/DIY, hardware-confirmed 64x64 full-raster Graffiti, static images and GIFs;
- persistent Device Assets Carousel;
- volatile Preset/Default playback;
- Alarm and Program/Schedule multipart media transfers;
- LEVEL and FFT Audio/Rhythm effects;
- dedicated audio stream framing;
- recovery from Audio/Rhythm to normal FA02 commands;
- TEXT/Preset/Carousel ownership isolation;
- LittleFS-backed media behavior.

## 0.5.2 qualification additions

### ICM-20689 orientation backend

The ICM-20689 backend is hardware-qualified on ESP32-C3 with the I2C bus shared with the gesture sensor. The MatrixPortal external-ICM profile remains a separate, unqualified board/sensor combination. MPU-6050 remains implemented but unqualified.

### Passive buzzer

The qualified ESP32-C3 module is a low-level-trigger transistor board. The current firmware holds GPIO3 HIGH while silent and uses LEDC at 2000 Hz only during audible output. This avoids DC bias/heating at rest.

The ESP32-C3 passive-buzzer configuration on GPIO3 at 2000 Hz is physically qualified. The backend uses LEDC hardware tone generation and keeps BLE/display processing non-blocking.

### DS3231 RTC and Clock persistence

The ESP32-C3 reference assembly has qualified RTC detection, battery-backed retained time, app time-sync writeback and reboot/cold-boot Clock fallback when no persisted Carousel starts. Alarm/Schedule continue to use the common time-source abstraction. When an enabled RTC is unavailable, the firmware retries every 60 seconds by default; a BLE time sync can request an immediate retry, a recovered invalid RTC can be synchronized from software time, and a valid RTC seeds the software clock for temporary I2C-failure fallback.

The last app-selected Clock style, 12/24-hour mode, date visibility and RGB color are stored in NVS and loaded before the boot display policy. A power-cycle test with non-default style/color and 24-hour mode has been exercised successfully on the qualified hardware baseline.

## Explicit exclusions

The following are outside the 0.5.2 release scope:

- complete iOS/RCSP compatibility on the diagnostic classic ESP32 path;
- password SET/VERIFY;
- GY-521 / MPU-6050 hardware qualification;
- MatrixPortal + external ICM-20689 qualification;
- additional RTC backends;
- exhaustive qualification of every logical/physical scaling combination.

## Packaging policy

The source package contains no `.pio` output, cache directory, local `IDotMatrixUserConfig.h`, temporary diagnostics or generated firmware binary. Public documentation is maintained in English and current release/build identifiers are `0.5.2 / Build 190`.

## Build verification

The ESP32-C3 on-device smoke tests listed below have been completed. A clean PlatformIO build of every published environment remains the recommended source-to-binary verification step; the packaging environment used for this source release does not provide PlatformIO and therefore does not claim a fresh four-environment build.

## Exact module references

See [[Hardware Modules]] for the photographed peripheral boards and their evidence-based qualification state.

## ESP32-C3 qualification update

The following behaviors have now been confirmed on the physical ESP32-C3 reference build:

- passive three-wire low-level-trigger buzzer on GPIO3, powered at 3.3 V: correct sound output and no appreciable idle heating with the HIGH-idle correction;
- Alarm operation after app disconnect and board reset;
- Program/Schedule operation after app disconnect and board reset;
- persisted Carousel has boot priority over the RTC Clock; removing the Carousel restores RTC Clock boot;
- Countdown completion buzzer and BLE connection beep;
- DS3231 hot recovery after temporary unavailability;
- no persisted Carousel plus unavailable RTC boots with the display off.

These results complete the 0.5.2 ESP32-C3 qualification set for the documented reference configuration.
