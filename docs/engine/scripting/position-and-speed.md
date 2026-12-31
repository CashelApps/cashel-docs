---
title: "Position and speed"
description: "These calls read and set where an object is, which way it faces and how fast it moves."
part: "scripting"
slug: "scripting/position-and-speed"
order: 6
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Position and speed

These calls read and set where an object is, which way it faces and how fast it moves. They also find a walking route from one place to another. Use them to move things yourself, to teleport a player or to plan a path for a character.

## `game.position(object)`

Where an object is.

Takes:

- `object` (object): the object

Returns `x` (number): across; `y` (number): up.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

## `game.set_position(object, x, y)`

Moves an object at once. A moving body glides there over the next physics step; any other body jumps there. Positions are kept to the engine's 32-bit precision.

Takes:

- `object` (object): the object
- `x` (number): across
- `y` (number): up

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or a coordinate is not a finite number.

## `game.velocity(object)`

How fast an object's body moves, in units a second; 0, 0 for an object without a body.

Takes:

- `object` (object): the object

Returns `x` (number): across; `y` (number): up.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

## `game.set_velocity(object, x, y)`

Sets how fast a dynamic body moves, in units a second. From API 185, in Luau, a copy this call made with `spawn` or `spawn_xyz` takes it too, as the speed it enters play with, when its kind's body is dynamic, whatever the call sets with `set_anchored`.

Takes:

- `object` (object): the object
- `x` (number): across
- `y` (number): up

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no dynamic body; or a speed is not a finite number; or the tick already set 4,096 things on copies, the most it can.

## `game.position_xyz(object)`

Where an object is in 3D, in the terms the game keeps it in: the world's, except for a plain child (one of the scene's own objects held by another, with no body, behaviour or bone to hang on of its own, and not a part, wheel or seat riding its holder; a copy made in play is never one), which keeps where it sits in its holder. From API 176 `world_position_xyz` is always the world's. A 2D game's objects are flat: their height is 0.

Takes:

- `object` (object): the object

Returns `x` (number): across; `y` (number): up; `z` (number): towards the viewer.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 3.

## `game.set_position_xyz(object, x, y, z)`

Moves an object at once in 3D, the way `set_position` does, in the terms `position_xyz` reads: its holder's for a plain child. From API 176 `set_world_position_xyz` takes a place in the world. A flat object keeps only `x` and `y`. A walking character (one `character.move` moves) is put exactly there, and its own walk and fall that tick are lost, so moving one there each tick holds it in the air: steer one with `set_velocity_xyz` instead, which keeps its fall.

Takes:

- `object` (object): the object
- `x` (number): across
- `y` (number): up
- `z` (number): towards the viewer

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or a coordinate is not a finite number.

Added in script API 3.

## `game.velocity_xyz(object)`

How fast an object moves in 3D, in units a second: its body's speed, or from API 186 a walking character's (one `character.move` moves), the speed it keeps in `character.vx`, `character.vy` and `character.vz` in millimetres a second, read in metres a second (1.5 where `character.vx` holds 1500). 0, 0, 0 for an object with neither.

Takes:

- `object` (object): the object

Returns `x` (number): across; `y` (number): up; `z` (number): towards the viewer.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 3.

## `game.set_velocity_xyz(object, x, y, z)`

Sets how fast a dynamic body moves in 3D, in units a second. A flat object keeps only `x` and `y`. From API 185, in Luau, a copy this call made with `spawn` or `spawn_xyz` takes it too, as the speed it enters play with, when its kind's body is dynamic, whatever the call sets with `set_anchored`. From API 186 it also sets a walking character's speed (one `character.move` moves), in metres a second, kept as millimetres a second in its `character.vx`, `character.vy` and `character.vz`; it walks and falls on from there. To steer one as it falls, set `x` and `z` each tick and pass back the `y` that `velocity_xyz` reads. One sitting in a seat is refused: the seat moves it.

Takes:

- `object` (object): the object
- `x` (number): across
- `y` (number): up
- `z` (number): towards the viewer

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no dynamic body; or a speed is not a finite number; or the tick already set 4,096 things on copies, the most it can; or the object is a walking character sitting in a seat.

Added in script API 3.

## `game.rotation(object)`

How an object is turned, as a unit quaternion, in the terms the game keeps it in, as `position_xyz` is: in its holder for a plain child. From API 176 `world_rotation` is always the world's. A flat object reads 0, 0, 0, 1.

