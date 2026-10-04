# Protocol Reference

This Wiki page summarizes the protocol areas implemented by **iDotMatrix ESP32 Emulator 0.6.0-rc.1**. The repository `PROTOCOL.md` remains the detailed capture-driven reference.

The project distinguishes between:

- directly captured original-device behavior;
- behavior observed from the official app against the emulator;
- emulator policy introduced for robustness or hardware integration.

## Device information

Request:

```text
04 00 01 80
```

Response shape:

```text
09 00 01 80 RELEASE_MAJOR RELEASE_MINOR 01 SCREEN_TYPE 00
```

Implemented `SCREEN_TYPE` values:

```text
01 = 16x16
03 = 32x32
04 = 64x64
```

RC1 runtime signature:

```text
IDOTMATRIX_FW=0.6.0-rc.1
```

The internal build number is not part of the app-facing Device Info version fields.

## Main implemented command families

- time synchronization;
- screen power / brightness / ECO;
- app-controlled 180-degree flip;
- Clock;
- Countdown / Stopwatch / Scoreboard;
- Solid and procedural effects;
- TEXT;
- GIF/image media;
- Graffiti/DIY, including the dedicated full-raster transport observed on original 64x64 hardware;
- Device Assets / Carousel;
- Preset / Default;
- Alarm;
- Program / Schedule;
- Audio/Rhythm LEVEL and FFT streams.

## Common Bulk media

The normal Bulk family carries GIF, static image and TEXT objects with total-size and CRC32 metadata.

Current media interpretation:

| Type | RC1 meaning |
| ---: | --- |
| `0x01` | GIF |
| `0x02` | static IMAGE container: exact logical RGB24 or PNG |
| `0x03` | TEXT |

The official app was captured sending a static 64x64 Device Assets entry as:

```text
type       0x02
imageIndex 0
timeSign   5
total      11296
payload    PNG
IHDR       64x64, 8-bit RGBA
```

This finding explains why treating every type-2 object as raw RGB was incorrect.

## Device Assets / Carousel

- persistent 12-slot bank, slot indices `0..11`;
- per-slot dwell metadata;
- GIF, static IMAGE and observed TEXT content;
- whole-bank transactional replacement;
- boot rollback if replacement is interrupted before commit;
- 8-second idle settle window because no explicit end-of-bank frame has been observed and a valid app push showed a multi-second inter-item gap.

The settle timeout is emulator policy, not a decoded protocol field.

## Preset / Default

Preset uses volatile slots `14..19`. Replacement is invocation-atomic in RC1: candidate files are staged, validated and published only when the activation command arrives. BLE disconnect can discard the candidate and resume the previous active bank.

## Graffiti

The project implements both ordinary coordinate/pixel DIY traffic and the original-hardware-confirmed full-raster 64x64 transfer. The full-raster path is kept separate from normal Bulk framing.

## Alarm and Program/Schedule

Large media can span multiple logical FA02 packets. The implementation keeps transaction identity and CRC validation across chunks and defers filesystem-heavy final publication when required for task-stack safety.

Schedule PNG decoding supports the captured 8-bit non-interlaced RGB/RGBA form and uses heap-allocated miniz inflater state to avoid large loop-task stack consumption.

## Confidence rule

Do not infer original-hardware semantics solely from emulator policy. Where the exact meaning of a field remains unresolved, raw captures and direct original-device evidence take precedence.

See [[BLE Protocol Overview]], [[Original Hardware Reference]], [[Media Storage]] and [[0.6.0 Engineering Notes]].
