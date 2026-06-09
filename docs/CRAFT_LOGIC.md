# Craft Logic — The Server Function

This is the function called by the button. It runs on the **server**
because inventory writes must be server-authoritative.

## Where it lives

On `PrimalStructure_InstantChemBench` (the structure blueprint,
not the item). It's a custom function with `Replicates = Server`
set in the function's replication settings.

## Function signature

```
UFUNCTION(BlueprintCallable, Server, Reliable, WithValidation)
void ServerInstantCraftAll(AShooterPlayerController* ForPlayer);
```

The `ForPlayer` arg lets us credit the output to a specific player
so the consumed/spawned items are added to **their** inventory, not
the bench's. In the bench's BP, create a function called
`ServerInstantCraftAll` with that signature.

---

## The graph (server-side)

```
[ServerInstantCraftAll (ForPlayer)]
  |
  v
[IsValid(ForPlayer)] -> [If false, Return]
  |
  v
[ForPlayer -> GetPawn] -> [Cast to AShooterCharacter]
  |
  v
[GetComponentByClass(PrimalInventoryComponent) from the bench itself]
  -> Store as BenchInv
  |
  v
[GetSelectedCraftingRecipe (function on bench; returns ItemClass + ResourceRequirements)]
  -> Store as CurrentRecipe
  |
  v
[If CurrentRecipe is None] -> [Return]    (no recipe selected)
  |
  v
==== STEP 1: Calculate min craftable count ====

[ForEach Req in CurrentRecipe.ResourceRequirements:
   qty_avail = BenchInv.GetInventoryItemCount(Req.ItemClass)
   qty_need  = Req.QuantityRequired
   if qty_avail < qty_need: MinCraftable = 0; break
   MinCraftable = min(MinCraftable, floor(qty_avail / qty_need))
]
  |
  v
[If MinCraftable == 0] -> [Return]    (not enough materials)
  |
  v
==== STEP 2: Snapshot inputs (for refund on failure) ====

[Create TArray<FPair<UClass*, int32>> ConsumedInputs]
  |
  v
==== STEP 3: Consume inputs atomically ====

[ForEach Req:
   qty = Req.QuantityRequired * MinCraftable
   ok = BenchInv.ConsumeItem(Req.ItemClass, qty, bAllowPartial=false)
   if ok:
      ConsumedInputs.Add({Req.ItemClass, qty})
   else:
      GOTO Rollback
]
  |
  v
==== STEP 4: Spawn outputs ====

[PerCraftYield = GetRecipeItemQuantityPerCraft(CurrentRecipe)]   ; default 6 for chem bench
[TotalOutput = MinCraftable * PerCraftYield]

[ForPlayer.InvComp.AddItem(CurrentRecipe.OutputItem, TotalOutput)]
  -> if false (inv full): drop to ground at bench location
  |
  v
==== STEP 5: Notify client ====

[Multicast OnInstantCraftAllCompleted:
   - PlaySound2D
   - HUD flash
   - Optional: shake camera slightly
]
  |
  v
[End function]

[Rollback:]
  [ForEach ConsumedInputs: BenchInv.AddItem(Pair.ItemClass, Pair.qty)]
  [Multicast OnInstantCraftAllFailed]
  [Return]
```

---

## Why a snapshot for rollback

Ark's inventory is not transactional. If a consume fails halfway
through (e.g. the server reloads the bench's inventory between two
consume calls and the second one finds a different stack), the
player loses materials. The snapshot lets us refund on partial
failure. The risk is small in single-player; on a busy dedicated
server it's real.

The rollback path is also the right place to drop a "craft failed"
HUD message so the player knows their materials are safe.

---

## Critical SDK function names (verify in your Dev Kit)

These are the real Ark SDK function names. Spelling matters because
the Dev Kit's node search uses them exactly.

