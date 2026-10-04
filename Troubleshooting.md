# Troubleshooting

## Waveshare: blank panel or repeated USB reset during early bring-up

Use the checked-in Waveshare PlatformIO profile. RC1 depends on the qualified `esp32s3camlcd` + `opi_opi` + Tasmota 2026.05.50 baseline and the WLED-qualified HUB75 pin map. Do not substitute an arbitrary generic S3 board definition or partition table.

## `nimble_host` stack-canary during Carousel replacement

RC1 Waveshare profiles compile NimBLE with an 8 KiB host-task stack and keep filesystem-heavy static-image publication off the BLE callback. If a custom build removes either safeguard, repeated Device Assets replacement must be re-qualified.

Check for:

```text
MYNEWT_VAL_NIMBLE_HOST_TASK_STACK_SIZE=8192
```

and avoid adding large local diagnostic buffers or blocking filesystem work to the BLE callback path.

## First Carousel image appears static and is skipped in older builds

The official app can send a static Device Assets entry as Bulk type `0x02` containing PNG, not as a one-frame GIF. The captured 64x64 case was an 11296-byte, 8-bit RGBA PNG with `imageIndex=0`. RC1 supports this representation.

## Carousel closes too early during upload

The official app can pause for several seconds between assets. RC1 uses an 8-second idle settle window. Custom builds with a shorter timeout can misclassify later GIF/TEXT items as live media.

## OTA button enters bootloader instead of maintenance mode

GPIO0 is a boot strap. Start the firmware normally first, then press/hold BOOT. Holding GPIO0 low during reset/power-up can invoke the ROM boot mode instead of the running firmware's OTA trigger.

## RTC not found on Waveshare

This is expected in RC1 if you are referring to the board's PCF85063. The Waveshare onboard RTC is outside the qualified release scope. DS3231 support belongs to the external/shared-I2C backend used on the C3 reference path.

## GY-521 identity does not match documentation

Treat runtime `WHO_AM_I` as authoritative. Visually similar GY-521 boards may contain different MPU-family silicon. The exact supplied MPU-6050 candidate board is not yet physically qualified by RC1.

## Build succeeds but behavior differs from the Wiki

Verify the selected PlatformIO environment and any local `src/IDotMatrixUserConfig.h`. Local overrides take precedence over profile defaults. See [[Compile Time Configuration]].
