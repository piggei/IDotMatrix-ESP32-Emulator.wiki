# LED Matrices

This page catalogs display hardware independently from controller boards. A matrix appearing here does **not** imply compatibility with every controller.

For complete hardware combinations actually exercised, see [[Tested Combinations]].

---

## 64x64 RGB HUB75 panel - SMD2121 black lamps

![64x64 HUB75 SMD2121 panel, front and rear](images/hub75-64x64-smd2121.jpg)

> **Project status:** Qualified display / primary 0.9 matrix

This is the physical HUB75 panel used for the main 0.9 development and qualification work.

### Panel characteristics

| Item | Value |
|---|---|
| Resolution | 64 x 64 pixels |
| LED package | SMD2121 black lamps |
| Interface | HUB75 RGB |
| Pixel pitch | 3 mm |
| Physical size | 192 x 192 mm |
| Scan mode | 1/32 scan, constant-current drive |
| Nominal brightness | >= 600 cd/m2 |
| Viewing angle | approximately 140 degrees horizontal / 140 degrees vertical |
| Mask | No mask |
| WLED output backend | Native HUB75 backend |
| Primary tested controller | Adafruit MatrixPortal S3 |

### iDotMatrix resolution mapping

The 64x64 panel is also used to exercise lower logical iDotMatrix profiles through the normal scaling layer.

| Logical canvas | Physical output | Mapping |
|---:|---:|---|
| 16x16 | 64x64 | 4x nearest-neighbour upscale |
| 32x32 | 64x64 | 2x nearest-neighbour upscale |
| 64x64 | 64x64 | Native 1:1 |

This distinction is important: a logical 32x32 profile tested on the 64x64 panel validates the renderer/scaler path, but it is not the same as qualifying a physical 32x32 HUB75 panel.

### Power note

HUB75 panels can draw substantial current depending on brightness and displayed content. Use a properly sized 5 V supply and wiring appropriate for the panel. For larger or chained displays, do not rely on USB-C power alone.

---

## 32x32 RGB matrix

> **Project status:** Software path simulated; exact physical panel not yet qualified

The 32x32 logical rendering path is implemented and has been visually exercised through the 64x64 scaler. A dedicated physical 32x32 panel has not yet received the same qualification level as the 64x64 panel.

When one is tested, document the exact panel rather than assuming that all 32x32 HUB75 panels share the same scan mode and electrical requirements.

Record at least:

- photograph and vendor/product code;
- LED package;
- physical resolution;
- pitch and dimensions;
- scan mode;
- voltage/current requirements;
- HUB75 pin/address configuration;
- tested controller;
- WLED environment;
- results for TEXT, GIF, Clock, Alarm, Program, Preset and Carousel.

---

## 16x16 digital matrix

> **Project status:** Qualified legacy display class; exact panel entry to be completed

The 16x16 matrix is the original iDotMatrix-compatible display generation used by the legacy ESP32 and ESP32-C3 paths.

| Item | Value |
|---|---|
| Resolution | 16 x 16 |
| Logical profile | 16x16 |
| Project role | Original / legacy display generation |
| Qualified controllers | Legacy ESP32 and ESP32-C3 paths |

The exact LED technology, electrical interface and physical panel model should be added once the specific matrix used for qualification is documented.

---

## Adding a new matrix

Please report both successful and unsuccessful tests. HUB75 panels with the same nominal resolution can differ in scan mode, address-line wiring, driver ICs and power requirements.

A useful matrix entry includes:

1. front and rear photographs;
2. vendor/product code if known;
3. LED package/type;
4. physical resolution;
5. interface;
6. pixel pitch and dimensions;
7. scan mode;
8. voltage/current requirements;
9. WLED output backend;
10. controller board used;
11. logical iDotMatrix profiles tested;
12. visual, mapping, refresh or color issues.

Use [[Hardware Compatibility Report]] to submit a new result.
