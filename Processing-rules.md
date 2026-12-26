A [processing rule](Content-elements#processingrules) changes a prefab as it is placed, without a change to its file:

```xml
<ProcessingRules Id="Harmless">
  <RemoveBlocks Type="Warhead" />
  <RemoveBlocks Name="DeleteThisBlock" />
  <ClearInventories Type="CargoContainer" />
</ProcessingRules>
```

- Structures, profiles and `Defaults` name the set with `Processing`. It can name several, with commas between them. A
  structure with `Processing` of its own doesn't get the rules of its profile or of `Defaults`, so list those it still
  needs as well.
- **A mistake in a set costs the whole set and every structure that uses it,** as the grids would otherwise keep blocks
  they should lose. This is so for an unknown element or attribute, a `RemoveBlocks` without `Name`, `Type` and
  `Subtype`, and a `ClearInventories` where those you write are all empty.
- **A mistyped block type or name costs nothing but the rule,** and the grid appears with the block. A type or subtype
  that the game doesn't have gives a warning, so look at the warnings in `/sy errors` too. A wrong `Name` gives none.
- A rule, [`RemoveBlocks`](Content-elements#removeblocks) or
  [`ClearInventories`](Content-elements#clearinventories), picks blocks by `Name`, `Type` and `Subtype`. All that you
  write must match exactly, with the same capitals.
- **Type and subtype** stand in the prefab file, in the element of the block. `xsi:type="MyObjectBuilder_Warhead"` is
  `Type="Warhead"`, without `MyObjectBuilder_`. The subtype is its `<SubtypeName>`, which can be empty. For a block with
  an inventory the [authoring tool](Loot-and-datapads#copy-a-block-selector) copies both.
- **`Name` is the custom name that is saved in the prefab.** A block that was never renamed has none there. Use `Type`
  or `Subtype` for it.
- `<ClearInventories />` without any of the three empties every container of the grid, also turrets, reactors and gas
  generators. What is loaded in a gun stays in it.

**Parts that nothing holds.** If a removed block was all that held a part of the grid, the part comes loose as soon as
the grid appears:

- The largest part stays the grid that was placed. Every other part becomes a grid of its own and keeps its owner.
- A part of a building stays static as long as it touches the ground or ends within about 10 cm above it. One that hangs
  in the air falls, and takes damage as it falls.
- The box and the height are those of the whole grid, before anything comes loose.
- To keep the grid whole, don't remove that block, or connect the part in the prefab with another one.

## Check what a prefab still does

A grid appears with its devices as they were saved. Scrapyard stops and disarms nothing. With power, an armed warhead, a
sensor, a timer or a turret works as soon as the grid stands, and a hostile owner makes turrets shoot at players. So a
prefab can hold a trap. Before you save a prefab, switch off or disarm what should be dead, or remove such blocks with a
rule.

**Projectors:** the blocks of a cluster have no builder, so they count against nobody's block limits. A projector on a
wreck therefore projects without the check of block limits, even after a player has taken it over. Where limits matter,
remove them with `<RemoveBlocks Type="Projector" />`.
