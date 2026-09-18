# Text and Fonts

The official app sends bitmap glyph data. The emulator preserves and renders that bitmap data rather than substituting local system fonts.

## Supported glyph families

The 0.5.0 renderer supports logical text families for:

- 16-pixel glyph height;
- 32-pixel glyph height;
- 64-pixel glyph height.

The large 64-pixel path supports 32x64 glyph bitmaps with 256 bytes per glyph and the larger complete TEXT objects required by that format.

## Non-scrolling layout

Static text uses resolution-aware line capacity:

| Logical canvas | 16 px font | 32 px font | 64 px font |
|---:|---:|---:|---:|
| 16x16 | 1 line | — | — |
| 32x32 | 2 lines | 1 line | — |
| 64x64 | 4 lines | 2 lines | 1 line |

The text block is vertically centered as a composition.

## Scrolling text

Scrolling remains a single-line behavior. The motion engine advances the bitmap according to the app-provided effect and speed values.

## Paging

Non-scrolling content that cannot fit on a single page can be shown page by page according to the current text mode. Preset TEXT playback waits for the full text presentation to complete before advancing rather than changing slot immediately after the first visible frame.

## Ownership

Live TEXT immediately takes display ownership. Active Preset playback is stopped, and active/pending Carousel playback is cancelled without deleting stored assets.

This prevents an autonomous player from redrawing over newly received live text.

## Fonts are app data

The emulator should not redesign or replace the official app's bitmap font. Visual corrections belong in layout/scaling logic, not in an unrelated local font engine.
