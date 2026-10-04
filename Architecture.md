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
        +--> deferred storage publication
        |
        v
LittleFS authoritative media
        |
        +--> optional PSRAM GIF staging/cache/prefetch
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

Only one visible mode should own the framebuffer at a time. Representative modes include Solid, live image, Graffiti, GIF, TEXT, effects, Audio/Rhythm, Clock, Countdown, Stopwatch, Scoreboard, Carousel and Preset.

Autonomous players are stopped or suspended when another mode takes ownership.

## Logical/physical separation

Protocol geometry is expressed in the logical iDotMatrix canvas. The final output stage adapts it to the attached hardware:

- direct copy when sizes match;
- nearest-neighbor upscaling;
- box-average downscaling;
- orientation transforms after logical rendering.

This allows one physical 64x64 Waveshare panel to expose 16x16, 32x32 or 64x64 logical identities.

## Persistence model

- Device Assets / Carousel: persistent and transactionally replaceable;
- Alarm and Program/Schedule metadata/media: persistent where documented by emulator policy;
- Preset/Default: intentionally volatile across reboot but invocation-atomic during replacement;
- live display state: runtime;
- software time: runtime unless backed by an enabled RTC;
- DS3231 time: persistent when the backend is enabled and valid.

## BLE callback safety boundary

The `nimble_host` callback is kept as small as practical. Filesystem-heavy final publication is deferred to `loopTask`. This boundary was introduced after stack-canary failures during repeated media replacement and is part of the qualified Waveshare architecture.

## PSRAM policy

Waveshare uses PSRAM as an optimization layer for compressed GIF sources and temporary static-image receive buffers. LittleFS remains authoritative. If PSRAM staging/cache/prefetch guards fail, the media path falls back to the filesystem.

## Audio separation

Audio/Rhythm visualization traffic is protocol input data and remains separate from notification output. Notification output can use a GPIO buzzer or the Waveshare ES8311/I2S synthesized backend.

## Release metadata

RC1 embeds:

```text
IDOTMATRIX_FW=0.6.0-rc.1
```

The internal numeric build is diagnostic only and is not encoded into the app-facing Device Info version fields.