Takes:

- `object` (object): the object

Returns `x` (number): the quaternion's x; `y` (number): the quaternion's y; `z` (number): the quaternion's z; `w` (number): the quaternion's w.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 3.

## `game.set_rotation(object, x, y, z, w)`

Turns an object at once, given a quaternion; it is scaled to unit length and kept to the engine's 32-bit precision. The turn is in the terms `rotation` reads: its holder's for a plain child, and from API 176 `set_world_rotation` takes a turn in the world. A flat object doesn't turn this way. From API 185, in Luau, a copy this call made with `spawn` or `spawn_xyz` takes it too, as the turn it enters play with.

Takes:

- `object` (object): the object
- `x` (number): the quaternion's x
- `y` (number): the quaternion's y
- `z` (number): the quaternion's z
- `w` (number): the quaternion's w

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or a part is not a finite number; or the rotation is all zeros; or the tick already set 4,096 things on copies, the most it can.

Added in script API 3.

## `game.world_position_xyz(object)`

Where an object is in the world, through every object holding it, as it is drawn. `position_xyz` reads the place the game keeps, which for a plain child (one held by another object, with no body or behaviour of its own) is where it sits in its holder: its position there, grown by its holder's size, turned by its holder's turn and moved to its holder's place, each holder in turn. For any other object the two are the same. A holder this batch moved counts where it was moved to. The object and each holder read cost a little of the call's work.

Takes:

- `object` (object): the object

Returns `x` (number): across, in the world; `y` (number): up, in the world; `z` (number): towards the viewer, in the world.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object sits inside more than 1,024 others.

Added in script API 176.

## `game.world_rotation(object)`

How an object is turned in the world, through every object holding it, as a unit quaternion: `rotation` turned by each holder's turn for a plain child, and `rotation` itself for any other object.

Takes:

- `object` (object): the object

Returns `x` (number): the quaternion's x; `y` (number): the quaternion's y; `z` (number): the quaternion's z; `w` (number): the quaternion's w.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object sits inside more than 1,024 others.

Added in script API 176.

## `game.set_world_position_xyz(object, x, y, z)`

Moves an object at once to a place in the world, the way `set_position_xyz` does: for a plain child the place is turned into its holder's terms first, so it is drawn there and keeps moving with its holder after. An axis its holder has no size on keeps what it had. A flat object keeps only `x` and `y`.

Takes:

- `object` (object): the object
- `x` (number): across, in the world
- `y` (number): up, in the world
- `z` (number): towards the viewer, in the world

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or a coordinate is not a finite number; or the object sits inside more than 1,024 others; or that place is too far out for the object's holder to keep.

Added in script API 176.

## `game.set_world_rotation(object, x, y, z, w)`

Turns an object at once to a turn in the world, given a quaternion, the way `set_rotation` does: for a plain child the turn is undone by its holders' turns first. A flat object doesn't turn this way.

Takes:

- `object` (object): the object
- `x` (number): the quaternion's x
- `y` (number): the quaternion's y
- `z` (number): the quaternion's z
- `w` (number): the quaternion's w

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or a part is not a finite number; or the rotation is all zeros; or the object sits inside more than 1,024 others.

Added in script API 176.

## `game.find_path(x, y, z, tx, ty, tz, [radius])`

The way from one point to another on the level's walking map, round walls, up small steps and through gaps the walker fits: `"found"` and the corners to walk to in turn, ending at the goal; `"closest"` and the way to the nearest point it can reach; `"too_far"` and the way as far as it got, perhaps no points, when the search stopped before it could tell: the goal is further than one search looks, the way has more than 256 corners, or the call's work ran short; `"none"` and no points when no floor is near the start or goal; or `"no_map"` and just the goal when the level has no walking map there (a flat game, a level the Studio hasn't made one for, or a start or goal off the part of a big scene its map covers), so the walker goes straight. Points are where a walker's feet go. A start a little off the map first steps onto its nearest floor point before its first corner. The Studio makes maps for the objects whose scripts find paths. Each search is paid for from the call's work by how far it looked, so a short way costs about as much as 4 ray casts and the longest about 170.

Takes:

- `x` (number): the start, across
- `y` (number): the start, up
- `z` (number): the start, towards the viewer
- `tx` (number): the goal, across
- `ty` (number): the goal, up
- `tz` (number): the goal, towards the viewer
- `radius` (number, optional): half the walker's width, so the way found fits a walker its size; 0.4 when left out

Returns `status` (text): `"found"`, `"closest"`, `"too_far"`, `"none"` or `"no_map"`; `points` (points): the corners to walk to in turn, at most 256.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite, a point is too large for the engine, or the radius is negative; or the scripts asked for more than 256 paths in one batch of scripts.

Added in script API 9.

## `game.find_path_with(x, y, z, tx, ty, tz, costs, [radius])`

`find_path`'s way for a walker to whom each kind of floor costs its own: a metre on a floor costing 3 counts as three, so the walker goes up to three metres round on floor costing 1 to save one across it, and a `closed` floor is crossed only where there is no other way. The costs are written as an object's `walk_costs` setting is: a ready-made set first, if wanted (`even`, `pedestrian`, `hiker` or `wildlife`), then floors and their costs, such as `"pedestrian, grass 4"` or `"road closed, crossing 1"`; a floor not named keeps the set's cost, or 1. The floors are `ground`, `grass`, `rough`, `trail`, `path`, `pavement`, `road`, `crossing` and `water`, as the walking map names them (each object's `walk_floor`). It answers as `find_path` does, is paid for the same way and counts towards the same 256 paths.

