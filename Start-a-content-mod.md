Your mod is an ordinary mod of the game with one more folder:

```text
MyMod
├─ Data
│  ├─ Prefabs\…          your prefabs
│  ├─ Factions.sbc       the faction that owns the clusters
│  └─ ContainerTypes.sbc what can be in the containers
└─ Scrapyard
   ├─ Manifest.xml       Scrapyard starts here
   └─ Farm.xml           further files, named in the manifest
```

`Scrapyard/Manifest.xml` must have this name and place. It lists your other files and holds what counts for the whole
mod ([`ScrapyardManifest`](Content-elements#scrapyardmanifest)):

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrapyardManifest SchemaVersion="1" Id="MyMod">
  <File>Scrapyard/Farm.xml</File>

  <Defaults Owner="SCRAP">
    <Conditions><Atmosphere>Required</Atmosphere></Conditions>
  </Defaults>
</ScrapyardManifest>
```

`Scrapyard/Farm.xml` has another first element, [`ScrapyardContent`](Content-elements#scrapyardcontent), and holds
the content. A small mod can write its structures, pools and themes into the manifest instead, below `Defaults`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrapyardContent>
  <Structure Prefab="My Silo" MaxSlope="8" MaxHeightVariation="2" />

  <Pool Id="Sheds">
    <Entry Prefab="Shed Long" Weight="2" />
    <Entry Prefab="Shed Short" />
  </Pool>

  <Theme Id="Farm">
    <Anchor Ref="My Silo" />
    <Slot Ref="Sheds" Count="1-3"><Scatter Distance="15-30" /></Slot>
  </Theme>
</ScrapyardContent>
```

This is a farm on every planet with an atmosphere: a silo with one to three sheds around it, 15 to 30 m away. Replace
the prefab names by yours. The name is the `SubtypeId` in the prefab file, not the name of the file.

To see it:

1. Ship the faction `SCRAP`. Copy the file under [Ship a faction](#ship-a-faction-for-your-clusters) to
   `Data/Factions.sbc`. Without it the theme is disabled.
2. Load a world with Scrapyard and your mod, and look for mistakes with `/sy errors`.
3. Place it with `/sy theme Farm`. See [Try your content](Try-your-content).

- **Keep the `Data` folder,** even if it is empty. Without one the game logs `MOD_CRITICAL_ERROR` with the name of your
  mod and "MOD PARTIALLY SKIPPED".
- **Keep your Scrapyard files out of `Data`.** The game reads every `.sbc` file there as its own definitions and rejects
  elements it doesn't know. Files under `Data/Scripts` can't be read at all.
- A path in [`File`](Content-elements#file) starts at the folder of your mod.
- **The `Id` in the first element** has only letters without accents, digits, `_` and `-`, so no spaces. Write
  `SchemaVersion="1"` as shown. A mistake in one of these two costs all content of your mod.
- **Changes count from the next load of the world.**
- **`<Settings>` in a manifest is an error.** The settings of a world belong to its admin. Set what you can on your
  themes and structures.

## Ship a faction for your clusters

The grids of a cluster belong to the faction whose tag stands in `Owner`. Scrapyard creates no faction. Ship your own in
`Data/Factions.sbc`:

```xml
<?xml version="1.0"?>
<Definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Factions>
    <Faction Tag="SCRAP" Founder="Haircut">
      <Id>
        <TypeId>MyObjectBuilder_FactionDefinition</TypeId>
        <SubtypeId>ScrapyardWreckers</SubtypeId>
      </Id>
      <DisplayName>Scrapyard Wreckers</DisplayName>
      <IsDefault>true</IsDefault>
      <Type>None</Type>
      <DefaultRelation>Enemies</DefaultRelation>
      <AcceptHumans>false</AcceptHumans>
      <AutoAcceptMember>false</AutoAcceptMember>
      <StaticReputation>true</StaticReputation>
      <StartingReputation>-1500</StartingReputation>
    </Faction>
  </Factions>
</Definitions>
```

- `IsDefault` makes the game create the faction in every world that loads the mod, also in a world that exists already.
- `Founder` is the name of the character that the game creates as its founder. The grids belong to this one.
- `StaticReputation` with a `StartingReputation` of -1500 makes the faction hostile to every player, and it stays so.
  Write `0` for one that is neutral, or `1500` for one that is friendly.
- Write `Type` as `None`. With neither `Type` nor `StaticReputation` new players are neutral to the faction until the
  world is saved and loaded again.
- `DefaultRelation` is only about other factions. It doesn't set how the faction stands to players.
- Upper and lower case make no difference in the tag.
- **A theme whose faction is missing, has no founder or has a player as its founder is disabled** with an error when the
  world starts. Check the tag and `IsDefault`. If players of that world have a faction with your tag, either they or you
  have to take another one.

## Ids and other mods

**Everything you define has an id** by which the rest of your content names it. A structure takes the name of its
prefab, the `SubtypeId` in the prefab file, if you write none. So most structures need no `Id`. It can have spaces in
it, but no `/` or `,`, and no spaces around it.

- A structure and a pool can't have the same id in one mod, as `Ref` can name either. Neither can two structures: both
  are lost then. So if you need the same prefab with other settings, give one of them an `Id` of its own.
- **Choose the `Id` in your manifest for good.** Other mods name your content by it, and an admin sees it. If two mods
  in a world have the same one, only the first is used, so take a name that nobody else will take.

**A plain id means your own mod's.** To use something of another mod, put that mod's id and a `/` in front:
`Ref="OtherMod/Sheds"`, `Loot="OtherMod/BasicLoot"`, `Profile="OtherMod/Building"`. Two mods can each have a pool called
`Sheds`. Neither gets in the way of the other.

- A name written in a profile or in `Defaults` belongs to the mod that wrote it, whoever takes the value.
- To use another mod's structure with other settings, define a structure of your own for the same prefab.

`/sy errors` can list this:

| Error or warning | What it means and what to do |
| --- | --- |
| **Error:** `this mod uses content of mod 'X', which is not loaded` | What needs the mod is not used. A structure or loot rule that only takes its loot or datapads from it stays and gets none. Load that mod, or take the references out. If you meant no other mod, look for a `/` in the name. The error comes once for each missing mod, however many places need it |
| **Error:** `this mod uses content of mod 'X', whose content is not used (see its error)` | The mod is there but has an error that costs it all its content. Correct that one first |

**Add to another mod's pool or theme** with `Mode="Extend"`. An add-on with one more shed doesn't copy the pool:

```xml
<Pool Id="OtherMod/Sheds" Mode="Extend">
  <Entry Prefab="My Shed" />
</Pool>
```

- It can only add entries to a pool or slots to a theme. It can't change what is there: writing a setting of the pool or
  theme, such as `NothingWeight`, `Weight`, `Owner`, `Loot`, `Conditions`, `Signal` or an anchor, is an error, and the
  addition is left out.
- Your own defaults and profiles hold for what you add, and a plain id in it is yours. The `Profile` of the other mod's
  pool doesn't count for it.
- If the other mod isn't there, you get a warning and nothing else happens. An addition without entries or slots gives a
  warning too.
- A mistake in it costs only what you add. The other mod's pool or theme stays as it was.
- An entry is also left out if it would break a theme that uses the pool: one that can lead to a `NothingWeight` where
  the pool gives an anchor, and one with a static grid where a plain [pin](Pools-and-slots#pinned-at-a-fixed-spot)
  draws from the pool.
- An entry that brings many structures gets [a lot of weight](Pools-and-slots#pools) in the other pool. Write a
  `Weight` if you don't want that.
- Loot rules, datapad sets and processing rules can't be extended.

## Values that hold for many

Write a value once if many structures or slots share it.

- **[`Defaults`](Content-elements#defaults) in the manifest** hold for your whole mod: `Owner`, `Loot`, `Processing`,
  `Conditions`, `Signal`, `GroundOffset`, `MaxSlope`, `MaxHeightVariation`, and `Spacing` for slots.
- **A profile** is a named set of values. An item names one with `Profile`.
  - A [`StructureProfile`](Content-elements#structureprofile) is for structures and takes `GroundOffset`, `MaxSlope`,
    `MaxHeightVariation`, `Processing`, `Loot` and `Pose` elements. A pool can name one for all entries that are written
    in it with `Prefab`.
  - A [`SlotProfile`](Content-elements#slotprofile) is for slots and takes a placement and `Count`, `Chance`,
    `Spacing`, `Required` and `Poses`.

```xml
<StructureProfile Id="Building" MaxSlope="8" MaxHeightVariation="2" />
<SlotProfile Id="NearAnchor"><Scatter Distance="5-10" /></SlotProfile>
```

**Which value counts:** the item's own, then that of its profile, then `Defaults`, then the built-in one. A profile
can't take values from another profile.

- **A list replaces, it doesn't add.** `Processing` on a structure takes the place of all of `Defaults`. Name every set
  you still need, with a comma between them. `Loot=""` and `Processing=""` mean none. Don't leave any other value empty.
- For `Loot` the theme comes before `Defaults`: see [which loot a grid
  gets](Loot-and-datapads#which-loot-a-grid-gets).
- **Both ends of a range can come up.** `Count="3-4"` gives 3 or 4. The smaller number stands first.
- Write numbers with a point and in full: `0.0000001` and not `1E-7`, `2.5` and not `2,5`.

## Connect an editor

`Scrapyard.xsd` in the `Scrapyard` folder of the Scrapyard mod describes every element and attribute with its limits,
its default and what a mistake costs. An XML editor that knows the file suggests names, shows these texts and marks
mistakes. Visual Studio Code does so with the extension "XML" by Red Hat, for example. Both are free. The same texts are
on the page [Content elements](Content-elements).

After you subscribed to Scrapyard and loaded a world with it, the file is in
`<Steam>\steamapps\workshop\content\244850\<number>\Scrapyard`. `<Steam>` is the Steam library that has the game, and
`<number>` stands at the end of the address of Scrapyard's Workshop page.

Copy the file into the `Scrapyard` folder of your mod and name it in the first element of each of your files. In the
manifest `SchemaVersion` and `Id` stay as they are:

```xml
<ScrapyardManifest SchemaVersion="1" Id="MyMod"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="Scrapyard.xsd">
```

```xml
<ScrapyardContent xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="Scrapyard.xsd">
```

- Write `xsi` exactly so. With another prefix `/sy errors` lists the attribute as unknown. For a file in a subfolder
  write the way to the schema, such as `../Scrapyard.xsd`.
- Never list the schema in a `File` element. Your content works without all this.
- If your editor adds anything else that begins with `xmlns` or `xsi:`, such as `xsi:nil="true"` on an empty element,
  take it out.
- Keep comments outside elements that hold text, such as `File`, `Atmosphere` and `Datapad`. A comment inside can cost
  the datapad, and in the other two the whole file.

**The editor doesn't find everything.** Whether a prefab, another mod or a referenced id exists, and what a profile
brings in, shows only when the world loads. Neither does it know every limit: `Count="5-2"`, `MaxSlope="200"` and
`Chance="5"` pass the editor, and `/sy errors` names them. The other way round, the editor can mark something that the
game only warns about.
