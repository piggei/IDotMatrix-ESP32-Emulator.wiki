# Media Storage

The emulator uses LittleFS for persistent media and deliberately separates persistent Device Assets from volatile Preset content.

## LittleFS

The reference MatrixPortal S3 partition provides a LittleFS-compatible data area of approximately 2.94 MB. Normal firmware updates should not overwrite that data partition unless intentional media erasure is desired.

## GIF and image transfers

Received media is assembled with declared-length and CRC32 validation. Large compressed GIF paths are filesystem-backed so they do not require one contiguous RAM allocation for the full compressed object.

## Device Assets / Carousel

Carousel is the persistent 12-slot device-asset bank.

Properties:

- slots `0..11`;
- persistent across normal reboot;
- mixed GIF/TEXT playback supported by the emulator;
- transactional replacement behavior;
- explicit display ownership transitions;
- indeterminate transfer indicator rather than a fake overall percentage.

A Carousel reconfiguration does not imply that every slot will be uploaded again. The emulator therefore does not pretend to know a global transfer percentage from the configured slot count alone.

## Preset / Default

Preset is separate from Carousel.

Properties:

- six volatile slots `14..19`;
- mixed TEXT/GIF/image content;
- temporary LittleFS staging;
- activation only on `06/02`;
- not restored after reboot/reset.

Uploaded Preset media does not preview automatically. Activation is explicit.

## Live-content ownership

When live content such as TEXT, GIF or Clock becomes active:

```text
stop current Preset playback
cancel active/pending Carousel playback
keep stored Carousel assets
keep staged Preset media unless reset/reboot semantics remove it
make the new live mode the sole display owner
```

This is essential to prevent old autonomous players from repainting the display after a live command.

## Device reset

The emulator's destructive reset clears emulator-owned persistent content including Carousel, Alarm and Schedule state plus volatile Preset state and several stored settings. It does not represent an electrical power cycle.
