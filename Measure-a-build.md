## Measure an original build

With the SY Authoring Tool you measure where one build stands beside another, and copy the result as a `Pinned` element.
The builds can be made by hand or pasted in Creative, before either prefab exists.

Select the grid that should own the slot as the **Parent**. For example, a crate resting on a truck inside a hangar can
be pinned to either the truck or the hangar. Select the truck to save the crate's position relative to the truck bed.
Select the hangar for a position relative to the building. A pin sets where the grid appears. It doesn't attach the
grids.

### Use the SY Authoring Tool

1. As an admin, run `/sy tool` with a living character and room in your inventory. Open **G → Character Tools**, put
   **SY Authoring Tool** on the toolbar and equip it. In Creative you can put it on the toolbar without the command. If
   G doesn't show the tool after you became an admin, close and open G again.
2. Press the key for **Reload** in the game's controls until the title is **Measure**. It cycles through **Measure →
   [Loot](Loot-and-datapads#check-loot-rules) → [Ground](#preview-a-groundoffset) → Measure**. In **Select Parent
   Grid**, aim at the parent and left-click. If the line of controls at the upper right of the screen says **Measure
   Child Grid**, right-click first. Check the pale blue **Parent** label and the **[P] Parent** tag on the grid.
3. Aim at a separate child and left-click. Check the name beside the sand-coloured **Measured** label, then the
   placement and the offsets. Paste the `<Pinned>` XML into the slot and look at it before you measure again.
   `Sent to clipboard` only says that the copy was tried. The paste shows whether it worked.
4. Left-click another child to use the same parent again. The sand-coloured line counts down how long the result shows,
   about 20 seconds. The parent stays selected. Right-click to change the parent or to cancel a measurement.
   `/sy measure clear` clears the selection.

Put the tool away to hide its controls. The panel at the upper right stays with the same names, warnings and remaining
time. With chat commands alone it shows too.

**The placement.** With a parent selected, **Shift + right-click** switches it. **AUTO**, **FIXED** or **GROUND** stands
at the right of the heading. The panel still shows the last result.

| Placement | When to use it |
| --- | --- |
| Auto | Start here. On the deck of a grid it normally gives Fixed, on terrain Ground. If the support is unclear, choose a placement and click again |
| Fixed | Keeps the full position and tilt of a dynamic child. It gives a [plain pin](Pools-and-slots#pinned-at-a-fixed-spot) |
| Ground | Works out height and tilt anew from the terrain. It gives a [pin to the ground](Pools-and-slots#pinned-to-the-ground-beside-its-parent). A static child always needs it. Check the heading and the horizontal offsets |

A new parent sets the placement back to Auto. If you see **No parent**, right-click to get to **Select Parent Grid** and
select one.

**Messages.** After a click, look just below the panel. Red errors stay for about five seconds and green confirmations
for about three. Amber text is a warning. **SY error · See chat** or **SY warning · See chat** means that the reason and
the remedy stand in the chat.

**While you paste a grid** all three tools pause. After placing or cancelling, let go of the controls and wait for the
line of controls to return. They stay paused after a paste that failed, for example after Ctrl + C aimed at the sky, as
there is nothing that you could place. Press Esc or choose slot 0 on the toolbar.

### What one click takes

- **The first thing in view counts,** up to 150 m from the camera. Blocks without collision let the click through. If
  something is in the way, move or look from another side.
- **Everything joined by a rotor, piston, hinge or wheel counts as one grid,** whichever part of it you click. A
  connector or a locked landing gear doesn't join, so a ship locked to a deck is a grid of its own.
- **Pick a child outside the parent's group:** parent and child are joined by a rotor, piston, hinge or wheel. Separate
  them, or make both one prefab.
- It works on foot, from a cockpit, through a camera block, in third person and as a spectator.

| Message | What to do |
| --- | --- |
| **Two surfaces meet under the crosshair** | Two builds are equally close there. Aim farther from the edge |
| **Measurement busy** | You clicked faster than the server answers. Wait a moment and click again |

### Use the values of a definition

A build in the world is measured as it stands. If a structure is defined for it already, that can have another pivot,
facing or box, and processing may remove some of its blocks. A pin measured without them then puts the grid beside its
place or turned.

- **A grid that Scrapyard has placed** is measured with its definition. You need nothing more. The tool calls such a
  grid *tracked*: Scrapyard still knows which structure it is, until a player takes it over or it breaks apart.
- **For another build** the tool looks at the name of its grid, the one that the terminal shows under Info. If that is
  exactly the id of a structure or the name of its prefab, and the structure has another pivot or facing, a line ends
  with **[Shift + LMB] Use** and a name. LMB is the left mouse button and RMB the right one. Check that it is the right
  one, aim at the same build and press **Shift + left-click**. The measurement is repeated with the definition, and the
  corrected pin is copied. The pin copied before ignores the definition.
- Shift + left-click keeps using the definition shown beside **As**, for example after you moved the child. A plain
  click measures the build as it stands again.
- **[RMB] Correct the parent** (or **the child**) means that the advice is about the other one. Right-click first, then
  use Shift + left-click there. Correct the parent before you measure its children, and measure those again that you had
  measured already.
- **Different grid** means that you aimed at another build. Nothing was copied or changed. Let go of Shift to measure
  that build instead.
- The advice for a child ends with its result after about 20 seconds. Click the child again to get it back.
- **In chat** name the definition with `as`: `/sy measure parent as "MyMod/My Hangar"`, or
  `/sy measure ground as "MyMod/My Fence"`. Put names with spaces in double quotes, and also a name that is a word of
  the command, such as `parent`.
- **After you changed a cockpit or Remote Control, save the prefab first** and measure with the definition then.
- **Static grids require ground placement.** The definition makes the grid static, though your copy is a ship. Use
  `/sy measure ground as "…"`.

A copy of a grid that Scrapyard placed can lack the cockpit or Remote Control that gave it its facing, since processing
took it out. With a definition it then takes the facing of the saved prefab, if the grid still matches that.

A block that processing removes can still hold up the build you measure. **Check a tracked copy** means: place the
structure with `/sy structure` and measure that one.

### Read the outline

- **The outline is a snapshot.** It moves with the build but doesn't notice a turned rotor or a changed suspension.
  Measure again after such a change. **Moving snapshot** means that the grid was moving when you picked it.
- From far away it is hard to see, as it doesn't grow with the distance. Go closer to check the box.
- It goes around whole blocks, so it can stand a little off a build whose sides are half blocks.
- **Outline hidden · out of range or gone** appears on a server when you are too far from the grid. The outline returns
  when you do.
- **Outline unavailable** means that there is no outline for this measurement: the parent's grids have changed, or there
  are too many of them. The values and the copied pin are still right. Select the parent again if you changed it.

### When the parent is lost

The parent stays selected until you clear it or something of this happens. Then select it again.

- You left the server or lost your admin rights, or the world was loaded again.
- The parent was split or merged, had a rotor, piston or hinge with its other part added, lost a part that was joined to
  it, or is gone.
- Scrapyard stopped tracking it, for example since a player took it over. **It is measured as it stands then,** and its
  pivot or facing can differ from its definition. Name the definition with `as`, or select a fresh copy.

Dying, a respawn, a seat or another camera don't matter.

### Why Auto can't tell what a build stands on

**Support unclear** isn't an error in your build. Auto only decides if one kind of support is certain. Look at the build
yourself. Then choose Fixed if a grid alone carries it, or Ground if the terrain does.

| What can cause it | What to do |
| --- | --- |
| The build touches both a grid and the terrain | Move it so that only one of them carries it |
| The build hangs over the edge of a deck, close to the terrain | Choose the placement |
| More than eight wheels, or more than 32 landing gears and connectors together | Choose Fixed on a platform and Ground on terrain |
| A long build on terrain beside another grid. With large grids this can start at about 20 m, measured across the corners of its box | Choose Ground, or measure away from the other grid |
| A long hull with wings across a slope | Choose the placement, or measure on level ground |
| A build that lies deep in a steep deck | Choose Fixed |
| A hook over a wall, or another support between two undersides of the build | Choose Fixed |
| Modded blocks with an unusual shape, or terrain that is being dug | Choose the placement |

Auto can overlook a very thin support. So look at the placement it shows before you use the pin.

### When there is no ground pin

A ground pin needs one planet under both grids. Choose Fixed if the child is dynamic and

- you are in space or in artificial gravity only,
- the gravity of two planets overlaps there,
- the grid faces almost straight up or down, as it has no heading then. Or give its structure another facing.

A child with a static grid always needs Ground, even if you click a rotor or a wheel on it. So it can't be measured in
space. Measure it on a planet.

### A vehicle inside a building's prefab

A prefab can hold a building and vehicles that aren't joined to it, such as a bridge with a locomotive and wagons.

- **The building can be measured,** as parent or child. The tool measures from its static grid, so the pin stays right
  after a vehicle in it has been driven away. The vehicles return to their places in the prefab at the next spawn.
- **A vehicle of such a prefab gives values and no pin,** also as the parent. The tool shows **Measure only**. It
  already comes with the building, and a slot would spawn it twice. Another placement or `as` doesn't change that.
- To get a pin, make two prefabs with a structure each, reload the world, spawn both and measure again. **Don't use the
  values you saw before.** The vehicle can get another facing when it stands alone, and the building another pivot when
  the vehicle is gone.
- A vehicle that you spawned from a structure of its own and parked in the building gives a pin.
- A prefab without a static grid whose grids aren't all joined can't be measured once Scrapyard has spawned it. Split it
  into one prefab for each joined group.

### Builds the tool refuses

| Message | What to do |
| --- | --- |
| **Build too large** | At most 64 grids and 8,192 blocks. The boxes around the grids may have room for one million blocks together, for example 100 × 100 × 100. If grids are only joined by connectors or landing gear, take them apart and pick one. A single build of this size can't be measured. Count its offset by hand from the [pivot](Structures#the-pivot-and-the-box), 2.5 m for each large block, or make several prefabs of it |
| **Partly tracked build** | A part of a spawned grid is missing or something was added to it. Spawn it again and measure that one |
| **Detached grid** | Aim at the original section, not at a part that came off |
| **Restore the base to a station first** | The static grid of the prefab was converted to a ship. Convert it back, or spawn it again |
| **Can't measure this grid** | Type the command that the tool names. The chat has the reason |

In the chat the reason can be that grids of two spawns are joined, so take them apart, or that the cluster is still
spawning, so wait until it has finished.

### Measure a grid that can lie in several poses

Nothing records which pose a spawned grid stands in, so Measure and Ground take it as built. For a structure with a
turned [pose](Structures#let-a-grid-lie-in-several-ways) they warn with **Several poses. Use one as built.** and the
chat names the structure. They still copy the pin or the offset.

- **Measure a grid that stands as built.** The pin then fits every pose, as each stands on its own bottom centre, where
  there is room for it. Use `Poses="false"` on a slot without that room.
- A **Fixed** pin measured on a tipped child has the tilt in it. It is right only for a slot with `Poses="false"`.
- A **Ground** pin measured on a tipped child drops the tilt, and it is off to the side by about half the height of the
  grid.
- A tipped parent gives a wrong pin, and the **Ground** tool gives a wrong offset for a tipped grid.
- A pasted build gives no warning, as Scrapyard doesn't know which structure it is.

### Precision of copied pins

A copied pin looks like this:

```xml
<Pinned>
  <Offset x="-1.692" y="2.5" z="9.201" />
  <Forward x="-1" y="0" z="0" />
  <Up x="0" y="1" z="0" />
</Pinned>
```

**Paste the numbers as they are,** with all their digits, so that the grid keeps its place.

If the parent is itself pinned at a tilt, check the whole assembly after spawning. A small change can turn a grid on the
ground farther down the chain, especially when the grid points nearly straight up or down.

### After you made the prefabs

A pin that you measured on two hand-built grids is right as long as the prefabs match them. Measure again if a saved
prefab has another facing, footprint or pivot than the build you measured, for example because processing removes blocks
that stood out of it.

### Use chat instead of the tool

The tool and the chat share the selected parent. Aim at it and run `/sy measure parent`, then click children or use
`/sy measure`. A typed `fixed` or `ground` holds for that command alone. Use chat for the details of a rotation and for
a definition that the tool doesn't suggest. Mouse clicks count again after you close the chat. `/sy measure clear` works
without aiming.

## Measure a wheeled vehicle

Park the vehicle and let the suspension settle. Select the platform with `/sy measure parent`, then aim at the vehicle
and run `/sy measure fixed`. Save the vehicle for its prefab without moving it in between. It doesn't matter which of
the two you do first.

- **Small differences in the height of the suspension are normal.** If you measure [with a
  definition](#use-the-values-of-a-definition), the tool compares the vehicle with the saved prefab and warns when they
  differ by more than 20 mm. Then let it stand still for some seconds, save it again and measure again.
- With a fixed pin, a wheel that has turned about its axle makes no difference, neither on the parent nor on the child.
  Steering, suspension travel, an off-centre axle or blocks attached to the spinning part do.
- The outline can change as the wheels turn, as it shows the room of whole blocks.
- **Leave room above it.** Even a correctly placed rover can bounce as the suspension settles, with large wheels by up
  to half a metre.
- **On the ground,** wheels that stand differently in the saved and the measured vehicle can shift it along a slope.
  Save and measure without moving it here too.
- **Modded wheels that aren't round:** the pivot goes by their shorter diameter. Check how such a vehicle stands.
- If the structure has a `Footprint`, the pivot follows it. A `Min` with a positive `y` can put the tyres or the body
  inside the ground.

## Preview a GroundOffset

Equip the tool and press **Reload** until you reach **Ground**. Aim at the grid and left-click once. You can look away
while adjusting [its `GroundOffset`](Structures#how-high-it-stands).

- Turn the mouse wheel to change **Draft** by 0.25 m per notch. Hold Shift for 0.01 m. Shift + left-click raises it by
  0.25 m and Shift + right-click lowers it by the same amount.
- Left-click to check the draft on the server. If the result changed, look at the new preview and click again. After
  **Sent to clipboard**, paste the attribute into the structure and compare the value.
- Right-click to clear the trial. **Reload** goes on to Measure with its parent still selected.
- **In chat:** aim and type `/sy ground -1.75` for an exact value, or `/sy ground` for the one in use. `/sy ground copy`
  and `/sy ground clear` work without aiming again.

**Check the final value on a spawned copy.** A pasted build has no definition, so Ground takes the built-in limits of
25° and 3 m and the build as it stands. The **Frame** row says so. If the definition sets a lower `MaxSlope`, Scrapyard
can refuse a slope that Ground accepts. Place the structure with `/sy structure` and select that copy to use its own
limits.

**What you see.** The grey box goes around the blocks as they stand when the trial starts. The amber rectangle is where
the bottom would be, before the grid settles. Faint dashes run through terrain and walls, solid lines are visible. Cyan
lines connect matching corners.

- **Draft** is the offset you try, **Effective** the one in use now.
- **Bottom shift** is how far the bottom moves at the centre, positive upwards. A full panel leaves it out. **Effective
  bottom shift** appears when the box of the definition differs from the grey one.
- On a static grid the amber rectangle can stand still through several steps down, as the grid is sunk that deep anyway.
- Dots show where the terrain was sampled. **Low** and **High** are heights relative to the terrain at the pivot. A deck
  can lie well above the rectangle.
- For a vehicle, **Grid** and **Terrain** ticks point to what its wheels touch. **Gap at probes** is shown when its
  wheels hang in the air: the least distance from a wheel to what is below it, looked at in a few places under each
  wheel. The vehicle drops by about that much, so lower the draft if it is more than a few centimetres. A tick can also
  be missing when the wheel does touch, for example on a moving deck.
- **Other groups respawn** means that the prefab also has vehicles or other grids that aren't joined to this build. They
  come with it, and Ground doesn't show them. Your offset holds for all of them. Look at a spawned copy, and give them
  no [slot of their own](#a-vehicle-inside-a-buildings-prefab).

| Message | What to do |
| --- | --- |
| **Moved or stale** | The build moved. This can happen on a parked rover too, by small movements of its suspension. Let it settle, left-click to refresh, and check the new preview before you copy. If it keeps coming back, Ground can't hold that rover long enough to copy an offset. Type the value by hand and check it on a spawned copy |
| **Out of range** | You are too far from the grid. The draft stays. Go back and left-click, or right-click to clear the trial |
| **Support survey unavailable** | Left-click to see the contacts again |
| **Wheel limited to eight steps** | A very fast turn counts as eight steps at most. Turn on until the draft is right, or type the value |
| **Wheel reset. Retry or Shift-click.** | The tool couldn't tell a turn of the mouse wheel from leaving the game's window. Wait a moment and turn it again |

A warning that an offset changes nothing doesn't stop the copy, as it can matter on other ground.
