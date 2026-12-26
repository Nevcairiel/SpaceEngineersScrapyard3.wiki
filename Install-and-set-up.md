## Install it

Scrapyard needs two kinds of mods in the world's list: Scrapyard itself, once, and at least one content mod made for it.
Scrapyard alone places nothing, as the buildings and vehicles come with the content mods.

- **Use the same version on the server and the players' games.** Players download it from the Workshop when they join. A
  dedicated server gets a new version when it is restarted. If a player's game keeps the old one, they leave, restart
  the game and join again. The game shows no version of a mod, so restart both if you are in doubt.
- **You can add it to a world that exists already.** The first cluster then comes as in a new world. The order of the
  mods in the list only matters if the same content mod is [there twice](Logs-and-messages#messages-about-content).
- **A dedicated server takes no local mods** (mods that lie only on your own disk). The game refuses every mod that has
  no Workshop id ("Local mods are not allowed in multiplayer"). So Scrapyard and each content mod must be in the world's
  list as items of the Workshop. In a world you play alone, a mod in the folder `%AppData%\SpaceEngineers\Mods` works
  too.
- **If changes to a world seem to have no effect,** look at `IgnoreLastSession` in `SpaceEngineers-Dedicated.cfg`.
  Unless it is `true`, a dedicated server loads the world it ran last and not the one in `LoadWorld`.
- **If a mod's scripts don't compile or load,** the game's log has `MOD_ERROR: <mod name>` or
  `MOD_CRITICAL_ERROR: <mod name>`, with the reason after it. Scrapyard can't report this itself, as none of it runs
  then. Download the mod again. If that doesn't help, report it with these lines on the Workshop page of that mod.

**Check that it works:**

1. Load the world and look into the game's log for a line such as
   `Scrapyard content: 2 mods, 12 structures, … 0 errors`. It counts the content mods that were found, without Scrapyard
   itself. If it counts none, look at the mod list of the world. If the line is missing, look for `MOD_ERROR` as
   described above.
2. As an admin, type `/sy errors` into the chat. It should answer `No errors or warnings.` If there are some, most are
   for the author of the content.
3. Go to a planet. A cluster should come [within a minute or two](Commands#read-the-directors-status). You don't see
   it from where you stand, as it comes at least 2.5 km away. `/sy clusters` gives its distance and direction. Or type
   `/sy content` to get the ids of the themes and [place one yourself](Commands#place-a-cluster).

## Set up the world

Four settings of the game matter. Scrapyard looks at them when the world loads and writes a warning into the log for
each one that is wrong.

| Setting of the game | Set it to | Otherwise |
| --- | --- | --- |
| Trash removal (`TrashRemovalEnabled`) | off | The game may delete grids of the clusters. With its default values it takes the small dynamic ones, such as wheelbarrows and barrels: not static, without power, under 20 blocks and more than 500 m from every player. If you need it for what the players leave behind, you can leave it on and accept that loss |
| Unsupported stations (`StationVoxelSupport`) | off | A part that is cut off a building stays hanging in the air |
| Selective physics updates (`EnableSelectivePhysicsUpdates`) | off | A dedicated server doesn't move grids far from every player. Dynamic grids settle only when somebody comes near |
| Reset ownership (`ResetOwnership`) | off | The world loses the owner of every grid while it loads, also of the clusters |

"Reset ownership" works for one load. The game then turns it off by itself, so the warning only tells you what has
happened. Clusters that are placed afterwards are not touched. Only a backup of the world brings the owners back. A
cluster that lost its owners this way stays in the list until its grids are claimed, broken apart or removed.

**While nobody is on a dedicated server** with `PauseGameWhenEmpty` on, the game stops the world, and Scrapyard stands
still with it: no cluster appears, no container is filled, and no time runs. All of it goes on when somebody joins.
