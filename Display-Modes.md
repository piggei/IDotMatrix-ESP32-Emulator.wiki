# Display Modes

The emulator implements the major visual modes exposed by the official app while keeping display ownership explicit.

## Solid

Fills the logical canvas with the requested 8-bit RGB color.

## Graffiti / DIY

Applies coordinate-based pixel updates on the active logical canvas.

## Images and GIFs

Static images and animated GIFs can be received through the bulk-media path. GIF media is LittleFS-backed where appropriate and rendered through the logical/physical scaling architecture.

## TEXT

Bitmap glyphs supplied by the app are rendered directly. Supported logical font families are documented in [[Text and Fonts]].

## Procedural light effects

The emulator reproduces the app-visible standalone procedural effects locally, using app-provided speed and palette data.

## Clock

Multiple clock styles are implemented. The 64x64 profile includes native compositions for selected styles, including combined time/date layouts where appropriate.

## Countdown

The Countdown uses the original-inspired animated hourglass artwork, blinking separator behavior and final-state freeze.

## Stopwatch

The Stopwatch uses an eight-frame dial/hand animation. The 16x16 geometry was verified against an original-device reference video before release 0.5.0.

## Scoreboard

The current layout uses two independent three-digit scores with leading zeroes.

## Audio/Rhythm

Five LEVEL and five FFT effects are implemented. See [[Audio and Rhythm]].

## Carousel and Preset

These are autonomous players rather than ordinary one-shot renderers:

- Carousel is persistent and can resume stored Device Assets;
- Preset is volatile and loops the explicitly activated temporary bank.

Both relinquish ownership when a live display mode is selected.
