---
title: "Terrain"
description: "The world's ground: workspace.Terrain, as Roblox's."
part: "scripting"
slug: "scripting/familiar-object-names/terrain"
order: 86
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Terrain

The world's ground: `workspace.Terrain`, as Roblox's. Its fills change every terrain object in the game at once, so the same call's later samples and rays see them, and a call that stops undoes them. A fill raises or digs the ground where the shape reaches its surface, making hills, pits, ramps and cliffs. Since script API 27 a fill under the surface carves caves, tunnels and arches with `Air`, and overhangs where it cuts into a cliff's face, and a solid fill fills them back. Water is its own objects: filling `Water` gives ground the colour of water.

- `.Name` (string): `Terrain`.
- `.ClassName` (string): `Terrain`.
- `.Parent` (Workspace): `workspace`.
- `:FillBlock(cframe: CFrame, size: Vector3, material: any)`: Fills a box with an `Enum.Material`, or `Air` to dig, as `game.fill_block`.
- `:FillBall(centre: Vector3, radius: number, material: any)`: Fills a ball, as `game.fill_ball`.
- `:FillCylinder(cframe: CFrame, height: number, radius: number, material: any)`: Fills a cylinder standing along the CFrame's up, as `game.fill_cylinder`.
- `:FillWedge(cframe: CFrame, size: Vector3, material: any)`: Fills a wedge, full height at its back and sloping to its front like a `WedgePart`, as `game.fill_wedge`.
- `:Sculpt(brush: string, path: {{number}}, settings: {[string]: any}?)`: Applies one brush to the ground during play, as `game.terrain_sculpt`. Give local {x, z} pairs in metres. Point counts and settings depend on the brush. For a stamp give one point, radius, height and grid rows.
- `:GetMaterialAt(position: Vector3)`: What the ground is made of at a place in it, under the surface too, as `game.ground_at`: an `Enum.Material`, `Air` in the open air and in a dug hollow, then how many metres under the ground as the game started it the place is, nil in the air.
- `:FindMaterial(position: Vector3, reach: number, materials: any)`: The nearest ground of a material to a place, or of any of a list of them, within `reach` metres (at most 64), as `game.find_ground`: where it is, which it is and how far off; nil when there is none.
- `:Clear()`: Takes all the ground away, as `game.clear_terrain`.
- `:GetMaterialColor(material: any)`: A terrain material's plain colour, as `game.terrain_colour`.
- `:SetMaterialColor(material: any, colour: Color3)`: Sets a terrain material's plain colour, as `game.set_terrain_colour`.
- `.Decoration` (boolean, settable): Whether every terrain grows its ground cover, its grass, flowers and pebbles, as `game.terrain_decoration` and `game.set_terrain_decoration`.
- `.GrassLength` (number, settable): How long every terrain's grass is, 0.1 to 1, as `game.terrain_grass_length` and `game.set_terrain_grass_length`; set outside that, it is kept to it, as in Roblox.
- `:CutGrass(cframe: CFrame, size: Vector3, height: number?)`: Cuts every terrain's grass in a box, turned about up as the CFrame is, down to `height` metres (0.05 when left out), as `game.cut_grass`: a mower's strip. The box's height is ignored. Answers how many quarter-metre cells it cut and whether any grass grows there. What is cut is the game's, saved and rolled back, and grows back at `GrassRegrowth`.
- `:CutGrassCircle(centre: Vector3, radius: number, height: number?)`: Cuts every terrain's grass in a circle down to `height` metres (0.05 when left out), as `game.cut_grass_circle`: a scythe's sweep.
- `:PickGrass(position: Vector3, reach: number?, stub: number?)`: Picks the blade of grass nearest a place, within `reach` metres (0.5 when left out), as `game.pick_grass`, leaving a stub `stub` metres tall (none when left out), and makes a MeshPart of the same shape and colour standing where it grew, not yet in play: set its Parent to show it, then hold or carry it. nil when no blade grows within reach that isn't picked or cut to the ground.
- `:GetGrassCut(position: Vector3)`: How short the grass at a place is cut, metres, as `game.grass_cut_at`; nil where it stands as it grew.
- `:GetGrassCutShare(cframe: CFrame, size: Vector3, height: number?)`: How much of the grass in a box is cut to `height` metres (0.05 when left out) or shorter, 0 to 1, and how many of its cells grow grass, as `game.grass_cut_share`: a mowing game's progress. nil where no grass grows in the box.
- `.GrassRegrowth` (number, settable): How quickly cut grass grows back, metres a second, 0 to 1 (0, keeping it cut, unless a script set it), as `game.grass_regrowth` and `game.set_grass_regrowth`; set outside that, it is kept to it.
- `:FindScenery(position: Vector3, radius: number, name: string?)`: The scenery copies the terrains' `scenery` rules place within `radius` metres (at most 32) of a place, nearest first, at most 64, as `game.find_scenery`: each a table of its `Id`, the id of the object it copies as its `Name` and its foot's `Position`. With `name`, an object's id, only that object's copies among those 64 nearest. Copies taken or removed are passed over.
- `:TakeScenery(copy: SceneryCopy | string)`: Takes a copy `FindScenery` found, or its `Id`, as `game.take_scenery`: the rules place it no more, and it comes back as a copy of its object where it stood, turned and sized as it was, not yet in play: set its Parent to show it, then fell, carry or burn it. nil when it was taken or removed already.
- `:RemoveScenery(copy: SceneryCopy | string)`: Removes a copy `FindScenery` found, or its `Id`, as `game.remove_scenery`: the rules place it no more. False when it was taken or removed already.
- `:Sample(x: number | Vector3, z: number?)`: The ground at a place, given as x and z or as a `Vector3` whose height is ignored, or nil off every terrain. Roblox has no one call for this. Use it to place things on the ground by rules.
- `:IsA(class: string)`: Whether it is a `Terrain`, `BasePart`, `PVInstance` or `Instance`, as in Roblox.
