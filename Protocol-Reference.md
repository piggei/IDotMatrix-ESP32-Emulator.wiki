# Protocol Reference

This page summarizes the protocol subset implemented by **iDotMatrix ESP32 Emulator 0.5.2-rc.4**. It documents confirmed behavior and explicit emulator policy; it does not claim that every command of every original iDotMatrix model is known.

For uncertain fields, original-device observations and raw captures take precedence over interpretation.

## Device information

Request:

```text
04 00 01 80
```

Example response shape:

```text
09 00 01 80 RELEASE_MAJOR RELEASE_MINOR 01 SCREEN_TYPE 00
```

Implemented `SCREEN_TYPE` values:

- `01` = 16x16
- `03` = 32x32
- `04` = 64x64

The emulator's internal build number is not encoded in this app-facing Device Info packet. The exact firmware state is instead exposed by the source/runtime signature, for example:

```text
IDOTMATRIX_FW=0.5.2-rc.4-B186
```

## Time synchronization

```text
0B 00 01 80 YEAR MONTH DAY DOW HOUR MINUTE SECOND
```

ACK:

```text
05 00 01 80 01
```

The software clock remains valid while the emulator remains powered. The emulator can also persist time through a hardware-qualified DS3231 RTC. A valid app time-sync updates both the volatile software clock and, by default, the DS3231; RTC persistence is an emulator extension rather than original 64x64 behavior.

## Screen power

```text
05 00 07 01 STATE
```

- `00` = off
- non-zero = on

ACK:

```text
05 00 07 01 01
```

## Brightness

```text
05 00 04 80 PERCENT
```

The emulator clamps brightness to `0..100` and applies it through the selected physical backend. The configured value is stored through the emulator settings path.

## Power saving / ECO

```text
0A 00 02 80 ENABLE SH SM EH EM REDUCTION
```

Implemented interpretation:

| Field | Meaning |
|---|---|
| `ENABLE` | enable flag |
| `SH:SM` | start time |
| `EH:EM` | end time |
| `REDUCTION` | brightness reduction percentage |

The emulator supports intervals that cross midnight and validates the configured time fields before publishing a new ECO state. The once-per-second reevaluation used to make static content react at interval boundaries is emulator policy, not an observed protocol timing requirement.

ACK:

```text
05 00 04 80 01
```

## 180-degree flip

```text
05 00 06 80 STATE
```

`00` disables the flip; any non-zero value enables it. This app-controlled transform is independent from the LIS3DH automatic-orientation layer added in 0.5.1.

## Full-screen RGB

```text
07 00 02 02 RED GREEN BLUE
```

RGB channels are 8-bit.

## Standalone procedural effects

```text
LENlo LENhi 03 02 EFFECT SPEED COUNT [R G B]...
```

The emulator renders the app-visible procedural effects locally. Effect speed and palette values are carried by the BLE packet and interpreted by the standalone renderer.

## Graffiti / DIY

Enter/exit:

```text
05 00 04 01 STATE
```

Pixel update:

```text
LENlo LENhi 05 01 UNKNOWN R G B X0 Y0 X1 Y1 ...
```

The byte at offset 4 remains semantically unresolved in current project documentation.

Coordinates are interpreted in the active logical profile, so the valid range is profile-dependent rather than always `0..15`.

## Clock

```text
08 00 06 01 FLAGS RED GREEN BLUE
```

Observed/implemented flag interpretation:

- `FLAGS & 0x3F` = clock style
- `FLAGS & 0x40` = 24-hour mode
- `FLAGS & 0x80` = date enabled

ACK:

```text
05 00 06 01 01
```

On the 64x64 logical profile, selected clock styles use native combined time/date compositions rather than simply scaling a 16x16 drawing.

## Countdown

```text
07 00 08 80 MODE MINUTES SECONDS
```

Modes:

- `0` = reset/stop
- `1` = start/restart
- `2` = pause
- `3` = resume

Completion notification:

```text
05 00 08 80 03
```

The emulator's completion sound policy is not identical to the original 64x64 device and should be treated as emulator behavior.

## Stopwatch

The stopwatch uses the captured `09/80` command family and maintains start/pause/resume state independently from display ownership.

