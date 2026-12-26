## Logs

Scrapyard writes into two logs on the server. Only a few lines about signals can also be in the log of a player's own
game.

- **The game's log** gets the start, the commands that place a cluster or change something, and all warnings and errors.
  To find its lines, search for `Scrapyard`.
- **The world log** gets the same, and more detail when debug is on. It is in the folder of the settings file. A number
  stands in front of each line there, the count of ticks since the world was loaded. To get the time of day, look for
  the same line in the game's log, which has the time, and count 60 ticks for a second from there.

**The two files of the world log,** `Scrapyard-A.log` and `Scrapyard-B.log`, take turns, one for each load of the world.
The older one is overwritten. So a log is gone after two more loads. Copy it before if you need it. The game's backups
of the world leave them out. `/sy diagnostics` names the file in use, how full it is and how many lines were left out.

**`/sy debug on`** writes the details of each placement: the player, the theme, the seed, the place, why other places
were rejected, and how it ended. It counts at once, is saved and stays on after a restart until `/sy debug off`. It is
off by default. Turn it on before the thing you want to look into, as it doesn't work backwards.

**When the world log has a problem,** the clusters are not affected, and the game's log still gets the warnings and
errors. One of these lines then stands in the game's log and in `/sy diagnostics`:

| Message | Meaning | What to do |
| --- | --- | --- |
| `World log limited to errors` | The file is nearly at its limit of 4 MiB. Only errors still go in, commands and warnings only into the game's log | Load the world again for the next file. Turn debug off if you don't need it |
| `World log full` | Nothing more goes in | The same |
| `World log unavailable` | The two files can't be read or written, or both are damaged, so Scrapyard overwrites neither | Stop the world, move both files to another place and start again. Check the rights on the folder if it comes back |

### Messages about content

When a world starts, the log gets one line for each error and warning in the content of the mods, and one line that sums
up, such as `Scrapyard content: 2 mods, 12 structures, … 0 errors, 1 warning, 0 disabled`. *Disabled* counts definitions
that are not used because of an error. `… left out` at the end counts mods whose content is not used at all. If a theme
names a faction that is missing or can't own grids, the line comes a second time a little later. Only the second one is
valid then. `/sy errors` has the same errors and warnings for reading in the game. Most of them are for the author of
the content.

One of them is for you:

| Error | What it means and what to do |
| --- | --- |
| `this mod has the same manifest Id as the mod '…', which is loaded before it` | The id that a content mod gives itself stands in two mods. Only the first of the two in the world's mod list is used. Often the same mod is there twice, as a local copy and from the Workshop. Take one of them out. If they are different mods, one of the authors has to change the id |

### Messages about grids

`… not spawned: …` and the reasons in it come only with debug on, in the world log. For a cluster placed with
`/sy theme`, `/sy structure` or `/sy repeat` the first reason is also in the answer. The other messages always come.

| Message | What it means | What to do |
| --- | --- | --- |
| `… not spawned: …` | A grid of a cluster is missing, with what would have stood on it. The rest of the cluster stands | Read the reason behind it. If it is `it was not created in time`, see the next row. Any other is about the grid itself: tell the author of the content |
| `it was not created in time` | The grid was not in the world within `Spawn.PieceTimeoutTicks` | Nothing, if it is rare. If it comes often, the server is overloaded. Raise the setting |
| `gave up on the spawn of …` | The same as in the row above, and the game was still busy creating the grid. It is removed as soon as it comes | As above. If grids go on missing afterwards, restart the server |
| `… placeholder prefabs are missing (…)`, at the start | Files of the Scrapyard mod are missing | Download the mod again |
| `let go of … though no ground was found under all of it` | The ground under a dynamic grid was not there after a second. It may sink in or fall | Nothing. Only that grid is affected |
| `clearing trees for cluster … failed and is given up` | The trees at this cluster stay | Nothing. Only that cluster is affected |

### Messages about the search for a place

In the log they come only with debug on.

**When no place was good,** the log has this line. It also stands behind `last:` in `/sy diagnostics`:

```text
no site in 96 candidates: players 2, clusters 0, grids 5, safezones 0, the ground 89
```

Each number is how many places were refused for that reason. A single line like this is normal. If a theme never finds
a place, look at the highest number:

| Highest number | What it means and what to do |
| --- | --- |
| `the ground` | The terrain is too rough for that theme. Raise `Director.MaxCandidatesPerJob`. If that doesn't help, the theme needs flatter land than there is, and only its author can change that |
| `players` or `grids` | Many players or much building around the player. It gets better when they travel on. Else lower `Director.MinPlayerDistance` or `Director.MinGridClearance` |
| `clusters` | The ground around is full of clusters. [Remove some](Commands#remove-a-cluster), whose places are free again after ten minutes, or let the player travel on |
| `safezones` | Large safe zones lie around the player. Nothing helps but to travel on |

**When a place was found,** nothing needs doing. The log can have this line about the places before it:

```text
earlier rejections: …, the ground 5, less complete 2
```

Here 5 places failed for the ground, and 2 had room for no more grids than the one that was built.

### Messages about loot

With debug on, each cluster gets a line when its containers are done:

```text
Scrapyard: loot: cluster 12: 5 filled, 1 left, 2 datapads
```

- **filled:** containers that were chosen and got something.
- **left:** containers that were chosen and got nothing. They were already full or stocked, are gone, were claimed by a
  player, have a container type that can't be used, failed, or were not reached before the cluster ended. One that
  failed can still have some items.
- Containers that were not chosen are in no number. If none was chosen, there is no line.
- **`, 1 datapads left out`**: a datapad was drawn, but mostly its container got nothing. It isn't put into another one.
- **`, ended before its loot was done`**: the cluster was removed or claimed first.

Errors about loot are in the log without debug too:

| Error | What it means and what to do |
| --- | --- |
| `no usable container type '<name>'` | A mod with this container type is missing, or the type has no items. Look at the required items on the Workshop page of the content mod and add what is missing, or tell its author. It comes once for each cluster and name |
| An error that names one block | It concerns only that block. The others are still filled |

### The list of clusters can't be read

`Scrapyard: error:` with `the saved cluster table can't be read` means that the list of the clusters in the save is
damaged. The world loads, but Scrapyard starts with an empty list and places no clusters by itself in this session. The
grids of the old clusters stay in the world and Scrapyard no longer knows them: they show no signal and count toward no
limit.

- **To get the list back,** load a backup of the world, which has its own list.
- **To go on without it,** save and load the world again. New clusters come as before. Remove or keep the old grids as
  you like.
