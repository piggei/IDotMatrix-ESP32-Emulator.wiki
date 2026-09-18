# Hardware Compatibility Report

Use this template when reporting a new board, panel, peripheral or complete emulator configuration.

**Successful and unsuccessful tests are both useful.**

## Report type

- [ ] New controller board
- [ ] New LED matrix/panel
- [ ] New peripheral
- [ ] New complete board + matrix combination
- [ ] Problem with already documented hardware

## Controller board

- Manufacturer:
- Exact model:
- PCB/hardware revision:
- MCU:
- Flash:
- PSRAM:
- Product link:
- Photo/link to photo:

## LED matrix

- Manufacturer:
- Exact model/product code:
- Resolution:
- Interface (WS2812/HUB75/other):
- Pixel pitch:
- Physical dimensions:
- Scan mode (if HUB75):
- Supply voltage:
- Product link:
- Photo/link to photo:

## Optional peripherals

- Buzzer:
- RTC:
- Level shifter/buffer:
- Other:

## Firmware

- Emulator release:
- Emulator build:
- PlatformIO environment:
- Logical iDotMatrix profile:
- Physical matrix size:

## Functional results

Mark each item `PASS`, `FAIL`, or `NOT TESTED`.

- Boot:
- BLE advertising:
- Official app connection:
- Device Info:
- Screen power:
- Brightness:
- Rotation:
- Clock:
- Countdown:
- Stopwatch:
- Scoreboard:
- Solid/Graffiti:
- Static images:
- GIF:
- TEXT 16:
- TEXT 32:
- TEXT 64:
- Carousel:
- Preset / Default:
- Alarm:
- Program/Schedule:
- LEVEL audio effects:
- FFT audio effects:
- Reset:
- Reboot/reconnect:
- Extended soak test:

## Problems observed

Describe any compilation errors, pin conflicts, incorrect mapping, color problems, flicker, BLE instability, filesystem failures, watchdog/reboot events, memory exhaustion, power problems or feature-specific failures.

## Overall result

- Fully working in the tested configuration
- Mostly working with minor limitations
- Partially working
- Boots/compiles but major functions fail
- Not working

Include serial logs, screenshots, photographs and exact reproduction steps when useful.
