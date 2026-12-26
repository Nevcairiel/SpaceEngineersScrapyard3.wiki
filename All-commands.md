<!-- Made from the catalogue of the commands by projects/ContentSchema. Don't edit it here. -->

Every command with all its words, in the order of `/sy help`. Only admins can use them.

- What stands in `[ ]` can be left out. Of what stands between `|` you choose one. Leave out the `( )`, they only hold a choice together. Replace what stands in `< >`, and also a word in `[ ]` that the table below shows in `< >`.
- Leave a space behind `/sy`. Capitals make no difference in the words of a command, but they do in ids. Put a value that has spaces in double quotes. A word in quotes is always a value and never a word of the command.
- **A place as numbers:** Three numbers x y z with spaces between them. They can have a decimal point and an exponent, such as 3e3.
- **A place as a GPS entry:** A GPS entry as the game copies it: `GPS:name:x:y:z:` with GPS in capitals. The name can have spaces. The numbers can't have an exponent. The colour at the end isn't needed.

## /sy help

Lists all commands. Only you see the list.

```text
/sy [help]
```

Examples:

```text
/sy
/sy help
```

## /sy spawn

Places a cluster around a random player, as the director would. Travel, the chance and the pauses don't count, and it works while the director is off. It answers only if something goes wrong.

```text
/sy spawn
```

Examples:

```text
/sy spawn
```

## /sy theme

Places a whole cluster from a theme. The answer has everything that is needed to place the same cluster again.

```text
/sy theme <id> [seed <n>] [here | at <place>]
```

- What follows the first value can stand in any order.

| Word or value | What it does | If left out |
| --- | --- | --- |
| `<id>` | The id as `/sy content` lists it. The part behind the / is enough, unless two mods have the same. Put it in double quotes if it has a space or is a word of the commands, such as seed, here or at. | It is needed. |
| `seed <n>` | Repeats the choices made by chance, such as which shed comes and where. A whole number, also a negative one. | the choices are new each time. |
| `here` | Ahead of you, in the direction your character or your seat faces. | ahead of you, the same as here. |
| `at <place>` | A place on a planet: three numbers, or a GPS entry that you copied in the game. | ahead of you, the same as here. |

Examples:

```text
/sy theme Farm
/sy theme ScrapyardExample/Farm seed +110 here
/sy theme Farm at 1.5 -2 3e3 seed -7
/sy theme Farm at GPS:My Base:1:2:3:
```

## /sy structure

Places a single structure with everything in its slots. It belongs to the faction that Defaults of its mod names.

```text
/sy structure <id> [seed <n>] [here | at <place>]
```

- What follows the first value can stand in any order.

| Word or value | What it does | If left out |
| --- | --- | --- |
| `<id>` | The id as `/sy content` lists it. The part behind the / is enough, unless two mods have the same. Put it in double quotes if it has a space or is a word of the commands, such as seed, here or at. | It is needed. |
| `seed <n>` | Repeats the choices made by chance, such as which shed comes and where. A whole number, also a negative one. | the choices are new each time. |
| `here` | Ahead of you, in the direction your character or your seat faces. | ahead of you, the same as here. |
| `at <place>` | A place on a planet: three numbers, or a GPS entry that you copied in the game. | ahead of you, the same as here. |

Examples:

```text
/sy structure "(NPC-SY) Hangar #01"
/sy structure Shed here seed 5
/sy structure Shed at 1 2 3
/sy structure Shed seed 0 at GPS:Site:1:2:3:
```

## /sy repeat

Places a cluster from the list again. It takes the same theme or structure with the same seed. The loot is drawn anew.

```text
/sy repeat <cluster id> [here | at <place>]
```

| Word or value | What it does | If left out |
| --- | --- | --- |
| `<cluster id>` | The number of the cluster in `/sy clusters`, without the #. | It is needed. |
| `here` | Ahead of you, in the direction your character or your seat faces. | the place of the old cluster, also if that still stands there. |
| `at <place>` | A place on a planet: three numbers, or a GPS entry that you copied in the game. | the place of the old cluster, also if that still stands there. |

Examples:

```text
/sy repeat 7
/sy repeat 7 here
/sy repeat 7 at 1 2 3
/sy repeat 7 at GPS:Site:1:2:3:
```

## /sy clusters

Lists the clusters around you, the nearest first and at most ten. The first line counts all in this distance. While you have no place in the world, for example while you are dead, it lists the oldest without distances.

```text
/sy clusters [within <metres>]
```

| Word or value | What it does | If left out |
| --- | --- | --- |
| `within <metres>` | How far to look. More than 0. | 10000 m. |

Examples:

```text
/sy clusters
/sy clusters within 2500.5
```

## /sy director

Shows how you stand with the director, or switches it. A switch holds until the next restart. The saved setting Director.Enabled stays as it is.

```text
/sy director [on | off]
```

| Word or value | What it does | If left out |
| --- | --- | --- |
| `on` | Switches the director on until the next restart. | it shows the status. |
| `off` | Switches the director off until the next restart. | it shows the status. |

Examples:

```text
/sy director
/sy director on
/sy director off
```

## /sy settings

Shows the settings of the world, or changes one. A new value is saved. The answer says when it counts.

```text
/sy settings [group]
/sy settings <key> [value]
/sy settings reset <key>
```

- Into your clipboard goes what these give: `/sy settings [group]`.

