# Hardware Modules

This page records the exact peripheral modules used or considered during the 0.5.2 hardware work. A photographed/listed module is not automatically qualified; use the status shown below.

| Module | Status | Reference configuration |
| --- | --- | --- |
| Three-wire passive low-level-trigger buzzer | **Hardware-qualified** | ESP32-C3 GPIO3, 3.3 V, 2000 Hz |
| DS3231 + AT24C32 RTC/EEPROM board | **RTC path hardware-qualified** | Shared I2C, DS3231 at `0x68` |
| External ICM-20689 | **Hardware-qualified** | ESP32-C3 automatic orientation |
| GY-521 sold as MPU-6050 | **Implemented / awaiting qualification** | MPU-6050 orientation backend |

## Passive low-level-trigger buzzer module

![Passive low-level-trigger buzzer module](images/hardware/passive-buzzer-low-level-trigger.png)

The tested module is a three-wire passive buzzer board marked `low level trigger`. Supplied seller information identifies an S9012 transistor stage, 3.3-5 V supply capability and a passive-drive requirement of roughly 2-5 kHz. The qualified project configuration is 3.3 V supply, GPIO3 I/O and a 2000 Hz LEDC tone. GPIO3 is held HIGH while silent so the low-level-trigger transistor remains off.

## DS3231 + AT24C32 module

![DS3231 plus AT24C32 module](images/hardware/ds3231-at24c32-module.png)

![Supplied seller specification table](images/hardware/ds3231-at24c32-vendor-specifications.png)

The tested module combines a DS3231-family RTC with an AT24C32 EEPROM. The emulator uses the DS3231 at `0x68`; the EEPROM, listed by the seller at default address `0x57`, is not currently used. The project has validated battery-backed RTC retention, BLE writeback, retry/recovery and RTC-backed boot Clock behavior.

The supplied seller material labels the EEPROM as `32 Kbit (4 KB)` in the table while one prose description says `32 KB`. Because the emulator does not use the EEPROM, this inconsistency does not affect current firmware behavior.

The seller notes for this particular board distinguish LIR2032 rechargeable use from CR2032 and warn not to apply main power with a non-rechargeable CR2032 installed on the charging version. Treat that as a board-specific electrical warning rather than a generic statement about every DS3231 breakout.

## GY-521 sold as MPU-6050

![GY-521 MPU-6050 reference module](images/hardware/gy521-mpu6050-module.png)

The supplied seller description identifies this board as MPU-6050 and lists 3-5 V module supply, I2C, 16-bit data, 2/4/8/16 g acceleration ranges and 250/500/1000/2000 deg/s gyro ranges. The emulator only needs accelerometer data for orientation.

The `IDOTMATRIX_ACCEL_DRIVER_MPU6050` code path is implemented but this exact board has not yet been hardware-qualified. A visually similar board previously examined in the project actually contained an ICM-20689 (`WHO_AM_I=0x98`), so runtime chip identification is authoritative.
