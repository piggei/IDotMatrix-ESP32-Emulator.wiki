# OTA Firmware Update

OTA maintenance is available in `0.6.0-rc.1` on the three Waveshare ESP32-S3 RGB Matrix profiles.

The feature is deliberately physical-triggered: Wi-Fi stays off during normal emulator operation.

## BOOT button behavior

After the firmware has completed normal startup:

- short BOOT/GPIO0 press and release → software reboot;
- hold BOOT/GPIO0 for at least 2 seconds → start OTA maintenance mode.

A long press is consumed, so releasing the button after OTA starts does not immediately reboot the device.

Do not hold GPIO0 low during reset/power-up unless deliberately entering the ESP32 ROM boot mode; GPIO0 is also a boot strap.

## Maintenance access point

Default SSID pattern:

```text
IDotMatrix-OTA-XXXXXX
```

Default password:

```text
idotmatrix
```

The password can be changed at compile time. See [[Compile Time Configuration]].

The temporary AP exposes a local HTTP firmware-upload page and health endpoint. OTA uses the standard Arduino Update API and writes the inactive application slot.

## 32 MB layout

| Region | Offset | Size |
| --- | ---: | ---: |
| NVS | `0x009000` | 20 KiB |
| OTA metadata | `0x00E000` | 8 KiB |
| `ota_0` | `0x010000` | 3 MiB |
| `ota_1` | `0x310000` | 3 MiB |
| LittleFS (`spiffs` subtype) | `0x610000` | 25.875 MiB |
| coredump | `0x1FF0000` | 64 KiB |

A normal OTA firmware upload does not rewrite LittleFS media.

## Qualified behavior

Physical testing has confirmed:

- successful firmware OTA;
- interrupted upload leaves the previous firmware bootable;
- stored emulator state remains intact;
- short BOOT press software reboot;
- Wi-Fi is not started during ordinary operation.

RC1 does **not** claim automatic rollback after an image is completely written and selected but then fails later during boot. That remains future work.
