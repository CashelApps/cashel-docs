---
title: "Terrain"
description: "Terrain is the game's ground."
part: "scripting"
slug: "scripting/terrain"
order: 17
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Terrain

Terrain is the game's ground. These calls fill and dig it in blocks, balls, cylinders and wedges, read what it is made of, paint it, cut and regrow its grass, take scenery off it and start slides of sand, snow or mud. Use them for digging games, building games and worlds that change as people play.

## `game.terrain_sculpt(stroke)`

Use workspace.Terrain:Sculpt(brush, path, settings) during play. Each point is a local {x, z} in metres. With several terrains choose one with target = {worldX, worldZ} in settings. Changes are immediate and roll back with a failed call. Work grows with bytes, samples and erosion rounds. Erode at most 32 metres across. For a dab or line give radius and one or more points. An empty path covers the terrain or the given area (two corners) or outline (polygon). Choose raise (height), lower (depth), smooth, flatten (optional height), noise (size, height, seed), terrace (step, sharpness), facet (size), erode (amount, angle), hydro_erode (rain, strength, seed), paint (material name and optional rules), remove (optional height), mountains (height, sharpness, steepness, foothills, seed) or hills (height, seed). Paint saves material changes. Soft edges belong to Studio. With one point use stamp (radius, height, grid of rows from 0 to 1), paste (piece with size, samples, heights and materials, plus blend), lake (level and a bowl with radius, depth, shore and wobble, or outline rings), or plateau (radius and sides). With two corners use plateau (sides), elevation (grid of metres), or caves (depth, roof and optional dials). Rows run along x, starting at the smallest z. A ramp takes two ends and width. A road (width, max_slope, sides), river (width, banks), sea coastline (level, land on left) or tunnel (width, height) takes a path of at least two points. Roads and water shape beds only. Place water, plants and road records in Studio. Use drain with an empty path. For example, workspace.Terrain:Sculpt('raise', {{0, 0}}, {radius = 4, height = 2}).

Takes:

- `stroke` (text): JSON with brush, path and optional settings, up to 65,536 bytes

Returns `changed` (integer): how many ground and cave samples changed.

Stops with an error when it is called outside a hook, while the script loads; or the stroke is missing, invalid or too large, or the terrain cannot be selected.

Added in script API 188.

## `game.fill_block(x, y, z, size_x, size_y, size_z, material, [qx], [qy], [qz], [qw])`

Fills a box of ground with a material, as Roblox's `Terrain:FillBlock`: a solid material raises every terrain's ground to the box's top where the box reaches its surface, or the box's part of it, and `Air` digs down to the box's bottom, to a hole below the terrain's lowest height. Since script API 27 a box under the surface carves a cave, a tunnel or an arch there with `Air`, or an overhang where it cuts into a cliff's face, and a solid material fills a carved one back; before, a box under it dug nothing out. A box floating clear of the ground leaves it as it is. The change is made at once, so this call's later reads, rays and fills see it, and undone with the rest of the call if the call stops. It costs about 2 µs of work and 0.1 µs for each column of ground the box may cross, and since script API 27 more for a box under the surface, paid before it fills.

Takes:

- `x` (number): the centre, across
- `y` (number): the centre, up
- `z` (number): the centre, towards the viewer
- `size_x` (number): its size across, 0 or more
- `size_y` (number): its height, 0 or more
- `size_z` (number): its size towards the viewer, 0 or more
- `material` (text): a terrain material's name, such as `Grass` or `Rock`, or `Air` to dig
- `qx` (number, optional): its turn, a quaternion's x
- `qy` (number, optional): its turn, a quaternion's y
- `qz` (number, optional): its turn, a quaternion's z
- `qw` (number, optional): its turn, a quaternion's w; unturned when left out

Returns `columns` (integer): how many columns of ground it changed, since script API 27 larger when it also carved or filled under the surface; 0 when nothing changed, as in a game with no terrain.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite, or a size is below 0; or the material is not one of the terrain's: `Air` (where it may dig), `Asphalt`, `Basalt`, `Brick`, `Cobblestone`, `Concrete`, `CrackedLava`, `Glacier`, `Grass`, `Ground`, `Ice`, `LeafyGrass`, `Limestone`, `Mud`, `Pavement`, `Rock`, `Salt`, `Sand`, `Sandstone`, `Slate`, `Snow`, `Water` and `WoodPlanks`; or the box reaches more than 1,048,576 columns of a terrain's ground, or since script API 27 more ground under the surface than one call may change (about a block 100 columns on each side), or more caves than a terrain has room for.

Added in script API 26.

## `game.fill_ball(x, y, z, radius, material)`

Fills a ball of ground with a material, as Roblox's `Terrain:FillBall`, the way `fill_block` fills a box.

Takes:

- `x` (number): the centre, across
- `y` (number): the centre, up
- `z` (number): the centre, towards the viewer
- `radius` (number): its radius, 0 or more
- `material` (text): a terrain material's name, or `Air` to dig

Returns `columns` (integer): how many columns of ground it changed, since script API 27 larger when it also carved or filled under the surface; 0 when nothing changed.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite, or the radius is below 0; or the material is not one of the terrain's: `Air` (where it may dig), `Asphalt`, `Basalt`, `Brick`, `Cobblestone`, `Concrete`, `CrackedLava`, `Glacier`, `Grass`, `Ground`, `Ice`, `LeafyGrass`, `Limestone`, `Mud`, `Pavement`, `Rock`, `Salt`, `Sand`, `Sandstone`, `Slate`, `Snow`, `Water` and `WoodPlanks`; or the ball reaches more than 1,048,576 columns of a terrain's ground, or since script API 27 more ground under the surface than one call may change (about a block 100 columns on each side), or more caves than a terrain has room for.

Added in script API 26.

## `game.fill_cylinder(x, y, z, height, radius, material, [qx], [qy], [qz], [qw])`

Fills a cylinder of ground with a material, as Roblox's `Terrain:FillCylinder`: it stands along its own up, the way `fill_block` fills a box.