The 16x16 artwork uses an eight-frame animation and was revalidated against an original-device reference video before the 0.5.0 release.

## Scoreboard

The current renderer uses two three-digit rows with leading zeroes:

```text
AAA

BBB
```

The app command family carries the two score values; rendering is local to the emulator.

### 64x64 full-raster Graffiti - ORIGINAL HARDWARE CONFIRMED

An Android Bluetooth HCI snoop captured against an original 64x64 iDotMatrix confirms a second Graffiti transport for complete RGB rasters. It is **not** the normal 16-byte Bulk format. Each logical packet uses a 9-byte header followed by RGB bytes:

```text
packet 1: 09 10 00 00 00 00 30 00 00 + 4096 RGB bytes -> 05 00 00 00 02
packet 2: 09 10 00 00 02 00 30 00 00 + 4096 RGB bytes -> 05 00 00 00 02
packet 3: 09 10 00 00 02 00 30 00 00 + 4096 RGB bytes -> 05 00 00 00 01
```

Confirmed interpretation:

- bytes 0..1: logical packet length (`4105`);
- byte 2: dedicated Graffiti type `0x00`;
- byte 4: marker `0x00` for the first packet, `0x02` for continuation packets;
- bytes 5..8: total raster size, little-endian (`12288` for 64x64 RGB);
- byte 9 onward: RGB payload (`4096` bytes per captured packet);
- ACK status `0x02`: more raster bytes required;
- ACK status `0x01`: complete raster accepted.

No CRC32 field is present in this 9-byte header. The emulator keeps this receiver state completely separate from normal Bulk, and publishes the framebuffer only after all expected RGB bytes have been received.

## Common bulk media header

The common bulk-media header is 16 bytes:

| Offset | Size | Field |
|---:|---:|---|
| 0 | 2 | packet length, little-endian |
| 2 | 1 | media type |
| 3 | 1 | `00` |
| 4 | 1 | field not yet identified by the current parser |
| 5 | 4 | total payload size, little-endian |
| 9 | 4 | payload CRC32, little-endian |
| 13..14 | 2 | GIF/Carousel timing metadata (`timeSign`) |
| 15 | 1 | image/slot index |
| 16.. | - | payload chunk |

Implemented media types:

| Type | Content |
|---:|---|
| `01` | GIF |
| `02` | RAW RGB image |
| `03` | TEXT |

CRC32 is verified over the complete payload.

### Bulk ACK behavior

During an incomplete transfer:

```text
05 00 TYPE 00 01
```

At transaction termination/completion:

```text
05 00 TYPE 00 03
```

The safest current interpretation is:

- `0x01` = accepted / transaction still in progress / more data expected;
- `0x03` = transaction terminated/completed.

`0x03` must not be documented as a universal success code. The emulator may close a failed transaction while refusing to publish invalid media.

## TEXT

TEXT supports 16, 32 and 64-pixel glyph families, motion modes, color/background modes, paging and multiline static layout.

The largest supported family uses 32x64 glyph bitmaps with 256 bytes per glyph. The emulator accepts complete large TEXT objects rather than truncating them to an old 4096-byte transport assumption.

See [[Text and Fonts]].

## Carousel / Device Assets

The persistent Device Assets bank contains 12 slots:

```text
0..11
```

Setup example:

```text
11 00 02 01 0C 00 01 02 03 04 05 06 07 08 09 0A 0B
```

Bulk metadata uses `imageIndex` in byte 15. Current project meanings include:

- `0..11` = persistent Carousel slots;
- `12` = transient/show-now;
- `13` = transient preview.

Persistent GIF and TEXT slots are supported by the emulator.

## Preset / Default

Preset is a volatile temporary playlist independent from Carousel.

Protocol slots:

```text
14..19
```

Activation:

```text
[lengthLE16] 06 02 <count> <slot1> ... <slotN>
```

Behavior:

- `count` = `1..6`;
- uploads are staged without immediately replacing the active display;
- `06/02` activates the selected pending bank;
- the playlist loops cyclically;
- files are cleared at boot/reset and are not restored after reboot.

Large Preset objects use repeated-header continuation. `0x01` means accepted/incomplete; `0x03` marks the terminal stage of the complete transport object.

## Alarm multipart media

