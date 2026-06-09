# Icon source files

Both PNGs are generated. Replace them with custom art if you want a
different look; the import settings in the Dev Kit are the same.

## InstantChemBenchIcon.png
- 512x512 RGBA, transparent background
- Sharp white letter A in Noto Sans Black (weight 900), centered
  with ~50px margin on all sides
- Dark outline ring (~5px) for legibility on light UI backgrounds
- Used as the item icon in inventory slots (renders at 64x64)
- 19 KB, optimized PNG

## InstantCraftAllButton.png
- 256x64 RGBA
- Blue rounded rectangle (#2850A0) with a light border
- White centered letter A as a placeholder glyph
- The TextBlock in the UMG widget should say "INSTANT CRAFT ALL"
  (this PNG is the *background brush*, not the final button text)
- 1.4 KB, optimized PNG

## Import settings (Dev Kit)
For both PNGs when importing into `Content/Mods/InstantChemBench/Icons/`:

| Setting | Value |
|---|---|
| Texture Group | UI |
| Mip Gen Settings | NoMipmaps |
| Compression Settings | UserInterface2D (RGBA, no compression artifacts) |
| sRGB | true |
| Alpha | (preserved automatically from RGBA PNG) |

## Replacing with custom art
If you want a different look, regenerate at the same dimensions:
- 512x512 RGBA, transparent background
- 256x64 RGBA, transparent background
- Keep fine details above ~8px (icons render small in-game)
- 32-bit color depth
