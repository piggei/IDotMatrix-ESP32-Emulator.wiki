# BLE Protocol Overview

The emulator presents a BLE interface compatible with the official iDotMatrix application and reproduces the command families observed on original devices and app captures.

## Architectural view

```text
Official iDotMatrix app
        |
        | BLE / GATT
        v
ESP32 iDotMatrix protocol layer
        |
        +--> command/state handling
        +--> media assembly + CRC32
        +--> display ownership
        +--> LittleFS persistence
        |
        v
logical renderer 16 / 32 / 64
        |
        v
physical output backend
WS2812/FastLED or HUB75 DMA
```

## BLE services

The emulator implements the FA and AE service/characteristic families used by the app. The main app command path arrives through FA02 and replies/notifications are sent through FA03. AE01/AE02 are retained for compatibility and ongoing RCSP/iOS research.

## MTU

The reference configuration uses BLE MTU 517 where the platform supports it.

## Normal FA02 framing

Ordinary command packets begin with a 16-bit little-endian total packet length.

Large media and automation objects may span multiple logical transactions depending on command family. Do not assume that every BLE ATT write is exactly one logical packet.

## Audio framing is different

Audio/Rhythm traffic is treated as a dedicated byte stream rather than as ordinary FA02 LE16 packets:

- LEVEL frame: 6 bytes;
- FFT frame: 21 bytes.

An ATT write can contain one complete FFT frame plus a prefix of the next. The emulator preserves the trailing partial frame and completes it with the following write.

This separation prevents audio traffic from poisoning the normal FA02 assembler.

## CRC32

Media transfer integrity uses standard CRC32 over the complete declared payload. CRC32 is an integrity check, not authentication.

## ACK convention

Captured behavior supports the broad convention:

- `0x01` — accepted / incomplete / more data expected;
- `0x03` — transaction terminated or complete.

`0x03` should not be described as a universal success byte: some emulator paths may use it to close a failed transaction while refusing to publish invalid content.

See [[Protocol Reference]] for command-family details and [[Original Hardware Reference]] for evidence boundaries.
