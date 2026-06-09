# Dev Kit Click-by-Click Setup

This is the full build walkthrough. Do it in this order; each step
depends on the previous one being in place.

---

## 0. Prerequisites

- Ark Dev Kit installed (ASE or ASA)
- Modder Point purchased on Steam (free for ASE; required for ASA
  mod uploads, free for personal use otherwise)
- A 512x512 RGBA icon ready at `Mods/InstantChemBench/Icons/InstantChemBenchIcon.png`

---

## 1. Create the mod project

1. Launch the Dev Kit
2. **File > New Mod**
3. **Mod Name**: `InstantChemBench`
4. **Mod Type**: `Standard` (we are adding new content, not overriding
   vanilla, but the editor still calls it Standard when the mod ships
   new top-level assets in the same project — use Stack if your
   version distinguishes; either works for our use)
5. **Base Map**: leave blank
6. Click **Create Mod**
7. Wait for compile

The mod folder is at:
`<ArkInstall>/ShooterGame/Content/Mods/InstantChemBench/`

---

## 2. Create the folder structure inside the mod

In the **Content Browser** (ASE) or **Content Drawer** (ASA), inside
`Content/Mods/InstantChemBench/`:

1. Right-click > **New Folder** > `Items`
2. Right-click > **New Folder** > `Structures`
3. Right-click > **New Folder** > `UI`
4. Right-click > **New Folder** > `Engrams`
5. Right-click > **New Folder** > `Icons`
6. Right-click > **New Folder** > `PrimalGameData`

(If the editor auto-generated some of these, just reuse them.)

---

## 3. Import the icon