Takes:

- `x` (number): the centre, across
- `y` (number): the centre, up
- `z` (number): the centre, towards the viewer
- `height` (number): its height, 0 or more
- `radius` (number): its radius, 0 or more
- `material` (text): a terrain material's name, or `Air` to dig
- `qx` (number, optional): its turn, a quaternion's x
- `qy` (number, optional): its turn, a quaternion's y
- `qz` (number, optional): its turn, a quaternion's z
- `qw` (number, optional): its turn, a quaternion's w; standing up when left out

Returns `columns` (integer): how many columns of ground it changed, since script API 27 larger when it also carved or filled under the surface; 0 when nothing changed.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite, or a size is below 0; or the material is not one of the terrain's: `Air` (where it may dig), `Asphalt`, `Basalt`, `Brick`, `Cobblestone`, `Concrete`, `CrackedLava`, `Glacier`, `Grass`, `Ground`, `Ice`, `LeafyGrass`, `Limestone`, `Mud`, `Pavement`, `Rock`, `Salt`, `Sand`, `Sandstone`, `Slate`, `Snow`, `Water` and `WoodPlanks`; or the cylinder reaches more than 1,048,576 columns of a terrain's ground, or since script API 27 more ground under the surface than one call may change (about a block 100 columns on each side), or more caves than a terrain has room for.

Added in script API 26.

## `game.fill_wedge(x, y, z, size_x, size_y, size_z, material, [qx], [qy], [qz], [qw])`

Fills a wedge of ground with a material, as Roblox's `Terrain:FillWedge`: a box whose top slopes from its full height at its back (its own +z) down to nothing at its front, like a `WedgePart`, the way `fill_block` fills a box. A ramp up a cliff.

Takes:

- `x` (number): the centre, across
- `y` (number): the centre, up
- `z` (number): the centre, towards the viewer
- `size_x` (number): its size across, 0 or more
- `size_y` (number): its height at its back, 0 or more
- `size_z` (number): its length, front to back, 0 or more
- `material` (text): a terrain material's name, or `Air` to dig
- `qx` (number, optional): its turn, a quaternion's x
- `qy` (number, optional): its turn, a quaternion's y
- `qz` (number, optional): its turn, a quaternion's z
- `qw` (number, optional): its turn, a quaternion's w; unturned when left out

Returns `columns` (integer): how many columns of ground it changed, since script API 27 larger when it also carved or filled under the surface; 0 when nothing changed.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite, or a size is below 0; or the material is not one of the terrain's: `Air` (where it may dig), `Asphalt`, `Basalt`, `Brick`, `Cobblestone`, `Concrete`, `CrackedLava`, `Glacier`, `Grass`, `Ground`, `Ice`, `LeafyGrass`, `Limestone`, `Mud`, `Pavement`, `Rock`, `Salt`, `Sand`, `Sandstone`, `Slate`, `Snow`, `Water` and `WoodPlanks`; or the wedge reaches more than 1,048,576 columns of a terrain's ground, or since script API 27 more ground under the surface than one call may change (about a block 100 columns on each side), or more caves than a terrain has room for.

Added in script API 26.

## `game.dig_block(x, y, z, size_x, size_y, size_z, [force], [pieces], [piece_size], [collectable], [qx], [qy], [qz], [qw])`

Digs a box of ground out, as `fill_block` does with `Air`, and answers what it took: how many cubic metres, their middle, the way out of the face it dug them from and the material most of them were. With `pieces`, or out of a terrain whose `dig_pieces` is on, the ground it took is thrown out of the dug face as pieces of that ground, rubble and dust, in its own colour and look: the bigger and harder the dig, the more and faster they fly, and what they hold adds up to what was dug. The pieces come two ticks later and act as a broken object's pieces do: at most 24 a dig and 96 a second, past which some land as rubble and dust, and in one batch of scripts at most 64 digs throw out ground. They are the same on every machine, saved and rolled back with the game. It costs a fill's work and 1 µs more, paid before it digs; the pieces are paid for by the engine's own limits.

Takes:

- `x` (number): the centre, across
- `y` (number): the centre, up
- `z` (number): the centre, towards the viewer
- `size_x` (number): its size across, 0 or more
- `size_y` (number): its height, 0 or more
- `size_z` (number): its size towards the viewer, 0 or more
- `force` (number, optional): how hard it digs, newton-seconds, from 0 to 100,000, which throws its ground out of the dug face; nil or 0 tosses it out as a spade does
- `pieces` (boolean, optional): true throws its ground out as pieces, rubble and dust even from a terrain whose `dig_pieces` is off; nil or false as each terrain says
- `piece_size` (number, optional): about how big each piece is across, metres, from 0 to 2; nil or 0 as each terrain's `dig_piece_size` says, or sized by how hard it digs
- `collectable` (boolean, optional): true keeps every piece a real object a script can pick up, however small; nil or false as each terrain's `dig_pieces_collectable` says
- `qx` (number, optional): its turn, a quaternion's x
- `qy` (number, optional): its turn, a quaternion's y
- `qz` (number, optional): its turn, a quaternion's z
- `qw` (number, optional): its turn, a quaternion's w; unturned when left out

Returns `columns` (integer): how many columns of ground it changed, larger when it also carved under the surface; 0 when nothing changed, as in a game with no terrain; `volume` (number): how many cubic metres of ground it took away; 0 when it took none; `x` (number): the middle of what it took, across; the dig's centre when it took none; `y` (number): the middle of what it took, up; `z` (number): the middle of what it took, towards the viewer; `nx` (number): the way out of the face it dug, across: from what it took towards the open air the shape held, straight up when it held none; `ny` (number): the way out of the face it dug, up; `nz` (number): the way out of the face it dug, towards the viewer; `material` (text or nil): the terrain material most of it was, such as `Rock`; nothing when it took none; `pieces` (boolean): whether its ground is thrown out as pieces, rubble and dust.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite, a size is below 0, or the force or piece size is past its range; or pieces or collectable is not true, false or nil; or the box reaches more than 1,048,576 columns of a terrain's ground, more ground under the surface than one call may change (about a block 100 columns on each side), or more caves than a terrain has room for.

