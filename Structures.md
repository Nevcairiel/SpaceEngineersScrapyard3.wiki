A [structure](Content-elements#structure) is a prefab with the rules for how it stands on the ground:

```xml
<Structure Prefab="My Hangar" MaxSlope="8" MaxHeightVariation="2" GroundOffset="-1.5" />
```

## Which way it faces

Every structure has a front and an up. They come from the prefab:

1. **From a cockpit or a Remote Control.** Scrapyard looks at the static grid with the most blocks first, or at the grid
   with the most blocks if none is static. Only if that grid has no such block does it look at all of them. It takes a
   cockpit that works and can control a ship, the main cockpit before others. Else it takes a Remote Control, the main
   one before others. Else a seat or a bed, and else an AI flight block. So a passenger seat or a toilet doesn't count
   as long as there is a Remote Control, and neither does a cockpit that is too damaged to work. Processing may remove
   the block. It still counts.
2. **Else from the axes of that grid,** as the game does with its own stations. Build upright and with the front to the
   grid's own front, then you need nothing more. In the prefab file that is the side that a block without a
   `<BlockOrientation>` faces.

**To see where the front is,** use the [SY Authoring Tool](Measure-a-build#use-the-sy-authoring-tool). Select the
grid as the parent, put a small dynamic grid beside it, and measure that. In the `Offset` a negative `z` means that it
stands in front of the grid, a positive one behind it. A positive `x` is to the right, a negative one to the left.

If the front is wrong, correct it on the structure:

- **`Yaw`** turns the front, in degrees, clockwise seen from above. `Yaw="180"` turns round a vehicle that faces
  backwards. A fence panel whose long side runs from its back to its front gets `Yaw="90"`. Its long side then runs from
  left to right, and it looks across the fence. In a [line](Pools-and-slots#line-a-row-of-grids) such panels stand
  with `Direction="90"`, side by side.
- **[`Up`](Content-elements#up) and [`Forward`](Content-elements#forward)** state both directions anew. Use them
  where the prefab lies on its side or its controls disagree. Always write both, and not together with `Yaw`. They count
  along the axes of the grid's blocks, which you find like this: take a block in the prefab file whose upper side and
  front you know, and read its `<BlockOrientation>`. If it has none, it is `Forward="Forward" Up="Up"`. Then write the
  two directions as numbers:

  | In `<BlockOrientation>` | x | y | z |
  | --- | --- | --- | --- |
  | `Right`, `Left` | `1`, `-1` | `0` | `0` |
  | `Up`, `Down` | `0` | `1`, `-1` | `0` |
  | `Backward`, `Forward` | `0` | `0` | `1`, `-1` |

  For example, a tower lies on its back in the prefab, and a lamp that should stand upright has
  `<BlockOrientation Forward="Up" Up="Backward" />`:

  ```xml
  <Structure Prefab="My Tower">
    <Up x="0" y="0" z="1" />
    <Forward x="0" y="1" z="0" />
  </Structure>
  ```

`/sy errors` can list this:

| Error or warning | What it means and what to do |
| --- | --- |
| **Warning:** `the prefab has several blocks that are equally good to take its orientation from, and they face different ways` | The first in the file is used, and the message names it. Set `Up` and `Forward` on the structure to choose. In the game you can also mark the one you mean as the main cockpit or main Remote Control and save the prefab again. A `Yaw` doesn't settle it, as it turns from the first |

**The axes** are the game's own. Seen from the grid, `x` is to the right, `y` is up, and `-z` is forward. So `z="-3"` is
3 m in front.

## The pivot and the box

**The box** goes around all blocks of the prefab, so that of a tower crane covers its jib as well. **The pivot** is the
point by which the grid is placed: the middle of the bottom of the box. On a bridge with two pillars it is midway
between them, at the level of their feet.

- **[`Footprint`](Content-elements#footprint)** replaces the box, with two corners, [`Min`](Content-elements#min)
  and [`Max`](Content-elements#max), counted from the pivot. The pivot is then the middle of the bottom of the new
  box. Use it for a long overhang: a tower crane stands better with a box around its tower only. Other grids may then
  stand below the overhang. Say the box of a crane is 40 m long, from `x="-20"` to `x="20"`, and its tower takes the 5 m
  at the left end:

  ```xml
  <Structure Prefab="My Crane">
    <Footprint><Min x="-20" y="0" z="-2.5" /><Max x="-15" y="40" z="2.5" /></Footprint>
  </Structure>
  ```
  To find the numbers, count blocks from the middle of the whole box, 2.5 m for each block of a large grid and 0.5 m for
  one of a small grid. Or put a small dynamic grid at the foot of the tower and measure it with the [SY Authoring
  Tool](Measure-a-build#use-the-sy-authoring-tool), with the crane as the parent. The `x` and `z` of its `Offset` are
  the middle of the tower.
- **[`Pivot`](Content-elements#pivot)** moves the point: `<Pivot x="0" y="0" z="-1.25" />` puts it 1.25 m further to
  the front.
- `/sy measure parent` shows both on a build in the world.

## How high it stands

**A static grid** stands upright and is always sunk at least 0.5 m under the lowest ground below its box, so that no
edge hangs in the air. The admin can change the 0.5 m for the whole world (`Spawn.StaticBurial`).

- **`GroundOffset`** can sink it deeper. It counts from the highest ground below the box: `-1.5` puts the bottom 1.5 m
  under that. Values from `0` to `-0.5` change nothing. On uneven ground an offset only shows once it sinks the grid
  deeper than the 0.5 m under the lowest ground already do. A static grid can't be lifted.
- **On uneven ground the high side is buried deeper,** by as much as the ground varies. `MaxHeightVariation` limits
  that.
- **So build a foundation:** solid blocks below the floor. To keep the floor clear on every side it has to be as high as
  `MaxHeightVariation` plus 0.5 m, or as `GroundOffset` if that is more. A building whose floor is its lowest layer has
  that floor in the ground.
- The bottom is counted in whole blocks. If the lowest blocks are slopes or half blocks, the grid can stand up to one
  block high. A deeper `GroundOffset` corrects that for a building. Under a dynamic grid put full blocks at the lowest
  points, or accept it.
- A build with an uneven bottom, such as a bridge with one longer pillar, stands by its lowest point. Its shorter parts
  can end in the air. Build all of them down to the same level, or sink the grid with a `GroundOffset`.

**A dynamic grid** lies on the slope with its bottom on the highest ground below it. A positive `GroundOffset` lifts it.
It can't be sunk.

An example of a `GroundOffset` that does nothing: a building on ground that falls evenly by 2 m over its 20 m is at
least 2.5 m deep on the high side. A higher offset doesn't lift it. For less burial set a lower `MaxHeightVariation` or
`MaxSlope`, so that the building only stands on flatter ground.

## How even the ground must be

- **`MaxSlope`** is the steepest ground the grid may stand on, in degrees. It is 25 if you leave it out. `90` switches
  the check off.
- **`MaxHeightVariation`** is how far the ground below the box may go up and down, in metres. It is 3 if you leave it
  out. For a dynamic grid it counts from the slope it lies on, so it says how rough the ground is and not how steep.

For a building set `MaxHeightVariation`, as on a slope the ground under it soon varies too much. For a vehicle set
`MaxSlope`. The anchor decides whether a place is good at all, so its limits decide how often your theme finds one.

- **The wider a building, the rarer a place for it.** `/sy diagnostics` shows [how often your theme found
  one](Try-your-content#see-it-come-by-itself).
- **Raise `MaxHeightVariation` only as far as the building can take it:** the height of its floor over its bottom, less
  0.5 m. A floor 2.5 m over the bottom gives 2 m. With more, ground can come up through the floor.
- **If a building is too rare,** give its theme more `Weight`, or give the prefab a deeper foundation and then a higher
  limit.
- **Keep `MaxSlope` below 30°.** On steeper ground most planets add rocks and bumps that Scrapyard can't see, so a grid
  can end up a few decimetres in the ground or over it. On the Moon and Triton it can happen on moderate slopes too. For
  a grid that must not do that, write `MaxSlope="10"`, or [keep it off these
  planets](Themes#where-a-theme-may-appear).
- A slope alone does a dynamic grid no harm. A truck stands safely on 15°.

## Static and dynamic grids

**Which grid is static is set in the prefab.** The base of a building is a station. What is joined to it by rotors,
hinges, pistons or wheels stays dynamic. A vehicle has no static grid.

- **`ForceStatic="true"`** makes the base static if the prefab was saved without one. The base is the grid from which
  all others hang by rotors, hinges, pistons or wheels.
- A small grid can't be static.
- **Dynamic parts of a building must be above the ground.** The game pushes a dynamic grid out of the ground, which can
  break it. As a building is sunk by 0.5 m at least, a small grid of it has to start 0.5 m or more above the bottom of
  the building. Where uneven ground would reach it, the building isn't placed.

`/sy errors` can list this:

| Error or warning | What it means and what to do |
| --- | --- |
| **Error:** `ForceStatic: the prefab has … grids that no other grid holds` | A grid that stands on locked landing gear, or hangs on a connector or merge block, counts as a grid of its own. A train car parked on a bridge is one. Then Scrapyard can't tell which grid is the base. A processing rule that removes a rotor or hinge can cause it too. Make the base grid a station in the prefab itself and leave `ForceStatic` out |
| **Warning:** `a small grid of this static structure reaches … m below the ground on flat terrain` | Raise the part in the prefab. If a `GroundOffset` below `-0.5` sinks the structure, a smaller depth can help too. A small grid is checked again at every place |
| **Warning:** `a large dynamic grid of this static structure reaches … m below the ground on flat terrain` | The same, but a large grid isn't checked again at every place. So put it higher: 0.5 m plus `MaxHeightVariation` above the bottom keeps it out of the ground everywhere |

## Let a grid lie in several ways

A wrecked car can come up on its wheels at one time and on its side at another. List the ways as
[`Pose`](Content-elements#pose) elements in a `Structure`, an `Entry` with a `Prefab` or a `StructureProfile`. A
profile serves a whole pool.

```xml
<StructureProfile Id="MayTip" MaxSlope="12">
  <Pose Weight="3" />    <!-- as built -->
  <Pose Roll="90" />     <!-- on its right side -->
  <Pose Roll="-90" />    <!-- on its left side -->
</StructureProfile>
<Pool Id="Wrecks" Profile="MayTip">
  <Entry Prefab="Car" />
  <Entry Prefab="Bus"><Pose /></Entry>  <!-- always as built -->
</Pool>
```

- The angles are in degrees and count from how the grid stands without a pose, with the `Yaw` or the `Up` and `Forward`
  of the structure.
  - `Roll="90"` lays it on its right side, `Roll="180"` on its roof.
  - `Pitch="90"` stands it on its tail, nose up.
  - `Yaw="90"` turns it a quarter to the right, seen from above.
  - They apply in this order, so `Yaw` always turns the grid on the map.
- **The `Yaw` of a pose goes the other way than that of a structure.** A pose turns the grid. The structure's `Yaw` says
  where its front is, and the grid is then turned so that this front looks ahead. So `Yaw="90"` on a pose gives what
  `Yaw="-90"` on the structure gives.
- `Weight` says how likely a pose is among the poses, not how often the grid itself comes. One with 0 is left out with a
  warning.
- The poses of a structure replace all of its profile's. A single `<Pose />` is the grid as built.
- `/sy structure` names the pose that came, such as `Truck, pose 2`, counted in the order you wrote them.
- Every pose is measured when the content loads, with a box of its own. A tipped car stands on its side, not half in the
  ground.
- Poses that turn the grid can't go together with a `Footprint`, a `Pivot`, a pinned slot or a `Line` with an `Offset`
  on the same structure. These name a point on the grid that fits one pose only, so the structure is rejected. Scattered
  slots and a `Line` with a `Distance` are fine.

`Poses="false"` on a `Slot`, a `SlotProfile` or an `Anchor` takes its grids as built. Use it where only the grid as
built has room, such as a tight garage. Slots that these grids have themselves aren't affected.

A theme is less strict: it may pin a slot to an anchor that has poses. The pin then stays at the same point whichever
way the anchor lies. For example, a lamp pinned to the roof of a bus hangs in the air when the bus lies on its side. Put
`Poses="false"` on the `Anchor` if the pin needs the anchor as built.

## What happens when a grid appears

**Trees** up to 2.5 m beside a grid are cleared. Under a building that happens only where the ground is loaded. A
dynamic grid in the cluster usually loads it. A building without one near can keep a tree inside. If yours should stand
clear, scatter a small dynamic grid such as a barrel close to it. Bushes, wild crops and boulders stay. An admin can
turn this off (`Spawn.ClearTrees`). Trees of a modded planet are cleared only if their type is `Tree`. If the planet
names them otherwise, nothing helps but to [keep your theme off it](Themes#where-a-theme-may-appear).

**A dynamic grid moves a little** after it appears:

- A plain container moves by a few centimetres.
- A grid on legs tips onto them, as a wheelbarrow does.
- A vehicle on wheels sinks into its suspension, a very large one by more than a metre, and can lean a little. So leave
  room beside it and don't build anything close below it.
- A grid pinned above a floor drops onto it. Pin it as low as it fits.
- A small grid pinned on a dynamic one, such as a wheelbarrow on the roof of a truck, can fall over or fall off. Nothing
  prevents that. Pin it where it can't roll.
