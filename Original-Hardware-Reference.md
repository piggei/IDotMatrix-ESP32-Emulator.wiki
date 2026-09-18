# Original Hardware Reference

A physical original iDotMatrix 64x64 is used as a protocol and behavior oracle. This page separates direct observations from emulator policy.

## Identification

- display class: original iDotMatrix 64x64;
- official-app screen type: `0x04`;
- MCU version shown by the official app: `5.11`;
- persistent Device Assets storage: observed;
- persistent valid RTC time across power cycle: not observed.

## Direct observations

### Boot and connection

The original device can show cosmetic boot/connection animations. The emulator does not attempt to reproduce all of these cosmetic transitions.

### Timekeeping

The original unit does not retain valid clock time across a power cycle. After app synchronization, time continues while the device remains powered.

Optional RTC support in the emulator is therefore an extension, not original-device behavior.

### Device Assets

Stored Device Assets can resume after reboot/power cycle on the original device.

### Alarm and Program

Original-device testing confirms Alarm/Program behaviors that depend on synchronized time and includes audible patterns. The emulator reproduces protocol-visible behavior but intentionally uses some simplified sound/UX policies.

### Countdown

The original device's Countdown completion is silent. The emulator may provide optional completion feedback; that difference is emulator policy.

### Reset

Direct testing shows that reset removes stored Device Assets and clears the password association/state used by the original workflow.

The emulator additionally clears its own persisted Carousel, Alarm/Schedule state, volatile Preset bank and selected settings according to its documented reset policy.

## Stopwatch visual reference

The 16x16 Stopwatch animation was revalidated frame-by-frame against a supplied original-device reference video before the 0.5.0 release. The existing eight-frame geometry matched the reference and required no further visual change.

## Known intentional emulator differences

Examples include:

- no reproduction of every cosmetic boot/connection animation;
- optional RTC support;
- some custom completion/buzzer policies;
- custom text effects beyond strict original-device behavior;
- explicit media ownership and safety guards designed to keep the emulator recoverable.

These differences should be documented as emulator policy, not presented as reverse-engineered protocol facts.

## Research rule

When new evidence conflicts with an existing interpretation, preserve the raw capture and update the interpretation separately. Do not rewrite old packet evidence to make it fit a newer theory.
