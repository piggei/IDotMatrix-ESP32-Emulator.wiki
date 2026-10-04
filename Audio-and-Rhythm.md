# Audio and Rhythm

The emulator supports the official app's Audio/Rhythm visualization traffic without requiring a microphone on the ESP32.

The phone/app sends already-derived visualization values over BLE.

## LEVEL family

LEVEL uses a fixed 6-byte frame and one global level value.

The current release retains five LEVEL effects. Current validated artwork includes the dynamic dancer, moving perimeter pattern and animated face variants.

LEVEL effects react to fresh packets. Effects that depend on packet activity freeze naturally when no new sample arrives rather than inventing local audio motion.

## FFT family

FFT uses a fixed 21-byte logical frame and provides five effects.

The wire frame carries 16 frequency values. The emulator maps these to eight logical renderer bands:

```text
logical[0] = average(wire[0], wire[1])
logical[1] = average(wire[2], wire[3])
...
logical[7] = average(wire[14], wire[15])
```

## Dedicated stream framing

Audio traffic does not use the ordinary FA02 length assembler.

This matters because a BLE ATT write can contain:

```text
21-byte complete FFT frame
+ 12 bytes of the next FFT frame
```

The emulator preserves the 12-byte suffix, waits for the following write and completes the next frame without losing synchronization.

The same stream layer supports fragmented sequences such as `24 + 18`, back-to-back frames and transitions from FFT to LEVEL.

## Returning to normal commands

When a recognized ordinary FA02 command begins after audio traffic, the audio stream state is reset and the command is routed through the normal packet assembler. This prevents a partial audio frame from trapping later Clock, GIF, Carousel, Preset or reset commands.

## Qualification

LEVEL and FFT rendering plus the dedicated audio transport path were hardware validated on the MatrixPortal S3 / 64x64 reference target and remain part of the 0.6.0 regression boundary.


Audio/Rhythm visualization input is separate from notification output. For GPIO buzzer and Waveshare ES8311/I2S notification sound, see [[Notification Audio]].
