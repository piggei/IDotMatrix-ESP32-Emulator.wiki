# LED Matrices

Matrix panels are documented separately from controller boards. A panel being listed here does not mean that it has been tested with every controller.

For complete tested combinations, see [[Tested Combinations]].

---

## 64x64 RGB HUB75 panel

> **Project status:** Qualified display class on the current 0.9 platform

**Photo**  
_Add a photograph of the exact 64x64 HUB75 panel used for qualification._

### Qualified panel characteristics

The physical panel used during the 0.9 development/qualification is a 64x64 HUB75 RGB panel.

| Item | Value |
|---|---|
| Resolution | 64 x 64 |
| Interface | HUB75 RGB |
| Driver model | WLED native HUB75 backend |
| Logical iDotMatrix profiles exercised | 16x16, 32x32, 64x64 |
| 16 -> 64 mapping | 4x nearest-neighbour upscale |
| 32 -> 64 mapping | 2x nearest-neighbour upscale |
| 64 -> 64 mapping | Native |
| Status | Qualified with MatrixPortal S3 |

If the exact panel vendor, pitch, scan mode and electrical ratings are known, record them here for the particular panel revision rather than assuming that every 64x64 HUB75 panel is electrically identical.

---

## 32x32 RGB matrix

> **Project status:** Simulated / physical validation pending

**Photo**  
_Add an image once an exact panel is selected and physically tested._

### Current project status

The 32x32 logical rendering path is implemented and has been exercised through the 64x64 output scaler. A dedicated physical 32x32 panel has not yet received the same qualification level as the 64x64 target.

When a physical panel is tested, record:

- exact panel/vendor;
- interface;
- pitch;
- scan mode;
- voltage/current requirements;
- WLED mapping;
- tested controller;
- results for TEXT/GIF/Clock/Carousel/Preset.

---

## 16x16 digital matrix

> **Project status:** Qualified legacy display class

**Photo**  
_Add a photograph of the exact 16x16 matrix used with the ESP32/C3 qualification hardware._

### Main characteristics

| Item | Value |
|---|---|
| Resolution | 16 x 16 |
| Project role | Original / legacy iDotMatrix-compatible display size |
| Logical profile | 16x16 |
| Status | Qualified on the legacy ESP32 and ESP32-C3 paths |

The exact electrical interface, LED type and wiring should be documented per physical panel rather than inferred from resolution alone.

---

## Adding a new matrix

A useful matrix entry should include:

1. photograph;
2. vendor/product code if known;
3. physical resolution;
4. interface (HUB75, addressable digital LEDs, etc.);
5. pixel pitch and dimensions;
6. scan mode for HUB75 panels;
7. voltage/current requirements;
8. WLED output backend;
9. tested controllers;
10. iDotMatrix logical profiles tested;
11. visual/mapping issues, if any.

Please report new panels through [[Hardware Compatibility Report]].
