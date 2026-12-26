A [theme](Content-elements#theme) is a whole place, with an anchor in the middle and slots around it:

```xml
<Theme Id="Farm" Weight="2">
  <Anchor Ref="FarmAnchors" />
  <Slot Ref="Clutter" Required="true"><Scatter Distance="5-10" /></Slot>
  <Slot Ref="Clutter" Count="0-3" Spacing="4"><Scatter Distance="15-30" /></Slot>
</Theme>
```

- **`Weight`** is how often the theme comes, compared with all themes of all mods that fit the planet.
- **`Owner`** is the tag of [the faction](Start-a-content-mod#ship-a-faction-for-your-clusters). Mostly it stands in
  `Defaults`.
- **`Loot`** is the loot for its grids, and also mostly in `Defaults`.
- **[`Anchor`](Content-elements#anchor)** is like a slot, but it has no placement and no `Yaw`: it stands at the
  chosen place, facing anywhere. It always comes, so its pool must have no `NothingWeight`, and neither may a pool below
  that. A `Chance` below 1 or a `Count` that starts at 0 is refused too, also when it comes from a profile.
- **An anchor can be a line,** `<Anchor Ref="Tracks" Count="10-20"><Line /></Anchor>`, without a `Distance`, `Offset`,
  `Yaw` or `FaceParent`. The first grid then is the middle of the cluster, and the other slots stand around that end of
  the line. Here `NothingWeight` is allowed and leaves holes.

## Where a theme may appear

[`Conditions`](Content-elements#conditions) can stand in `Defaults`, a theme, a slot or an entry of a pool:

```xml
<Conditions>
  <Atmosphere>Required</Atmosphere>
  <Planets Allowed="EarthLike, Mars" />
</Conditions>
```

- [`Atmosphere`](Content-elements#atmosphere) is `Required`, `Forbidden` or `Any`.
- [`Planets`](Content-elements#planets) takes `Allowed`, `Blocked` or both, with commas between the names. Blocked
  wins. The name is that of the kind of planet and not the one a player gave it: `EarthLike`, `Mars`, `Alien`, `Pertam`,
  `Triton`, `Moon`, `Europa` and `Titan` for those of the game. For a planet from a mod it is the `SubtypeId` of its
  `PlanetGeneratorDefinition`, in an `.sbc` file in the `Data` folder of that mod. **Nothing warns you about a mistyped
  name.** It just matches no planet.
- Without conditions it may appear on every planet. Clusters only come on planets.
- **`Conditions` in a theme take the place of all of `Defaults`.** If `Defaults` ask for an atmosphere and the theme
  only names planets, the atmosphere no longer counts, so write it again. `<Conditions />` allows every planet.
- Conditions of a slot or an entry come on top of those of the theme.

## The marker of a theme

A cluster that nobody has visited yet can show a marker on the HUD, if the admin has turned signals on.
[`Signal`](Content-elements#signal) says whether the clusters of a theme may have one, and how it looks:

```xml
<Signal Enabled="true" Label="Old yard" Colour="#C98B4A" />
```

- `Enabled` is `true` or `false`. With `false` the theme still comes, only without a marker.
- `Label` is the name that a player reads near the crosshair. It is one line of at most 64 bytes, and letters such as
  `é` or `ü` take two of them. Line breaks, tabs and invisible characters are refused.
- `Colour` is `#` and six hexadecimal digits for red, green and blue.
- All three are optional. What is missing comes from `Signal` in `Defaults`, then from the built-in values: `true`,
  `Salvage` and `#FFC341`.
- How far away a marker shows and how often is the same for all themes. Only the admin can set it.
- A structure that an admin places alone has no marker.
- **To look at yours,** turn signals on with `/sy settings Signals.Enabled true`, which counts at once. Make a GPS entry
  in the game where you stand, copy it, and go at least 3 km away from it. Type `/sy theme Farm at` with a space behind
  it, paste the entry and send the command. The marker shows for 3 seconds in every 15, as long as you are within 8 km.
  When somebody comes within 2 km the cluster counts as visited, and the marker is gone for good.
- **A beacon in the prefab** goes on sending after the visit. If it isn't meant to be found, remove the block with a
  processing rule or save the prefab with it switched off.

**A mistake in `Signal` never costs the theme.** A bad value is replaced by the inherited one, and the warning names it.
An unknown attribute, an element or a text inside it is ignored. If there are two `Signal` elements in one theme,
neither counts.
