## Inspect a loaded world

After the world loads, `/sy errors` lists what was wrong, and `/sy content` everything that is in use. Both are for
admins, and put their text into the clipboard, so paste it into an editor. If there is nothing to list, `/sy errors`
says `No errors or warnings.` in the chat.

- **Each error names the mod, the file and what to do.** An error in an addition to another mod's pool names the mod
  that adds.
- **An unknown name costs the smallest part it is in,** such as the entry, the slot or the rule. Correct the name first
  and load again. What seemed to be missing in that part is not reported as well, because it may be there under the
  wrong name.
- **Some mistakes cost much more.** A slot whose `Profile` can't be found counts as `Required` if it doesn't write that
  itself, as the profile may say so. So it costs its parent too, up to the whole theme. A mistake in a set of
  [processing rules](Processing-rules) costs the whole set and every structure that uses it. One in `Defaults`, other
  than in `Signal`, costs all content of your mod, and so does one in the first element of the manifest.
- **Something that needs what was left out is left out too,** each with its own message. So begin with the first error.
  Only missing loot or datapads cost nothing else: the structure stays and gets none.
- Warnings leave nothing out but what they name. Read them too: most of them mean that something of yours never comes or
  does nothing.

`/sy content` counts what is in use, with what other mods added. A pool that is an entry counts as one, and so does a
slot with a range.

**`/sy show theme Farm`** shows a theme as it is used, with all its values and where each comes from. The same works
with `structure` and `pool`, and for a single slot as below. Profiles, loot rules, processing rules and datapads have no
such view: `/sy content` lists them with the number of their rules or texts, and the lines of a structure name those it
uses. A line looks like this:

```text
MaxHeightVariation  3 m  [Direct MyMod/Station]  replaces 2 m
```

Here the structure itself says 3 m, and that takes the place of the 2 m from its profile. If you change the profile,
this structure keeps its 3 m. The brackets say where a value comes from:

| In the brackets | The value stands in |
| --- | --- |
| `Direct` | the item itself |
| `Profile` | the profile that the item names |
| `PoolProfile` | the profile that its pool names |
| `ModDefaults` | `Defaults` of the manifest |
| `Extension` | an addition of another mod, or of yours |
| `built-in` | none of your files. It is the built-in value |

- `/sy show slot theme Farm anchor` shows just the anchor, `/sy show slot structure "My Hangar" 1` its first slot. Slots
  are counted as they are in use, so one that was left out changes the numbers.
- A weight marked `[sum of the pool]` belongs to [a pool without a `Weight`](Pools-and-slots#pools). On a planet
  where some entries don't hold it is lower.
- **`[path withheld]`** stands for a text of yours that looks like a path on a disk or a web address, for example a
  label like `Fuel / Water`. The report hides it, as reports get posted in public. The game uses your value as you wrote
  it.

## Place it

`/sy theme Farm` places a whole cluster ahead of you, and `/sy structure "My Hangar"` a single structure with what
belongs to it. Both take more words:

```text
/sy theme <id> [seed <number>] [at <place>]
/sy theme Farm seed 110 at GPS:Field:-45123.5:14700.25:-2160.125:
```

The place is on a planet, either three numbers `<x> <y> <z>` or a GPS entry that you copied in the game and paste there.
More about both commands is under [Place a cluster](Commands#place-a-cluster).

- **For `/sy structure` your mod needs an `Owner` in `Defaults`,** as a structure without a theme has no other source
  for its faction.
- The answer has the seed, a number from which all choices by chance come. With `seed <number>` you get the same choices
  again, for example to look at a mistake once more.
- **To try again,** remove what you placed: turn on the creative tools on the admin screen (Alt + F10), aim at each grid
  and press Ctrl + X. Or go a few hundred metres further. A save from before is quicker when you test a lot.
- **`not placed: …`** says why this place doesn't suit it:

| The answer has | What to do |
| --- | --- |
| `the theme '…' is not for this planet (…), or its anchor has nothing to give here` | The [conditions](Themes#where-a-theme-may-appear) of the theme or of all its anchors don't hold on this planet. A command keeps to them too. Go to another planet, or change them |
| `height variation … m over MaxHeightVariation … m` | The ground is too uneven there. Try a flatter place, or raise the limit if the grid can take it |
| `slope …° over MaxSlope …°` | Too steep. Try a flatter place, or raise `MaxSlope` |
| `the ground under it would take … terrain samples, more than the 100000 …` | The grid is far too large. Mostly a number in its `Footprint` is mistyped |
| `the spacing of … m to its parent is over its largest Distance of … m` | The grid can never stand there. Lower the `Spacing` or raise the upper end of `Distance` |

Such an answer can also come from a `Required` slot of the anchor that found no room. The numbers in it name the limit
that failed at the last try.

## See it come by itself

A command places the theme you name, whatever its `Weight`. To see that it also comes by itself:

1. Go to a planet that suits your [conditions](Themes#where-a-theme-may-appear), in a new world that has only your
   content mod. `/sy director` must answer `Director on`. If not, `/sy director on` switches it on.
2. The first cluster comes within about a minute. `/sy clusters` lists it, with its theme, distance and direction.
3. For the next one travel 6 km. It comes with a chance of 60 %, and not within two minutes of the last. To speed that
   up in your test world, type `/sy settings Director.SpawnChancePerTrigger 1` and
   `/sy settings Director.TravelDistanceTrigger 1000`, and load the world again.
4. Or don't wait at all: [`/sy spawn`](Commands#place-a-cluster-around-a-random-player) picks a theme and a place as
   the director does, without travel and chance. Type it again as soon as the cluster stands.
5. `/sy diagnostics` shows how often each theme came and how often it was tried. If yours is tried and rarely comes, or
   none comes at all, its anchor [finds no even ground](Structures#how-even-the-ground-must-be).

## When a changed prefab is ignored

The game keeps a binary copy of each prefab file next to it, with the ending `.sbcB5`. It reads that copy from then on
and does not notice that the `.sbc` was changed. After you edit a prefab file, delete the `.sbcB5` beside it and load
the world again.

If a grid doesn't come, the reason in the answer or in the [world log](Logs-and-messages#logs) can be this:

| Reason | What it means and what to do |
| --- | --- |
| `the prefab '…' is not as it was measured at load` | The prefab has other grids or another number of blocks than when the world was loaded, and the structure is left out. The file was changed while the world was running, or another mod changed the prefab. Load the world again. If it comes back, use a copy of the prefab under another name |

## What loads without a warning and still doesn't work

- a `MaxSlope` of [30° or more](Structures#how-even-the-ground-must-be),
- a scattered slot whose [`Spacing` is larger than its largest `Distance`](Pools-and-slots#keep-grids-apart),
- a scattered slot on a grid that is itself pinned inside a building, unless its `Distance` reaches outside,
- a `Required` slot written after optional ones, which can take its room,
- a mistyped name of a planet in [`Conditions`](Themes#where-a-theme-may-appear),
- a [loot rule](Loot-and-datapads#what-ends-up-in-a-container) for a block that has no inventory,
- a wrong `Name` in a [processing rule](Processing-rules).