| Word or value | What it does | If left out |
| --- | --- | --- |
| `<group>` | A group of settings, such as Director. Capitals don't matter. | all groups. |
| `<key>` | The full name of a setting, such as Director.Enabled. Capitals don't matter. | It is needed. |
| `<value>` | The new value. The setting says what it accepts. | it shows the setting. |
| `reset` | Takes the setting out of the file, so that its default counts. | It is needed. |

Examples:

```text
/sy settings
/sy settings Director
/sy settings Director.Enabled
/sy settings Spawn.SamplesPerTick 497
/sy settings reset Director.Enabled
```

## /sy diagnostics

Copies a report on the running server, with all players and themes.

```text
/sy diagnostics
```

- `/sy diag` does the same.
- The answer goes into your clipboard.

Examples:

```text
/sy diagnostics
/sy diag
```

## /sy content

Copies a list of the content mods, with the ids of what is in use and of what was left out.

```text
/sy content
```

- The answer goes into your clipboard.

Examples:

```text
/sy content
```

## /sy errors

Copies what is wrong with the content and the settings, if there is anything.

```text
/sy errors
```

- The answer goes into your clipboard.

Examples:

```text
/sy errors
```

## /sy debug

Writes more detail into the log, or stops it. It is saved as Logging.Debug and counts at once.

```text
/sy debug (on | off)
```

| Word or value | What it does | If left out |
| --- | --- | --- |
| `on` | Writes more detail. | It is needed. |
| `off` | Stops it. | It is needed. |

Examples:

```text
/sy debug on
/sy debug off
```

## /sy show

Copies a theme, a structure, a pool or a single slot as it is used. The report has all its values and where each comes from. For authors of content.

```text
/sy show (theme | structure | pool) <id>
/sy show slot theme <id> (anchor | <number>)
/sy show slot structure <id> <number>
```

- The answer goes into your clipboard.

| Word or value | What it does | If left out |
| --- | --- | --- |
| `theme` | A theme. | It is needed. |
| `structure` | A structure. | It is needed. |
| `pool` | A named pool. | It is needed. |
| `<id>` | The id as `/sy content` lists it. The part behind the / is enough, unless two mods have the same. Put it in double quotes if it has a space or is a word of the commands, such as seed, here or at. | It is needed. |
| `slot` | A single slot of a theme or a structure. | It is needed. |
| `anchor` | The anchor of the theme. | It is needed. |
| `<number>` | The number of the slot, counted from 1. Slots are counted as they are in use. | It is needed. |

Examples:

```text
/sy show theme Farm
/sy show structure Shed
/sy show pool Clutter
/sy show slot theme Farm anchor
/sy show slot theme Farm 1
/sy show slot structure Shed 1
```

## /sy tool

Gives you the SY Authoring Tool. It comes into the inventory of your character, which needs room for it. For authors of content.

```text
/sy tool
```

Examples:

```text
/sy tool
```

## /sy measure

Measures where one build stands beside another. Aim at the parent and select it, then aim at the other build. If the two can be used for a pin, it is copied. For authors of content.

```text
/sy measure parent [as <structure>]
/sy measure [ground | fixed] [as <structure>]
/sy measure clear
```

- Into your clipboard goes what these give: `/sy measure [ground | fixed] [as <structure>]`.

| Word or value | What it does | If left out |
| --- | --- | --- |
| `parent` | Selects the build you aim at as the parent. | It is needed. |
| `as <structure>` | Measures with the pivot and the facing of this structure. | a grid that Scrapyard placed has its own structure, and any other build is measured as it stands. |
| `ground` | Gives a pin to the ground. | it goes by what the build stands on. |
| `fixed` | Gives a plain pin, with the full position and tilt. | it goes by what the build stands on. |
| `clear` | Forgets the parent. | It is needed. |

Examples:

```text
/sy measure parent
/sy measure
/sy measure fixed as A/B
/sy measure ground
/sy measure clear
```

## /sy ground

Shows how a grid would stand on the ground with another GroundOffset. Aim at the grid. Nothing in the world changes. For authors of content.

```text
/sy ground [metres]
/sy ground copy
/sy ground clear
```

- Into your clipboard goes what these give: `/sy ground copy`.

| Word or value | What it does | If left out |
| --- | --- | --- |
| `<metres>` | The offset to try, as you would write it in GroundOffset. | the offset in use now. |
| `copy` | Checks the offset that is shown and copies it. | It is needed. |
| `clear` | Ends the trial. | It is needed. |

Examples:

```text
/sy ground
/sy ground -1.75
/sy ground copy
/sy ground clear
```

## /sy loot

Shows which blocks loot rules would fill. Aim at the build. No inventory is changed. For authors of content.

```text
/sy loot inspect
/sy loot preview [rules]
/sy loot overlaps [rules]
/sy loot clear
```

- Into your clipboard goes what these give: `/sy loot inspect`.

| Word or value | What it does | If left out |
| --- | --- | --- |
| `inspect` | Copies the Block element for the block you aim at. | It is needed. |
| `preview` | Shows all blocks with an inventory, and which rules match them. | It is needed. |
| `<rules>` | The id of a set of loot rules, for a build that Scrapyard didn't place. | the rules of a grid that Scrapyard placed. Any other build needs a set. |
| `overlaps` | Shows only the blocks that two or more rules match. | It is needed. |
| `clear` | Ends the preview. | It is needed. |

Examples:

```text
/sy loot inspect
/sy loot preview A/B
/sy loot overlaps
/sy loot clear
```
