A signal is a marker on the HUD that leads players to a cluster nobody has visited yet. Signals are off by default.
`/sy settings Signals.Enabled true` turns them on, `false` turns them off. Both count at once, are saved and hold after
a restart. Nobody has to join again. As a marker shows for only a few seconds at a time, it can take a quarter of a
minute until you see the first one.

**What a player sees.** Every such cluster within 8 km (`Signals.VisibleRange`) shows a marker for 3 seconds in every
15: a coloured dot, the distance below it, and the name above it when the player looks near it. A cluster outside the
picture shows as an arrow at the edge of the screen, with the distance only. The markers are no GPS entries.

- They show with the full and the light HUD, and not with the hidden one (Tab). They stay behind the terminal and the
  Esc menu.
- The distance counts from the camera in use. With the camera of a ship steered from afar a marker can show that is more
  than 8 km from the character.
- A dead player sees none. They come back after the respawn.
- A cluster has none if its author turned the signal off, and neither has a structure that was placed alone.

**What removes a marker.** When a player comes within 2 km of the edge of the cluster (`Signals.DiscoveryRange`), it
counts as visited. The marker is then gone for everybody and for good, also after a restart. So be careful with [a
larger range](Settings#change-settings-in-chat).

- It counts for a player who stands still, sits in a cockpit or is in a safe zone. **It also counts while signals are
  off,** so such a cluster shows no marker when they are turned on later.
- A ship steered from afar doesn't count, and neither does an admin's spectator camera.
- The players are checked every 2 seconds. Whoever flies through the range in between isn't noticed.
- The marker also goes when the cluster ends.
- **A cluster that you place near yourself shows no marker,** as it counts as visited at once. To see one, make a GPS
  entry where you stand, go at least 3 km away from it, and place a theme there [with
  `at`](Commands#place-a-cluster). No other player may be near it. Then look at it from within 8 km.
- A marker that is missing can also mean that the cluster is too far away or gone. `/sy clusters` lists those that are
  there.

**A signal that stays after the visit** can be a beacon that belongs to the cluster. The game shows it, with a text of
its own, as long as the beacon works. Switch the beacon off or grind it down.

**Markers beside their place.** If a player set the game's option "UI scale" below 100 %, the markers stand closer to
the middle of the screen than they should: at 70 % by 30 % of their distance from the middle. Straight ahead they are
right. A mod can't correct this. Setting the option to 100 % does.

**No markers at all,** though signals are on: look into the logs.

| Message | What it means and what to do |
| --- | --- |
| `incompatible signal protocol from server`, in the log of the player's own game | The player's game has another version of Scrapyard than the server. [Update the mod](Install-and-set-up#install-it) on both and join again |
| `incompatible signal protocol from client`, in the log of the server | The same |
| `signal set exceeds 64 messages`, in the log of the server | There are thousands of clusters around the player that nobody has visited. Lower `Signals.VisibleRange`, or remove some of them |
