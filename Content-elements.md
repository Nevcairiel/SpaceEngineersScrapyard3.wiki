<!-- Made from the schema of the content by projects/ContentSchema. Don't edit it here. -->

Every element that a content file can have, with its attributes. The same texts are in `Scrapyard.xsd`, for your XML editor.

A mistake in an attribute costs what stands under *If wrong*. Where it costs something else, the attribute says so.

| Element | What it is |
| --- | --- |
| [`ScrapyardManifest`](#scrapyardmanifest) | The first element of Scrapyard/Manifest.xml, which makes a mod a content mod. |
| [`ScrapyardContent`](#scrapyardcontent) | The first element of a file that the manifest lists. |
| [`File`](#file) | Another file with content. |
| [`Defaults`](#defaults) | Values that hold for your whole mod, where nothing else is written. |
| [`StructureProfile`](#structureprofile) | A named set of values that several structures share. |
| [`SlotProfile`](#slotprofile) | A named set of values that several slots share, with one placement at most. |
| [`Structure`](#structure) | A building or vehicle, made from a prefab. |
| [`Pool`](#pool) | Gives one of its entries, by chance. |
| [`Theme`](#theme) | A whole cluster: an anchor and the slots around it. |
| [`LootRules`](#lootrules) | A named set of rules that fill containers. |
| [`DatapadSet`](#datapadset) | A named set of texts for the datapads that loot can bring. |
| [`ProcessingRules`](#processingrules) | A named set of rules that change a prefab as it is placed. |
| [`Pose`](#pose-in-structureprofile) in StructureProfile | One way the grid can lie, such as on its side. Each grid draws one of them. |
| [`Pose`](#pose-in-structure) in Structure | One way the grid can lie, such as on its side. Each grid draws one of them. |
| [`Pose`](#pose-in-entry) in Entry | One way the grid can lie, such as on its side. Each grid draws one of them. |
| [`Entry`](#entry-in-pool) in Pool | One choice of the pool. |
| [`Entry`](#entry-in-slot) in Slot | One choice of the slot. |
| [`Entry`](#entry-in-anchor) in Anchor | One choice of the anchor. |
| [`Signal`](#signal-in-defaults) in Defaults | The marker on the HUD that leads players to a cluster nobody has visited yet. |
| [`Signal`](#signal-in-theme) in Theme | The marker on the HUD that leads players to a cluster nobody has visited yet. |
| [`Slot`](#slot-in-theme) in Theme | Places something around the anchor. |
| [`Slot`](#slot-in-structure) in Structure | Places something around this structure, or in it. |
| [`Slot`](#slot-in-entry) in Entry | Places something around this structure, or in it. |
| [`Anchor`](#anchor) | The main grid in the middle of the cluster. |
| [`Scatter`](#scatter-in-slot) in Slot | Puts each grid at a random spot around the parent, on the ground there. |
| [`Scatter`](#scatter-in-slotprofile) in SlotProfile | Puts each grid at a random spot around the parent, on the ground there. |
| [`Pinned`](#pinned-in-slot) in Slot | Puts one grid at a fixed spot in or on its parent. |
| [`Pinned`](#pinned-in-slotprofile) in SlotProfile | Puts one grid at a fixed spot in or on its parent. |
| [`Line`](#line-in-slot) in Slot | A row of grids, such as a fence or a train. |
| [`Line`](#line-in-slotprofile) in SlotProfile | A row of grids, such as a fence or a train. |
| [`Line`](#line-in-anchor) in Anchor | A row of grids, such as a fence or a train. |
| [`Up`](#up-in-structure) in Structure | Which way is up, along the axes of the grid's blocks. |
| [`Up`](#up-in-entry) in Entry | Which way is up, along the axes of the grid's blocks. |
| [`Up`](#up-in-pinned) in Pinned | Which way is up, counted from where the parent faces. |
| [`Forward`](#forward-in-structure) in Structure | Which way is ahead, along the axes of the grid's blocks. |
| [`Forward`](#forward-in-entry) in Entry | Which way is ahead, along the axes of the grid's blocks. |
| [`Forward`](#forward-in-pinned) in Pinned | Which way is ahead, counted from where the parent faces. |
| [`Footprint`](#footprint-in-structure) in Structure | A box in place of the one around all blocks, for a grid with a long overhang. |
| [`Footprint`](#footprint-in-entry) in Entry | A box in place of the one around all blocks, for a grid with a long overhang. |
| [`Pivot`](#pivot-in-structure) in Structure | Moves the point by which the grid is placed. |
| [`Pivot`](#pivot-in-entry) in Entry | Moves the point by which the grid is placed. |
| [`Min`](#min) | The corner with the smaller values. |
| [`Max`](#max) | The corner with the larger values. |
| [`Offset`](#offset-in-pinned) in Pinned | The spot, counted from the pivot of the parent: x to the right, y up, -z ahead. |
| [`Offset`](#offset-in-line) in Line | A fixed spot for the first grid, counted from the pivot of the parent. |
| [`Conditions`](#conditions-in-defaults) in Defaults | On which planets the themes of this mod come. |
| [`Conditions`](#conditions-in-theme) in Theme | On which planets it comes. |
| [`Conditions`](#conditions-in-entry) in Entry | On which planets it comes. |
| [`Conditions`](#conditions-in-anchor) in Anchor | On which planets it comes. |
| [`Conditions`](#conditions-in-slot) in Slot | On which planets it comes. |
| [`Atmosphere`](#atmosphere) | Whether the planet has to have an atmosphere (Required), must not have one (Forbidden), or both are fine (Any). |
| [`Planets`](#planets) | The kinds of planet, such as EarthLike or Mars, and not the name a player gave. |
| [`Rule`](#rule) | Fills matching blocks with what a container type gives. |
| [`Block`](#block) | A type of block that is filled. |
| [`Datapads`](#datapads) | Adds datapads to the loot of this rule. |
| [`Datapad`](#datapad) | One text of the set. |
| [`RemoveBlocks`](#removeblocks) | Removes blocks from the prefab. |
| [`ClearInventories`](#clearinventories) | Empties the inventories of blocks. |

## ScrapyardManifest

The first element of Scrapyard/Manifest.xml, which makes a mod a content mod.

- **Limits:** What stands in the manifest is read first, then its files in their order. The settings of a world don't belong here.
- **If left out:** Scrapyard takes nothing from the mod.
- **If wrong:** a mistake in SchemaVersion, Id or Defaults costs all content of the mod.
- **Can contain:** [`File`](#file), [`Defaults`](#defaults), [`StructureProfile`](#structureprofile), [`SlotProfile`](#slotprofile), [`Structure`](#structure), [`Pool`](#pool), [`Theme`](#theme), [`LootRules`](#lootrules), [`DatapadSet`](#datapadset), [`ProcessingRules`](#processingrules).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `SchemaVersion` | The version of this format, always 1. |  | Required. |
| `Id` | The name of your mod, by which other mods and admins name your content. Choose it for good. If two mods have the same, only the first is used. | ASCII letters, digits, '\_' and '-'. | Required. |

```xml
<ScrapyardManifest SchemaVersion="1" Id="MyMod">
```

## ScrapyardContent

The first element of a file that the manifest lists.

- **If left out:** Required.
- **If wrong:** the file is left out.
- **Can contain:** [`StructureProfile`](#structureprofile), [`SlotProfile`](#slotprofile), [`Structure`](#structure), [`Pool`](#pool), [`Theme`](#theme), [`LootRules`](#lootrules), [`DatapadSet`](#datapadset), [`ProcessingRules`](#processingrules).

```xml
<ScrapyardContent xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="Scrapyard.xsd">
```

## File

Another file with content.

- **Stands in:** [`ScrapyardManifest`](#scrapyardmanifest). Can be there several times.
- **If left out:** only what stands in the manifest is read.
- **If wrong:** the file is left out.
- **Its text:** The path from the folder of your mod, such as Scrapyard/Farm.xml. Keep it out of the Data folder. A path outside the mod isn't read, and one that stands there twice is read once. Takes a nonempty path. It can't be empty.

```xml
<File>Scrapyard/Farm.xml</File>
```

## Defaults

Values that hold for your whole mod, where nothing else is written.

- **Stands in:** [`ScrapyardManifest`](#scrapyardmanifest).
- **If left out:** the built-in values hold, and each theme needs an Owner of its own.
- **If wrong:** a mistake in SchemaVersion, Id or Defaults costs all content of the mod.
- **Can contain:** [`Signal`](#signal-in-defaults), [`Conditions`](#conditions-in-defaults).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Owner` | The tag of the faction that owns the clusters of your themes. Without spaces around it. | a faction tag, such as SCRAP. | each theme needs one of its own. |
| `GroundOffset` | Sinks a building or lifts a dynamic grid, counted from the highest ground below its box. A building takes only values below 0. As it is sunk by 0.5 m anyway, 0 to -0.5 changes nothing. A dynamic grid takes only values above 0. | a number, in metres. | 0. |
| `MaxSlope` | The steepest ground the grid may stand on. 90 switches the check off. | a number from 0 to 90, in degrees. | 25. |
| `MaxHeightVariation` | How far the ground below the box may go up and down. For a dynamic grid it counts from the slope it lies on. | a number of 0 or more, in metres. | 3. |
| `Processing` | The ProcessingRules that change the prefab, with commas between them. A profile or structure with a Processing of its own doesn't get these. `Processing=""` means none. If a set doesn't exist, the structure is left out. | Each item is an id, or ModId/Id for another mod's, without ',' and without spaces around it. | none. |
| `Loot` | The LootRules for your themes, and for your structures when they are placed alone. `Loot=""` means none. If the set doesn't exist, the grid gets none. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | none. |
| `Spacing` | How far the grids of a slot stay away from the others of the cluster. | a number of 0 or more, in metres. | 0. |

```xml
<Defaults Owner="SCRAP" Loot="BasicLoot" />
```

## StructureProfile

A named set of values that several structures share.

- **Stands in:** [`ScrapyardManifest`](#scrapyardmanifest) or [`ScrapyardContent`](#scrapyardcontent). Can be there several times.
- **If left out:** structures have their own values and those from Defaults.
- **If wrong:** the profile is lost, with every structure that uses it.
- **Can contain:** [`Pose`](#pose-in-structureprofile).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Id` | The name by which others refer to it. If two of a kind have the same Id in this mod, both are lost. | an id without '/' or ',' and without spaces around it. | Required. |
| `GroundOffset` | Sinks a building or lifts a dynamic grid, counted from the highest ground below its box. A building takes only values below 0. As it is sunk by 0.5 m anyway, 0 to -0.5 changes nothing. A dynamic grid takes only values above 0. | a number, in metres. | from Defaults, else 0. |
| `MaxSlope` | The steepest ground the grid may stand on. 90 switches the check off. | a number from 0 to 90, in degrees. | from Defaults, else 25. |
| `MaxHeightVariation` | How far the ground below the box may go up and down. For a dynamic grid it counts from the slope it lies on. | a number of 0 or more, in metres. | from Defaults, else 3. |
| `Processing` | The ProcessingRules that change the prefab, with commas between them. They take the place of those from Defaults, they aren't added. `Processing=""` means none. If a set doesn't exist, the structure is left out. | Each item is an id, or ModId/Id for another mod's, without ',' and without spaces around it. | from Defaults, else none. |
| `Loot` | The LootRules for the structures with this profile. `Loot=""` means none. If the set doesn't exist, the grid gets none. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | from the theme. If placed alone, from Defaults. |

```xml
<StructureProfile Id="Building" GroundOffset="-1.5" MaxSlope="8" MaxHeightVariation="2" Processing="Harmless" Loot="BasicLoot" />
```

## SlotProfile

A named set of values that several slots share, with one placement at most.

- **Stands in:** [`ScrapyardManifest`](#scrapyardmanifest) or [`ScrapyardContent`](#scrapyardcontent). Can be there several times.
- **If left out:** slots have their own values.
- **If wrong:** the profile is lost, with every slot that uses it. Such a slot counts as required unless it writes Required itself, and then costs its parent too.
- **Contains one of:** [`Scatter`](#scatter-in-slotprofile), [`Pinned`](#pinned-in-slotprofile), [`Line`](#line-in-slotprofile).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Id` | The name by which others refer to it. If two of a kind have the same Id in this mod, both are lost. | an id without '/' or ',' and without spaces around it. | Required. |
| `Count` | How many grids. Both ends of a range can come up. A Pinned slot takes 1 at most. With 0 nothing comes, which gives a warning. | a whole number or a range such as 3-4, without spaces. | 1. |
| `Chance` | The chance that the slot is used at all, for all its grids together. With 0 nothing comes, which gives a warning. | a number from 0 to 1. | 1. |
| `Spacing` | How far its grids stay away from the others of the cluster. Between two grids the larger value counts. If it is larger than the Distance, the grid never finds room. | a number of 0 or more, in metres. | from Defaults, else 0. |
| `Required` | The parent can't stand here without this slot. One grid that stands is enough. Holds for the slots that don't write Required. | true or false. | false. |
| `Poses` | Lets each grid draw one of its structure's poses. With false the grids come as built. Slots that the grids have themselves aren't affected. | true or false. | true. |

```xml
<SlotProfile Id="NearAnchor" Count="1-2" Chance="0.7" Spacing="4" Required="true" Poses="false">
  <Scatter Distance="5-10" />
</SlotProfile>
```

## Structure

A building or vehicle, made from a prefab.

- **Stands in:** [`ScrapyardManifest`](#scrapyardmanifest) or [`ScrapyardContent`](#scrapyardcontent). Can be there several times.
- **If left out:** a structure can also be written in an Entry with Prefab.
- **If wrong:** the structure is left out, with the entries that need it.
- **Can contain:** [`Pose`](#pose-in-structure), [`Slot`](#slot-in-structure), [`Up`](#up-in-structure), [`Forward`](#forward-in-structure), [`Footprint`](#footprint-in-structure), [`Pivot`](#pivot-in-structure).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Prefab` | The name of the prefab: its SubtypeId in the prefab file, not the name of the file. | a prefab name. | Required. |
| `Id` | The id of the structure. If two of a kind have the same Id in this mod, both are lost. A structure and a pool can't have the same Id either. | an id without '/' or ',' and without spaces around it. | the name of the prefab. |
| `Profile` | The StructureProfile whose values it takes. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | none. |
| `ForceStatic` | Makes the base of a building static if the prefab was saved without a station. Needs exactly one large grid that holds all others by rotors, hinges, pistons or wheels. | true or false. | false. |
| `Yaw` | Says where the front is if Scrapyard takes the wrong side, clockwise seen from above. 180 turns round a vehicle that faces backwards. Without it a cockpit or Remote Control says where the front is, else the grid. Not together with Up and Forward. | a number from -360 to 360, in degrees. | the front stays where it was found, or as Up and Forward say. |
| `GroundOffset` | Sinks a building or lifts a dynamic grid, counted from the highest ground below its box. A building takes only values below 0. As it is sunk by 0.5 m anyway, 0 to -0.5 changes nothing. A dynamic grid takes only values above 0. | a number, in metres. | from its Profile, else from Defaults, else 0. |
| `MaxSlope` | The steepest ground the grid may stand on. 90 switches the check off. | a number from 0 to 90, in degrees. | from its Profile, else from Defaults, else 25. |
| `MaxHeightVariation` | How far the ground below the box may go up and down. For a dynamic grid it counts from the slope it lies on. | a number of 0 or more, in metres. | from its Profile, else from Defaults, else 3. |
| `Processing` | The ProcessingRules that change the prefab, with commas between them. They take the place of those from the Profile and Defaults, they aren't added. `Processing=""` means none. If a set doesn't exist, the structure is left out. | Each item is an id, or ModId/Id for another mod's, without ',' and without spaces around it. | from its Profile, else from Defaults, else none. |
| `Loot` | The LootRules for this structure. `Loot=""` means none. If the set doesn't exist, the grid gets none. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | from its Profile, else from the theme. If placed alone, from Defaults. |

```xml
<Structure Prefab="My Silo" MaxSlope="8" MaxHeightVariation="2" />
```

## Pool

Gives one of its entries, by chance.

- **Stands in:** [`ScrapyardManifest`](#scrapyardmanifest) or [`ScrapyardContent`](#scrapyardcontent). Can be there several times.
- **If left out:** a slot can also name a structure, or have entries itself.
- **If wrong:** the pool or the addition is left out.
- **Can contain:** [`Entry`](#entry-in-pool).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Id` | The name by which others refer to it. If two of a kind have the same Id in this mod, both are lost. A structure and a pool can't have the same Id either. With `Mode="Extend"` it is the id of what to add to, or ModId/Id for another mod's, without ',' and without spaces around it. | an id without '/' or ',' and without spaces around it. | Required. |
| `Mode` | `Mode="Extend"` adds entries to a pool that exists, mostly one of another mod. Nothing else of it can be changed. **If wrong:** the addition is left out. What it should add to stays as it is. | Extend. | this is a definition of its own. |
| `Profile` | The StructureProfile for the entries with Prefab that name none. Entries with Ref don't get it. **If wrong:** a name that can't be read costs the pool, together with these structures. If there is no such profile, only these structures are left out. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | none. |
| `NothingWeight` | How often the pool gives no grid, compared with the weights of its entries. Not together with `Mode="Extend"`. An anchor must always give a grid. So its pool, and any pool below that, can't have a NothingWeight, or the theme is left out. If another mod's addition is the reason, only that entry is. An anchor with a Line may have one: its first grid always comes, and the later ones can leave gaps. | a number of 0 or more. | 0. |

```xml
<Pool Id="Sheds">
  <Entry Prefab="Shed Long" />
  <Entry Prefab="Shed Short" />
</Pool>
```

## Theme

A whole cluster: an anchor and the slots around it.

- **Stands in:** [`ScrapyardManifest`](#scrapyardmanifest) or [`ScrapyardContent`](#scrapyardcontent). Can be there several times.
- **If left out:** the director has no such cluster to place.
- **If wrong:** the theme or the addition is left out.
- **Can contain:** [`Signal`](#signal-in-theme), [`Slot`](#slot-in-theme), [`Anchor`](#anchor), [`Conditions`](#conditions-in-theme).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Id` | The name by which others refer to it. If two of a kind have the same Id in this mod, both are lost. With `Mode="Extend"` it is the id of what to add to, or ModId/Id for another mod's, without ',' and without spaces around it. | an id without '/' or ',' and without spaces around it. | Required. |
| `Mode` | `Mode="Extend"` adds slots to a theme that exists, mostly one of another mod. Nothing else of it can be changed. **If wrong:** the addition is left out. What it should add to stays as it is. | Extend. | this is a definition of its own. |
| `Owner` | The tag of the faction that owns the clusters of this theme. Not together with `Mode="Extend"`. Without spaces around it. | a faction tag, such as SCRAP. | from Defaults. Without one there either, the theme is left out. |
| `Weight` | How often the theme comes, compared with all themes of all mods that fit the planet. Not together with `Mode="Extend"`. 0 means never, and gives a warning. | a number of 0 or more. | 1. |
| `Loot` | The loot for structures that name none themselves. Not together with `Mode="Extend"`. `Loot=""` means none. If the set doesn't exist, the grid gets none. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | from Defaults, else none. |

```xml
<Theme Id="Farm" Weight="2">
  <Anchor Ref="My Silo" />
  <Slot Ref="Sheds" Count="1-3">
    <Scatter Distance="15-30" />
  </Slot>
</Theme>
```

## LootRules

A named set of rules that fill containers.

- **Stands in:** [`ScrapyardManifest`](#scrapyardmanifest) or [`ScrapyardContent`](#scrapyardcontent). Can be there several times.
- **If left out:** there is no such set.
- **If wrong:** the set can't be used. What names it stays, but gets no loot from it.
- **Can contain:** [`Rule`](#rule).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Id` | The name by which others refer to it. If two of a kind have the same Id in this mod, both are lost. | an id without '/' or ',' and without spaces around it. | Required. |

```xml
<LootRules Id="BasicLoot">
  <Rule Container="MyCargoLoot" Count="0-6">
    <Block Type="CargoContainer" Subtype="LargeBlockSmallContainer" />
  </Rule>
  <Rule Container="MyLockerLoot" Fraction="0.5">
    <Block Type="CargoContainer" Subtype="LargeBlockLockers" />
    <Datapads From="SettlerStories" Chance="0.2" Count="1" />
  </Rule>
</LootRules>
```

## DatapadSet

A named set of texts for the datapads that loot can bring.

- **Stands in:** [`ScrapyardManifest`](#scrapyardmanifest) or [`ScrapyardContent`](#scrapyardcontent). Can be there several times.
- **If left out:** there is no such set.
- **If wrong:** the set can't be used. Rules that name it keep their other loot.
- **Can contain:** [`Datapad`](#datapad).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Id` | The name by which others refer to it. If two of a kind have the same Id in this mod, both are lost. | an id without '/' or ',' and without spaces around it. | Required. |

```xml
<DatapadSet Id="SettlerStories">
  <Datapad Title="Day 41" Weight="2">We have water for six days. After that we walk to the depot.</Datapad>
</DatapadSet>
```

## ProcessingRules

A named set of rules that change a prefab as it is placed.

- **Stands in:** [`ScrapyardManifest`](#scrapyardmanifest) or [`ScrapyardContent`](#scrapyardcontent). Can be there several times.
- **If left out:** there is no such set.
- **If wrong:** the whole set is lost, with every structure that uses it.
- **Can contain:** [`RemoveBlocks`](#removeblocks), [`ClearInventories`](#clearinventories).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Id` | The name by which others refer to it. If two of a kind have the same Id in this mod, both are lost. | an id without '/' or ',' and without spaces around it. | Required. |

```xml
<ProcessingRules Id="Harmless">
  <RemoveBlocks Type="Warhead" />
  <ClearInventories Type="CargoContainer" />
</ProcessingRules>
```

## Pose

### Pose in StructureProfile

One way the grid can lie, such as on its side. Each grid draws one of them.

- **Stands in:** [`StructureProfile`](#structureprofile). Can be there several times.
- **Limits:** Angles count from how the grid stands without a pose. The poses of a structure replace all of its profile's. A single Pose without attributes is the grid as built. Poses that turn the grid can't go together with a Footprint, a Pivot, a pinned slot or a Line with an Offset on it.
- **If left out:** structures stand as built, or have their own poses.
- **If wrong:** the profile is lost, with every structure that uses it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Roll` | Rolls the grid to its right. 90 lays it on its right side, 180 on its roof. Roll comes first, then Pitch, then Yaw. | a number from -360 to 360, in degrees. | 0. |
| `Pitch` | Lifts the front. 90 stands the grid on its tail. Roll comes first, then Pitch, then Yaw. | a number from -360 to 360, in degrees. | 0. |
| `Yaw` | Turns the grid clockwise, seen from above. Roll comes first, then Pitch, then Yaw. The Yaw of a structure goes the other way, as it says where the front is. | a number from -360 to 360, in degrees. | 0. |
| `Weight` | How often this pose comes, compared with the others of the structure. Doesn't change how often the grid itself comes. 0 means never, and gives a warning. One pose needs a Weight above 0. | a number of 0 or more. | 1. |

```xml
<Pose Roll="90" />
```

### Pose in Structure

One way the grid can lie, such as on its side. Each grid draws one of them.

- **Stands in:** [`Structure`](#structure). Can be there several times.
- **Limits:** Angles count from how the grid stands without a pose. The poses of a structure replace all of its profile's. A single Pose without attributes is the grid as built. Poses that turn the grid can't go together with a Footprint, a Pivot, a pinned slot or a Line with an Offset on it.
- **If left out:** from its Profile, else as built.
- **If wrong:** the structure is left out, with the entries that need it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Roll` | Rolls the grid to its right. 90 lays it on its right side, 180 on its roof. Roll comes first, then Pitch, then Yaw. | a number from -360 to 360, in degrees. | 0. |
| `Pitch` | Lifts the front. 90 stands the grid on its tail. Roll comes first, then Pitch, then Yaw. | a number from -360 to 360, in degrees. | 0. |
| `Yaw` | Turns the grid clockwise, seen from above. Roll comes first, then Pitch, then Yaw. The Yaw of a structure goes the other way, as it says where the front is. | a number from -360 to 360, in degrees. | 0. |
| `Weight` | How often this pose comes, compared with the others of the structure. Doesn't change how often the grid itself comes. 0 means never, and gives a warning. One pose needs a Weight above 0. | a number of 0 or more. | 1. |

```xml
<Pose Roll="90" />
```

### Pose in Entry

One way the grid can lie, such as on its side. Each grid draws one of them.

- **Stands in:** [`Entry`](#entry). Can be there several times.
- **Limits:** Angles count from how the grid stands without a pose. The poses of a structure replace all of its profile's. A single Pose without attributes is the grid as built. Poses that turn the grid can't go together with a Footprint, a Pivot, a pinned slot or a Line with an Offset on it.
- **If left out:** from its Profile, else as built.
- **If wrong:** the structure is left out, with the entries that need it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Roll` | Rolls the grid to its right. 90 lays it on its right side, 180 on its roof. Roll comes first, then Pitch, then Yaw. | a number from -360 to 360, in degrees. | 0. |
| `Pitch` | Lifts the front. 90 stands the grid on its tail. Roll comes first, then Pitch, then Yaw. | a number from -360 to 360, in degrees. | 0. |
| `Yaw` | Turns the grid clockwise, seen from above. Roll comes first, then Pitch, then Yaw. The Yaw of a structure goes the other way, as it says where the front is. | a number from -360 to 360, in degrees. | 0. |
| `Weight` | How often this pose comes, compared with the others of the structure. Doesn't change how often the grid itself comes. 0 means never, and gives a warning. One pose needs a Weight above 0. | a number of 0 or more. | 1. |

```xml
<Pose Roll="90" />
```

## Entry

### Entry in Pool

One choice of the pool.

- **Stands in:** [`Pool`](#pool). Can be there several times.
- **Limits:** Write either Ref for something defined elsewhere, or Prefab for a structure on the spot, which can have everything that a Structure has.
- **If left out:** Required. A pool needs at least one of its own with a Weight above 0. An addition without any gives a warning.
- **If wrong:** the entry is left out. If the mistake is in the settings of its structure, that is lost too.
- **Can contain:** [`Pose`](#pose-in-entry), [`Slot`](#slot-in-entry), [`Up`](#up-in-entry), [`Forward`](#forward-in-entry), [`Footprint`](#footprint-in-entry), [`Pivot`](#pivot-in-entry), [`Conditions`](#conditions-in-entry).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Prefab` | The name of the prefab: its SubtypeId in the prefab file, not the name of the file. | a prefab name. | Ref says what comes. |
| `Id` | The id of the structure. If two of a kind have the same Id in this mod, both are lost. A structure and a pool can't have the same Id either. Only together with Prefab. An entry with Ref and this is left out. | an id without '/' or ',' and without spaces around it. | the name of the prefab. |
| `Profile` | The StructureProfile whose values it takes. Only together with Prefab. An entry with Ref and this is left out. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | that of the pool, else none. |
| `ForceStatic` | Makes the base of a building static if the prefab was saved without a station. Needs exactly one large grid that holds all others by rotors, hinges, pistons or wheels. Only together with Prefab. An entry with Ref and this is left out. | true or false. | false. |
| `Yaw` | Says where the front is if Scrapyard takes the wrong side, clockwise seen from above. 180 turns round a vehicle that faces backwards. Without it a cockpit or Remote Control says where the front is, else the grid. Not together with Up and Forward. Only together with Prefab. An entry with Ref and this is left out. | a number from -360 to 360, in degrees. | the front stays where it was found, or as Up and Forward say. |
| `GroundOffset` | Sinks a building or lifts a dynamic grid, counted from the highest ground below its box. A building takes only values below 0. As it is sunk by 0.5 m anyway, 0 to -0.5 changes nothing. A dynamic grid takes only values above 0. Only together with Prefab. An entry with Ref and this is left out. | a number, in metres. | from its Profile, else from Defaults, else 0. |
| `MaxSlope` | The steepest ground the grid may stand on. 90 switches the check off. Only together with Prefab. An entry with Ref and this is left out. | a number from 0 to 90, in degrees. | from its Profile, else from Defaults, else 25. |
| `MaxHeightVariation` | How far the ground below the box may go up and down. For a dynamic grid it counts from the slope it lies on. Only together with Prefab. An entry with Ref and this is left out. | a number of 0 or more, in metres. | from its Profile, else from Defaults, else 3. |
| `Processing` | The ProcessingRules that change the prefab, with commas between them. They take the place of those from the Profile and Defaults, they aren't added. `Processing=""` means none. If a set doesn't exist, the structure is left out. Only together with Prefab. An entry with Ref and this is left out. | Each item is an id, or ModId/Id for another mod's, without ',' and without spaces around it. | from its Profile, else from Defaults, else none. |
| `Loot` | The LootRules for this structure. `Loot=""` means none. If the set doesn't exist, the grid gets none. Only together with Prefab. An entry with Ref and this is left out. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | from its Profile, else from the theme. If placed alone, from Defaults. |
| `Ref` | The id of a structure or a pool. Pools can't lead back to themselves. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | Prefab says what comes. |
| `Weight` | How often the entry comes, compared with the others. 0 means never, and gives a warning. | a number of 0 or more. | 1 for a structure. A pool weighs as much as all its entries together, with its NothingWeight, except where a grid must come. |

```xml
<Entry Prefab="Shed Long" />
```

### Entry in Slot

One choice of the slot.

- **Stands in:** [`Slot`](#slot). Can be there several times.
- **Limits:** Write either Ref for something defined elsewhere, or Prefab for a structure on the spot, which can have everything that a Structure has.
- **If left out:** Ref says what comes.
- **If wrong:** the entry is left out. If the mistake is in the settings of its structure, that is lost too.
- **Can contain:** [`Pose`](#pose-in-entry), [`Slot`](#slot-in-entry), [`Up`](#up-in-entry), [`Forward`](#forward-in-entry), [`Footprint`](#footprint-in-entry), [`Pivot`](#pivot-in-entry), [`Conditions`](#conditions-in-entry).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Prefab` | The name of the prefab: its SubtypeId in the prefab file, not the name of the file. | a prefab name. | Ref says what comes. |
| `Id` | The id of the structure. If two of a kind have the same Id in this mod, both are lost. A structure and a pool can't have the same Id either. Only together with Prefab. An entry with Ref and this is left out. | an id without '/' or ',' and without spaces around it. | the name of the prefab. |
| `Profile` | The StructureProfile whose values it takes. Only together with Prefab. An entry with Ref and this is left out. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | none. |
| `ForceStatic` | Makes the base of a building static if the prefab was saved without a station. Needs exactly one large grid that holds all others by rotors, hinges, pistons or wheels. Only together with Prefab. An entry with Ref and this is left out. | true or false. | false. |
| `Yaw` | Says where the front is if Scrapyard takes the wrong side, clockwise seen from above. 180 turns round a vehicle that faces backwards. Without it a cockpit or Remote Control says where the front is, else the grid. Not together with Up and Forward. Only together with Prefab. An entry with Ref and this is left out. | a number from -360 to 360, in degrees. | the front stays where it was found, or as Up and Forward say. |
| `GroundOffset` | Sinks a building or lifts a dynamic grid, counted from the highest ground below its box. A building takes only values below 0. As it is sunk by 0.5 m anyway, 0 to -0.5 changes nothing. A dynamic grid takes only values above 0. Only together with Prefab. An entry with Ref and this is left out. | a number, in metres. | from its Profile, else from Defaults, else 0. |
| `MaxSlope` | The steepest ground the grid may stand on. 90 switches the check off. Only together with Prefab. An entry with Ref and this is left out. | a number from 0 to 90, in degrees. | from its Profile, else from Defaults, else 25. |
| `MaxHeightVariation` | How far the ground below the box may go up and down. For a dynamic grid it counts from the slope it lies on. Only together with Prefab. An entry with Ref and this is left out. | a number of 0 or more, in metres. | from its Profile, else from Defaults, else 3. |
| `Processing` | The ProcessingRules that change the prefab, with commas between them. They take the place of those from the Profile and Defaults, they aren't added. `Processing=""` means none. If a set doesn't exist, the structure is left out. Only together with Prefab. An entry with Ref and this is left out. | Each item is an id, or ModId/Id for another mod's, without ',' and without spaces around it. | from its Profile, else from Defaults, else none. |
| `Loot` | The LootRules for this structure. `Loot=""` means none. If the set doesn't exist, the grid gets none. Only together with Prefab. An entry with Ref and this is left out. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | from its Profile, else from the theme. If placed alone, from Defaults. |
| `Ref` | The id of a structure or a pool. Pools can't lead back to themselves. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | Prefab says what comes. |
| `Weight` | How often the entry comes, compared with the others. 0 means never, and gives a warning. | a number of 0 or more. | 1 for a structure. A pool weighs as much as all its entries together, with its NothingWeight, except where a grid must come. |

```xml
<Entry Ref="Cars" />
```

### Entry in Anchor

One choice of the anchor.

- **Stands in:** [`Anchor`](#anchor). Can be there several times.
- **Limits:** Write either Ref for something defined elsewhere, or Prefab for a structure on the spot, which can have everything that a Structure has.
- **If left out:** Ref says what comes.
- **If wrong:** the entry is left out. If the mistake is in the settings of its structure, that is lost too.
- **Can contain:** [`Pose`](#pose-in-entry), [`Slot`](#slot-in-entry), [`Up`](#up-in-entry), [`Forward`](#forward-in-entry), [`Footprint`](#footprint-in-entry), [`Pivot`](#pivot-in-entry), [`Conditions`](#conditions-in-entry).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Prefab` | The name of the prefab: its SubtypeId in the prefab file, not the name of the file. | a prefab name. | Ref says what comes. |
| `Id` | The id of the structure. If two of a kind have the same Id in this mod, both are lost. A structure and a pool can't have the same Id either. Only together with Prefab. An entry with Ref and this is left out. | an id without '/' or ',' and without spaces around it. | the name of the prefab. |
| `Profile` | The StructureProfile whose values it takes. Only together with Prefab. An entry with Ref and this is left out. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | none. |
| `ForceStatic` | Makes the base of a building static if the prefab was saved without a station. Needs exactly one large grid that holds all others by rotors, hinges, pistons or wheels. Only together with Prefab. An entry with Ref and this is left out. | true or false. | false. |
| `Yaw` | Says where the front is if Scrapyard takes the wrong side, clockwise seen from above. 180 turns round a vehicle that faces backwards. Without it a cockpit or Remote Control says where the front is, else the grid. Not together with Up and Forward. Only together with Prefab. An entry with Ref and this is left out. | a number from -360 to 360, in degrees. | the front stays where it was found, or as Up and Forward say. |
| `GroundOffset` | Sinks a building or lifts a dynamic grid, counted from the highest ground below its box. A building takes only values below 0. As it is sunk by 0.5 m anyway, 0 to -0.5 changes nothing. A dynamic grid takes only values above 0. Only together with Prefab. An entry with Ref and this is left out. | a number, in metres. | from its Profile, else from Defaults, else 0. |
| `MaxSlope` | The steepest ground the grid may stand on. 90 switches the check off. Only together with Prefab. An entry with Ref and this is left out. | a number from 0 to 90, in degrees. | from its Profile, else from Defaults, else 25. |
| `MaxHeightVariation` | How far the ground below the box may go up and down. For a dynamic grid it counts from the slope it lies on. Only together with Prefab. An entry with Ref and this is left out. | a number of 0 or more, in metres. | from its Profile, else from Defaults, else 3. |
| `Processing` | The ProcessingRules that change the prefab, with commas between them. They take the place of those from the Profile and Defaults, they aren't added. `Processing=""` means none. If a set doesn't exist, the structure is left out. Only together with Prefab. An entry with Ref and this is left out. | Each item is an id, or ModId/Id for another mod's, without ',' and without spaces around it. | from its Profile, else from Defaults, else none. |
| `Loot` | The LootRules for this structure. `Loot=""` means none. If the set doesn't exist, the grid gets none. Only together with Prefab. An entry with Ref and this is left out. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | from its Profile, else from the theme. If placed alone, from Defaults. |
| `Ref` | The id of a structure or a pool. Pools can't lead back to themselves. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | Prefab says what comes. |
| `Weight` | How often the entry comes, compared with the others. 0 means never, and gives a warning. | a number of 0 or more. | 1 for a structure. A pool weighs as much as all its entries together, with its NothingWeight, except where a grid must come. |

```xml
<Entry Ref="Dark hangar" />
```

## Signal

### Signal in Defaults

The marker on the HUD that leads players to a cluster nobody has visited yet.

- **Stands in:** [`Defaults`](#defaults).
- **Limits:** The admin decides whether markers show at all.
- **If left out:** the built-in one.
- **If wrong:** the inherited value is used, with a warning. Of two Signal elements neither counts.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Enabled` | Whether the clusters of your themes have a marker. | true or false. | true. |
| `Label` | The name a player reads when looking near the marker. A plain letter is one byte, é or ü two. | one nonblank line without controls, zero-width spaces or direction overrides, at most 64 UTF-8 bytes. | Salvage. |
| `Colour` | The colour of the marker. | #RRGGBB in hexadecimal. | #FFC341. |

```xml
<Signal Enabled="true" Label="Old yard" Colour="#C98B4A" />
```

### Signal in Theme

The marker on the HUD that leads players to a cluster nobody has visited yet.

- **Stands in:** [`Theme`](#theme).
- **Limits:** The admin decides whether markers show at all. Not together with `Mode="Extend"`.
- **If left out:** from Defaults.Signal, else the built-in one.
- **If wrong:** the inherited value is used, with a warning. Of two Signal elements neither counts.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Enabled` | Whether the clusters of this theme have a marker. | true or false. | from Defaults.Signal, else true. |
| `Label` | The name a player reads when looking near the marker. A plain letter is one byte, é or ü two. | one nonblank line without controls, zero-width spaces or direction overrides, at most 64 UTF-8 bytes. | from Defaults.Signal, else Salvage. |
| `Colour` | The colour of the marker. | #RRGGBB in hexadecimal. | from Defaults.Signal, else #FFC341. |

```xml
<Signal Enabled="true" Label="Old yard" Colour="#C98B4A" />
```

## Slot

### Slot in Theme

Places something around the anchor.

- **Stands in:** [`Theme`](#theme). Can be there several times.
- **Limits:** Needs a Ref or Entry elements, and one placement: Scatter, Pinned or Line, here or in its SlotProfile.
- **If left out:** nothing more comes.
- **If wrong:** the slot is left out. A required one costs its parent too, up to the whole theme. In an addition to another mod's theme it costs all slots of the addition.
- **Can contain:** [`Entry`](#entry-in-slot), [`Scatter`](#scatter-in-slot), [`Pinned`](#pinned-in-slot), [`Line`](#line-in-slot), [`Conditions`](#conditions-in-slot).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Ref` | The id of a structure or a pool. Not together with Entry elements. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | Entry elements say what comes. |
| `Profile` | The SlotProfile whose values it takes. If there is no such profile, the slot counts as required, unless Required is written here. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | none. |
| `Count` | How many grids. Both ends of a range can come up. A Pinned slot takes 1 at most. With 0 nothing comes, which gives a warning. | a whole number or a range such as 3-4, without spaces. | from its SlotProfile, else 1. |
| `Chance` | The chance that the slot is used at all, for all its grids together. With 0 nothing comes, which gives a warning. | a number from 0 to 1. | from its SlotProfile, else 1. |
| `Spacing` | How far its grids stay away from the others of the cluster. Between two grids the larger value counts. If it is larger than the Distance, the grid never finds room. | a number of 0 or more, in metres. | from its SlotProfile, else from Defaults, else 0. |
| `Required` | The parent can't stand here without this slot. One grid that stands is enough. A value that can't be read counts as true. | true or false. | from its SlotProfile, else false. |
| `Poses` | Lets each grid draw one of its structure's poses. With false the grids come as built. Slots that the grids have themselves aren't affected. | true or false. | from its SlotProfile, else true. |

```xml
<Slot Ref="Sheds" Count="1-3">
  <Scatter Distance="15-30" />
</Slot>
```

### Slot in Structure

Places something around this structure, or in it.

- **Stands in:** [`Structure`](#structure). Can be there several times.
- **Limits:** Needs a Ref or Entry elements, and one placement: Scatter, Pinned or Line, here or in its SlotProfile.
- **If left out:** nothing more comes.
- **If wrong:** the slot is left out. A required one costs its parent too, up to the whole theme. In an addition to another mod's theme it costs all slots of the addition.
- **Can contain:** [`Entry`](#entry-in-slot), [`Scatter`](#scatter-in-slot), [`Pinned`](#pinned-in-slot), [`Line`](#line-in-slot), [`Conditions`](#conditions-in-slot).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Ref` | The id of a structure or a pool. Not together with Entry elements. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | Entry elements say what comes. |
| `Profile` | The SlotProfile whose values it takes. If there is no such profile, the slot counts as required, unless Required is written here. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | none. |
| `Count` | How many grids. Both ends of a range can come up. A Pinned slot takes 1 at most. With 0 nothing comes, which gives a warning. | a whole number or a range such as 3-4, without spaces. | from its SlotProfile, else 1. |
| `Chance` | The chance that the slot is used at all, for all its grids together. With 0 nothing comes, which gives a warning. | a number from 0 to 1. | from its SlotProfile, else 1. |
| `Spacing` | How far its grids stay away from the others of the cluster. Between two grids the larger value counts. If it is larger than the Distance, the grid never finds room. | a number of 0 or more, in metres. | from its SlotProfile, else from Defaults, else 0. |
| `Required` | The parent can't stand here without this slot. One grid that stands is enough. A value that can't be read counts as true. | true or false. | from its SlotProfile, else false. |
| `Poses` | Lets each grid draw one of its structure's poses. With false the grids come as built. Slots that the grids have themselves aren't affected. | true or false. | from its SlotProfile, else true. |

```xml
<Slot Ref="Cars">
  <Pinned Yaw="0 180">
    <Offset x="0" y="1" z="5" />
  </Pinned>
</Slot>
```

### Slot in Entry

Places something around this structure, or in it.

- **Stands in:** [`Entry`](#entry). Can be there several times.
- **Limits:** Needs a Ref or Entry elements, and one placement: Scatter, Pinned or Line, here or in its SlotProfile. Only together with Prefab. An entry with Ref and this is left out.
- **If left out:** nothing more comes.
- **If wrong:** the slot is left out. A required one costs its parent too, up to the whole theme. In an addition to another mod's theme it costs all slots of the addition.
- **Can contain:** [`Entry`](#entry-in-slot), [`Scatter`](#scatter-in-slot), [`Pinned`](#pinned-in-slot), [`Line`](#line-in-slot), [`Conditions`](#conditions-in-slot).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Ref` | The id of a structure or a pool. Not together with Entry elements. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | Entry elements say what comes. |
| `Profile` | The SlotProfile whose values it takes. If there is no such profile, the slot counts as required, unless Required is written here. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | none. |
| `Count` | How many grids. Both ends of a range can come up. A Pinned slot takes 1 at most. With 0 nothing comes, which gives a warning. | a whole number or a range such as 3-4, without spaces. | from its SlotProfile, else 1. |
| `Chance` | The chance that the slot is used at all, for all its grids together. With 0 nothing comes, which gives a warning. | a number from 0 to 1. | from its SlotProfile, else 1. |
| `Spacing` | How far its grids stay away from the others of the cluster. Between two grids the larger value counts. If it is larger than the Distance, the grid never finds room. | a number of 0 or more, in metres. | from its SlotProfile, else from Defaults, else 0. |
| `Required` | The parent can't stand here without this slot. One grid that stands is enough. A value that can't be read counts as true. | true or false. | from its SlotProfile, else false. |
| `Poses` | Lets each grid draw one of its structure's poses. With false the grids come as built. Slots that the grids have themselves aren't affected. | true or false. | from its SlotProfile, else true. |

```xml
<Slot Ref="Sheds" Profile="NearAnchor" Count="1-2" Chance="0.7" Spacing="4" Required="true" Poses="false" />
```

## Anchor

The main grid in the middle of the cluster.

- **Stands in:** [`Theme`](#theme).
- **Limits:** Needs a Ref or Entry elements. It can be a Line, but no other placement. An anchor must always give a grid. So its pool, and any pool below that, can't have a NothingWeight, or the theme is left out. If another mod's addition is the reason, only that entry is. An anchor with a Line may have one: its first grid always comes, and the later ones can leave gaps.
- **If left out:** Required, except with `Mode="Extend"`, where none is allowed.
- **If wrong:** the theme is left out.
- **Can contain:** [`Entry`](#entry-in-anchor), [`Line`](#line-in-anchor), [`Conditions`](#conditions-in-anchor).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Ref` | The id of a structure or a pool. Not together with Entry elements. An anchor must always give a grid. So its pool, and any pool below that, can't have a NothingWeight, or the theme is left out. If another mod's addition is the reason, only that entry is. An anchor with a Line may have one: its first grid always comes, and the later ones can leave gaps. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | Entry elements say what comes. |
| `Profile` | The SlotProfile whose values it takes. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | none. |
| `Count` | How many grids. Both ends of a range can come up. More than one needs a Line. | a whole number or a range such as 3-4, without spaces. At least 1, also when it comes from the profile. | from its SlotProfile, else 1. |
| `Chance` | The chance that the slot is used at all, for all its grids together. An anchor always comes. | a number from 0 to 1. At least 1, also when it comes from the profile. | from its SlotProfile, else 1. |
| `Spacing` | How far its grids stay away from the others of the cluster. Between two grids the larger value counts. If it is larger than the Distance, the grid never finds room. | a number of 0 or more, in metres. | from its SlotProfile, else from Defaults, else 0. |
| `Required` | **Ignored here.** Not needed, as an anchor is always required. Gives a warning. | true or false. | nothing changes. |
| `Poses` | Lets each grid draw one of its structure's poses. With false the grids come as built. Use it when a theme's slot is pinned to an anchor that has poses. | true or false. | from its SlotProfile, else true. |

```xml
<Anchor Ref="My Silo" />
```

## Scatter

### Scatter in Slot

Puts each grid at a random spot around the parent, on the ground there.

- **Stands in:** [`Slot`](#slot).
- **Limits:** Only one of Scatter, Pinned and Line. It takes the place of the whole placement in the SlotProfile.
- **If left out:** another placement, or that of its SlotProfile.
- **If wrong:** the slot is left out. A required one costs its parent too, up to the whole theme. In an addition to another mod's theme it costs all slots of the addition.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Distance` | How far from the parent. Counts from box to box, seen from above. Both ends of a range can come up. More than 10000 m gives a warning. | a number or a range such as 5-10, without spaces, in metres. | Required. |
| `Yaw` | Which way it faces, counted from where the parent faces, or with FaceParent from facing the parent. Clockwise, seen from above. With several numbers each grid takes one, all as likely. One written twice counts twice. | one or more numbers from -360 to 360, with spaces between them, in degrees. | any way, or straight at the parent with FaceParent. |
| `FaceParent` | Turns the front to the parent. A Yaw then counts from there. | true or false. | false. |

```xml
<Scatter Distance="15-30" />
```

### Scatter in SlotProfile

Puts each grid at a random spot around the parent, on the ground there.

- **Stands in:** [`SlotProfile`](#slotprofile).
- **Limits:** Only one of Scatter, Pinned and Line.
- **If left out:** the profile has no such placement.
- **If wrong:** the profile is lost, with every slot that uses it. Such a slot counts as required unless it writes Required itself, and then costs its parent too.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Distance` | How far from the parent. Counts from box to box, seen from above. Both ends of a range can come up. More than 10000 m gives a warning. | a number or a range such as 5-10, without spaces, in metres. | Required. |
| `Yaw` | Which way it faces, counted from where the parent faces, or with FaceParent from facing the parent. Clockwise, seen from above. With several numbers each grid takes one, all as likely. One written twice counts twice. | one or more numbers from -360 to 360, with spaces between them, in degrees. | any way, or straight at the parent with FaceParent. |
| `FaceParent` | Turns the front to the parent. A Yaw then counts from there. | true or false. | false. |

```xml
<Scatter Distance="5-10" />
```

## Pinned

### Pinned in Slot

Puts one grid at a fixed spot in or on its parent.

- **Stands in:** [`Slot`](#slot).
- **Limits:** Without `OnGround="true"` only for dynamic grids: no prefab that the slot can give may have a static grid. Only one of Scatter, Pinned and Line. It takes the place of the whole placement in the SlotProfile.
- **If left out:** another placement, or that of its SlotProfile.
- **If wrong:** the slot is left out. A required one costs its parent too, up to the whole theme. In an addition to another mod's theme it costs all slots of the addition.
- **Can contain:** [`Up`](#up-in-pinned), [`Forward`](#forward-in-pinned), [`Offset`](#offset-in-pinned).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `OnGround` | Puts it at this spot beside the parent, on the ground there. Needed for buildings. | true or false. | false. |
| `Yaw` | Turns it clockwise from the way its parent faces. 90 is a quarter to the right. Not together with Up and Forward. With several numbers each grid takes one, all as likely. One written twice counts twice. | one or more numbers from -360 to 360, with spaces between them, in degrees. | it looks the way its parent does, or as Up and Forward say. |

```xml
<Pinned Yaw="0 180">
  <Offset x="0" y="1" z="5" />
</Pinned>
```

### Pinned in SlotProfile

Puts one grid at a fixed spot in or on its parent.

- **Stands in:** [`SlotProfile`](#slotprofile).
- **Limits:** Without `OnGround="true"` only for dynamic grids: no prefab that the slot can give may have a static grid. Only one of Scatter, Pinned and Line.
- **If left out:** the profile has no such placement.
- **If wrong:** the profile is lost, with every slot that uses it. Such a slot counts as required unless it writes Required itself, and then costs its parent too.
- **Can contain:** [`Up`](#up-in-pinned), [`Forward`](#forward-in-pinned), [`Offset`](#offset-in-pinned).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `OnGround` | Puts it at this spot beside the parent, on the ground there. Needed for buildings. | true or false. | false. |
| `Yaw` | Turns it clockwise from the way its parent faces. 90 is a quarter to the right. Not together with Up and Forward. With several numbers each grid takes one, all as likely. One written twice counts twice. | one or more numbers from -360 to 360, with spaces between them, in degrees. | it looks the way its parent does, or as Up and Forward say. |

```xml
<Pinned Yaw="0 180">
  <Offset x="0" y="1" z="5" />
</Pinned>
```

## Line

### Line in Slot

A row of grids, such as a fence or a train.

- **Stands in:** [`Slot`](#slot).
- **Limits:** Each stands behind the last and looks the same way. Needs either a Distance or an Offset for its first grid. Only one of Scatter, Pinned and Line. It takes the place of the whole placement in the SlotProfile.
- **If left out:** another placement, or that of its SlotProfile.
- **If wrong:** the slot is left out. A required one costs its parent too, up to the whole theme. In an addition to another mod's theme it costs all slots of the addition.
- **Can contain:** [`Offset`](#offset-in-line).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Distance` | How far from the parent the first grid stands, somewhere around it. Not together with Offset. Counts from box to box, seen from above. Both ends of a range can come up. | a number or a range such as 5-10, without spaces, in metres. | Offset says where it stands. |
| `Yaw` | Which way the first grid faces, counted from where the parent faces, or with FaceParent from facing the parent. Clockwise, seen from above. | a number from -360 to 360, in degrees. | any way, or straight at the parent with FaceParent. |
| `FaceParent` | Turns the front to the parent. A Yaw then counts from there. | true or false. | false. |
| `Direction` | Which way the line runs, from the front of the first grid: 0 ahead, 90 to its right. Clockwise, seen from above. | a number from -360 to 360, in degrees. | 0. |
| `Gap` | The open space between two grids. Both ends of a range can come up. | a number or a range such as 5-10, without spaces, in metres. | 0. |

```xml
<Line Distance="25-60" Direction="90" FaceParent="true" />
```

### Line in SlotProfile

A row of grids, such as a fence or a train.

- **Stands in:** [`SlotProfile`](#slotprofile).
- **Limits:** Each stands behind the last and looks the same way. Needs either a Distance or an Offset for its first grid. For an anchor it takes neither, nor a Yaw. Only one of Scatter, Pinned and Line.
- **If left out:** the profile has no such placement.
- **If wrong:** the profile is lost, with every slot that uses it. Such a slot counts as required unless it writes Required itself, and then costs its parent too.
- **Can contain:** [`Offset`](#offset-in-line).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Distance` | How far from the parent the first grid stands, somewhere around it. Not together with Offset. Counts from box to box, seen from above. Both ends of a range can come up. | a number or a range such as 5-10, without spaces, in metres. | Offset says where it stands. |
| `Yaw` | Which way the first grid faces, counted from where the parent faces, or with FaceParent from facing the parent. Clockwise, seen from above. | a number from -360 to 360, in degrees. | any way, or straight at the parent with FaceParent. |
| `FaceParent` | Turns the front to the parent. A Yaw then counts from there. | true or false. | false. |
| `Direction` | Which way the line runs, from the front of the first grid: 0 ahead, 90 to its right. Clockwise, seen from above. | a number from -360 to 360, in degrees. | 0. |
| `Gap` | The open space between two grids. Both ends of a range can come up. | a number or a range such as 5-10, without spaces, in metres. | 0. |

```xml
<Line Distance="25-60" Direction="90" />
```

### Line in Anchor

A row of grids, such as a fence or a train.

- **Stands in:** [`Anchor`](#anchor).
- **Limits:** Each stands behind the last and looks the same way. Takes neither a Distance nor an Offset, nor a Yaw. It takes the place of the whole placement in the SlotProfile.
- **If left out:** a single grid, or the Line of its SlotProfile.
- **If wrong:** the theme is left out.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `FaceParent` | Turns the front to the parent. An anchor has no parent, so only false is allowed. | false. | false. |
| `Direction` | Which way the line runs, from the front of the first grid: 0 ahead, 90 to its right. Clockwise, seen from above. | a number from -360 to 360, in degrees. | 0. |
| `Gap` | The open space between two grids. Both ends of a range can come up. | a number or a range such as 5-10, without spaces, in metres. | 0. |

```xml
<Line Direction="0" Gap="2-4" FaceParent="false" />
```

## Up

### Up in Structure

Which way is up, along the axes of the grid's blocks.

- **Stands in:** [`Structure`](#structure).
- **Limits:** Write both Up and Forward, at a right angle to each other. Not together with Yaw.
- **If left out:** Yaw says it, else the prefab.
- **If wrong:** the structure is left out, with the entries that need it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `x` | To the right. | A number. | Required. |
| `y` | Up. | A number. | Required. |
| `z` | To the back, so ahead is negative. | A number. | Required. |

```xml
<Up x="0" y="0" z="1" />
```

### Up in Entry

Which way is up, along the axes of the grid's blocks.

- **Stands in:** [`Entry`](#entry).
- **Limits:** Write both Up and Forward, at a right angle to each other. Not together with Yaw. Only together with Prefab. An entry with Ref and this is left out.
- **If left out:** Yaw says it, else the prefab.
- **If wrong:** the structure is left out, with the entries that need it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `x` | To the right. | A number. | Required. |
| `y` | Up. | A number. | Required. |
| `z` | To the back, so ahead is negative. | A number. | Required. |

```xml
<Up x="0" y="0" z="1" />
```

### Up in Pinned

Which way is up, counted from where the parent faces.

- **Stands in:** [`Pinned`](#pinned).
- **Limits:** Write both Up and Forward, at a right angle to each other. Not together with Yaw or `OnGround="true"`.
- **If left out:** Yaw says it, else it looks the way its parent does.
- **If wrong:** the placement can't be used, nor can the slot or profile that has it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `x` | To the right. | A number. | Required. |
| `y` | Up. | A number. | Required. |
| `z` | To the back, so ahead is negative. | A number. | Required. |

```xml
<Up x="0" y="1" z="0" />
```

## Forward

### Forward in Structure

Which way is ahead, along the axes of the grid's blocks.

- **Stands in:** [`Structure`](#structure).
- **Limits:** Write both Up and Forward, at a right angle to each other. Not together with Yaw.
- **If left out:** Yaw says it, else the prefab.
- **If wrong:** the structure is left out, with the entries that need it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `x` | To the right. | A number. | Required. |
| `y` | Up. | A number. | Required. |
| `z` | To the back, so ahead is negative. | A number. | Required. |

```xml
<Forward x="0" y="1" z="0" />
```

### Forward in Entry

Which way is ahead, along the axes of the grid's blocks.

- **Stands in:** [`Entry`](#entry).
- **Limits:** Write both Up and Forward, at a right angle to each other. Not together with Yaw. Only together with Prefab. An entry with Ref and this is left out.
- **If left out:** Yaw says it, else the prefab.
- **If wrong:** the structure is left out, with the entries that need it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `x` | To the right. | A number. | Required. |
| `y` | Up. | A number. | Required. |
| `z` | To the back, so ahead is negative. | A number. | Required. |

```xml
<Forward x="0" y="1" z="0" />
```

### Forward in Pinned

Which way is ahead, counted from where the parent faces.

- **Stands in:** [`Pinned`](#pinned).
- **Limits:** Write both Up and Forward, at a right angle to each other. Not together with Yaw or `OnGround="true"`.
- **If left out:** Yaw says it, else it looks the way its parent does.
- **If wrong:** the placement can't be used, nor can the slot or profile that has it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `x` | To the right. | A number. | Required. |
| `y` | Up. | A number. | Required. |
| `z` | To the back, so ahead is negative. | A number. | Required. |

```xml
<Forward x="1" y="0" z="0" />
```

## Footprint

### Footprint in Structure

A box in place of the one around all blocks, for a grid with a long overhang.

- **Stands in:** [`Structure`](#structure).
- **Limits:** Its two corners count from the pivot, and each value of Min is smaller than that of Max. The middle of its bottom becomes the pivot.
- **If left out:** the box around all blocks.
- **If wrong:** the structure is left out, with the entries that need it.
- **Can contain:** [`Min`](#min), [`Max`](#max).

```xml
<Footprint>
  <Min x="-20" y="0" z="-2.5" />
  <Max x="-15" y="40" z="2.5" />
</Footprint>
```

### Footprint in Entry

A box in place of the one around all blocks, for a grid with a long overhang.

- **Stands in:** [`Entry`](#entry).
- **Limits:** Its two corners count from the pivot, and each value of Min is smaller than that of Max. The middle of its bottom becomes the pivot. Only together with Prefab. An entry with Ref and this is left out.
- **If left out:** the box around all blocks.
- **If wrong:** the structure is left out, with the entries that need it.
- **Can contain:** [`Min`](#min), [`Max`](#max).

```xml
<Footprint>
  <Min x="-20" y="0" z="-2.5" />
  <Max x="-15" y="40" z="2.5" />
</Footprint>
```

## Pivot

### Pivot in Structure

Moves the point by which the grid is placed.

- **Stands in:** [`Structure`](#structure).
- **If left out:** the middle of the bottom of the box.
- **If wrong:** the structure is left out, with the entries that need it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `x` | To the right. | A number, in metres. | Required. |
| `y` | Up. | A number, in metres. | Required. |
| `z` | To the back, so ahead is negative. | A number, in metres. | Required. |

```xml
<Pivot x="0" y="0" z="-1.25" />
```

### Pivot in Entry

Moves the point by which the grid is placed.

- **Stands in:** [`Entry`](#entry).
- **Limits:** Only together with Prefab. An entry with Ref and this is left out.
- **If left out:** the middle of the bottom of the box.
- **If wrong:** the structure is left out, with the entries that need it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `x` | To the right. | A number, in metres. | Required. |
| `y` | Up. | A number, in metres. | Required. |
| `z` | To the back, so ahead is negative. | A number, in metres. | Required. |

```xml
<Pivot x="0" y="0" z="-1.25" />
```

## Min

The corner with the smaller values.

- **Stands in:** [`Footprint`](#footprint).
- **Limits:** Counts from the pivot.
- **If left out:** Required.
- **If wrong:** the structure is left out, with the entries that need it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `x` | To the right. | A number, in metres. | Required. |
| `y` | Up. | A number, in metres. | Required. |
| `z` | To the back, so ahead is negative. | A number, in metres. | Required. |

```xml
<Min x="-20" y="0" z="-2.5" />
```

## Max

The corner with the larger values.

- **Stands in:** [`Footprint`](#footprint).
- **Limits:** Counts from the pivot.
- **If left out:** Required.
- **If wrong:** the structure is left out, with the entries that need it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `x` | To the right. | A number, in metres. | Required. |
| `y` | Up. | A number, in metres. | Required. |
| `z` | To the back, so ahead is negative. | A number, in metres. | Required. |

```xml
<Max x="-15" y="40" z="2.5" />
```

## Offset

### Offset in Pinned

The spot, counted from the pivot of the parent: x to the right, y up, -z ahead.

- **Stands in:** [`Pinned`](#pinned).
- **Limits:** With OnGround y doesn't count and can be left out.
- **If left out:** Required.
- **If wrong:** the placement can't be used, nor can the slot or profile that has it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `x` | To the right. | A number, in metres. | Required. |
| `y` | Up. | A number, in metres. | Required without OnGround. With it y doesn't count. |
| `z` | To the back, so ahead is negative. | A number, in metres. | Required. |

```xml
<Offset x="0" y="1" z="5" />
```

### Offset in Line

A fixed spot for the first grid, counted from the pivot of the parent.

- **Stands in:** [`Line`](#line).
- **Limits:** Not together with Distance, and not for an anchor. y doesn't count. If the first grid finds no room, the later ones still come.
- **If left out:** Distance says where it stands.
- **If wrong:** the placement can't be used, nor can the slot or profile that has it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `x` | To the right. | A number, in metres. | Required. |
| `y` | Up. | A number, in metres. | nothing changes, as it doesn't count. |
| `z` | To the back, so ahead is negative. | A number, in metres. | Required. |

```xml
<Offset x="24" z="-12" />
```

## Conditions

### Conditions in Defaults

On which planets the themes of this mod come.

- **Stands in:** [`Defaults`](#defaults).
- **Limits:** `<Conditions />` allows every planet.
- **If left out:** on every planet.
- **If wrong:** a mistake in SchemaVersion, Id or Defaults costs all content of the mod.
- **Can contain:** [`Atmosphere`](#atmosphere), [`Planets`](#planets).

```xml
<Conditions>
  <Atmosphere>Required</Atmosphere>
</Conditions>
```

### Conditions in Theme

On which planets it comes.

- **Stands in:** [`Theme`](#theme).
- **Limits:** Takes the place of all of the Conditions in Defaults. `<Conditions />` allows every planet. Not together with `Mode="Extend"`.
- **If left out:** from Defaults, else on every planet.
- **If wrong:** the theme is left out.
- **Can contain:** [`Atmosphere`](#atmosphere), [`Planets`](#planets).

```xml
<Conditions>
  <Atmosphere>Required</Atmosphere>
  <Planets Allowed="EarthLike, Mars" />
</Conditions>
```

### Conditions in Entry

On which planets it comes.

- **Stands in:** [`Entry`](#entry).
- **Limits:** `<Conditions />` allows every planet.
- **If left out:** on every planet.
- **If wrong:** the entry is left out.
- **Can contain:** [`Atmosphere`](#atmosphere), [`Planets`](#planets).

```xml
<Conditions>
  <Planets Blocked="Pertam" />
</Conditions>
```

### Conditions in Anchor

On which planets it comes.

- **Stands in:** [`Anchor`](#anchor).
- **Limits:** `<Conditions />` allows every planet.
- **If left out:** on every planet.
- **If wrong:** the theme is left out.
- **Can contain:** [`Atmosphere`](#atmosphere), [`Planets`](#planets).

```xml
<Conditions>
  <Planets Allowed="EarthLike, Mars" />
</Conditions>
```

### Conditions in Slot

On which planets it comes.

- **Stands in:** [`Slot`](#slot).
- **Limits:** `<Conditions />` allows every planet.
- **If left out:** on every planet.
- **If wrong:** the slot is left out. A required one costs its parent too, up to the whole theme. In an addition to another mod's theme it costs all slots of the addition.
- **Can contain:** [`Atmosphere`](#atmosphere), [`Planets`](#planets).

```xml
<Conditions>
  <Planets Blocked="Pertam" />
</Conditions>
```

## Atmosphere

Whether the planet has to have an atmosphere (Required), must not have one (Forbidden), or both are fine (Any).

- **Stands in:** [`Conditions`](#conditions).
- **If left out:** both are fine.
- **If wrong:** what the conditions stand in is left out. In Defaults that is all content of the mod.
- **Its text:** One of the three words, with these capitals. Spaces around it don't matter. Takes Required, Forbidden or Any. It can't be empty.

```xml
<Atmosphere>Required</Atmosphere>
```

## Planets

The kinds of planet, such as EarthLike or Mars, and not the name a player gave.

- **Stands in:** [`Conditions`](#conditions).
- **Limits:** Blocked wins over Allowed. Nothing warns you about a mistyped name.
- **If left out:** on every planet.
- **If wrong:** what the conditions stand in is left out. In Defaults that is all content of the mod.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Allowed` | Only on these planets, with commas between them. Empty means on all. |  | on all planets. |
| `Blocked` | Not on these planets, with commas between them. Empty means none. |  | none. |

```xml
<Planets Blocked="Pertam" />
```

## Rule

Fills matching blocks with what a container type gives.

- **Stands in:** [`LootRules`](#lootrules). Can be there several times.
- **Limits:** The rules apply in their order, and each block is filled once. Needs either Count or Fraction.
- **If left out:** the set fills nothing.
- **If wrong:** the rule is left out. The others stay.
- **Can contain:** [`Block`](#block), [`Datapads`](#datapads).

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Container` | The SubtypeId of a container type, from your own Data/ContainerTypes.sbc or the game's. **If wrong:** the rule is left out, also if the type has no items. | a nonempty name. | Required. |
| `Count` | How many of the matching blocks are filled in each grid, subgrids included. Both ends of a range can come up. Not together with Fraction. | a whole number or a range such as 3-4, without spaces. | Fraction says it. |
| `Fraction` | Which share of the matching blocks is filled in each grid, such as 0.5 for half. Above 0 it fills at least one. Not together with Count. | a number from 0 to 1. | Count says it. |

```xml
<Rule Container="MyCargoLoot" Count="0-6">
  <Block Type="CargoContainer" Subtype="LargeBlockSmallContainer" />
</Rule>
```

## Block

A type of block that is filled.

- **Stands in:** [`Rule`](#rule). Can be there several times.
- **Limits:** With several it is enough if one matches.
- **If left out:** Required.
- **If wrong:** the rule is left out. The others stay.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Type` | The type of the block, such as CargoContainer. **If wrong:** the rule is left out. A type or subtype that the game doesn't have gives a warning and matches nothing. | a nonempty name. | Required. |
| `Subtype` | Only this subtype. Empty means all subtypes too. **If wrong:** a type or subtype that the game doesn't have gives a warning and matches nothing. |  | all subtypes. |

```xml
<Block Type="CargoContainer" Subtype="LargeBlockSmallContainer" />
```

## Datapads

Adds datapads to the loot of this rule.

- **Stands in:** [`Rule`](#rule).
- **If left out:** no datapads.
- **If wrong:** only the datapads are left out.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `From` | The DatapadSet the texts come from. | an id, or ModId/Id for another mod's, without ',' and without spaces around it. | Required. |
| `Chance` | The chance that a grid gets any. | a number from 0 to 1. | 1. |
| `Count` | How many it then gets, each in another container. Both ends of a range can come up. | a whole number or a range such as 3-4, without spaces. | 1. |

```xml
<Datapads From="SettlerStories" Chance="0.2" Count="1" />
```

## Datapad

One text of the set.

- **Stands in:** [`DatapadSet`](#datapadset). Can be there several times.
- **Limits:** Title and text together take at most 900 bytes. A plain letter is one byte, ä two. No emoji.
- **If left out:** the set gives nothing.
- **If wrong:** the datapad is left out.
- **Its text:** What the datapad says. The indentation doesn't count. Write {{ for { and }} for }. Put no comment inside. At most 999 characters. It can't be empty.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Title` | The name of the datapad in the inventory. Write {{ for { and }} for }. | a nonblank title. At most 250 characters. | Required. |
| `Weight` | How often this text comes, compared with the others. 0 means never, and gives a warning. | a number of 0 or more. | 1. |

```xml
<Datapad Title="Day 41" Weight="2">We have water for six days. After that we walk to the depot.</Datapad>
```

## RemoveBlocks

Removes blocks from the prefab.

- **Stands in:** [`ProcessingRules`](#processingrules). Can be there several times.
- **Limits:** A block has to match all that you write, with the same capitals. Needs a Name, Type or Subtype.
- **If left out:** no blocks are removed.
- **If wrong:** the whole set is lost, with every structure that uses it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Name` | The name the block was given in the terminal, as saved in the prefab. A block that was never renamed has none. |  | any name. |
| `Type` | The type of the block, such as Warhead. **If wrong:** the whole set is lost, with every structure that uses it. A type or subtype that the game doesn't have gives a warning and matches nothing. |  | any type. |
| `Subtype` | The subtype of the block. **If wrong:** the whole set is lost, with every structure that uses it. A type or subtype that the game doesn't have gives a warning and matches nothing. |  | any subtype. |

```xml
<RemoveBlocks Type="Warhead" />
```

## ClearInventories

Empties the inventories of blocks.

- **Stands in:** [`ProcessingRules`](#processingrules). Can be there several times.
- **Limits:** A block has to match all that you write, with the same capitals. Without any of them it empties every block. Those you write can't all be empty.
- **If left out:** what is saved in the prefab stays.
- **If wrong:** the whole set is lost, with every structure that uses it.

| Attribute | What it is | Takes | If left out |
| --- | --- | --- | --- |
| `Name` | The name the block was given in the terminal, as saved in the prefab. A block that was never renamed has none. |  | any name. |
| `Type` | The type of the block, such as Warhead. **If wrong:** the whole set is lost, with every structure that uses it. A type or subtype that the game doesn't have gives a warning and matches nothing. |  | any type. |
| `Subtype` | The subtype of the block. **If wrong:** the whole set is lost, with every structure that uses it. A type or subtype that the game doesn't have gives a warning and matches nothing. |  | any subtype. |

```xml
<ClearInventories Type="CargoContainer" />
```