Added in script API 92.

## `game.dig_ball(x, y, z, radius, [force], [pieces], [piece_size], [collectable])`

Digs a ball of ground out, as `fill_ball` does with `Air`, the way `dig_block` digs a box: it answers what it took and throws it out as pieces, rubble and dust as `dig_block` does.

Takes:

- `x` (number): the centre, across
- `y` (number): the centre, up
- `z` (number): the centre, towards the viewer
- `radius` (number): its radius, 0 or more
- `force` (number, optional): how hard it digs, newton-seconds, from 0 to 100,000, which throws its ground out of the dug face; nil or 0 tosses it out as a spade does
- `pieces` (boolean, optional): true throws its ground out as pieces, rubble and dust even from a terrain whose `dig_pieces` is off; nil or false as each terrain says
- `piece_size` (number, optional): about how big each piece is across, metres, from 0 to 2; nil or 0 as each terrain's `dig_piece_size` says, or sized by how hard it digs
- `collectable` (boolean, optional): true keeps every piece a real object a script can pick up, however small; nil or false as each terrain's `dig_pieces_collectable` says

Returns `columns` (integer): how many columns of ground it changed, larger when it also carved under the surface; 0 when nothing changed, as in a game with no terrain; `volume` (number): how many cubic metres of ground it took away; 0 when it took none; `x` (number): the middle of what it took, across; the dig's centre when it took none; `y` (number): the middle of what it took, up; `z` (number): the middle of what it took, towards the viewer; `nx` (number): the way out of the face it dug, across: from what it took towards the open air the shape held, straight up when it held none; `ny` (number): the way out of the face it dug, up; `nz` (number): the way out of the face it dug, towards the viewer; `material` (text or nil): the terrain material most of it was, such as `Rock`; nothing when it took none; `pieces` (boolean): whether its ground is thrown out as pieces, rubble and dust.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite, a size is below 0, or the force or piece size is past its range; or pieces or collectable is not true, false or nil; or the ball reaches more than 1,048,576 columns of a terrain's ground, more ground under the surface than one call may change (about a block 100 columns on each side), or more caves than a terrain has room for.

Added in script API 92.

## `game.dig_cylinder(x, y, z, height, radius, [force], [pieces], [piece_size], [collectable], [qx], [qy], [qz], [qw])`

Digs a cylinder of ground out, standing along its own up as `fill_cylinder`'s does, the way `dig_block` digs a box: it answers what it took and throws it out as pieces, rubble and dust as `dig_block` does.

Takes:

- `x` (number): the centre, across
- `y` (number): the centre, up
- `z` (number): the centre, towards the viewer
- `height` (number): its height, 0 or more
- `radius` (number): its radius, 0 or more
- `force` (number, optional): how hard it digs, newton-seconds, from 0 to 100,000, which throws its ground out of the dug face; nil or 0 tosses it out as a spade does
- `pieces` (boolean, optional): true throws its ground out as pieces, rubble and dust even from a terrain whose `dig_pieces` is off; nil or false as each terrain says
- `piece_size` (number, optional): about how big each piece is across, metres, from 0 to 2; nil or 0 as each terrain's `dig_piece_size` says, or sized by how hard it digs
- `collectable` (boolean, optional): true keeps every piece a real object a script can pick up, however small; nil or false as each terrain's `dig_pieces_collectable` says
- `qx` (number, optional): its turn, a quaternion's x
- `qy` (number, optional): its turn, a quaternion's y
- `qz` (number, optional): its turn, a quaternion's z
- `qw` (number, optional): its turn, a quaternion's w; standing up when left out

Returns `columns` (integer): how many columns of ground it changed, larger when it also carved under the surface; 0 when nothing changed, as in a game with no terrain; `volume` (number): how many cubic metres of ground it took away; 0 when it took none; `x` (number): the middle of what it took, across; the dig's centre when it took none; `y` (number): the middle of what it took, up; `z` (number): the middle of what it took, towards the viewer; `nx` (number): the way out of the face it dug, across: from what it took towards the open air the shape held, straight up when it held none; `ny` (number): the way out of the face it dug, up; `nz` (number): the way out of the face it dug, towards the viewer; `material` (text or nil): the terrain material most of it was, such as `Rock`; nothing when it took none; `pieces` (boolean): whether its ground is thrown out as pieces, rubble and dust.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite, a size is below 0, or the force or piece size is past its range; or pieces or collectable is not true, false or nil; or the cylinder reaches more than 1,048,576 columns of a terrain's ground, more ground under the surface than one call may change (about a block 100 columns on each side), or more caves than a terrain has room for.

Added in script API 92.

## `game.dig_wedge(x, y, z, size_x, size_y, size_z, [force], [pieces], [piece_size], [collectable], [qx], [qy], [qz], [qw])`

Digs a wedge of ground out, sloping as `fill_wedge`'s does, the way `dig_block` digs a box: it answers what it took and throws it out as pieces, rubble and dust as `dig_block` does.

Takes:

- `x` (number): the centre, across
- `y` (number): the centre, up
- `z` (number): the centre, towards the viewer
- `size_x` (number): its size across, 0 or more
- `size_y` (number): its height at its back, 0 or more
- `size_z` (number): its length, front to back, 0 or more
- `force` (number, optional): how hard it digs, newton-seconds, from 0 to 100,000, which throws its ground out of the dug face; nil or 0 tosses it out as a spade does
- `pieces` (boolean, optional): true throws its ground out as pieces, rubble and dust even from a terrain whose `dig_pieces` is off; nil or false as each terrain says
- `piece_size` (number, optional): about how big each piece is across, metres, from 0 to 2; nil or 0 as each terrain's `dig_piece_size` says, or sized by how hard it digs
- `collectable` (boolean, optional): true keeps every piece a real object a script can pick up, however small; nil or false as each terrain's `dig_pieces_collectable` says
- `qx` (number, optional): its turn, a quaternion's x
- `qy` (number, optional): its turn, a quaternion's y
- `qz` (number, optional): its turn, a quaternion's z
- `qw` (number, optional): its turn, a quaternion's w; unturned when left out