| Function | Class | Purpose |
|---|---|---|
| `ConsumeItem` | `PrimalInventoryComponent` | Atomic consume. Signature: `bool ConsumeItem(UClass* ItemClass, int32 Quantity, bool bAllowPartial)` |
| `AddItem` | `PrimalInventoryComponent` | Add items. Signature: `int32 AddItem(UClass* ItemClass, int32 Quantity, bool bForceIntoInventory)` |
| `GetInventoryItemCount` | `PrimalInventoryComponent` | Count of a specific item. Signature: `int32 GetInventoryItemCount(UClass* ItemClass, bool bIgnoreQuality)` |
| `GetResourceRequirements` | `PrimalInventoryComponent` (or bench subclass) | Returns the recipe's required items. Returns array of `FCustomItemResource` structs. |
| `GetSelectedCraftingResourceRequirements` | bench subclass | Returns the *currently selected* recipe's requirements. Fallback if `GetResourceRequirements` returns all recipes. |
| `CraftItem` | `PrimalInventoryComponent` (or bench) | Vanilla craft. Used to validate the recipe exists. Do **not** call this for the instant craft — we replicate its behavior. |

If `GetResourceRequirements` doesn't exist on the chem bench in
your version, hardcode the recipes. See the **Recipe table**
section below.

---

## Recipe table (fallback for older Dev Kit versions)

If the bench doesn't expose its recipes programmatically, add a
`TMap<UClass*, TArray<FItemAmount>>` variable on the bench
blueprint called `InstantChemBenchRecipes`. Populate it with the
vanilla chem bench recipes in **Class Defaults**:

| Output Item | Inputs |
|---|---|
| `PrimalItemConsumable_Narcotic_C` | 20× Narcoberry, 4× Spoiled Meat |
| `PrimalItemConsumable_Sparkpowder_C` | 4× Stone, 8× Flint |
| `PrimalItemConsumable_Gunpowder_C` | 4× Sparkpowder, 4× Charcoal |
| `PrimalItemResource_ChitinPaste_C` | 16× Chitin/Keratin, 32× Stone |
| `PrimalItemConsumable_Stimulant_C` | 20× Stimberry, 8× Sparkpowder |
| `PrimalItemConsumable_BugRepellant_C` | 24× Pelt, 8× Narcotic, 16× Citronal, 16× Rockarrot |
| `PrimalItemConsumable_LesserAntidote_C` | 40× Rare Flower, 40× Rare Mushroom, 12× Leech Blood/Horns, 4× Narcotic |
| `PrimalItemConsumable_AbsorbentSubstrate_C` | 8× Black Pearl, 8× Sap, 8× Oil |
| `PrimalItemResource_Clay_C` | 8× Sand, 4× Cactus Sap |
| `PrimalItemConsumable_Propellant_C` | 4× Sulfur, 4× Cactus Sap, 4× Oil |
| `PrimalItemAmmo_Flamethrower_C` | 40× Propellant, 40× Gasoline |
| `PrimalItemConsumable_PreservingSalt_C` | 8× Raw Salt, 4× Sulfur |
| `PrimalItemResource_Gasoline_C` (gas-crafted) | 20× Green Gem, 20× Congealed Gas Ball |
| `PrimalItemConsumable_Mutagel_C` | 4× Mutagen (yields 408, so recipe needs special handling) |
| `PrimalItemConsumable_Mutagen_C` | 800× Mutagel (yields 6) |

For `Mutagel` (yields 408 from 4 Mutagen), store the per-craft yield
in a parallel map: `TMap<UClass*, int32> InstantChemBenchPerCraftYield`.

This table is ugly. It's also version-independent and works
without introspecting the bench's internal state. The first
preference is the live `GetResourceRequirements` call; fall back to
this only if your Dev Kit version doesn't expose it.

---

## Replication order

1. Client clicks button
2. `OnInstantCraftAllClicked` (client) calls `ServerInstantCraftAll`
3. Server executes the function, consumes, spawns, refunds on fail
4. Server multicast `OnInstantCraftAllCompleted` or `OnInstantCraftAllFailed`
5. Inventory replication carries the bench's new state to the
   client's bench panel automatically
6. Client sees bench inventory update + HUD flash + SFX

There is no new persistent state on the bench. The bench is
state-equivalent to the vanilla one.
