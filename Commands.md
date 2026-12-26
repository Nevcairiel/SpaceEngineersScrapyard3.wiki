You type commands into the game's chat. All of them start with `/sy`. `/sy help` or `/sy` alone lists them with all
their words, and [All commands](All-commands) also says what each word does. A command and its answer are private:
nobody else sees them in the chat. Only an admin can use them.

| Command | What it is for |
| --- | --- |
| `/sy content` | Lists the content mods, with the ids of all themes and structures |
| `/sy spawn` | [Place a cluster around a random player](#place-a-cluster-around-a-random-player) |
| `/sy theme`, `/sy structure` | [Place a cluster](#place-a-cluster) |
| `/sy clusters`, `/sy repeat` | [List the clusters](#list-and-repeat-clusters) near you, or place one of them again |
| `/sy director` | [See how you stand](#read-the-directors-status), or switch the director on and off |
| `/sy settings` | [Read and change the settings](Settings#change-settings-in-chat) |
| `/sy errors` | Lists what is wrong with the content and the settings |
| `/sy diagnostics` | A report on the running server, with all players and themes |
| `/sy debug` | [More detail in the log](Logs-and-messages#logs) |
| `/sy show`, `/sy measure`, `/sy ground`, `/sy loot`, `/sy tool` | Only for [authors of content](Try-your-content) |

- Others get one refusal, and after that no answer in the same session of the server, also when they join again.
- Whoever is made an admin can use the commands at once.

**Ids.** You name a theme or a structure by its id. `/sy content` puts a list of them into your clipboard. Paste it into
an editor. Each line begins with the id of the mod, a `/` and the id of the item, such as `ScrapyardExample/Farm`.

- The part behind the `/` is enough, unless two mods have the same: `/sy theme Farm` or
  `/sy theme ScrapyardExample/Farm`.
- Capitals matter.
- Put an id with spaces in double quotes, `/sy structure "My Hangar"`, and with the mod
  `/sy structure "MyMod/My Hangar"`. Do the same with an id that is a word of the commands, such as `here`, `seed` or
  `at`.

An id that has both a space and a double quote in it, or begins with a double quote, can't be typed. Only the author of
the mod can change that.

If no theme or structure has the id, the answer lists up to ten that are there. If it was left out because of a mistake
in the content, the answer says which.

**Long answers.** An answer that is too long for one message comes in several. If a single line is still too long, it
ends in `…`. A command that gets no answer at all may be too long itself, which only happens with about 2000 letters.
Only `/sy spawn` is silent when it works.

**The time in front of an answer** is a setting of the game for all chat. `/timestamp off` and `/timestamp on` change
it, for you only.

## Errors and warnings

An answer that starts with `ERROR` means that the command failed. `WARNING` means that it worked, but that something
needs your attention. In both cases a red or yellow line in the lower half of the screen points to the chat for 3
seconds. It doesn't show while you have hidden the HUD (Tab). The answer in chat is there all the same.

These are about Scrapyard itself:

| Message | What it means and what to do |
| --- | --- |
| `the Scrapyard engine is not running in this session; the server's log says why` | Scrapyard failed to start. Look for `Scrapyard: error:` in the log of the server. If the reason is a missing file or a script that didn't load, download the mod again. If it is about the settings, [repair them](Settings#repair-the-settings). Anything else is a fault in Scrapyard: report it on its Workshop page, with these lines |
| `the director is not running in this session` | Only the director failed to start. The log of the server says why, as above |
| `Errors found. /sy errors for details, /sy content for mods.` | It shows when an admin joins a world whose content or settings had errors at the load. Mere warnings don't cause it. `/sy errors` lists each one with its mod, its file and what to do |

## Place a cluster around a random player

`/sy spawn` places one cluster the way they also [come by themselves](Clusters#where-and-when-clusters-appear): with a
random theme that suits the planet, between 2.5 km and 10 km away, and clear of players, grids and safe zones. It is
handy for a test and to fill a new world. If you are alone, it always comes around you.

- Nobody has to have travelled, the chance doesn't matter, and there is no pause to wait for. It also works while the
  director is off.
- **You get no answer when it works.** `/sy clusters` shows what came near you. With several players it can stand around
  another one: `/sy clusters within 200000` looks further, and `/sy diagnostics` has the last cluster of each player.
- Type it again as soon as the cluster stands.
- The limit of clusters in an area counts here too. To fill a planet, travel on in between.
- For the player it comes to, it counts as if it had come by itself: they have to travel again for the next one.

| Answer | What it means and what to do |
| --- | --- |
| `a cluster is still being placed. Try again when it stands` | Only one is placed at a time, also when the director has begun it. Wait some seconds |
| `no player is alive on a planet and outside a safe zone` | Only such a player can get a cluster |
| `the area is full: 10 clusters within 15000 m are the limit. Travel on to place more`, or `the area around every player is full: …` | There are enough clusters around the player. The second answer comes with several players, if it is so for each of them. The limit is `Director.MaxClustersPerArea` |
| `not placed: …` | No place was found, or the cluster couldn't be built, for [the reason given](Logs-and-messages#messages-about-the-search-for-a-place). Try again: the next one looks at other places, mostly with another theme |

## Place a cluster

```text
/sy theme <id> [seed <number>] [here | at <place>]
/sy structure <id> [seed <number>] [here | at <place>]
```

`/sy theme` places a whole cluster, `/sy structure` a single structure with what belongs to it. What stands in square
brackets can be left out.

- **`here`** is ahead of you, in the direction your character or your seat faces, so far that its main grid stays 10 m
  away from you. It is the same as naming no place.
- **`at <place>`** is a place on a planet, see below.
- **`seed <number>`** repeats the choices made by chance, such as which shed comes and where. Without it they are new
  each time.

**These two look only at the ground.** Unlike the director and `/sy spawn` they don't keep away from players, bases or
safe zones, and grids that come up inside something can damage it. Other grids of a theme can also land around you. So
choose a place with a few hundred metres of free ground.

- From the cockpit of a large ship "ahead" counts from the cockpit, so the main grid can come inside the ship. Give a
  place instead, or get out first.
- The camera of a spectator doesn't count, only the character or the seat does.

**A place** follows the word `at`. It is three numbers, `at <x> <y> <z>`, or a GPS entry as the game copies it: press
the copy button in the GPS screen and paste it behind `at`.

```text
/sy theme Farm at GPS:My old base:-45123.5:14700.25:-2160.125:#FF75C9F1:
```

- The name of the entry can have spaces and up to 32 characters. The colour at the end isn't needed.
- Leave a space behind the entry before you write on. Whatever is glued to it is ignored.
- The place must be on a planet, at most 1000 m over its highest ground. Its height doesn't matter otherwise, as the
  grids are set on the ground.

**The answers.** The first one comes at once and has everything that is needed to place the same cluster again: the id,
the seed and the place with all its digits. Keep it if you want to do that later. The second one comes when the cluster
stands:

| Answer | Meaning |
| --- | --- |
| `Cluster #7 spawned (16 grids)` | All grids that found room are there. 7 is the id of the cluster |
| `Cluster #7 spawned (15 of 16 grids)`, as a warning | The game didn't create one of them, though it had room. The next line has the first reason. Try again, and see [the messages about grids](Logs-and-messages#messages-about-grids) if it happens often |
| `3 left out` | Three grids found no room on this ground. The answer is a warning then. Try another place or another seed |
| `Spawned 0 of 16 grids`, as an error | Nothing was placed. The next line has the reason |
| `not placed: …` | This place doesn't suit the cluster, for the reason given. Try another place |

**When `/sy structure` is refused** and the answer says that no owner is named, the mod of the structure names no
faction for grids that are placed alone. Place a theme that uses the structure. If the faction isn't in the world, see
[Factions and block limits](Clusters#factions-and-block-limits).

**The same seed, theme and place give the same cluster** as long as the content mods and the ground are the same. The
place must have all its digits. A GPS entry rounds them, and a grid that only just had room can then stand elsewhere or
be missing. Its loot is drawn anew each time.

## List and repeat clusters

`/sy clusters` lists the clusters around you, the nearest first and at most ten. Without `within <metres>` it looks
10,000 m far. `/sy clusters within 200000` looks over a whole planet, but still shows the ten nearest only. To see
further ones, go nearer to them and ask again. A line looks like this:

```text
#3: Farm (ScrapyardExample), seed 110, 19 grids with subgrids, 12 counting, 523 m NE
```

- **`#3`** is the id of the cluster, for `/sy repeat`.
- **`19 grids with subgrids`** counts every subgrid too, as players claim each one by itself. So it can be more than the
  number that `/sy theme` gave for the same cluster.
- **`counting`** is how many of them still keep the cluster alive. One that a player has claimed doesn't count any more.
  When none counts, the cluster has ended and leaves the list.
- **`523 m NE`** is the straight distance to its centre and the direction along the ground. The directions are those of
  the mod HUD Compass from the Workshop, as the game itself has no compass. Without it, go some way in one direction and
  ask again. If the distance falls, you are on the right way.
- **`[loot due]`** means that its containers are not filled yet. That usually takes a few ticks.
- **`spawning`** means that its grids are still being built.

The first line of the answer counts the live clusters in this distance, and the ended ones whose place is still
remembered. If you have no place in the world, for example while you are dead, you get the ten oldest without distances.
A line `… omitted (invalid centre)` names clusters whose data in the save is damaged. They can't be listed or repeated.
Nothing needs doing about them.

**Repeat a cluster.** `/sy repeat <cluster id>` places the same cluster again, with the same seed. Without a place it
goes to the place of the old one, and into it if the old one still stands. So add [`here` or `at` with a
place](#place-a-cluster) to get a second one. The loot is drawn anew.

**Place an ended cluster again.** `/sy repeat` knows only clusters from the list. For an ended one use `/sy theme` or
`/sy structure` with the id, the seed and the place:

```text
/sy theme Farm seed 110 at <x> <y> <z>
/sy structure "<id>" seed 110 at <x> <y> <z>
```

If you placed it with one of these two or with `/sy repeat`, all of that is in the first answer you got. Otherwise it is
in the [world log](Logs-and-messages#logs), but only if `/sy debug on` was set before the cluster came. Turning it on
later helps for new clusters only.

## Remove a cluster

There is no command for it. Remove its grids yourself:

1. Find it with `/sy clusters` and go there. If you placed it with `/sy theme`, `/sy structure` or `/sy repeat`, the
   place is in the first answer you got.
2. Turn on the creative tools on the admin screen (Alt + F10).
3. Aim at one grid after the other and press Ctrl + X, which cuts it out of the world. The grids of a cluster have the
   faction of the content mod as their owner. Fences and other parts without a terminal have no owner.
4. Ask `/sy clusters` again. The line of the cluster shows how many of its grids still count. When the last one that
   counts is gone, the cluster leaves the list. To go through a whole planet, take `/sy clusters within 200000`, remove
   the nearest, and ask again from there until none is left.

You can also delete grids in the list on the admin screen. It shows the names that the grids got in the prefabs, which
often aren't the ids of the structures, and one click also removes what is connected to the grid. Don't use "Remove
owner" there, see [Factions and block limits](Clusters#factions-and-block-limits).

## Read the director's status

`/sy director` says whether the director is on and how you stand with it. `/sy diagnostics` has the same for all
players, and how often the director has placed and tried each theme since the start. `/sy director off` and
`/sy director on` switch it until the next restart. To keep it switched, use `/sy settings Director.Enabled false`. That
also counts at once.

```text
Director on, 0 active jobs
You: 4210/6000 m, cooldown 87 s
```

- **`0 active jobs`** means that no cluster is being placed by the director at the moment.
- **`4210/6000 m`** is how far you are, along the ground, from where you were when the last cluster came for you or the
  chance last said no. It is not the way you went, so it falls when you turn back. If it starts again from 0 and no
  cluster came, the chance said no.
- **`new to the director`** or **`no travel point`**, with **`first attempt free`**, stands there until your first
  cluster came. That one needs no travel and no chance roll. **`travel point on another planet`** counts as far enough.
- **`looking for a place`** is about your next cluster. **`spawning`** means that its grids are being built. Both often
  take less than a second.
- **`cooldown 87 s`** is the pause after a cluster of yours. **`retry not before 42 s`** is the pause after a failed
  attempt. Both give the earliest time, not the time a cluster comes. The director looks at each player only every 15
  seconds.
- **`attempt open`** together with a retry is normal. No place was found on this ground, and the director tries again
  without more travel and without a new chance roll.
- **`waiting for a placement slot`** means that a cluster for somebody else is being placed. Yours comes afterwards.
- **`in a safe zone`**, **`not on a planet`** and **`dead`** say why no cluster comes at the moment.
- **`last: …`** stands only in `/sy diagnostics` and says how the last attempt ended. It can be older than the rest of
  the line.

All of these numbers can be changed under `Director` in the settings. The ones here are the defaults.

**What to expect.** With the director on, a player on a planet gets a first result within about half a minute after the
start: a cluster, or an open attempt with a retry. If the area is full already, for example after a restart, nothing
comes until there is room. What comes after that is under [Where and when clusters
appear](Clusters#where-and-when-clusters-appear).

**`last: the area is full (12 of 10)`** in `/sy diagnostics` counts live clusters and also those that ended a short time
ago, whoever placed them. So it can show in a place where hardly any cluster is left. The first line of
`/sy clusters within 15000` tells both numbers. An ended one counts for ten minutes, so wait if most of them have ended.
If they are live, travel on, or remove some, which then also count for ten minutes more. Or raise
`Director.MaxClustersPerArea`, which counts from the next load.

**After `off`** a cluster whose grids are already being built is finished. One that is still looking for a place is
given up. The pauses run on. **After `on`** nothing comes at once. Each player's turn comes within 15 seconds.

## Reports in the clipboard

Some commands put a longer text into your clipboard instead of the chat, such as `/sy diagnostics`, `/sy errors`,
`/sy content`, `/sy show` and `/sy settings` without a key. When the line `Sent to clipboard. Paste to verify.` shows on
the screen, paste the text into an editor. The game doesn't tell whether the copy worked, so look whether it is the new
text.

- **A new copy command replaces one that is still on its way.** So does a mistake in a command.
- **`/sy errors` with nothing to list** says `No errors or warnings.` in the chat and copies nothing.

| Message | What it means and what to do |
| --- | --- |
| `Report timed out` | Repeat the command, as after any other error |
| `Reports busy` | The server has other reports to do. Repeat the command a little later |
| `Reports unavailable. Retry once connected.` | It can come right after joining. Wait a few seconds. If it stays, Scrapyard failed to start, and [the log of the server says why](#errors-and-warnings) |
| `Report exceeds 240 KiB` | You get nothing of it. Of the settings, ask for one group with `/sy settings <group>`, such as `/sy settings Director`. The errors and warnings are also in the log of the server, from the start of the world. The ids of a mod's content are in its files. If `/sy diagnostics` is too long, only `/sy director` is left, which shows how you stand yourself |

**Before you post a report in public:** `/sy diagnostics` has the names of the players, and for those who are offline
the number of their identity in this world. Take the names out if your players don't want them there. No report has
Steam ids. A value that looks like a path on a disk or a web address shows as `[path withheld]`. The log of the server
has the full text.

The pages for authors have more on content and on measuring your own builds: [Inspect a loaded
world](Try-your-content#inspect-a-loaded-world), [the SY Authoring
Tool](Measure-a-build#use-the-sy-authoring-tool), [loot rules](Loot-and-datapads#check-loot-rules) and [the ground
under a grid](Measure-a-build#preview-a-groundoffset).

## Who can use the SY Authoring Tool

The tool is for authors who measure builds for their content. You don't need it to run a world. How to use it is under
[Use the SY Authoring Tool](Measure-a-build#use-the-sy-authoring-tool).

- **Only admins find it** in the game's item menu (G). After you gave somebody admin rights or took them away, they have
  to close the menu and open it again. Just after joining, it can take a moment to appear.
- **Without admin rights it does nothing.** Somebody can still hold one, from before or because an admin handed it over.
  The server checks the rights at every use. Whoever loses them also loses what they had selected.
- `/sy tool` puts one into your inventory. You need a living character with room in the inventory, and you don't get a
  second one. It can't be crafted.
- **A missing icon or a pale model** means that files of Scrapyard are missing or old. Download the mod again and
  restart the game, as it loads such files only once.
- **It costs the server** nothing while nobody uses it, and too little to notice when somebody does.
