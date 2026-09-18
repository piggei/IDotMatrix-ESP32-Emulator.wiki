# Controller Boards

This page describes controller boards independently from the LED matrix connected to them.

The support level shown here refers to the board itself. For complete tested board + display combinations, see [[Tested Combinations]].

---

## Adafruit MatrixPortal S3

> **Project status:** Qualified controller / primary 0.9 platform

**Photo**  
_Add an official or project photograph of the exact MatrixPortal S3 revision used for qualification._

### Main characteristics

| Item | Value |
|---|---|
| MCU | ESP32-S3 |
| Flash | 8 MB on the qualified board |
| PSRAM | 2 MB on the qualified board |
| Wireless | 2.4 GHz Wi-Fi + Bluetooth LE |
| Matrix interface | Native HUB75 connector / MatrixPortal pinout |
| Primary WLED use | Native HUB75 backend |
| Qualified WLED baseline | WLED 0.17.0-devV5, commit `06ae26db67107cb3f6a3d107a92340035991a063` |
| Project role | Primary controller for the 0.9 hardware generation |

### iDotMatrix notes

- Preferred platform for native 64x64 HUB75 output.
- PSRAM is used by the large GIF/TEXT paths when available.
- Logical 16x16, 32x32 and 64x64 iDotMatrix profiles can be mapped to the physical WLED matrix.
- The 0.9 profile retains the upstream MatrixPortal WLED OTA/partition policy.

See [[Build Profiles]] for the exact environment.

---

## ESP32-C3 4 MB reference target

> **Project status:** Qualified legacy controller

**Photo**  
_Add the photograph of the exact ESP32-C3 development board used in the project once its board model / PCB revision is recorded._

The current repository documents a qualified **ESP32-C3 4 MB** path, but the carrier-board model is not encoded in the project metadata. The MCU/profile must therefore not be confused with a claim that every ESP32-C3 development board has the same pinout.

### Main characteristics

| Item | Value |
|---|---|
| MCU | ESP32-C3 |
| Flash | 4 MB on the qualified target |
| PSRAM | Not required by the qualified 16x16 path |
| Wireless | 2.4 GHz Wi-Fi + Bluetooth LE |
| WLED output path | Shared-RMT / IDF5 qualified path |
| Qualified WLED baseline | commit `d55037f7510541eddc390c8f3d01afc5787aa44a` |
| Project role | Legacy 16x16 hardware line |

### iDotMatrix notes

- Hardware-qualified with the 16x16 logical/display generation.
- An optional AudioReactive build profile is available.
- A directly driven 5 V active buzzer was found too weak on the tested C3 GPIO path; use an external transistor/MOSFET driver when required.

---

## Classic ESP32 4 MB

> **Project status:** Qualified legacy controller

**Photo**  
_Add the exact board photograph when the carrier-board model used for historical qualification is documented._

### Main characteristics

| Item | Value |
|---|---|
| MCU | ESP32 |
| Flash | 4 MB qualification baseline |
| PSRAM | Not required by the qualified path |
| Wireless | 2.4 GHz Wi-Fi + Bluetooth |
| WLED baseline | WLED 16.0.1 historical qualification |
| Project role | Original / legacy 16x16 WLED target |

### iDotMatrix notes

This remains a historical supported baseline. New 0.9 development is centered on ESP32-S3/MatrixPortal hardware.

---

## Heltec boards

> **Project status:** Model-specific entry pending

**Photo**  
_Add the exact Heltec board photograph after the model is identified._

Heltec produces multiple ESP32-family boards with substantially different:

- MCU generations;
- flash / PSRAM configurations;
- onboard displays;
- GPIO assignments;
- USB interfaces;
- power circuitry.

For that reason, the Wiki must **not** describe “Heltec” as one generic supported board.

When a Heltec target is added, create a dedicated subsection using the exact commercial model and, when relevant, hardware revision. Record:

- exact model;
- MCU;
- flash / PSRAM;
- WLED environment used;
- matrix interface/pinout;
- BLE result;
- display result;
- any board-specific limitations.

Community tests are welcome; see [[Hardware Compatibility Report]].

---

## Adding a new board

Please do not add only a chip family name such as “ESP32-S3”. Whenever possible identify the actual development board or controller PCB.

A useful board entry contains:

1. exact product/model name;
2. photo or official product image;
3. MCU;
4. flash;
5. PSRAM;
6. wireless features;
7. matrix/output connectors;
8. relevant GPIO/power constraints;
9. WLED profile/environment;
10. iDotMatrix support status;
11. link to one or more entries in [[Tested Combinations]].
