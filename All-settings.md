<!-- Made from the catalogue of the settings by projects/ContentSchema. Don't edit it here. -->

Every setting of a world, in the order of the settings file. In chat, `/sy settings <key>` shows one with the same description.

A tick is 1/60 of a second at full simulation speed: 60 ticks are a second, 3600 a minute.

## Director

| Setting | What it does | Default | Accepts | A change in chat counts |
| --- | --- | --- | --- | --- |
| `Director.Enabled` | The director places clusters around players who travel. This says whether it runs after the world is loaded. A change in chat also switches it now. | `true` | true or false | at once |
| `Director.RunIntervalTicks` | How often the director runs. Each run looks at a few players. | `60` ticks (1 second) | a whole number, 1 or more | from the next load of the world |
| `Director.PlayersPerRun` | How many players one run looks at, at most. | `4` players | a whole number, 1 or more | from the next load of the world |
| `Director.EvaluationIntervalTicks` | How long until the director looks at the same player again, at least. With 0 it can do so in every run. | `900` ticks (15 seconds) | a whole number, 0 or more | from the next load of the world |
| `Director.TravelDistanceTrigger` | How far a player has to get, along the ground and in a straight line, before a new cluster can come for them. | `6000` metres | a number above 0 | from the next load of the world |
| `Director.SpawnChancePerTrigger` | The chance that a cluster comes once a player has gone that far. 0.6 is 60 %. If it says no, they have to go as far again. | `0.6` | a number from 0 to 1 | from the next load of the world |
| `Director.RetryDelayTicks` | How long a player waits after an attempt that failed, for example because no place was found or the area is full. With 0 it is tried again the next time the director looks at them. | `3600` ticks (1 minute) | a whole number, 0 or more | from the next load of the world |
| `Director.SpawnCooldownTicks` | How long no new cluster comes for a player after one came. 0 means no pause. | `7200` ticks (2 minutes) | a whole number, 0 or more | from the next load of the world |
| `Director.AreaRadius` | How far around a player the clusters are counted for MaxClustersPerArea. Keep it at least as large as MaxSpawnDistance. | `15000` metres | a number, 0 or more | from the next load of the world |
| `Director.MaxClustersPerArea` | With this many clusters around a player no new one comes for them. With 0 none ever comes. | `10` clusters | a whole number, 0 or more | from the next load of the world |
| `Director.MaxSpawnsInFlight` | How many clusters the director places at the same time. Only 1 is possible. | `1` cluster | 1 only | from the next load of the world |
| `Director.MinSpawnDistance` | How far away the edge of a new cluster is, at least, from the player it comes for. Measured along the ground. To bring clusters closer, lower MinPlayerDistance too. Goes together with `Director.MaxSpawnDistance`. | `2500` metres | a number, 0 or more | from the next load of the world |
| `Director.MaxSpawnDistance` | How far away the centre of a new cluster is, at most, from the player it comes for. Measured along the ground. Goes together with `Director.MinSpawnDistance`. | `10000` metres | a number above 0 | from the next load of the world |
| `Director.MinPlayerDistance` | How far the edge of a new cluster stays away from every player, not only from the one it comes for. | `2500` metres | a number, 0 or more | from the next load of the world |
| `Director.MinGridClearance` | How far the edge of a new cluster stays away from every grid in the world. | `300` metres | a number, 0 or more | from the next load of the world |
| `Director.MaxCandidatesPerJob` | How many places are looked at for one cluster, at most. Raise it if clusters often find no place. | `96` places | a whole number, 1 or more | from the next load of the world |
| `Director.CandidatesPerTick` | How many places that don't suit are passed over in one tick. Lower it if the server lags while a place is looked for. | `4` places | a whole number, 1 or more | from the next load of the world |
| `Director.PlansPerJob` | How many good places are compared, at most, if some grids of the cluster find no room. With 1 the first good place is taken. | `4` places | a whole number, 1 or more | from the next load of the world |
| `Director.TravelSeen` | How far a player has to move before the director knows which way they travel. Most clusters come ahead of them. | `50` metres | a number, 0 or more | from the next load of the world |
| `Director.HeadingLifeTicks` | How long the director remembers which way a player travels. After that a cluster can come on any side. Keep it above EvaluationIntervalTicks. 0 means that it isn't remembered. | `7200` ticks (2 minutes) | a whole number, 0 or more | from the next load of the world |

