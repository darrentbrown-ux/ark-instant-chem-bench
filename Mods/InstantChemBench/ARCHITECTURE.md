# Instant Chem Bench — Mod Skeleton

Adds a new craftable structure **"Instant Chem Bench"** that is a
near-clone of the vanilla Chemistry Bench, with one extra button:
**"Instant Craft All"** at the bottom of the crafting UI.

Clicking the button:
1. Reads the bench's currently-selected recipe
2. Reads the materials present in the bench's inventory
3. Calculates the max craftable count
4. Consumes the inputs and spawns the outputs into the bench inventory
5. Plays a client-side SFX/HUD flash

## Why a remapped bench, not a vanilla hack

A button cannot be injected into the **vanilla** chem bench's UMG
widget — the widget asset is sealed and not exposed for subclassing
in the Dev Kit. So we don't touch vanilla at all. We make a **new
bench** that:

- Inherits the vanilla chem bench's mesh, material, inventory, and
  recipe list (by parenting)
- Uses a **new UMG widget** that copies the vanilla layout and adds
  the Instant Craft All button at the bottom

This is the same pattern S+ uses for `PrimalItemStructure_ChemBenchPlus`
and SS uses for its chem bench — a child blueprint of the vanilla
item/structure, with a separate widget asset.

## What you will build in the Dev Kit

| Asset | Type | Parent | Purpose |
|---|---|---|---|
| `PrimalItemStructure_InstantChemBench` | Blueprint | `PrimalItemStructure_ChemBench_C` | The placeable item (crafted in fabricator) |
| `PrimalStructure_InstantChemBench` | Blueprint | `PrimalStructureItemContainer_ChemBench_C` | The placed structure |
| `UI_InstantChemBenchPanel` | Widget Blueprint | `UI_InventoryPanel_Base_C` (or vanilla chem bench's widget class) | The crafting UI with the extra button |
| `EngramEntry_InstantChemBench` | Blueprint | `EngramEntry_Item_Base_C` | The engram row |
| `PrimalGameData_BP_InstantChemBench` | Blueprint | `PrimalGameData_BP_C` | Mod root, registers all of the above |

## Folder layout

```
InstantChemBench/
├── ModInfo.ini
├── PrimalGameData_BP_InstantChemBench.uasset
├── Engrams/
│   └── EngramEntry_InstantChemBench.uasset
├── Items/
│   └── PrimalItemStructure_InstantChemBench.uasset
├── Structures/
│   └── PrimalStructure_InstantChemBench.uasset
├── UI/
│   └── UI_InstantChemBenchPanel.uasset
├── Icons/
│   ├── InstantChemBenchIcon.png
│   └── InstantCraftAllButton.png
└── docs/
    ├── ARCHITECTURE.md      (this file's content)
    ├── WIDGET_GUIDE.md      (UMG widget construction)
    ├── CRAFT_LOGIC.md       (the function called by the button)
    ├── DEVKIT_STEPS.md      (click-by-click editor walkthrough)
    └── TESTING.md
```

## Build order

1. `docs/DEVKIT_STEPS.md` — follow top to bottom
2. The widget is the most complex asset; budget the most time there
3. Test the craft logic in single-player before adding the button
4. The button itself is one node wiring in the widget's graph

## Multiplayer notes

- All craft logic runs on the **server** — the button click triggers
  a `Server` RPC, the server does the consume/spawn, and inventory
  replication carries the result to the client
- The button's `IsEnabled` state is server-driven: the server tells
  the owning client whether the button is grayed out (no recipe
  selected) or active
- No new replicated state on the bench itself; we lean on the
  existing inventory + crafting replication
