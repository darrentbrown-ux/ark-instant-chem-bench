# Ark Instant Chem Bench

An Ark: Survival Ascended mod that adds a new craftable structure,
**Instant Chem Bench**, a clone of the vanilla Chemistry Bench with
an extra "Instant Craft All" button at the bottom of the crafting
UI. Click the button to consume all required materials in the bench
and spawn the maximum number of output items.

## Status

🚧 **Pre-build documentation only.** The mod has not yet been built
in the Dev Kit. The `Mods/InstantChemBench/` folder contains the
asset layout, metadata, and icons that the Dev Kit consumes. The
Blueprint assets (`.uasset`) and the widget (`.uasset`) are
documented in `docs/DEVKIT_STEPS.md` and `docs/WIDGET_GUIDE.md` —
they must be authored in the Dev Kit because they are binary and
version-locked to a specific Ark/Unreal release.

## What's in this repo

| Path | What it is |
|---|---|
| `Mods/InstantChemBench/ARCHITECTURE.md` | Asset list, build order, multiplayer notes |
| `Mods/InstantChemBench/ModInfo.ini` | Steam Workshop metadata |
| `Mods/InstantChemBench/Icons/InstantChemBenchIcon.png` | 512x512 item icon (sharp white A) |
| `Mods/InstantChemBench/Icons/InstantCraftAllButton.png` | 256x64 button background |
| `Mods/InstantChemBench/Icons/README.md` | Icon notes + Dev Kit import settings |
| `docs/DEVKIT_STEPS.md` | Click-by-click walkthrough of the build |
| `docs/WIDGET_GUIDE.md` | UMG widget construction + button wiring |
| `docs/CRAFT_LOGIC.md` | Server function graph (the craft logic) |
| `docs/TESTING.md` | Single-player and multiplayer test plan |

## Build order (TL;DR)

1. Open the ASA Dev Kit, create a new mod named `InstantChemBench`
2. Copy `Mods/InstantChemBench/Icons/*.png` into the new mod's
   `Content/Mods/InstantChemBench/Icons/` and import them
3. Follow `docs/DEVKIT_STEPS.md` to create:
   - `PrimalItemStructure_InstantChemBench` (child of
     `PrimalItemStructure_ChemBench_C`)
   - `PrimalStructure_InstantChemBench` (child of
     `PrimalStructureItemContainer_ChemBench_C`)
   - `UI_InstantChemBenchPanel` (child of the vanilla chem bench
     widget)
   - `EngramEntry_InstantChemBench`
   - `PrimalGameData_BP_InstantChemBench`
4. Wire the button click to the server function in
   `docs/CRAFT_LOGIC.md`
5. Test per `docs/TESTING.md`
6. Publish via the Dev Kit's Steam Workshop uploader

## License

TBD — pick MIT or Apache 2.0 if you intend to share source.
