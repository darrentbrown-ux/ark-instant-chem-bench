# Testing the Instant Chem Bench

## Single-player

1. Launch ASE/ASA
2. Host > Single Player > enable `InstantChemBench` mod > Start
3. Console (`~`):
   ```
   cheat giveitem "Blueprint'/Game/Mods/InstantChemBench/Items/PrimalItemStructure_InstantChemBench.PrimalItemStructure_InstantChemBench'" 1 0 0
   cheat unlockengram "Blueprint'/Game/Mods/InstantChemBench/Engrams/EngramEntry_InstantChemBench.EngramEntry_InstantChemBench'"
   cheat giveitem "Blueprint'/Game/PrimalEarth/CoreBlueprints/Items/Consumables/PrimalItemConsumable_Sparkpowder.PrimalItemConsumable_Sparkpowder'" 400 0 0
   cheat giveitem "Blueprint'/Game/PrimalEarth/CoreBlueprints/Items/Consumables/PrimalItemConsumable_Stone.PrimalItemConsumable_Stone'" 200 0 0
   cheat giveitem "Blueprint'/Game/PrimalEarth/CoreBlueprints/Items/Consumables/PrimalItemConsumable_Flint.PrimalItemConsumable_Flint'" 200 0 0
   cheat giveitem "Blueprint'/Game/PrimalEarth/CoreBlueprints/Items/Consumables/PrimalItemConsumable_Charcoal.PrimalItemConsumable_Charcoal'" 200 0 0
   ```
4. Place the Instant Chem Bench, power it (gasoline + generator)
5. Open the bench crafting panel
6. Verify: the panel renders identically to vanilla, plus the
   "INSTANT CRAFT ALL" button is visible at the bottom
7. Select a recipe (e.g. Gunpowder)
8. Verify: button becomes enabled
9. Load the bench inventory with materials
10. Click INSTANT CRAFT ALL
11. Expected: bench inventory drains, player inventory fills with
    the output, SFX plays, HUD flashes

## Edge cases

| Case | Expected |
|---|---|
| Click button with no recipe selected | Button disabled, click does nothing |
| Click button with bench empty | No-op, no materials lost, no error |
| Click button with materials for 2.5 batches | Crafts 2 batches (floor), leftover materials remain |
| Click button with partial inputs (e.g. 1/4 of a batch) | No-op, no materials lost (atomicity test) |
| Click button while inventory is full | Output drops on ground at bench, no material loss |
| Open bench, log out, log in, click button | Works — server state is authoritative |
| Two players can both click the button simultaneously | Each click processes independently, no double-spend |

## Multiplayer

1. **Host**: non-dedicated listen server, enable mod
2. **Client 2**: join, must also have mod subscribed
3. Player 1 places the bench, loads it with materials
4. Player 1 clicks INSTANT CRAFT ALL
5. Expected: Player 1's bench updates. Player 2 sees the updated
   bench inventory automatically.
6. Player 2 places their own bench, loads it
7. Player 2 clicks their bench's button
8. Expected: Player 2's bench updates independently
9. Host disconnects mid-craft (use `/quit` on host console):
   Client's bench inventory should be unchanged (server is
   source of truth; no partial state was committed)

## Server admin (dedicated)

The mod uses no admin commands. All logic is server-side, gated by
the standard `BPServerHandleUseItem`/`Server` RPC pattern.

If you later add admin commands (e.g. `/refill-instant-bench`),
wrap them in `IsServer()` checks and validate the caller's
player state.
