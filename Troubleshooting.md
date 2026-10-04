# Troubleshooting

## Waveshare: blank panel or repeated USB reset during early bring-up

Use the checked-in Waveshare PlatformIO profile. 0.6.0 depends on the qualified `esp32s3camlcd` + `opi_opi` + Tasmota 2026.05.50 baseline and the WLED-qualified HUB75 pin map. Do not substitute an arbitrary generic S3 board definition or partition table.

## `nimble_host` stack-canary during Carousel replacement

Waveshare profiles compile NimBLE with an 8 KiB host-task stack **and** buffer persistent Carousel GIF/IMAGE/TEXT receive data in PSRAM so LittleFS open/write/publication runs on `loopTask`. Persistent filesystem operations must not run from `nimble_host`.

Check for:

```text
MYNEWT_VAL_NIMBLE_HOST_TASK_STACK_SIZE=8192
```

and avoid adding large local diagnostic buffers or blocking filesystem work to the BLE callback path.

## First Carousel image appears static and is skipped in older builds

The official app can send a static Device Assets entry as Bulk type `0x02` containing PNG, not as a one-frame GIF. The captured 64x64 case was an 11296-byte, 8-bit RGBA PNG with `imageIndex=0`. 0.6.0 supports this representation.

## Carousel closes too early during upload

The official app can pause for several seconds between assets. 0.6.0 uses an 8-second idle settle window. Custom builds with a shorter timeout can misclassify later GIF/TEXT items as live media.

## OTA button enters bootloader instead of maintenance mode

GPIO0 is a boot strap. Start the firmware normally first, then press/hold BOOT. Holding GPIO0 low during reset/power-up can invoke the ROM boot mode instead of the running firmware's OTA trigger.

## RTC not found on Waveshare

This is expected in 0.6.0 if you are referring to the board's PCF85063. The Waveshare onboard RTC is outside the qualified release scope. DS3231 support belongs to the external/shared-I2C backend used on the C3 reference path.

## GY-521 identity does not match documentation

Treat runtime `WHO_AM_I` as authoritative. Visually similar GY-521 boards may contain different MPU-family silicon. The exact supplied MPU-6050 candidate board is not yet physically qualified for 0.6.0.

## Build succeeds but behavior differs from the Wiki

Verify the selected PlatformIO environment and any local `src/IDotMatrixUserConfig.h`. Local overrides take precedence over profile defaults. See [[Compile Time Configuration]].


## Carousel uploads successfully but Preset/Default remains visible

In 0.6.0, Device Assets bank setup establishes Carousel view intent. A successful `[CARBANK] state=commit` should therefore be followed, after the settle boundary, by Carousel startup even if Preset/Default owned the display when the upload began. If `gif.live` for `/pre*.gif` continues indefinitely after commit and no `carousel.before_start` appears, capture the serial log because this indicates a display-ownership regression rather than a failed bank upload.
