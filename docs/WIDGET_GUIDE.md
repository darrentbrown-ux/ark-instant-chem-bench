# UMG Widget Guide — Adding the Instant Craft All Button

## The honest part first

You cannot open the vanilla chem bench's UMG widget in the Dev Kit
and add a button to it. The asset is in `/Game/PrimalEarth/...` and
is marked non-editable. So we **don't** modify it. We make a new
widget that the new bench uses instead.

The vanilla chem bench exposes a hook for this. Look at the
**Class Defaults** of `PrimalStructureItemContainer_ChemBench_C` for
fields like:

- `Custom UI Widget Class` (or `Override Inventory Panel Widget`,
  the field name has shifted between patches — check the class
  browser in your Dev Kit version)
- `Custom Crafting UI Widget Class`

If those fields exist, you set them on the new bench's child
blueprint and the engine uses your custom widget for the crafting
panel. If they don't exist in your version, the fallback is to
override `GetUIWidgetClass` in the bench's BP graph and return your
custom widget class there. The reference for which path exists
is in the `PrimalStructureItemContainer.h` header.

---

## What the widget looks like

The new widget is a copy of the vanilla chem bench crafting panel
with one addition: a wide button at the bottom of the panel.

```
+----------------------------------------+
|  [Vanilla chem bench crafting UI]      |
|  - Recipe list (left)                  |
|  - Selected recipe details (right)     |
|  - "Craft" button (bottom right)       |
|  - "Auto-Craft" toggle (vanilla)       |
+----------------------------------------+
|  [ ] INSTANT CRAFT ALL                 |   <-- new button, full width
+----------------------------------------+
```

## Building it in the Dev Kit

1. **Content Browser** > navigate to
   `Content/Mods/InstantChemBench/UI/`
2. Right-click > **User Interface > Widget Blueprint**
3. **Parent Class**: search for the vanilla chem bench's crafting
   widget class. Try these in order:
   - `UI_CraftingPanel_ChemBench_C`
   - `UI_InventoryPanel_ChemBench_C`
   - `UI_CraftingInventoryPanel_Base_C`
4. **Name**: `UI_InstantChemBenchPanel`

### Designer tab (the layout)

1. Open the new widget
2. Switch to the **Designer** tab
3. The inherited layout fills in. Find the bottom of the existing
   panel — there's usually a vertical box (`UVerticalBox`) containing
   the recipe list, details, and craft button.
4. Add a **Border** at the bottom of that box (drag from Palette to
   the bottom of the vertical box, OR add as a sibling below)
5. Inside the Border, add a **Button** (full-width, height 48px)
6. Inside the Button, add a **TextBlock** saying "INSTANT CRAFT ALL"
7. Set the Button's name to `Btn_InstantCraftAll` — you need this
   name for the graph binding

### Designer styling (optional, makes it readable)

- Button background: `Brush` from the Icons folder
  (`InstantCraftAllButton.png`, 256x64 RGBA)
- Text: white, bold, 18pt
- Border padding: 8px all sides
- Button disabled color: 50% alpha

---

## Graph tab (the wiring)

The widget graph binds the click to a function on the bench.

### Variables (add in the My Blueprint panel)

| Name | Type | Default |
|---|---|---|
| `OwningBench` | `PrimalStructure_InstantChemBench` (object reference) | None |
| `bButtonEnabled` | `Boolean` | `false` |

### Construction Script

The Construction Script runs whenever the widget is created or its
parent is rebuilt. It binds the click.

```
[Construction Script]
  |
  v
[Btn_InstantCraftAll -> OnClicked] -> [Add Event] -> Custom Event "OnInstantCraftAllClicked"
```

### Custom Event: `OnInstantCraftAllClicked`

```
[OnInstantCraftAllClicked]
  |
  v
[If bButtonEnabled == false] -> [Return]
  |
  v
[OwningBench -> ServerInstantCraftAll]
```

`ServerInstantCraftAll` is a custom function on the bench BP that
is replicated as a Server RPC. The full graph for it is in
`CRAFT_LOGIC.md`.

### Custom Event: `UpdateButtonState` (called by the bench on recipe change)

```
[UpdateButtonState (bNewEnabled: bool)]
  |
  v
[Set bButtonEnabled = bNewEnabled]
  |
  v
[Btn_InstantCraftAll -> SetIsEnabled(bNewEnabled)]
  |
  v
[If bNewEnabled == false] -> [Set Color (grayed)]
[If bNewEnabled == true]  -> [Set Color (normal)]
```

The bench calls this event on the widget every time the player
selects a new recipe. See `CRAFT_LOGIC.md` for the bench-side
trigger.

---

## Hooking the widget to the bench

In the **bench** blueprint (`PrimalStructure_InstantChemBench`):

1. **Class Defaults**: find the `Custom Crafting UI Widget Class`
   field (or `Override Inventory Panel Widget` — verify name in
   your version). Set it to `UI_InstantChemBenchPanel`.
2. **Event BeginPlay** (server-side):
   ```
   [Get Custom UI Widget] -> [Cast to UI_InstantChemBenchPanel]
     -> [Set OwningBench = self]
     -> [Call UpdateButtonState(false)]
   ```
3. Whenever the bench's selected recipe changes, call
   `UpdateButtonState(true)` on the widget if a recipe is selected,
   else `UpdateButtonState(false)`.

The exact event to bind for "recipe changed" depends on the
Dev Kit version. Look in the bench's class for events like
`OnCraftingInventoryUpdated`, `OnItemSelected`, or override
`BPSelectCraftingResource`. Wire your `UpdateButtonState` call
to whichever one fires when a player clicks a recipe.

---

## Fallback: Custom UI hook at runtime

If your Dev Kit version doesn't expose a `Custom Widget Class` field
on the bench, override this in the bench's BP graph:

```
Event: BPSetupCraftingUI (or equivalent)
  |
  v
[Create Widget of Class: UI_InstantChemBenchPanel]
  -> [Add to Viewport] (or [AddChildToPanel] depending on Ark version)
  -> [Cast widget -> Set OwningBench = self]
```

The exact event name to override is the one that builds and shows
the crafting panel. Find it by searching the
`PrimalStructureItemContainer.h` header for functions starting
with `BPSetup`, `BPCreate`, or `BPShow` plus `UI`, `Inventory`,
or `Crafting`.