## Spawn

| Setting | What it does | Default | Accepts | A change in chat counts |
| --- | --- | --- | --- | --- |
| `Spawn.BlocksPerTick` | How many blocks the grids have that are started in one tick, over all clusters. Lower it if the server lags while a cluster appears. The grids then come more slowly. | `1000` blocks | a whole number, 1 or more | from the next load of the world |
| `Spawn.SamplesPerTick` | How many points of the terrain are read in one tick to plan clusters. Lower it if the server lags while a place is looked for. The search then takes longer. | `500` samples | a whole number, 1 or more | from the next load of the world |
| `Spawn.PieceTimeoutTicks` | How long a grid may take to appear before Scrapyard gives up on it. Raise it on a slow server. | `600` ticks (10 seconds) | a whole number, 1 or more | from the next load of the world |
| `Spawn.StaticBurial` | How deep a building is sunk, at least, under the lowest ground below it. A higher value can let the ground come up through its floor. Keep it well below 2.5 m, the height of a large block. | `0.5` metres | a number above 0 | from the next load of the world |
| `Spawn.ClearTrees` | Clear the trees where the grids of a cluster stand, if the server has loaded the ground there. They don't come back. | `true` | true or false | from the next load of the world |

## Tracking

| Setting | What it does | Default | Accepts | A change in chat counts |
| --- | --- | --- | --- | --- |
| `Tracking.EndedClusterMemoryTicks` | How long an ended cluster is remembered. Until then no new one comes there, and it still counts for MaxClustersPerArea. | `36000` ticks (10 minutes) | a whole number, 0 or more | from the next load of the world |
| `Tracking.OwnSplitFrames` | For how many frames after a grid appeared the parts that break off it still belong to the cluster. Loot waits as long. There is no reason to change it. | `2` frames | a whole number from 1 to 60 | from the next load of the world |

## Loot

| Setting | What it does | Default | Accepts | A change in chat counts |
| --- | --- | --- | --- | --- |
| `Loot.ContainersPerTick` | How many containers are worked on in one tick to fill them with loot. Lower it if the server lags just after a cluster has appeared. With 0 there is no loot. | `25` containers | a whole number, 0 or more | from the next load of the world |

## Signals

| Setting | What it does | Default | Accepts | A change in chat counts |
| --- | --- | --- | --- | --- |
| `Signals.Enabled` | Show markers on the HUD that lead players to clusters nobody has visited yet. | `false` | true or false | at once |
| `Signals.VisibleRange` | From how far away a player sees a marker. It counts from the camera. | `8000` metres | a number above 0 | within about 2 seconds |
| `Signals.DiscoveryRange` | How close a player has to come to the edge of a cluster for it to count as visited. Its marker is then gone for good, so a larger range can remove many markers at once. Also counts while signals are off. | `2000` metres | a number, 0 or more | within about 2 seconds |
| `Signals.IntervalSeconds` | How often a marker shows: once in this time. Can't be shorter than VisibleSeconds. Goes together with `Signals.VisibleSeconds`. | `15` seconds | a whole number, 1 or more | within about 2 seconds |
| `Signals.VisibleSeconds` | How long it shows each time. Can't be longer than IntervalSeconds. Goes together with `Signals.IntervalSeconds`. | `3` seconds | a whole number, 1 or more | within about 2 seconds |

## Logging

| Setting | What it does | Default | Accepts | A change in chat counts |
| --- | --- | --- | --- | --- |
| `Logging.Debug` | Write more detail into the log, to find out why something doesn't work. | `false` | true or false | at once |