Takes:

- `x` (number): the start, across
- `y` (number): the start, up
- `z` (number): the start, towards the viewer
- `tx` (number): the goal, across
- `ty` (number): the goal, up
- `tz` (number): the goal, towards the viewer
- `costs` (text): what each floor costs the walker, at most 512 bytes, such as `"pedestrian"` or `"road closed, grass 2"`
- `radius` (number, optional): half the walker's width, so the way found fits a walker its size; 0.4 when left out

Returns `status` (text): `"found"`, `"closest"`, `"too_far"`, `"none"` or `"no_map"`; `points` (points): the corners to walk to in turn, at most 256.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite, a point is too large for the engine, or the radius is negative; or the costs are not text, longer than 512 bytes, name a floor or set there isn't, or give a cost that isn't a number above 0 or `closed`; or the scripts asked for more than 256 paths in one batch of scripts.

Added in script API 76.

## `game.find_path_for(x, y, z, tx, ty, tz, walker, [costs])`

`find_path`'s way for a walker described in words: how wide and tall it is, and whether it jumps gaps and ledges or climbs ladders. `walker` is a list such as `"radius 0.4, height 1.8, jump, climb"`; each item may be left out. `radius` is half its width (0.4 when left out) and `height` keeps it out from under whatever it would hit its head on, where the scene has a walking map for walkers that tall: the Studio makes one for each height written as a number in the game's scripts and modules, up to four sizes of walker a scene, and any other goes by the nearest there is. `jump` lets it go where only a jump leads: up onto a crate, across a gap or down off a ledge, at most 1.2 m up and 3 m across on the level, or as `jump 2 5` says (2 up, 5 across), landing at most 8 m down. `climb` lets it take ladders. `jump_cost` and `climb_cost` are what a metre jumped or climbed counts as, 1 when left out. A place it can walk to it walks to; it jumps or climbs where no walk goes. It answers as `find_path` does, with how to get to each point from the one before in `ways`: `"walk"`, `"jump"` or `"climb"`. Have a character jump with `game.jump` as it sets off for a `"jump"` point, and walk it into the ladder for a `"climb"` one. It is paid for as `find_path` is and counts towards the same 256 paths.

Takes:

- `x` (number): the start, across
- `y` (number): the start, up
- `z` (number): the start, towards the viewer
- `tx` (number): the goal, across
- `ty` (number): the goal, up
- `tz` (number): the goal, towards the viewer
- `walker` (text): what the walker is like, at most 256 bytes, such as `"height 2.4"` or `"jump, climb"`
- `costs` (text, optional): what each floor costs the walker, as `find_path_with` takes it; every floor alike when left out

Returns `status` (text): `"found"`, `"closest"`, `"too_far"`, `"none"` or `"no_map"`; `points` (points): the corners to go to in turn, at most 256; `ways` (values): how to get to each of `points`: `"walk"`, `"jump"` or `"climb"`.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite or a point is too large for the engine; or the walker is not text, longer than 256 bytes, names something a walker doesn't have, or gives a size, a jump or a cost out of its range; or the costs are not text, longer than 512 bytes, name a floor or set there isn't, or give a cost that isn't a number above 0 or `closed`; or the scripts asked for more than 256 paths in one batch of scripts.

Added in script API 214.