Returns `columns` (integer): how many columns of ground it changed, larger when it also carved under the surface; 0 when nothing changed, as in a game with no terrain; `volume` (number): how many cubic metres of ground it took away; 0 when it took none; `x` (number): the middle of what it took, across; the dig's centre when it took none; `y` (number): the middle of what it took, up; `z` (number): the middle of what it took, towards the viewer; `nx` (number): the way out of the face it dug, across: from what it took towards the open air the shape held, straight up when it held none; `ny` (number): the way out of the face it dug, up; `nz` (number): the way out of the face it dug, towards the viewer; `material` (text or nil): the terrain material most of it was, such as `Rock`; nothing when it took none; `pieces` (boolean): whether its ground is thrown out as pieces, rubble and dust.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite, a size is below 0, or the force or piece size is past its range; or pieces or collectable is not true, false or nil; or the wedge reaches more than 1,048,576 columns of a terrain's ground, more ground under the surface than one call may change (about a block 100 columns on each side), or more caves than a terrain has room for.

Added in script API 92.

## `game.dig(shape, x, y, z, size_x, [size_y], [size_z], [leaves], [force], [pieces], [piece_size], [collectable], [qx], [qy], [qz], [qw])`

Digs a ball, a box, a cylinder or a wedge of ground out and says how much of each material it took: what a mining game puts in the player's bag. It digs as `dig_ball` and the rest do, but leaves the materials `leaves` names standing, so a pick too soft for the ore uncovers it and a better one takes it. What a terrain's own `dig_leaves` names stays too. In Luau `materials` is a table by material name, such as `{ Rock = 4.2, Basalt = 0.3 }`; other languages read it as JSON text. It costs a fill's work and 1 µs more, paid before it digs.

Takes:

- `shape` (text): `ball`, `block`, `cylinder` (standing along its own up) or `wedge`
- `x` (number): the centre, across
- `y` (number): the centre, up
- `z` (number): the centre, towards the viewer
- `size_x` (number): a ball's radius, a cylinder's height, or a box's or a wedge's size across; 0 or more
- `size_y` (number, optional): a cylinder's radius, or a box's or a wedge's height; a ball has none
- `size_z` (number, optional): a box's or a wedge's size towards the viewer; a ball and a cylinder have none
- `leaves` (text, optional): the materials it can't take, parted by commas, such as `Basalt, Slate`; nil takes them all
- `force` (number, optional): how hard it digs, newton-seconds, from 0 to 100,000, which throws its ground out of the dug face; nil or 0 tosses it out as a spade does
- `pieces` (boolean, optional): true throws its ground out as pieces, rubble and dust even from a terrain whose `dig_pieces` is off; nil or false as each terrain says
- `piece_size` (number, optional): about how big each piece is across, metres, from 0 to 2; nil or 0 as each terrain's `dig_piece_size` says, or sized by how hard it digs
- `collectable` (boolean, optional): true keeps every piece a real object a script can pick up, however small; nil or false as each terrain's `dig_pieces_collectable` says
- `qx` (number, optional): its turn, a quaternion's x; a ball has none
- `qy` (number, optional): its turn, a quaternion's y
- `qz` (number, optional): its turn, a quaternion's z
- `qw` (number, optional): its turn, a quaternion's w; unturned when left out

Returns `materials` (json): how many cubic metres of each material it took, by name; empty when it took none; `volume` (number): how many cubic metres of ground it took away; 0 when it took none; `x` (number): the middle of what it took, across; the dig's centre when it took none; `y` (number): the middle of what it took, up; `z` (number): the middle of what it took, towards the viewer; `nx` (number): the way out of the face it dug, across: from what it took towards the open air the shape held, straight up when it held none; `ny` (number): the way out of the face it dug, up; `nz` (number): the way out of the face it dug, towards the viewer; `material` (text or nil): the terrain material most of it was, such as `Rock`; nothing when it took none; `pieces` (boolean): whether its ground is thrown out as pieces, rubble and dust; `columns` (integer): how many columns of ground it changed, larger when it also carved under the surface; 0 when nothing changed, as in a game with no terrain.

Stops with an error when it is called outside a hook, while the script loads; or the shape is not ball, block, cylinder or wedge; or a number is not finite, a size is missing or below 0, or the force or piece size is past its range; or leaves names a material no terrain has; or pieces or collectable is not true, false or nil; or the shape reaches more than 1,048,576 columns of a terrain's ground, more ground under the surface than one call may change (about a block 100 columns on each side), or more caves than a terrain has room for.

Added in script API 238.

## `game.ground_at(x, y, z)`

What the ground is made of at a place in it, under the surface too, and how deep that is: what a dig there would take, layers, ore and all. Use it to say what the player's drill is in, to slow a pick in hard rock, or to have a miner choose a way. It reads the ground as it is now, so a dug hollow answers nothing. It costs about 0.5 µs of work.

Takes:

- `x` (number): the place, across
- `y` (number): the place, up
- `z` (number): the place, towards the viewer

Returns `material` (text or nil): the terrain material there, such as `Rock`; nothing in the open air, in a dug hollow and off the terrain; `depth` (number or nil): how many metres under the ground as the game started it the place is, below 0 in ground built up above that.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite.

Added in script API 238.

## `game.find_ground(x, y, z, reach, materials)`

The nearest ground of a kind to a place, under the surface too: the ore a detector beeps for, the clay a potter walks to, the rock a creature burrows from. It finds the ground as it is now, so ore that was dug out is not found again, and it is the same on every machine. It looks at the nearest ground first and costs more the further it looks and the more kinds it looks for, up to half the work the call has left: then it answers the nearest it has found. So a detector asks a few times a second, not every tick, and asks before the rest of its call's work.

Takes:

- `x` (number): where to look from, across
- `y` (number): where to look from, up
- `z` (number): where to look from, towards the viewer
- `reach` (number): how far to look, metres, more than 0 and at most 64
- `materials` (text): the terrain materials to look for, parted by commas, such as `Basalt, Brick`: the nearest of any of them is found

Returns `x` (number or nil): where it is, across; nothing when there is none within reach; `y` (number or nil): where it is, up; `z` (number or nil): where it is, towards the viewer; `material` (text or nil): which of the materials it is; `distance` (number or nil): how far off it is, metres.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite, or the reach is not more than 0 and at most 64; or materials is not text, is empty or names a material no terrain has.

Added in script API 238.

## `game.clear_terrain()`

Takes every terrain's ground away, as Roblox's `Terrain:Clear`: each becomes a hole that fills can build up again. It costs as a fill that crosses every column.

Returns `columns` (integer): how many columns of ground it changed.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 26.

## `game.terrain_at(x, z)`

The ground at a place across the world, as `Terrain:Sample` reads it: of the terrains under it, the one whose ground is highest there. The height is the ground's as it is drawn and collides, and the slope and facing are that height's own, so the ground reads as smooth between samples. It reads the ground as this call has it, after its own fills, the same on every machine, and costs about 0.5 µs of work.

Takes:

- `x` (number): the place, across
- `z` (number): the place, towards the viewer

Returns `height` (number or nil): the ground's height there; nothing off every terrain; `slope` (number or nil): how steep it is, degrees from level; `material` (text or nil): its material's name, from the nearest sample; `Air` is a hole; `nx` (number or nil): the way it faces, across; `ny` (number or nil): the way it faces, up; `nz` (number or nil): the way it faces, towards the viewer; `terrain` (object or nil): the terrain's object.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite.

Added in script API 26.

## `game.terrain_range(x0, z0, x1, z1)`

What the ground under a box across the world can be, over every terrain under it: the lowest and highest it can be, the steepest, and the materials it can be. No `game.terrain_at` inside the box reads outside these, so a script that places things by rules can skip ground where its rules can't hold without reading each place. They are worked out from the samples under the box, so they can be a little wider than the ground itself; a terrain tilted at all gives no bounds on height or slope, only its materials. It costs about 0.5 µs of work and 10 ns for each sample under the box.

Takes:

- `x0` (number): the box's lower corner, across
- `z0` (number): the box's lower corner, towards the viewer
- `x1` (number): the box's upper corner, across
- `z1` (number): the box's upper corner, towards the viewer

Returns `low` (number or nil): the lowest the ground can be; nothing with no terrain under the box; `high` (number or nil): the highest the ground can be; `steepest` (number or nil): the steepest it can be, degrees from level: 0 to 180, past 90 only on a terrain turned past level; `materials` (integer or nil): a bit for each material it can be, from bit 0: Air, Asphalt, Basalt, Brick, Cobblestone, Concrete, CrackedLava, Glacier, Grass, Ground, Ice, LeafyGrass, Limestone, Mud, Pavement, Rock, Salt, Sand, Sandstone, Slate, Snow, Water, WoodPlanks.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite; or the box's lower corner is past its upper one.

Added in script API 26.

## `game.terrain_water(x, z)`

How wet the ground is at a place and how far it is from water, as `Terrain:Sample`'s `Wetness`, `WaterDistance` and `WaterDepth` read them, from the ground as this call has it. Wetness is how much rain gathers there, as the Studio's wetness map shows it: 0 on a ridge, about 0.5 and up in a stream bed, 1 at most. Water is the water objects whose still surface stands over the ground, within their bounds. It costs about 1 µs of work. On a big terrain a water read can cost more: up to about 0.15 µs for each of its samples.

Takes:

- `x` (number): the place, across
- `z` (number): the place, towards the viewer

Returns `wetness` (number or nil): 0 to 1; nothing off every terrain; `water_distance` (number or nil): metres along the ground to water; 0 under it, and infinitely far when there is none; `water_depth` (number or nil): how deep water stands there; 0 when dry.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite.

Added in script API 26.

## `game.terrain_colour(material)`

A terrain material's plain colour, as Roblox's `Terrain:GetMaterialColor`: the engine's own until a script sets it. Textured ground shows its textures over it.

Takes:

- `material` (text): a terrain material's name, not `Air`

Returns `r` (number): red, 0 to 1; `g` (number): green, 0 to 1; `b` (number): blue, 0 to 1.

Stops with an error when it is called outside a hook, while the script loads; or the material is not one of the terrain's: `Air` (where it may dig), `Asphalt`, `Basalt`, `Brick`, `Cobblestone`, `Concrete`, `CrackedLava`, `Glacier`, `Grass`, `Ground`, `Ice`, `LeafyGrass`, `Limestone`, `Mud`, `Pavement`, `Rock`, `Salt`, `Sand`, `Sandstone`, `Slate`, `Snow`, `Water` and `WoodPlanks`.

Added in script API 26.

## `game.set_terrain_colour(material, r, g, b)`

Sets a terrain material's plain colour for every terrain, as Roblox's `Terrain:SetMaterialColor`, kept to eight bits a channel as Roblox keeps it. It is saved with the game and comes back with a rollback.

Takes:

- `material` (text): a terrain material's name, not `Air`
- `r` (number): red, 0 to 1
- `g` (number): green, 0 to 1
- `b` (number): blue, 0 to 1

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the material is not one of the terrain's: `Air` (where it may dig), `Asphalt`, `Basalt`, `Brick`, `Cobblestone`, `Concrete`, `CrackedLava`, `Glacier`, `Grass`, `Ground`, `Ice`, `LeafyGrass`, `Limestone`, `Mud`, `Pavement`, `Rock`, `Salt`, `Sand`, `Sandstone`, `Slate`, `Snow`, `Water` and `WoodPlanks`; or a colour is not from 0 to 1.

Added in script API 26.

## `game.terrain_decoration()`