1. Open the `Icons` folder
2. Right-click > **Import to /Game/Mods/InstantChemBench/Icons/**
3. Pick `InstantChemBenchIcon.png` (and `InstantCraftAllButton.png`
   if you have it for the button background)
4. Import settings:
   - **Texture Group**: UI
   - **Mip Gen Settings**: NoMipmaps
   - **Compression**: UserInterface2D
5. Save

---

## 4. Create the placeable item Blueprint (PrimalItemStructure_InstantChemBench)

1. `Content/Mods/InstantChemBench/Items/`
2. Right-click > **Blueprint Class**
3. **Parent Class**: `PrimalItemStructure_ChemBench_C` (the vanilla
   chem bench's item class)
4. **Name**: `PrimalItemStructure_InstantChemBench`
5. Open it

### Class Defaults

This BP inherits almost everything from the vanilla chem bench item.
Only override:

| Field | Value |
|---|---|
| `Custom Item Name` | "Instant Chem Bench" |
| `Custom Description` | "Chemistry Bench with Instant Craft All button" |
| `Icon Material` | the imported `InstantChemBenchIcon` texture |
| `Stack Size` | 100 |

DO NOT touch: crafting requirements, structure template reference,
engram prerequisites — these all inherit correctly from the parent.

---

## 5. Create the structure Blueprint (PrimalStructure_InstantChemBench)

1. `Content/Mods/InstantChemBench/Structures/`
2. Right-click > **Blueprint Class**
3. **Parent Class**: `PrimalStructureItemContainer_ChemBench_C`
   (the vanilla chem bench's structure class — verify in your
   class browser; some versions name it `PrimalStructure_ChemBench_C`)
4. **Name**: `PrimalStructure_InstantChemBench`
5. Open it

### Class Defaults

Find and override (if the field exists in your version — see notes):

| Field | Value |
|---|---|
| `Custom Crafting UI Widget Class` | `UI_InstantChemBenchPanel` (the widget you build in step 7) |
| `Override Inventory Panel Widget` | (same — one of these is the real field) |

If neither field exists, do the runtime hook in the Event Graph
(see WIDGET_GUIDE.md, "Fallback" section).

### Functions (add these — see CRAFT_LOGIC.md for full graphs)

1. `ServerInstantCraftAll(ForPlayer: AShooterPlayerController*)`
   - Replication: Server, Reliable, WithValidation
   - Implementation: the graph in CRAFT_LOGIC.md
2. `MulticastOnInstantCraftAllCompleted()` — Multicast
3. `MulticastOnInstantCraftAllFailed()` — Multicast
4. `UpdateCraftingPanelButtonState(WidgetRef: UI_InstantChemBenchPanel*, bEnabled: bool)` — server-called helper

### Event: Event BeginPlay (server-side)

Wire:
```
[Event BeginPlay] -> [Branch: HasAuthority]
  True -> [Find UI widget instance on this bench]
       -> [Cast to UI_InstantChemBenchPanel]
       -> [Set widget's OwningBench = self]
       -> [Call widget's UpdateButtonState(false)]
```

---

## 6. Create the engram

1. `Content/Mods/InstantChemBench/Engrams/`
2. Right-click > **Blueprint Class**
3. **Parent Class**: `EngramEntry_Item_Base_C`
4. **Name**: `EngramEntry_InstantChemBench`
5. Open it

### Class Defaults

| Field | Value |
|---|---|
| Engram Index | `9990` (unused high number) |
| Engram Group | `Crafting` |
| Engram Points Cost | `0` (free) |
| Required Player Level | `82` (matches chem bench) |
| Item Blueprint | `PrimalItemStructure_InstantChemBench` (the BP from step 4) |
| Hide Engram | unchecked |

---

## 7. Build the custom widget (THE BIG ONE)

See `WIDGET_GUIDE.md` for the full widget build. The short version:

1. `Content/Mods/InstantChemBench/UI/`
2. Right-click > **User Interface > Widget Blueprint**
3. **Parent Class**: `UI_CraftingPanel_ChemBench_C` (or whatever the
   vanilla chem bench's widget class is — search for "Chem" in
   the class browser)
4. **Name**: `UI_InstantChemBenchPanel`
5. Open it, switch to **Designer**:
   - Add a Border at the bottom of the layout
   - Add a Button inside the Border, full width, height 48px
   - Add a TextBlock inside the Button: "INSTANT CRAFT ALL"
   - Name the button `Btn_InstantCraftAll`
6. Switch to **Graph**:
   - Add variables `OwningBench` (object ref) and `bButtonEnabled` (bool)
   - In **Construction Script**: bind `Btn_InstantCraftAll OnClicked`
     to custom event `OnInstantCraftAllClicked`
   - Implement `OnInstantCraftAllClicked` to call
     `OwningBench.ServerInstantCraftAll(owning player)`
   - Add custom event `UpdateButtonState(bEnabled: bool)` that
     sets `bButtonEnabled`, calls `SetIsEnabled` on the button,
     and adjusts the button color

---

## 8. Register everything in PrimalGameData

1. `Content/Mods/InstantChemBench/PrimalGameData/`
2. Right-click > **Blueprint Class**
3. **Parent Class**: `PrimalGameData_BP_C`
4. **Name**: `PrimalGameData_BP_InstantChemBench`
5. Open it

### In the PrimalGameData BP

Find the relevant arrays and add:

| Array | Entry to add |
|---|---|
| `Engrams` (or `AdditionalEngrams`) | `EngramEntry_InstantChemBench` |
| `Item Blueprints` (or `AdditionalItemClasses`) | `PrimalItemStructure_InstantChemBench` |
| `Custom Structure Classes` (or `OverrideStructureEngrams`) | `PrimalStructure_InstantChemBench` |

Field names vary between ASE and ASA. If `Engrams` doesn't exist,
look for `EngramEntries` or `OverrideEngrams`. Use the class
browser's "Find References" on `PrimalGameData_BP_C` to see what
arrays it exposes in your version.

---

## 9. Save, build, test

1. **File > Save All**
2. **Build > Build Mods > InstantChemBench** (ASE)
   or **Platform > Build > Windows** (ASA)
3. The cooked mod goes to
   `<ArkInstall>/ShooterGame/Content/Mods/InstantChemBench/`
4. **Test**: launch game, single-player, enable mod, craft the
   Instant Chem Bench from a fabricator, place it, power it, open
   the panel, click the button. See `TESTING.md`.

---

## Common gotchas

- **The vanilla chem bench's widget class has a different name in
  your version** → search the class browser for "Chem" and look at
  widget classes. Pick the one with `Crafting` or `Inventory` in
  the name.
- **The bench's "Custom UI Widget Class" field doesn't exist** →
  do the runtime hook (see WIDGET_GUIDE.md "Fallback").
- **The button shows but click does nothing** → the button's
  `OnClicked` event isn't bound. In the widget's Construction
  Script, drag from the button to "Add Event > OnClicked > Add
  Custom Event". This is the most common miss.
- **Click works in single-player but not multiplayer** → you wired
  to a client-side function. The function on the bench must be
  marked `Server, Reliable, WithValidation` in its replication
  settings. The button's OnClicked should call the local stub,
  which under the hood RPCs to the server.
- **Button is grayed out forever** → `UpdateButtonState(true)` is
  never called. Find the recipe-selected event on the bench and
  wire it to the widget's update function.
- **Materials disappear but no item appears** → `MinCraftable`
  was 0 because the recipe's `QuantityRequired` is per-craft and
  the bench has fewer than that. Check the math: chem bench
  recipes have small per-craft quantities (e.g. 4 Stone for
  Sparkpowder) so the min is usually > 0.
