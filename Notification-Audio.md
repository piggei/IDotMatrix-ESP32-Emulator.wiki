# Notification Audio

0.6.0 has two notification-output families: GPIO buzzer and Waveshare ES8311/I2S synthesized audio. Both reuse the same non-blocking event state machine.

## Notification events

Compile-time policy can independently enable:

- Alarm;
- Countdown completion;
- Program/Schedule;
- BLE connection.

The event cadence remains non-blocking so BLE and display refresh continue while sound is active.

## GPIO buzzer

Supported electrical backends:

```text
NONE
ACTIVE   self-oscillating module, static GPIO level
PASSIVE  LEDC-generated square wave
```

The hardware-qualified ESP32-C3 reference module is a three-wire passive transistor module marked `low level trigger`:

```text
GPIO        3
frequency   2000 Hz
supply      3.3 V
trigger     low-level module
silent      GPIO held HIGH
```

## Waveshare ES8311 / I2S1

The Waveshare profiles enable a synthesized codec backend by default. No WAV or PCM assets are stored in the repository or filesystem.

Qualified mapping:

```text
codec address   0x18
I2C1 SDA/SCL    GPIO47 / GPIO48
I2S1 MCLK       GPIO12
I2S1 BCLK       GPIO43
I2S1 WS/LRCK    GPIO38
I2S1 DOUT       GPIO21
PA enable       GPIO11
sample rate     48000 Hz
sample format   16-bit stereo
reference tone  2000 Hz
codec volume    100% default
```

The codec backend uses the modern ESP-IDF I2S standard-channel API on `I2S_NUM_1`.

Physical qualification covers BLE connection, Countdown completion, Program/Schedule and repeating Alarm notifications on the Waveshare 64x64 target.

## Compile-time settings

See [[Compile Time Configuration]] for codec enable, address, pin map, volume, GPIO buzzer wiring and individual notification-policy flags.