Whether every terrain grows its ground cover, its grass, flowers and pebbles, as Roblox's `Terrain.Decoration`: as a script set it, else as the game's first terrain's `decoration` says. Ground cover is only drawn, never part of play.

Returns `on` (boolean or nil): whether it grows; nothing when the game has no terrain.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 45.

## `game.set_terrain_decoration(on)`

Turns every terrain's ground cover on or off, as Roblox's `Terrain.Decoration`, over each terrain's own `decoration`. It is saved with the game and comes back with a rollback. A game with no terrain has none to set.

Takes:

- `on` (boolean): whether every terrain grows it

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 45.

## `game.terrain_grass_length()`

How long every terrain's grass is, as Roblox's `Terrain.GrassLength`: as a script set it, else as the game's first terrain's `grass_length` says.

Returns `length` (number or nil): 0.1 to 1, 1 about knee high; nothing when the game has no terrain.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 45.

## `game.set_terrain_grass_length(length)`

Sets how long every terrain's grass is, as Roblox's `Terrain.GrassLength`, over each terrain's own `grass_length`. It is saved with the game and comes back with a rollback. A game with no terrain has none to set.

Takes:

- `length` (number): 0.1 to 1, 1 about knee high

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the length is not from 0.1 to 1.

Added in script API 45.

## `game.cut_grass(x, z, size_x, size_z, yaw, height)`

Cuts every terrain's grass in a box down to a height, as a mower or a scythe does: each quarter-metre cell whose middle is in the box, where the ground grows grass, is cut to the height or left if it is shorter. What is cut is the game's, the same on every machine, saved with the game and brought back by a rollback; it grows back at `game.grass_regrowth`. The box is turned about up as a CFrame's yaw turns it. It costs about 2 µs of work, 5 ns for each cell under the box's bounds and 0.1 µs for each cell it may hold, and, once the game keeps as much cut grass as it may, 30 ns for each patch of cut grass it keeps.

Takes:

- `x` (number): the box's middle, across
- `z` (number): the box's middle, towards the viewer
- `size_x` (number): its side along its own x, above 0 to 1024 metres
- `size_z` (number): its side along its own z, above 0 to 1024 metres
- `yaw` (number): its turn about up, radians, from +x towards -z
- `height` (number): how short to cut, 0 to 3 metres; 0 cuts to the ground

Returns `cells` (number): how many cells it cut shorter; `grows` (boolean): whether any terrain grows grass in the box at all; `full` (boolean): whether it stopped because the game keeps as much cut grass as it may, about 360 by 360 metres, still growing back.

Stops with an error when it is called outside a hook, while the script loads; or a side is not above 0 and at most 1024 metres; or the height is not from 0 to 3 metres; or the area crosses more than 65,536 cells of grass, a 64 m square.

Added in script API 55.

## `game.cut_grass_circle(x, z, radius, height)`

Cuts every terrain's grass in a circle down to a height, as `game.cut_grass` cuts a box: a sweep of a scythe or a patch trodden flat.

Takes:

- `x` (number): the circle's middle, across
- `z` (number): the circle's middle, towards the viewer
- `radius` (number): above 0 to 512 metres
- `height` (number): how short to cut, 0 to 3 metres

Returns `cells` (number): how many cells it cut shorter; `grows` (boolean): whether any terrain grows grass in the circle; `full` (boolean): whether the game keeps as much cut grass as it may.

Stops with an error when it is called outside a hook, while the script loads; or the radius is not above 0 and at most 512 metres; or the height is not from 0 to 3 metres; or the area crosses more than 65,536 cells of grass, a 64 m square.

Added in script API 55.

## `game.grass_cut_share(x, z, size_x, size_z, yaw, height)`

How much of the grass in a box is cut to a height or shorter: a mowing game's progress. Counted over the quarter-metre cells in the box where a terrain grows grass.

Takes:

- `x` (number): the box's middle, across
- `z` (number): the box's middle, towards the viewer
- `size_x` (number): its side along its own x, above 0 to 1024 metres
- `size_z` (number): its side along its own z, above 0 to 1024 metres
- `yaw` (number): its turn about up, radians, from +x towards -z
- `height` (number): the height that counts as cut, 0 to 3 metres

Returns `share` (number or nil): 0 to 1; nothing where no terrain grows grass in the box; `cells` (number or nil): how many of its cells grow grass.

Stops with an error when it is called outside a hook, while the script loads; or a side is not above 0 and at most 1024 metres; or the height is not from 0 to 3 metres; or the area crosses more than 65,536 cells of grass, a 64 m square.

Added in script API 55.

## `game.pick_grass(x, z, reach, stub)`

Picks the blade of grass nearest a place: the same blade on every machine, one the ground cover draws, whether or not this machine draws grass. It leaves a stub and is kept picked, saved and rolled back, until it grows back. It answers where the blade stood and its shape and colour, so a script can make an object of the same shape to hold; `Terrain:PickGrass` makes that object. A blade already picked or cut to the ground is passed over. It costs about 2 µs of work and 5 ns for each blade it may look at.

Takes:

- `x` (number): the place, across
- `z` (number): the place, towards the viewer
- `reach` (number): how far from it to look, above 0 to 2 metres
- `stub` (number): how tall a stub to leave, 0 to 3 metres; 0 leaves none

Returns `x` (number or nil): where its root stood, across; nothing when no blade grows within reach; `y` (number or nil): its root's height; `z` (number or nil): its root, towards the viewer; `height` (number or nil): how tall it was, metres, as cut if it was; `width` (number or nil): how wide it was at its root, metres; `facing` (number or nil): which way its flat side ran, radians about up from +x towards -z; `r` (number or nil): its colour's red, 0 to 1; `g` (number or nil): green, 0 to 1; `b` (number or nil): blue, 0 to 1.

Stops with an error when it is called outside a hook, while the script loads; or the reach is not above 0 and at most 2 metres; or the stub is not from 0 to 3 metres.

Added in script API 55.

## `game.grass_cut_at(x, z)`

How short the grass at a place is cut, as it has grown back since.

