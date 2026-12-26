## Pools

A [pool](Content-elements#pool) gives one of its [entries](Content-elements#entry), by chance:

```xml
<Pool Id="Yard clutter" Profile="Loose" NothingWeight="2">
  <Entry Prefab="Barrel" Weight="3" />
  <Entry Prefab="Dumpster" />
  <Entry Ref="Cars" />
  <Entry Ref="My Truck"><Conditions><Planets Blocked="Pertam" /></Conditions></Entry>
</Pool>
```

- **`Weight`** says how often an entry comes, compared with the others. It is 1 if you leave it out. Here the barrel
  comes three times as often as the dumpster.
- **`NothingWeight`** is the weight of nothing at all: how often the pool gives no grid.
- **`Entry Prefab`** defines a structure on the spot, with everything a `Structure` can have. You can name it elsewhere
  by its id, like any other. **Write a prefab this way only once in your mod.** In a second pool name it with
  `Entry Ref="Barrel"`, or both are lost. **`Entry Ref`** names a structure or a pool that is defined elsewhere, and
  can't have settings of a structure. Even `Loot=""` on it drops the entry.
- **An entry that names a pool and has no `Weight`** weighs as much as all entries of that pool together, with its
  `NothingWeight`. (In an anchor, where something must come, `NothingWeight` is left out of that sum.) Each of them then
  comes as often as if it stood in the outer pool: beside a shed of weight 1, a pool of three cars weighs 3. Write
  `Weight="1"` on each of several sets that should be equally common, whatever their size.
- Entries whose [conditions](Themes#where-a-theme-may-appear) don't hold on a planet are taken out there before the
  draw.
- `Profile` on a pool holds for its inline entries that name none.

## Slots

A [slot](Content-elements#slot) stands in a theme, where it counts from the anchor, or in a structure, where it goes
with the structure wherever that is used. A hangar with a car inside is a structure with a slot, and every theme that
uses the hangar gets the car. The grid that has the slot is the parent, for a slot of a theme the anchor.

```xml
<Slot Ref="Cars" Count="1-2" Chance="0.7" Spacing="4" Required="true">
  <Scatter Distance="5-10" />
</Slot>
```

- **`Ref`** names a structure or a pool. Or write `Entry` elements into the slot, as in a pool.
- **`Count`** is how many, 1 if left out. **`Chance`** from 0 to 1 is whether the slot is used at all.
- **`Spacing`** is how far its grids stay away from the other grids of the cluster, in metres. See
  [below](#keep-grids-apart).
- **`Conditions`** say on which planets it is used.
- **One placement** says where: [`Scatter`](Content-elements#scatter), [`Pinned`](Content-elements#pinned) or
  [`Line`](Content-elements#line). It can come from a `SlotProfile`.

**The order counts.** Slots are placed in the order you write them, each with everything that belongs to it, so what is
written first has the first choice of ground.

**`Required="true"`** means that the parent can't stand here without this slot. The parent then tries another place, or
is left out. For a slot of the theme or the anchor, the whole place is given up and the next one is tried.

- One grid that stands is enough, whatever the `Count`. If the `Chance` said no or the pool gave nothing, that is no
  failure.
- Write required slots before optional ones, which can take their room.
- **Don't nest them deep.** Each required `Scatter` has 8 tries, and each level multiplies them: two levels make 64.
  With three levels the search can take seconds on rough ground, and no other cluster comes in that time. Pin what must
  be there, as a pin has one place.

### Scatter: somewhere around

`<Scatter Distance="5-10" />` puts each grid at a random spot 5 to 10 m from the parent, on the ground there, facing
anywhere. The distance is the open ground between the two boxes, seen from above, so it means the same beside a small
silo and a large hangar. Each grid has 8 tries and is left out if none of them fits.

- `Yaw="90"` gives it a fixed heading: a quarter turn to the right from the way the parent faces. All such angles go
  from −360 to 360.
- `FaceParent="true"` turns its front to the parent. A `Yaw` then counts from there: `Yaw="180"` turns its back to the
  parent.
- A `Distance` above 10,000 m gives a warning, as it is mostly a mistake. The value is used.

### Pinned: at a fixed spot

`<Pinned><Offset x="0" y="3" z="5" /></Pinned>` puts the pivot of the grid at this point, the
[`Offset`](Content-elements#offset), counted from the pivot of its parent. The grid follows the parent when that is
tilted. Use it for what stands inside or on top of something, such as a car in a garage. [The authoring
tool](Measure-a-build#use-the-sy-authoring-tool) measures these numbers for you.

- **Turn it** with `Yaw`, or with `Forward` and `Up` for any direction. Without either it looks the way its parent does.
  For example, a quarter turn to the right is either of these:

  ```xml
  <Pinned Yaw="90"><Offset x="0" y="3" z="5" /></Pinned>

  <Pinned>
    <Offset x="0" y="3" z="5" />
    <Forward x="1" y="0" z="0" />
    <Up x="0" y="1" z="0" />
  </Pinned>
  ```
- **Only dynamic grids.** A static building pinned like this would not stay static. Pin it to the ground instead.
- It may overlap its parent, and whatever that is pinned to. It may not overlap any other grid. Two grids that are
  pinned to the same building can stand on different floors.
- A `Count` above 1 is an error, as all would stand on the same spot.
- The slope and the `GroundOffset` don't count for it.

`/sy errors` can list this:

| Error or warning | What it means and what to do |
| --- | --- |
| **Warning:** `its Offset puts the grid far outside …` | Most often a sign is wrong or two axes are swapped: `y` is up and `-z` is forward. The slot is used as written, so if you mean it, leave it |

### Pinned to the ground: beside its parent

With `OnGround="true"` the grid stands at a fixed spot beside its parent, on the ground there:

```xml
<Pinned OnGround="true" Yaw="90">
  <Offset x="-22" z="-3" />
</Pinned>
```

This is 22 m to the left and 3 m ahead. The ground sets height and tilt, so `y` can be left out, and `Forward` and `Up`
aren't allowed. `Yaw` turns it from the way its parent faces.

- **Use it for every dynamic grid on the ground beside a building.** A plain pin takes its height from the building. On
  uneven ground the grid then floats or is buried. It can also fall over, as it appears before the server has loaded the
  ground under it.
- The slope and the variation of the ground there have to suit the grid. There is one spot and no second try.
- **Keep it clear of its parent's blocks yourself.** Scrapyard places the grid also inside the box of its parent, and
  doesn't check whether a wall or a roof is there. Under a low roof the two get into each other and the grid breaks. A
  building is also sunk into the ground, so there is less room below its roof than in the prefab.

### Line: a row of grids

A fence, a road or a train. The first grid starts the line, and each further one stands behind the last:

```xml
<Slot Ref="FencePanels" Count="4-6"><Line Distance="25-60" Direction="90" FaceParent="true" /></Slot>

<Slot Ref="FencePanels" Count="3-4"><Line Yaw="90" Direction="90"><Offset x="24" z="-12" /></Line></Slot>
```

- **Where it starts:** `Distance` puts the first grid somewhere around the parent, `Offset` at a fixed spot on the
  ground.
- **`Direction`** is where it runs, in degrees clockwise from the front of the first grid: 0 is ahead, 90 to its right.
  To copy a fence that stands in the game, measure its first panel with the [authoring
  tool](Measure-a-build#measure-an-original-build), with the placement Ground. That gives `Offset` and `Yaw`. Then
  stand at this panel and look the way it faces: if the next one is on your right, `Direction` is 90, on your left 270,
  ahead of you 0. `Gap` is the open space between the two, 0 if they touch.
- **`Gap`** is the open ground between two grids, 0 if left out, or a range such as `2-4`. As it counts from edge to
  edge, grids of different length still join.
- **All grids look the way the first one does.** `Yaw` and `FaceParent` turn the first. Without either it faces
  anywhere, and the line runs in any direction, also with an `Offset`. `Yaw="0"` makes it face as its parent does.
- **`NothingWeight`** in the pool leaves holes on purpose. Each hole is as wide as the grid before it. The first grid is
  never nothing.
- The line is straight and follows the ground up and down. Every grid stands on the ground of its own spot. On uneven
  ground a dynamic grid can lean into the one before it and is then left out.

**When a line finds no room.** Each grid has one place and one try there. One that finds no room, mostly because the
ground is too uneven, leaves a hole, and the line goes on behind it. No place is moved or added to make up for it. If
grids are missing often, raise their `MaxHeightVariation` as far as they can take it, build them a deeper foundation, or
use shorter ones.

- With an `Offset` that is so for the first grid too. A bridge can then have a hole beside it and its track further on.
- With a `Distance` the first grid tries eight spots. Without it there is no line, as nothing else says where the others
  belong.
- `Required="true"` asks for one grid of the slot, whichever it is. Holes never count against it.

### Keep grids apart

Two grids may touch but never overlap. **`Spacing`** keeps more room. A grid has the `Spacing` of the slot it came from.
Between two grids the larger of their two values counts, also between a grid and its parent.

- **If one of these two values is larger than the largest `Distance`, the grid never finds room,** and nothing warns you
  at the load. This can also be the `Spacing` of the parent, of the `Anchor` or in `Defaults`. Make the distance larger.
- **Pinned grids, and the first grid of a line with an `Offset`,** stand where you put them. They only must not overlap
  others.
- Grids that are placed after a pinned one keep their distance from it. If they may come close to it, write
  `Spacing="0"` on the pinned slot, and they only keep their own `Spacing`.
- The further grids of a line with an `Offset` keep no `Spacing` from the parent. From all others they do.
- The grids of one line keep no `Spacing` from each other.
- **A scattered slot on a grid that is itself pinned inside a building** finds no room either, unless its `Distance`
  reaches outside the building. Pin it, or give the slot to the building.

### Let a slot face one of several ways

`Yaw` on a `Scatter` or a `Pinned`, fixed or on the ground, takes several numbers with spaces between them. Each grid
takes one of them, all as likely. So a car in a hangar can stand nose in or nose out:

```xml
<Slot Ref="Cars">
  <Pinned Yaw="0 180">
    <Offset x="0" y="1" z="5" />
  </Pinned>
</Slot>
```

- A number written twice counts twice: `Yaw="0 0 180"` turns about one of three grids round.
- What a grid carries in slots of its own turns with it.
- A `Line` takes one number, since its grids share the heading of the first.
- Choose a yaw when the grid stands as built and only looks another way, and [a
  pose](Structures#let-a-grid-lie-in-several-ways) when it lies another way. The two work together.
