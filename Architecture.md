# Architecture

The emulator is a standalone firmware project. It does not depend on WLED at runtime.

## Main data path

```text
Official iDotMatrix app
        |
        v
BLE GATT server
        |
        v
protocol / packet dispatch
        |
        +--> device state
        +--> media assembly + CRC32
        +--> automation state
        +--> LittleFS persistence
        |
        v
display-mode ownership
        |
        v
logical framebuffer (16 / 32 / 64)
        |
        v
orientation / scaler / physical mapping
        |
        +--> FastLED / WS2812
        +--> HUB75 DMA
```

## Display ownership

Only one display mode should own the visible framebuffer at a time. Representative modes include:

- Solid;
- RAW/image;
- Graffiti;
- GIF;
- TEXT;
- procedural effects;
- Audio/Rhythm;
- Clock;
- Countdown;
- Stopwatch;
- Scoreboard;
- Carousel;
- Preset.

Entering a new live mode stops autonomous players that would otherwise continue repainting the display.

## Logical/physical separation

All feature geometry is authored against the logical iDotMatrix canvas. The final output stage is responsible for orientation and adaptation to the physical matrix. This keeps protocol behavior independent from whether the hardware is 16x16 WS2812 or 64x64 HUB75.

## Persistence model

- Device Assets Carousel — persistent;
- Alarm/Program media and metadata — persistent where implemented by emulator policy;
- Preset/Default — volatile;
- live display state — runtime;
- time — volatile after BLE synchronization unless the optional DS3231 backend is enabled; a valid RTC persists time across MCU reboot.

## Media safety

The firmware uses temporary/staging paths and CRC32 validation for media transactions so invalid or incomplete content is not silently promoted to the active asset.

## Audio transport separation

LEVEL/FFT traffic has its own fixed-frame stream assembler. Ordinary FA02 packets keep their LE16 length-based assembler. Keeping these paths separate is a deliberate architectural rule, not merely a parser optimization.

## Release metadata

The firmware embeds both release and build:

```text
IDOTMATRIX_FW=0.5.2-rc.4-B186
```

The release identifies the public version while the build identifies the exact source state.