Takes:

- `x` (number): the place, across
- `z` (number): the place, towards the viewer

Returns `height` (number or nil): metres; nothing where it stands as it grew, or off every terrain.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 55.

## `game.grass_regrowth()`

How quickly cut grass grows back, metres a second: 0, keeping it cut, unless a script set it.

Returns `rate` (number or nil): 0 to 1 metre a second; nothing when the game has no terrain.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 55.

## `game.set_grass_regrowth(rate)`

Sets how quickly every terrain's cut grass grows back: what is cut first stands at the height it has grown to, so the new rate changes only what comes after. It is saved with the game and comes back with a rollback. It costs about 0.2 µs and 30 ns for each patch the game keeps cut.

Takes:

- `rate` (number): 0 to 1 metre a second; 0 keeps it cut

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the regrowth is not from 0 to 1 metre a second.

Added in script API 55.

## `game.find_scenery(x, y, z, radius, index)`

Finds a scenery copy near a place: the trees, bushes and rocks a terrain's `scenery` rules place, none of them an object. Every machine finds the same copies, nearest first, whether or not it draws them; a copy a script took or removed is passed over. It answers the copy's id, which stays its own for the rest of the game, the document object it copies and where its foot stands. `Terrain:FindScenery` lists them all. It costs about 2 µs of work and 0.1 µs for each place a rule may put a copy in and near the radius, so thick scenery costs more to search than sparse.

Takes:

- `x` (number): the place, across
- `y` (number): the place, up
- `z` (number): the place, towards the viewer
- `radius` (number): how far from it to look, above 0 to 32 metres
- `index` (integer): which copy, 1 to 64: 1 is the nearest

Returns `id` (text or nil): the copy's id, for `take_scenery` and `remove_scenery`; nothing past the last; `kind` (kind or nil): the document object it copies; `x` (number or nil): where its foot stands, across; `y` (number or nil): its foot's height; `z` (number or nil): its foot, towards the viewer.

Stops with an error when it is called outside a hook, while the script loads; or the radius is not above 0 and at most 32 metres; or the index is not a whole number from 1 to 64.

Added in script API 62.

## `game.take_scenery(id)`

Takes a scenery copy by its id: the rules place it no more, on every machine, saved and rolled back with the game, and its trunk stops being solid. It answers what it copies, where it stood, its turn and its scale, so a script makes it an object there to fell, carry or burn; `Terrain:TakeScenery` makes that object. A copy already taken or removed answers nothing. A game keeps 65,536 copies taken or removed; past that it raises. It costs about 2 µs of work and 0.1 µs for each place its rule may put a copy near it.

Takes:

- `id` (text): the copy's id from `find_scenery`

Returns `kind` (kind or nil): the document object it copies; nothing when it doesn't stand; `x` (number or nil): where its foot stood, across; `y` (number or nil): its foot's height; `z` (number or nil): its foot, towards the viewer; `qx` (number or nil): its turn, a unit quaternion's x; `qy` (number or nil): its turn's y; `qz` (number or nil): its turn's z; `qw` (number or nil): its turn's w; `sx` (number or nil): its scale across; `sy` (number or nil): its scale up; `sz` (number or nil): its scale towards the viewer.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a scenery copy's id; or the game already keeps 65,536 scenery copies taken or removed.

Added in script API 62.

## `game.remove_scenery(id)`

Removes a scenery copy by its id: felled to nothing, burnt up or picked, the rules place it no more, on every machine, saved and rolled back with the game, and its trunk stops being solid. A game keeps 65,536 copies taken or removed; past that it raises. It costs as `take_scenery` does.

Takes:

- `id` (text): the copy's id from `find_scenery`

Returns `removed` (boolean): whether it stood: false when it was taken or removed already.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a scenery copy's id; or the game already keeps 65,536 scenery copies taken or removed.

Added in script API 62.

## `game.terrain_clearance(x, z, what, [reach])`

