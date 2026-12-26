Loot fills containers after a cluster was placed. What can be in a container is a *container type*, a definition of the
game in your `Data/ContainerTypes.sbc`:

```xml
<?xml version="1.0"?>
<Definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <ContainerTypes>
    <ContainerType CountMin="1" CountMax="4">
      <Id>
        <TypeId>ContainerTypeDefinition</TypeId>
        <SubtypeId>MyCargoLoot</SubtypeId>
      </Id>
      <Items>
        <Item AmountMin="2" AmountMax="15">
          <Frequency>1.0</Frequency>
          <Id>
            <TypeId>Component</TypeId>
            <SubtypeId>Motor</SubtypeId>
          </Id>
        </Item>
        <Item AmountMin="100" AmountMax="400">
          <Frequency>0.5</Frequency>
          <Id>
            <TypeId>Ore</TypeId>
            <SubtypeId>Ice</SubtypeId>
          </Id>
        </Item>
      </Items>
    </ContainerType>
  </ContainerTypes>
</Definitions>
```

`Frequency` is how often an item is drawn, compared with the others. The game's own types are in its
`Content/Data/ContainerTypes.sbc`, and you can use them too. Many of them can also give a datapad with one of the game's
own stories, for example `PersonalItemsMilitary` and `BasicComponents`. No rule of yours has a say in that. If you don't
want them, write a type of your own.

