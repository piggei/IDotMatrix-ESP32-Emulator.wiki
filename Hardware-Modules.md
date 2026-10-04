# Hardware Modules

This page records exact peripheral modules used or considered by the standalone emulator. A photographed module is not automatically qualified; use the status shown below.

| Module | Status | Reference configuration |
| --- | --- | --- |
| Three-wire passive low-level-trigger buzzer | **Hardware-qualified** | ESP32-C3 GPIO3, 3.3 V, 2000 Hz |
| DS3231 + AT24C32 RTC/EEPROM board | **RTC path hardware-qualified** | shared I2C, DS3231 at `0x68` |
| External ICM-20689 | **Hardware-qualified backend** | ESP32-C3 orientation path |
| GY-521 sold as MPU-6050 | **Implemented / awaiting exact-board qualification** | MPU-6050-compatible orientation path |
| Waveshare on-board ES8311 | **Hardware-qualified** | synthesized notification audio |

## Passive low-level-trigger buzzer

![Passive low-level-trigger buzzer module](images/passive-buzzer-low-level-trigger.png)

The tested module is a three-wire passive buzzer board marked `low level trigger`. Qualified configuration:

```text
VCC       3.3 V
I/O       GPIO3
frequency 2000 Hz
idle      GPIO HIGH
```

## DS3231 + AT24C32 module

![DS3231 plus AT24C32 module](images/ds3231-at24c32-module.png)

![Supplied DS3231/AT24C32 seller specification](images/ds3231-at24c32-vendor-specifications.png)

The emulator uses the DS3231 at fixed address `0x68`. The AT24C32 EEPROM is present but not used by the firmware.

Hardware qualification includes battery-backed retention, BLE time writeback, retry/recovery and RTC-backed Clock boot behavior on ESP32-C3.

## GY-521 sold as MPU-6050

![GY-521 MPU-6050 reference module](images/gy521-mpu6050-module.png)

The compatible driver path exists, but this exact supplied board remains unqualified. Runtime `WHO_AM_I` is authoritative because visually similar boards encountered during the project have contained ICM-20689 silicon instead.

## Waveshare ES8311

The Waveshare board's on-board ES8311 codec, I2S1 TX path and amplifier-enable GPIO are hardware-qualified for synthesized notifications. See [[Notification Audio]].
