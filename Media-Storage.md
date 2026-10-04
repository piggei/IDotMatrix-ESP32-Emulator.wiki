# Media Storage

The emulator uses LittleFS as authoritative persistent media storage. Waveshare additionally uses PSRAM as a bounded performance layer; PSRAM never replaces the filesystem as the source of truth.

## Device Assets / Carousel

- 12 persistent slots (`0..11`).
- GIF, static IMAGE and observed TEXT entries are supported.
- Static IMAGE type `0x02` accepts exact logical RGB24 or the app-observed PNG container.
- A static 64x64 image captured from the official app was PNG RGBA, not a one-frame GIF.
- Mixed PNG/GIF/TEXT playback is hardware-qualified.
- Dwell metadata is stored per slot.

### Transactional replacement

Whole-bank replacement is crash-recoverable. The emulator records a small transaction journal and preserves old declared-slot media by rename-only backup. If reset/power loss happens before the commit point, boot rollback restores the previous complete bank. After the journal is removed, the new bank is authoritative.

### Upload settle window

No explicit end-of-bank protocol frame has been observed. A valid official-app push paused for about 3.8 seconds between items, so 0.6.0 waits **8 seconds** of upload inactivity before publishing the completed bank. This timeout is emulator policy, not a wire-protocol field.

Starting a Device Assets bank replacement establishes Carousel view intent. After the bank reaches commit and the settle boundary expires, an active Preset/Default owner is stopped and playback starts from the first valid Carousel slot. A later explicit Assets-view command is preserved rather than overwritten by the deferred setup.

## Preset / Default bank

- Slots `14..19`.
- Intentionally volatile across reboot.
- Candidate assets are staged separately during replacement.
- Publication occurs only on the activation command after all declared candidates are present.
- Disconnect/abort discards the candidate and can resume the previous authoritative Preset.

## Waveshare PSRAM GIF policy

Checked-in Waveshare values:

```text
transient whole-GIF staging cap       2 MiB
PSRAM reserve                         4 MiB
persistent compressed cache budget   1 MiB
per-cache-entry maximum               512 KiB
maximum cache entries                 12
Carousel look-ahead                   one GIF
prefetch delay                        250 ms
prefetch copy chunk                   4096 bytes
```

The cache stores compressed GIF sources, not decoded frames. If staging/cache guards fail, playback falls back to LittleFS.

## BLE callback safety

On Waveshare, the complete persistent Carousel asset (GIF, IMAGE/PNG/RGB24 or TEXT) is first buffered in PSRAM. LittleFS open/write/final publication then runs on `loopTask`, keeping persistent filesystem activity out of the BLE callback.

See [[0.6.0 Engineering Notes]], [[Compile Time Configuration]] and [[Testing and Qualification]].