How far a place is across the ground from the nearest road, or from the nearest object of a name or tag: metres to the edge of its strip or its box, 0 on or inside one, and `math.huge` when none is within `reach`. `roads` answers for every road the terrains keep (sculpt_terrain's road strokes) and every lane; any other name for each object with a shape or a model whose id, name or tag, or those of what holds it, it is, in any case, so `"Farm"` keeps clear of every shed in a farm. It reads the game as it starts, the same on every machine: objects scripts make or move don't move it. Use it to keep placed plants off roads and away from houses. It costs about 0.5 µs of work and 10 ns for each piece of road or box it measures.

Takes:

- `x` (number): the place, across
- `z` (number): the place, towards the viewer
- `what` (text): `roads`, or an object's id or name, or a tag objects carry
- `reach` (number, optional): how far to look, 0 to 64 metres; 64 when left out

Returns `metres` (number): to the edge of the nearest; `math.huge` when none is within reach.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite; or the name is not text, is only spaces or is longer than 1,000 bytes; or the reach is not from 0 to 64 metres.

Added in script API 64.

## `game.block_at(x, y, z)`

Reads one cell in a 3D world with `block_world` turned on. Cell (0, 0, 0) begins at `block_origin` and each edge is `block_size` metres long. Use whole cell numbers. Reads see the grid as the batch began, including after a write in the same hook.

Takes:

- `x` (integer): cell across, 0 to 65535
- `y` (integer): cell up, −32768 to 32767
- `z` (integer): cell towards the viewer, 0 to 65535

Returns `material` (integer or nil): 0 for air, 1 to 255 for a solid, or nil without a block grid.

Stops with an error when it is called outside a hook, while the script loads; or an argument is not a whole number in its range.

Added in script API 187.

## `game.set_block(x, y, z, material)`

Sets one cell in a 3D world with `block_world` turned on. Give whole cell numbers as for `game.block_at`. The sixteen colours of `block_palette` repeat for higher materials, so 17 and 1 share a colour and keep separate IDs. Block edits take effect together in call order when the batch ends. Use `on_start` to build before play or edit as the game runs. A batch can visit up to 4,194,304 cells across all block edits. A blast counts its enclosing box plus 32,768 cells. The grid holds up to 1,024 occupied chunks of 32 cells per side.

Takes:

- `x` (integer): cell across, 0 to 65535
- `y` (integer): cell up, −32768 to 32767
- `z` (integer): cell towards the viewer, 0 to 65535
- `material` (integer): 0 for air or a solid material from 1 to 255

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or an argument is not a whole number in its range; or the tick already queued as many commands as it may; or the batch reports a fault and leaves all blocks unchanged if the world has no block grid or the edits exceed the world's limits.

Added in script API 187.

## `game.dig_voxel(x, y, z)`

Clears one cell of the block grid when the batch ends, just like `game.set_block(x, y, z, 0)`. For a brush on smooth terrain use `game.dig_block`.

Takes:

- `x` (integer): cell across, 0 to 65535
- `y` (integer): cell up, −32768 to 32767
- `z` (integer): cell towards the viewer, 0 to 65535

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or an argument is not a whole number in its range; or the tick already queued as many commands as it may; or the batch reports a fault and leaves all blocks unchanged if the world has no block grid or the edits exceed the world's limits.

Added in script API 187.

## `game.fill_blocks(x0, y0, z0, x1, y1, z1, material)`

Sets a box of cells in the block grid when the batch ends. Give the lowest x, y and z first, then the highest. Both corners count. Fill up to 32768 cells at a time with up to 64 cells along any edge. Use material 0 to clear the box.

Takes:

- `x0` (integer): least x, 0 to 65535
- `y0` (integer): least y, −32768 to 32767
- `z0` (integer): least z, 0 to 65535
- `x1` (integer): greatest x, x0 to 65535
- `y1` (integer): greatest y, y0 to 32767
- `z1` (integer): greatest z, z0 to 65535
- `material` (integer): 0 for air or a solid material from 1 to 255

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or an argument is not a whole number in its range; or a corner is out of order or the box is too large; or the tick already queued as many commands as it may; or the batch reports a fault and leaves all blocks unchanged if the world has no block grid or the edits exceed the world's limits.

Added in script API 187.

## `game.blast_blocks(x, y, z, radius)`

Digs a sphere out of the block grid and throws loose pieces when the batch ends. The sphere starts at the centre of the given cell. Give the radius in whole cells.

Takes:

- `x` (integer): cell across, 0 to 65535
- `y` (integer): cell up, −32768 to 32767
- `z` (integer): cell towards the viewer, 0 to 65535
- `radius` (integer): reach in cells, 1 to 15

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or an argument is not a whole number in its range; or the tick already queued as many commands as it may; or the batch reports a fault and leaves all blocks unchanged if the world has no block grid or the edits exceed the world's limits.

Added in script API 187.

## `game.pour_ground(x, y, z, material, amount)`

Pours loose ground from a place as the batch's calls end: sand off a ledge, snow off a roof, a tipper emptying. It lands on the first floor under the place, piles to its resting angle and runs off what is steeper, slowing, carrying and burying what stands in its way, then comes to rest as new ground. The world's `slides` setting says which ground slides and how: nothing happens in a world that doesn't set `slides`, for ground its `slides` doesn't name, or while the world already runs as many slides as it keeps, and a pour with no floor under it blows away.

Takes:

- `x` (number): the place, across, metres
- `y` (number): the place, up, metres
- `z` (number): the place, towards the viewer, metres
- `material` (text): the ground's terrain material's name, such as `Sand`, `Snow` or `Mud`: not `Air` or `Water`
- `amount` (number): how much: more than 0, up to 4,000 cubic metres

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play, and slides are part of play; or a part of the place or a number is not a number, not finite or too large; or the material is not a terrain material's name, or is `Air` or `Water`; or the amount is not more than 0 and at most 4,000 cubic metres.

Added in script API 151.

## `game.start_slide(x, y, z, radius)`

Shakes the loose ground round a place as the batch's calls end, as a blast shakes it: on the ground within `radius` metres of the place, above or below it, the top layer of every kind of ground the world's `slides` setting names breaks away and runs down every slope steep enough for it to slide on; on gentler ground it stays where it lies. A slide moves in a window 128 of the world's `slide_cell`s a side, so a circle wider than that is cut to the window round its middle. Nothing happens in a world that doesn't set `slides`.

Takes:

- `x` (number): the place, across, metres
- `y` (number): the place, up, metres
- `z` (number): the place, towards the viewer, metres
- `radius` (number): how far round the place: more than 0, up to 60 metres

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play, and slides are part of play; or a part of the place or a number is not a number, not finite or too large; or the radius is not more than 0 and at most 60 metres.

Added in script API 151.

## `game.dig_out(object)`

Frees an object a slide has buried, as the batch's calls end: it is held no longer and stands on top of what covered it. Nothing happens to an object that isn't buried, or in a world that doesn't set `slides`.

Takes:

- `object` (object): the object

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 151.

## `game.buried(object)`

Whether a slide has buried an object, as this batch of scripts began: loose ground covered it deep enough to hold it where it lies, and it stays held until enough of what covers it is dug or cleared away, or `dig_out` frees it. False in a world that doesn't set `slides`.

Takes:

- `object` (object): the object

Returns `buried` (boolean): whether a slide holds it buried.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 151.

## `game.slide_at(x, z)`

The loose ground a slide holds over a place across the world, on the move or just come to rest, as this batch of scripts began: how deep it is, how fast it runs and what it is made of. Where slides cross, it is the deepest. Nil alone where no slide is, and in a world that doesn't set `slides`.

Takes:

- `x` (number): the place, across
- `z` (number): the place, towards the viewer

Returns `depth` (number or nil): how deep the loose ground is there, metres; nothing where no slide is; `speed` (number or nil): how fast it runs, metres a second; 0 once it has come to rest; `material` (text or nil): its terrain material's name.

Stops with an error when it is called outside a hook, while the script loads; or a part of the place or a number is not a number, not finite or too large.

Added in script API 151.