Alarm media uses a 24-byte feature header. Large media can span multiple complete logical FA02 packets.

Each packet repeats the Alarm feature header while:

- `mediaSize` describes the complete media object;
- `mediaCRC` describes the complete media object.

Observed markers:

- `0x00` = first packet;
- `0x02` = continuation.

Completion is determined by:

```text
accumulated media bytes == declared mediaSize
AND
CRC32(full media) == mediaCRC
```

The marker alone never means "final chunk".

## Program / Schedule multipart media

Validated Schedule activity framing uses a 23-byte header.

Important fields:

- byte 10 = `uint8 contentType`;
- byte 11 = multipart marker;
- bytes 12..15 = total media size;
- bytes 16..19 = CRC32;
- byte 22 = media ID.

`contentType` is one byte only. Byte 11 is a separate marker field and must not be accidentally decoded as the high byte of a LE16 content type.

Observed marker values:

- `0x00` = first packet;
- `0x02` = continuation.

Validated ACK behavior:

```text
accepted, incomplete       -> 05 00 05 80 01
complete + CRC-valid       -> 05 00 05 80 03
rejected / failed          -> 05 00 05 80 02
```

## Audio / Rhythm

Two fixed-frame families are implemented:

### LEVEL

```text
length = 6 bytes
header = 06 00 00 02
```

Five effects use a single overall level value.

### FFT

```text
length = 21 bytes
header = 21 00 01 02
```

The frame contains 16 wire-band values. The renderer reduces them to eight logical bands by averaging adjacent pairs.

Audio traffic has its own stream assembler and is not passed through the ordinary FA02 LE16 packet-length parser.

See [[Audio and Rhythm]].


## Original-hardware command cross-check

The 2026-09-20 Android HCI snoop against the original 64x64 display confirmed several normal FA02/FA03 exchanges in addition to the full-raster Graffiti transport. Exact examples observed were:

| Function | FA02 write | FA03 notification |
|---|---|---|
| Time sync | `0B 00 01 80 1A 09 14 07 0F 13 16` | `05 00 01 80 01` |
| DIY enter | `05 00 04 01 01` | `05 00 04 01 01` |
| DIY leave | `05 00 04 01 00` | `05 00 04 01 01` |
| Clock | `08 00 06 01 C0 61 18 D6` | `05 00 06 01 01` |
| Device Assets view | `04 00 0A 01` | `05 00 0A 01 01` |
| Device Assets 12-slot setup | `11 00 02 01 0C 00 01 02 03 04 05 06 07 08 09 0A 0B` | `05 00 02 01 01` |
| Countdown start (15 s) | `07 00 08 80 01 00 0F` | `05 00 08 80 01` |
| Countdown reset | `07 00 08 80 00 00 00` | `05 00 08 80 01` |
| Preset activation | `0A 00 06 02 05 0E 0F 10 11 12` | `05 00 06 02 01` |
| Program state | `05 00 07 80 02` / `05 00 07 80 03` | `05 00 07 80 01` |
| Display power | `05 00 07 01 00` / `05 00 07 01 01` | `05 00 07 01 01` |

These are packet-level observations from the original device. Media-sized HCI writes are not listed as commands because many of them are fragments of larger logical objects.

## Device reset

```text
04 00 03 80
```

The emulator treats this as a destructive **logical device-state reset**, not an electrical ESP32 reboot.

The 0.5.1 policy clears transient renderer state plus emulator-owned Carousel, Alarm and Schedule media/metadata, volatile Preset content, stored brightness, ECO settings and app-controlled rotation. The active BLE connection and already synchronized volatile software clock can remain valid, and the matrix remains logically on with a black framebuffer ready for the next command.

Password support is not implemented, so there is no emulator password state to clear.

## Password — partially reverse-engineered, not implemented

Observed SET command for a six-digit password:

```text
08 00 04 02 enable pair01 pair23 pair45
```

The digits are encoded as decimal pairs, not ASCII or packed BCD. Example:

```text
123456 -> 12,34,56 -> 0C 22 38
```

A VERIFY transaction is strongly indicated:

```text
07 00 05 02 pair01 pair23 pair45
```

The complete completion/verification semantics remain unresolved. Experimental runtime support was removed rather than claim compatibility without sufficient evidence.