A [loot rule](Content-elements#rule) says which blocks get which type. `Container` is the `SubtypeId` of the type.
`MyLockerLoot` is a second type, written like the first:

```xml
<LootRules Id="BasicLoot">
  <Rule Container="MyCargoLoot" Count="0-6">
    <Block Type="CargoContainer" Subtype="LargeBlockSmallContainer" />
    <Block Type="CargoContainer" Subtype="LargeBlockLargeContainer" />
  </Rule>
  <Rule Container="MyLockerLoot" Fraction="0.5">
    <Block Type="CargoContainer" Subtype="LargeBlockLockers" />
    <Datapads From="SettlerStories" Chance="0.2" />
  </Rule>
</LootRules>
```

A set ([`LootRules`](Content-elements#lootrules)) does something only where it is named. For your whole mod that is
`Defaults` in the manifest, `<Defaults Owner="SCRAP" Loot="BasicLoot">`. A theme or a structure can [name
another](#which-loot-a-grid-gets).

- **`Count` or `Fraction`** is how many of the matching blocks get filled in each grid, subgrids included. `Count="0-6"`
  fills any number from none to six, `Fraction="0.5"` half of them. A fraction is rounded to the nearest whole number,
  and one above 0 fills at least one block.
- **[`Block`](Content-elements#block)** names a type of block. Without `Subtype` it means all of that type. [The
  authoring tool](#copy-a-block-selector) copies this line for you.
- **Rules apply in the order written,** and each block is filled once. A later rule only chooses among what is left.

## Which loot a grid gets

The first of these that is written counts, and only that one:

1. the `Loot` of the structure itself, or else of its profile;
2. in a cluster of a theme, the `Loot` of the theme, or else of `Defaults` of the theme's mod;
3. for a structure that an admin placed alone, the `Loot` in `Defaults` of the mod that defines this structure. That
   also holds for the grids that its slots bring, even from another mod.

`Loot=""` means none.

## What ends up in a container

**Loot is added to what the prefab has in it.** For each kind of item the container type draws an amount. What is
already in the container is taken off that amount. So a container that already has 1200 ice gets no more ice from a type
that gives 1200 at most.

- Prefabs carry whatever was in them when they were saved. If a container should hold loot only, empty it with a
  `<ClearInventories>` rule in the [processing rules](Processing-rules), for example `<ClearInventories
  Type="CargoContainer" />`.
- **The game never reaches `CountMax` of a container type.** With `CountMin` 1 and `CountMax` 4 a container gets one,
  two or three kinds of item. Write 5 if you want up to 4.
- The type needs an `<Items>` list with something in it. Without the element the game itself fails while it loads your
  mod. With an empty one Scrapyard reports an error and leaves out the rules that use the type.

**Which blocks can be filled.** Everything that has an inventory, also blocks that a player can't open in the terminal,
such as the freight blocks and the dead bodies: `<Block Type="CubeBlock" Subtype="Freight2" />`, with `Freight3` and
`DeadBody01` to `DeadBody06` in the same way.

- The old `DeadAstronaut` blocks have no inventory. A rule that names a block without one never does anything, and there
  is no warning. If a block stays empty, look in the game whether it has an inventory at all.
- Damaged and unfinished blocks are filled too.
- **Only the first inventory is filled.** In a refinery and an assembler that is the input. It takes only what the block
  can use, so most loot doesn't fit. Give an assembler ingots, or put the loot into a cargo container.
- A generator for oxygen takes ice and bottles only.
- A container that is full, or already has as much as the type would give, gets nothing, and no datapad either.

## Datapads

A [datapad set](Content-elements#datapadset) has texts for the game's datapads. A rule puts them into the containers
it fills:

```xml
<DatapadSet Id="SettlerStories">
  <Datapad Title="Day 41">
    The pump failed again last night. Marta says the well is fine and it's the wiring.

    We have water for six days. After that we walk to the depot.
  </Datapad>
  <Datapad Title="Notice to all tenants" Weight="2">
    Rent is due on the first. No exceptions this season.
  </Datapad>
</DatapadSet>
```

- [`Datapads`](Content-elements#datapads) in a rule names the set. In `<Datapads From="SettlerStories" Chance="0.2"
  Count="1" />`, `Chance` is whether a grid gets any and `Count` is how many it gets. Each goes into another container
  that got loot. If too few got some, the rest are left out.
- Within one cluster no text comes twice. When all of a set are used, it gives no more there.
- The indentation of the lines doesn't count. Blank lines between paragraphs stay.
- **Write the text in one piece.** A comment in the middle makes the game drop all that stands before it. Scrapyard
  reports it as `split by a comment` and leaves the datapad out. Put comments outside the element.
- **Double every brace.** `{{` gives `{` and `}}` gives `}`. A single one is an error. For example, `Door code {{4711}}`
  shows as `Door code {4711}`.
- **Words that the game translates:** the game has a name for each of its texts, such as `DisplayName_Item_Ice`. Write
  it as `{{LOCG:DisplayName_Item_Ice}}`, and each player reads the word in their own language, here `Ice`. The names are
  in the game's `Content/Data/Localization/MyTexts.resx`. The text gets longer or shorter by it, so stay well below the
  limits.
- If the prefab has a datapad with the same title and text in that container, the two show as one item with the amount
  2.

**How long a [datapad](Content-elements#datapad) may be.** One that breaks a limit is left out with an error, and the
others of the set stay:

| Limit | What to do |
| --- | --- |
| Title and text together: 900 bytes. A plain letter is one byte, `ä` two, `界` three. This is the limit you meet first | Shorten the text, or tell the story in two datapads |
| Title: 250 characters | Shorten the title |
| Text: 999 characters, a line break counts as one | Shorten the text |
| No emoji and no other rare character, such as old scripts | Leave them out |

## Warnings about loot

`/sy errors` can list this:

| Warning | What it means and what to do |
| --- | --- |
| `none of the structures that can get this loot has a block the rule names` | Check `Type` and `Subtype` of the rule. If they are right, the set may be named by the wrong structure or theme |
| `its Weight is 0, so it is never picked` | The datapad can never come. Give it a weight, or take it out |
| `the datapad set has no entries` | The rule gives no datapads. Look for errors in the set |
| `every entry of the datapad set has a Weight of 0` | The rule gives no datapads. Give those of the set a weight |
| `the set has no rule that can be used, so it fills nothing` | Something names this loot set, but it has no rules left. If there are errors about its rules, correct those first |

A block type that the game doesn't have gives a warning and matches nothing. It may belong to a block mod that isn't
loaded. A container type that is missing or has no items costs the rule.

## Check loot rules

As an admin, equip the [SY Authoring Tool](Measure-a-build#use-the-sy-authoring-tool) and press **Reload** until you
reach **Loot**. Right-click cycles **Inspect → Preview → Overlaps → Inspect**. Left-click acts on the block under the
crosshair.

### Copy a block selector

In **Inspect**, aim at a block with an inventory and left-click, or type `/sy loot inspect`. After **Sent to
clipboard**, paste into the `<Rule>`. A small cargo container of a large grid gives this:

```xml
<Block Type="CargoContainer" Subtype="LargeBlockSmallContainer" />
```

- Some blocks of the game have no subtype. The large O₂/H₂ generator gives `<Block Type="OxygenGenerator" />`. The
  warning **Matches every subtype of this type** means that the rule also takes the small one.
- Armour and other blocks without an inventory leave the clipboard alone.
- A block without collision, such as a camera, a sensor or a control panel, doesn't stop the aim. Inspect then takes the
  block behind it.
- If the grid changes meanwhile, aim again and retry.

### Scan a build

Switch to **Preview**. Aim at any block on the build, including armour.

- **A grid that Scrapyard has placed:** left-click. It is checked with its own rules, and parts that split off belong to
  it. The panel says how many grids were left out since a player has claimed them. The mouse wheel can't choose other
  rules here, and in chat another set is refused.
- **Any other build:** scroll to choose the **Loot rules**. Wait for the name to appear, then left-click. Scrolling
  alone never scans. The result is what would happen: it covers only the group you aim at, as if no player owned it, and
  takes no block out by processing. So a rule with `Count` or `Fraction` can choose from more blocks than it has on a
  spawned copy.

While a scan shows, click again to use its rules once more on the same build. To use them on another build, scroll by
**one notch** in either direction, then click. The first notch only brings back the set you had, and further ones change
it. Going once through Inspect cancels the choice and brings the last scan back.

In chat, use `/sy loot preview` or `/sy loot overlaps` for a grid that Scrapyard has placed. For another build name the
set each time, for example `/sy loot preview MyMod/BasicLoot`. The short name is enough if only one mod has it.

| Message | What it means and what to do |
| --- | --- |
| **Selection unavailable.** | A part of Scrapyard failed to start in this world. Load the world again. If it comes back, it is no fault of your content: report it on Scrapyard's Workshop page, with the lines that have `Scrapyard: error:` in the game's log, which is the server's if you play on one. The newest `SpaceEngineers_….log` in `%AppData%\SpaceEngineers` is that of your own game |
| **Scrolling too fast. Try again.** | Turn the wheel by one notch again |

### Read the result

**Aim** has the block you picked and **Match** up to three matching rules with their containers. If **More** appears,
run the same scan in chat for the full list. Each block counts once, even with two inventories, and so do several
matching lines in one rule.

| Marker | Matching rules |
| --- | --- |
| Dash | None |
| Cyan plus | One |
| Amber diamond | Two or more |

Right-click from Preview to **Overlaps** to show just the diamonds. The totals stay the same.

- **Eligible** counts blocks that could be filled. An earlier rule may skip a block and leave it for a later one. No
  view rolls loot, reads items or changes an inventory.
- **Cluster loot pending at scan** means that the containers of the cluster weren't all filled yet. You can ignore it.
- At most eight rows of rules and 48 markers fit in a result. **Omitted** says how many are missing. Use the totals for
  large builds. If markers are missing on a server, move closer and scan again. A marker also stays away when it would
  lie behind a panel, at the edge of the screen or too close to another.
- A build can be [too large](Measure-a-build#builds-the-tool-refuses) for Inspect and for a scan. A set of rules can
  be too large for a scan as well: it may have 256 rules, 4096 `Block` lines, and 65,536 when you multiply its `Block`
  lines by the types of block in the build. `Preview limit exceeded` names the limit that was hit. Scan a smaller build
  with some of the blocks then. The set itself still works, as only the scan has these limits.

Adding or removing a block on the build ends the scan. Putting the tool away hides the controls and leaves the result.
After about a minute hidden it clears by itself. `/sy loot clear` forgets the scan and leaves the other tools and the
clipboard alone.
