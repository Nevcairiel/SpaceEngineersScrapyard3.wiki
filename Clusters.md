## Where and when clusters appear

Clusters come by themselves around players who travel on a planet. All numbers here are the defaults, and you can change
them under [`Director`](All-settings#director) in [the settings](Settings#the-settings-file).

- **The first one is free.** After each start of the server every player gets one cluster without having to travel, as
  soon as they are on a planet. If no place was found for it, Scrapyard tries again until one has come. Leaving and
  joining again gives no second free one.
- **After that they have to travel** until they are 6 km from where they were when the last cluster came for them
  (`Director.TravelDistanceTrigger`). It counts along the ground and in a straight line, so flying in a circle brings
  nothing. Then a cluster comes with a chance of 60 % (`Director.SpawnChancePerTrigger`). If the chance says no, they
  have to go 6 km again from there. Going to another planet counts as far enough.
- **Where it comes:** mostly ahead of a player who travels, between 2.5 km and 10 km away from them
  (`Director.MinSpawnDistance` and `Director.MaxSpawnDistance`). It also keeps 2.5 km from every other player
  (`Director.MinPlayerDistance`) and 300 m from all grids (`Director.MinGridClearance`), and stays out of safe zones. To
  bring clusters closer, lower both `Director.MinSpawnDistance` and `Director.MinPlayerDistance`. If you use
  [signals](Signals), keep both above `Signals.DiscoveryRange` or lower that too. Else a cluster counts as visited as
  soon as it is there and never shows its marker.
- **How many:** no new one comes for a player with 10 clusters within 15 km (`Director.MaxClustersPerArea` and
  `Director.AreaRadius`). Players who travel together share this number, and each gets clusters until the area is full.
  **There is no limit for the whole world,** so on a server that runs for long the number of clusters grows with the
  ground the players cover. Lower the chance or raise the distance to slow that down, and [remove
  clusters](Commands#remove-a-cluster) nobody needs.
- **Who doesn't get one:** a player who is dead, off the planet or in a safe zone. Sitting in a seat makes no
  difference.
- **After a cluster came for a player they get no new one for two minutes** (`Director.SpawnCooldownTicks`). This is for
  servers with a raised speed limit, where players soon travel far. Raise it if clusters come too fast.
- **An admin can call one at once** with [`/sy spawn`](Commands#place-a-cluster-around-a-random-player), without
  travel, chance and pause. The limit of the area still counts.
- **Only the player's own body counts,** not a ship they steer from afar.
- **A player whom the game gives a new identity counts as new** and gets a free cluster again. That happens at each
  respawn in a world with permanent death. It also happens when the game removes the identity of a player who was away
  for long (`RemoveOldIdentitiesH`, off by default) and who has no block in the world.

**When no cluster comes.** For each attempt Scrapyard looks at up to 96 places around the player. On rough ground it can
happen that none of them is even enough. The next attempt comes a little over a minute later without more travel, and
with a theme drawn anew. Small themes find a place more easily, so they are more frequent on rough ground. `/sy
director` shows [how you stand](Commands#read-the-directors-status), and `/sy diagnostics` how each player stands and
why the last attempt failed, for example because the area is full.

**How it appears.** The main grid of a cluster comes first and the others follow, mostly within a second. A building or
vehicle takes longest when it comes for the first time after a start of the server, and the first cluster can cause one
short hitch. That is normal. The containers are filled a few ticks after the last grid.

**If the server stops while a cluster is being placed,** the missing grids don't come later. If it stops in the short
time before the containers are filled, those that are left stay as the author saved them. The same holds if you load a
save that was made in such a moment. A save while the world goes on does no harm. To stop without this, switch the
director off with `/sy director off` and wait until `/sy director` shows `0 active jobs`, until each cluster placed with
`/sy theme`, `/sy structure` or `/sy repeat` has given its [second answer](Commands#place-a-cluster), and until no
line of `/sy clusters` has `[loot due]`.

**To have no loot,** set `Loot.ContainersPerTick` to 0. From the next load of the world Scrapyard then puts nothing into
the containers of new clusters. What the author saved in them stays there.

### Trees at a cluster

A dynamic grid that comes down on a tree is thrown and loses blocks. So Scrapyard clears the trees where the grids of a
cluster stand, up to 2.5 m beside them. `Spawn.ClearTrees` turns that off.

- They stay gone, also after a save. Turning the setting off doesn't bring them back.
- Only trees go. Bushes, wild crops and boulders stay.
- A building without a dynamic grid near it can keep a tree inside, as trees are cleared only where the server has
  loaded the ground. You can only cut it down.
- **A player who is close by when a cluster appears may still see a cleared tree** and walk through it. It is gone after
  they join again. This happens mostly with clusters placed by command.

### Before you delete a planet

1. Switch the director off with `/sy director off`. A cluster that is being placed while the planet goes can end up in
   the middle of the world.
2. Wait until `/sy director` shows `0 active jobs`, and until each cluster that somebody placed with `/sy theme`,
   `/sy structure` or `/sy repeat` has given its [second answer](Commands#place-a-cluster).
3. Remove the clusters on this planet if you don't want to keep them. They stay in the world and in the list without the
   planet.
4. Delete the planet and turn the director on again with `/sy director on`.

## How long clusters stay

A cluster stays until players have taken it apart or taken it over. Scrapyard never removes one. It only keeps a list of
which grids belong to it. When none of them counts any more, the cluster has *ended*: it leaves the list, its
[signal](Signals) goes, and the grids that are left stay in the world.

Each subgrid is on that list by itself, so all that follows holds for each one alone.

**A grid counts no more as long as a player owns one block of it,** also while that player is offline. If that block is
ground off while the cluster still lives, the grid counts again, as long as another block of it has an owner. It also
counts again when the game has given that player a new identity, as the block then belongs to nobody who plays. That can
take until the next load of the world.

**A grid counts no more for good:**

- when its last block with an owner is gone. A block with a terminal loses its owner already when it is ground down
  below its hacking line, or badly damaged. Welding it back gives it to the welder and doesn't bring the cluster back;
- when it breaks in two, even if only a small part comes off. Neither part counts then.

**Special cases:**

- A pasted copy of a grid belongs to no cluster.
- Grids that nobody can own, such as fences and stretches of road, count only in a cluster that has nothing else. Such a
  cluster can't be claimed. It ends when its grids are removed or cut apart.
- To get rid of a cluster yourself see [Remove a cluster](Commands#remove-a-cluster).

**The place of an ended cluster is remembered for ten minutes** (`Tracking.EndedClusterMemoryTicks`). For that time no
new cluster comes to the same place, and the old one still counts toward the limit of the area. The time runs only while
the world runs, and at half simulation speed it takes twice as long.

## Factions and block limits

**The faction that owns the clusters** comes with the content mod, and the game creates it when the world loads. If it
is missing, has no founder, or has a player as its founder, the themes of this faction are disabled with an error in the
log, and nothing of them is placed. The error names the tag of the faction. With the creative tools of the admin screen
on, you find it by this tag in the list of factions in the terminal, with its members.

- **Missing:** a world with a limit on factions (`MaxFactionsCount`) that already has that many factions which players
  can join gets no further one, and the game says nothing about it. Raise the limit or remove a faction, and load the
  world again.
- **No founder:** never use "Remove owner" in the admin screen's list on a grid of a cluster. The game then deletes the
  other grids of this faction in the list too, and the faction's founder with them. Clusters that come afterwards belong
  to nobody, and there may be no error that says so. Load a backup of the world from before.
- **A player as its founder:** a faction of players has the same tag, or a player joined the faction and became its
  founder when the old one was removed. Give the faction of the players another tag. If it is the faction of the mod
  that a player took over, kick all its members in the terminal, which an admin can do. With the last one the game
  removes the faction. Then load the world again, and the game creates the faction of the mod anew.

**Block limits.** The blocks of a cluster have an owner but no builder.

- They count against nobody's limits, and not against the budget that all NPCs of the world share (`PiratePCU`). So
  clusters don't stop the game's own cargo ships and encounters. A player who takes over a wreck gets nothing added
  either.
- The PCU figure that the game shows for a damaged or repaired wreck can be wrong until the world is loaded again.
  Nobody is charged by it.
- A projector on a wreck projects without the check of block limits, also for a player who has taken it over. If that
  matters to you, grind the projector down or remove it before a player gets it, and ask the author of the content to
  leave projectors out.
