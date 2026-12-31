---
title: "Pushing and joining bodies"
description: "These calls push and spin bodies, anchor them in place, change their weight and gravity, and join them together."
part: "scripting"
slug: "scripting/pushing-and-joining-bodies"
order: 20
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Pushing and joining bodies

These calls push and spin bodies, anchor them in place, change their weight and gravity, and join them together. A joint links two bodies, like a hinge on a door or a rope between two posts. Use them for things that should move by physics, not by a script setting their position.

## `game.push(object, x, y, z)`

Pushes a body through its middle as the tick's physics steps, as Roblox's `ApplyImpulse`: kilogram metres a second (newton seconds) along each world axis, so a heavier body moves less. A flat object moves only along x and y. Pushing by nothing does nothing. `part:ApplyImpulse` calls it.

Takes:

- `object` (object): the object
- `x` (number): the push across
- `y` (number): the push up
- `z` (number): the push towards the viewer

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no physics body, or the game itself moves it: a character, a vehicle or its rider, something carried or on a path, the ground or a break; or the object is anchored, so physics holds it where it is; or a part of the push is not a finite number from -1,000,000 to 1,000,000; or the scripts already pushed bodies 1,024 times this tick.

Added in script API 48.

## `game.push_at(object, x, y, z, at_x, at_y, at_z)`

The same push at a point in the world, metres, as Roblox's `ApplyImpulseAtPosition`: away from the body's middle it turns the body too, as a kick to a crate's corner does. `part:ApplyImpulseAtPosition` calls it.

Takes:

- `object` (object): the object
- `x` (number): the push across
- `y` (number): the push up
- `z` (number): the push towards the viewer
- `at_x` (number): where, across
- `at_y` (number): where, up
- `at_z` (number): where, towards the viewer

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no physics body, or the game itself moves it: a character, a vehicle or its rider, something carried or on a path, the ground or a break; or the object is anchored, so physics holds it where it is; or a part of the push is not a finite number from -1,000,000 to 1,000,000, or of the point from -10,000,000 to 10,000,000; or the scripts already pushed bodies 1,024 times this tick.

Added in script API 48.

## `game.push_spin(object, x, y, z)`

Turns a body about each world axis through its middle as the tick's physics steps, kilogram square metres a second, as Roblox's `ApplyAngularImpulse`. A flat object turns only about z. `part:ApplyAngularImpulse` calls it.

Takes:

- `object` (object): the object
- `x` (number): the turn about x
- `y` (number): the turn about y
- `z` (number): the turn about z

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no physics body, or the game itself moves it: a character, a vehicle or its rider, something carried or on a path, the ground or a break; or the object is anchored, so physics holds it where it is; or a part of the turn is not a finite number from -1,000,000 to 1,000,000; or the scripts already pushed bodies 1,024 times this tick.

Added in script API 48.

## `game.drag(object, x, y, z, [stiffness], [strength], [at_x], [at_y], [at_z])`

Drags a body by a point towards a target, as a hand, a pointer or an AI pulls a loose thing across the floor, knocks over a stack or swings a door open by its handle. It pulls, as if on a spring, the point `at` (a world point, as the body stands now, such as where a ray hit it; its centre of mass when left out) towards `x, y, z`, and nothing holds how it turns, so a hinged door turns about its hinge. `stiffness` is newtons a metre for each kilogram held (400 when left out, so light and heavy things follow as quickly) and `strength` the most it pulls with, newtons (400 when left out, about one hand's), which a heavy thing outweighs. Call it each tick with the new target: while it drags, the point held stays where it was first taken. A flat object moves only along x and y. It counts as a push. Let go with `let_go`.

Takes:

- `object` (object): the object
- `x` (number): the target, across
- `y` (number): the target, up
- `z` (number): the target, towards the viewer
- `stiffness` (number, optional): newtons a metre for each kilogram held, 0 to 10,000
- `strength` (number, optional): the most it pulls with, newtons, 0 to 1,000,000
- `at_x` (number, optional): the point held, across
- `at_y` (number, optional): the point held, up
- `at_z` (number, optional): the point held, towards the viewer

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no physics body, or the game itself moves it: a character, a vehicle or its rider, something carried or on a path, the ground or a break; or the object is anchored, so physics holds it where it is; or a part of the target or the point is not a finite number from -10,000,000 to 10,000,000, the stiffness not from 0 to 10,000 or the strength not from 0 to 1,000,000; or the scripts already pushed bodies 1,024 times this tick.

Added in script API 118.

## `game.let_go(object)`

Lets go of what `drag` drags: the spring goes as the next step starts, and the body keeps the speed it had. It lets go of a body the game has taken since, such as one a pack carries, too. Nothing happens when nothing drags it. It counts as a push.

Takes:

- `object` (object): the object

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no physics body, or the game itself moves it: a character, a vehicle or its rider, something carried or on a path, the ground or a break; or the scripts already pushed bodies 1,024 times this tick.

Added in script API 118.

## `game.make_soft(object, kind, [settings], [holders], [points], [links], [faces])`

Makes an object soft as the tick's physics steps: a `rope`, a `cloth`, a `jelly` or a `balloon` of points the physics moves, joined by links that stretch, bend and may tear, as its `soft` setting makes one. Left with no points, it is made in the shape of the object's own body: a rope along its longest side, a cloth across its two longest, a jelly through it and a balloon over it. Its own shape is `points`, each point's three numbers in turn (a Luau script may hand a list of Vector3s), where each is in the world, with `links` between pairs of them and `faces`, threes of them a surface goes through, each by its number from 1; a jelly fills its body's shape and takes none. `settings` are what the `soft` setting's own are: `detail` (metres between points, 0.005 to 100), `stiffness`, `bend` and `damping` (0 to 1), `air` (how full a balloon is, 0.2 to 3), `tear` (how far a link stretches before it tears, a part of its length, 0.01 to 10), `strength` (the pull a link tears at, newtons, 0.01 to 100,000,000) and `self` (its points meet each other); each one left out is its `soft` setting's, or the engine's. `holders` are up to 8 other objects whose bodies hold the points inside them, as `soft_holds` does; left out, its `soft_holds`'. The object keeps its handle, its values and its script, and an object already soft is made again with the new settings. It is soft from the next tick, when `soft_points` reads it. A make the engine can't carry out (a shape of more than 1,024 points, more than 4,096 in the world, or a body with no solid shape) stops the script in the next tick's words, and the object stays solid. A flat object's points move along x and y. It counts as 64 of the 1,024 pushes a tick may make, as it makes the object's whole soft self again. A lasting save keeps no script's make: loaded, the object is as its `soft` setting makes it, so make it soft again as the game starts.

Takes:

- `object` (object): the object
- `kind` (text): `"rope"`, `"cloth"`, `"jelly"` or `"balloon"`
- `settings` (settings, optional): its settings: a table of them, or the same as JSON text
- `holders` (objects, optional): up to 8 other objects that hold its points inside them
- `points` (numbers, optional): its own points' three numbers in turn, metres, up to 1,024 points
- `links` (numbers, optional): pairs of its points, each by its number from 1, up to 4,096 links
- `faces` (numbers, optional): threes of its points, each by its number from 1, up to 2,048 faces

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no physics body, or the game itself moves it: a character, a vehicle or its rider, something carried or on a path, the ground or a break; or the object is anchored, so physics holds it where it is; or the kind is not `rope`, `cloth`, `jelly` or `balloon`; or the settings are not a table or text, are longer than 1,024 bytes or not a JSON object, or a setting is unknown, of the wrong type or out of its range; or a holder is not an object, is the object itself, is named twice, or there are more than 8; or the points, links or faces are not lists of numbers, are too many, name a point that is not there or the same point twice, give a link or face twice (either way round), or a part of a point is not a finite number from -10,000,000 to 10,000,000; or a jelly is given points, points are given with no links or faces, links or faces with no points, or fewer than two points; or the scripts already pushed bodies more than 960 times this tick, leaving no room for a make's 64.

Added in script API 181.

## `game.make_solid(object)`

Makes a soft object solid again as the tick's physics steps: its body comes back where the soft shape carried it, moving at its points' mean speed, and every point a holder held is let go of. An object soft by its `soft` setting stays solid until a script makes it soft again or its setting changes. Nothing happens to an object that is not soft. It counts as a push.

Takes:

- `object` (object): the object

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no physics body, or the game itself moves it: a character, a vehicle or its rider, something carried or on a path, the ground or a break; or the scripts already pushed bodies 1,024 times this tick.

Added in script API 181.

## `game.soft_points(object)`

A soft object's points as the last physics step left them: where each is and how fast it moves, in the order `push_soft`, `hold_soft_point` and `let_go_soft_point` number them from 1, every piece a tear made in turn. Read it in `on_after_step` for this tick's step.

Takes:

- `object` (object): the soft object

Returns `points` (points): where each point is, metres; `speeds` (points): how fast each moves, metres a second.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not soft: make it soft with `make_soft` or its `soft` setting, and read it from the next tick.

Added in script API 181.

## `game.push_soft(object, point, x, y, z)`

Changes the speed of one point of a soft object as the next physics step takes it, as a hit, a gust or a tug moves one place of a rope or a cloth: the point by its number from 1, as `soft_points` lists it, and the change of speed, metres a second, up to 1,000 each way. A flat object's z is ignored. It counts as a push.

Takes:

- `object` (object): the soft object
- `point` (integer): the point, from 1
- `x` (number): the change of speed, across
- `y` (number): the change of speed, up
- `z` (number): the change of speed, towards the viewer

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not soft: make it soft with `make_soft` or its `soft` setting, and read it from the next tick; or the point is not a whole number from 1 to the object's points, as `soft_points` counts them; or a part of the change of speed is not a finite number from -1,000 to 1,000; or the scripts already pushed bodies 1,024 times this tick.

Added in script API 181.

## `game.push_soft_near(object, x, y, z, reach, push_x, push_y, push_z)`

Changes the speed of every point of a soft object round a place as the next physics step takes them, as a blast, a hand or the wind pushes a cloth: each point within `reach` metres of the place is given the change of speed less the further it is, all of it at the place and none at the reach. A flat object's z is ignored. It counts as a push.

Takes:

- `object` (object): the soft object
- `x` (number): the place, across
- `y` (number): the place, up
- `z` (number): the place, towards the viewer
- `reach` (number): how far it reaches, metres, above 0 to 1,000
- `push_x` (number): the change of speed at the place, across
- `push_y` (number): the change of speed at the place, up
- `push_z` (number): the change of speed at the place, towards the viewer

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not soft: make it soft with `make_soft` or its `soft` setting, and read it from the next tick; or a part of the place is not a finite number from -10,000,000 to 10,000,000, the reach not above 0 to 1,000, or a part of the change of speed not from -1,000 to 1,000; or the scripts already pushed bodies 1,024 times this tick.

Added in script API 181.

## `game.hold_soft_point(object, point, [holder])`

Holds one point of a soft object as the next physics step takes it, as a hand takes the end of a rope or a peg a corner of a cloth: to `holder`'s body, which then carries it and feels its pull, or, with no holder, where the point is. The point by its number from 1, as `soft_points` lists it. It holds until `let_go_soft_point` lets go or the holder goes. It counts as a push.

Takes:

- `object` (object): the soft object
- `point` (integer): the point, from 1
- `holder` (object, optional): the object whose body holds it; where it is when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not soft: make it soft with `make_soft` or its `soft` setting, and read it from the next tick; or the point is not a whole number from 1 to the object's points, as `soft_points` counts them; or the holder is the object itself, or has no physics body; or the scripts already pushed bodies 1,024 times this tick.

Added in script API 181.

## `game.let_go_soft_point(object, point)`

Lets go of one point of a soft object that `hold_soft_point` or a holder holds, as the next physics step takes it: it keeps the speed it had. Nothing happens when nothing holds it. It counts as a push.

Takes:

- `object` (object): the soft object
- `point` (integer): the point, from 1

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not soft: make it soft with `make_soft` or its `soft` setting, and read it from the next tick; or the point is not a whole number from 1 to the object's points, as `soft_points` counts them; or the scripts already pushed bodies 1,024 times this tick.

Added in script API 181.

## `game.cut_soft(object, x1, y1, z1, x2, y2, z2, [reach])`

Cuts a soft object along a line as the next physics step takes it, as a blade, a shot or a claw does: every link that passes within `reach` of the line from one end to the other tears, as a link pulled past its `tear` does, so a cut rope falls in two and a cut cloth opens. `reach` is metres either side of the line, half the object's mean link when left out. Every link it tears counts towards the `soft` state's `tears` and the `soft_tear` event (`on_event`, its note the links torn), which come the next tick. Nothing is cut while the world's soft things hold 4,096 points, as a cut parts points in two. A flat object's z is ignored. It counts as a push.

Takes:

- `object` (object): the soft object
- `x1` (number): one end, across
- `y1` (number): one end, up
- `z1` (number): one end, towards the viewer
- `x2` (number): the other end, across
- `y2` (number): the other end, up
- `z2` (number): the other end, towards the viewer
- `reach` (number, optional): how far either side of the line it cuts, metres, above 0 to 1,000

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not soft: make it soft with `make_soft` or its `soft` setting, and read it from the next tick; or a part of an end is not a finite number from -10,000,000 to 10,000,000, or the reach not above 0 to 1,000; or the scripts already pushed bodies 1,024 times this tick.

Added in script API 181.

## `game.soft_stretch(object)`

How far a soft object's most stretched link is past its own length as the last physics step left it, as a part of that length: 0 when nothing is stretched, 0.5 when one link is half again as long. A game hears a rope about to snap, or a net take a weight, by it; its `tear` setting is the stretch that tears.

Takes:

- `object` (object): the soft object

Returns `stretch` (number): the most stretched link's stretch, a part of its length.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not soft: make it soft with `make_soft` or its `soft` setting, and read it from the next tick.

Added in script API 181.

## `game.spin(object)`

How fast a body turns, radians a second about each world axis, as Roblox's `AssemblyAngularVelocity`, as of the start of this batch of scripts with what this call has set since; 0, 0, 0 for an object with no body.

Takes:

- `object` (object): the object

Returns `x` (number): about x; `y` (number): about y; `z` (number): about z.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 48.

## `game.set_spin(object, x, y, z)`

Sets how fast a body turns, radians a second about each world axis. A flat object turns only about z. Setting `AssemblyAngularVelocity` calls it.

Takes:

- `object` (object): the object
- `x` (number): about x
- `y` (number): about y
- `z` (number): about z

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no physics body, or the game itself moves it: a character, a vehicle or its rider, something carried or on a path, the ground or a break; or the object is anchored, so physics holds it where it is; or a part is not a finite number from -1,000 to 1,000.

Added in script API 48.

## `game.mass(object)`

What a body weighs, kilograms, as Roblox's `GetMass`: its density times its shapes' volume, or its `mass` setting; 0 for an object with no body.

Takes:

- `object` (object): the object

Returns `kilograms` (number): its weight.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 48.

## `game.load_on(object)`

The weight resting on a 3D physics body, in newtons, from the last physics step. Includes stacks above it and shares their weight between supports, under the gravity in play. Excludes the body's own weight. Returns 0 for a flat object or one without a body, and nil when the query cannot finish within its work limit. Use for scales and pressure plates; nil is an unknown load, never an empty plate.

Takes:

- `object` (object): the support to weigh

Returns `newtons` (number or nil): the supported weight, or nil when out of query work.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 99.

## `game.anchored(object)`

Whether physics leaves an object where it is, as Roblox's `Anchored`: true for an anchored or fixed body, a body the game itself moves, and an object with no body.

Takes:

- `object` (object): the object

Returns `anchored` (boolean): whether it holds still.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 48.

## `game.set_anchored(object, anchored)`

Anchors a 3D object's own body, so physics holds it where it is, or lets it go to fall and be pushed, as Roblox's `Anchored`. A copy this call made may be given it before it enters play. A body whose shapes can't fall, a mesh or a terrain, stays anchored. It is saved with the game and comes back with a rollback.

Takes:

- `object` (body): the object, or a copy this call made
- `anchored` (boolean): true to hold it still

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the copy is not one this call made with `spawn` or `spawn_xyz`; or the object is flat, has no 3D physics body of its own, or is moved by the game itself; or the copy's kind has no 3D body; or the body's shapes can't fall: a mesh or a terrain stays anchored; or the tick already set 4,096 things on copies, the most it can.

Added in script API 48.

## `game.collides(object)`

Whether an object's body collides with other bodies, as Roblox's `CanCollide`; false for an object with no body.

Takes:

- `object` (object): the object

Returns `collides` (boolean): whether it is solid.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 48.

## `game.set_collides(object, collides)`

Whether a 3D object's own body collides with other bodies, as Roblox's `CanCollide`: one that doesn't passes through them, still touching them for `on_touch`. A copy this call made may be given it before it enters play.

Takes:

- `object` (body): the object, or a copy this call made
- `collides` (boolean): true for solid

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the copy is not one this call made with `spawn` or `spawn_xyz`; or the object is flat, has no 3D physics body of its own, or is moved by the game itself; or the copy's kind has no 3D body; or the tick already set 4,096 things on copies, the most it can.

Added in script API 48.

## `game.add_collision_group(name)`

Adds a collision group: a named set of bodies, as Roblox's `PhysicsService:RegisterCollisionGroup`. It bumps into every group, itself among them, until `set_groups_collide` says otherwise, and `set_collision_group` puts an object in it. Every body starts in the group `Default`. A game has at most 31 groups, `Default` among them. They are saved with the game and come back with a rollback, and a game that adds none pays nothing for them.

Takes:

- `name` (text): its name, such as `Players`; capitals count

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or a name is not 1 to 32 letters, digits, spaces or signs, or has a space first or last; or a group of that name is there already; or the game has 31 collision groups already.

Added in script API 257.

## `game.remove_collision_group(name)`

Removes a collision group; its bodies go back to `Default`. Roblox's `PhysicsService:UnregisterCollisionGroup`.

Takes:

- `name` (text): the group, but not `Default`

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or a name is not 1 to 32 letters, digits, spaces or signs, or has a space first or last; or there is no collision group of that name (see `add_collision_group`); or the `Default` group can't be removed.

Added in script API 257.

## `game.rename_collision_group(from, to)`

Gives a collision group another name; its bodies stay in it. Roblox's `PhysicsService:RenameCollisionGroup`.

Takes:

- `from` (text): the group, but not `Default`
- `to` (text): its new name

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or a name is not 1 to 32 letters, digits, spaces or signs, or has a space first or last; or there is no collision group of that name (see `add_collision_group`); or a group of the new name is there already; or the `Default` group can't be renamed.

Added in script API 257.

## `game.set_groups_collide(a, b, collide)`

Whether the bodies of two collision groups bump into each other, as Roblox's `PhysicsService:CollisionGroupSetCollidable`. Groups set apart pass through each other and don't touch, so `on_touch` stays quiet between them; the same group twice says it of the group's own bodies, such as teammates. The far ground, roads and buildings a lot makes are met by every group.

Takes:

- `a` (text): a group
- `b` (text): another, or the same one
- `collide` (boolean): false to pass through each other

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or a name is not 1 to 32 letters, digits, spaces or signs, or has a space first or last; or there is no collision group of that name (see `add_collision_group`).

Added in script API 257.

## `game.groups_collide(a, b)`

Whether the bodies of two collision groups bump into each other, as Roblox's `PhysicsService:CollisionGroupsAreCollidable`.

Takes:

- `a` (text): a group
- `b` (text): another, or the same one

Returns `collide` (boolean): whether they do.

Stops with an error when it is called outside a hook, while the script loads; or a name is not 1 to 32 letters, digits, spaces or signs, or has a space first or last; or there is no collision group of that name (see `add_collision_group`).

Added in script API 257.

## `game.collision_groups()`

The game's collision groups, `Default` first, and a mask for each: bit `i` of a mask, counted from 0, says the group bumps into the list's `i`-th. `Default` alone in a game that made none.

Returns `names` (values): the groups' names; `masks` (numbers): which groups each bumps into.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 257.

## `game.collision_group(object)`

The collision group an object's body is in, as Roblox's `part.CollisionGroup`; `Default` until a script puts it in another, and for an object with no body.

Takes:

- `object` (object): the object

Returns `group` (text): the group's name.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 257.

## `game.set_collision_group(object, group)`

Puts a 3D object's own body in a collision group, as setting Roblox's `part.CollisionGroup`: it bumps only into what the group does. A copy this call made may be given it before it enters play.

Takes:

- `object` (body): the object, or a copy this call made
- `group` (text): a group `add_collision_group` added, or `Default`

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the copy is not one this call made with `spawn` or `spawn_xyz`; or the object is flat, has no 3D physics body of its own, or is moved by the game itself; or the copy's kind has no 3D body; or a name is not 1 to 32 letters, digits, spaces or signs, or has a space first or last; or there is no collision group of that name (see `add_collision_group`); or the tick already set 4,096 things on copies, the most it can.

Added in script API 257.

## `game.physical_properties(object)`

What an object's body is made of, as Roblox's `CustomPhysicalProperties`: its density, kilograms a cubic metre (water is 1,000), how much it grips, and how much it bounces; nil for an object with no body.

Takes:

- `object` (object): the object

Returns `density` (number or nil): kilograms a cubic metre; `friction` (number or nil): 0 for ice to 10; `elasticity` (number or nil): 0 for no bounce to 1.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 48.

## `game.set_physical_properties(object, [density], [friction], [elasticity])`

What a 3D object's own body is made of, as Roblox's `CustomPhysicalProperties`: a new density changes its weight, unless the scene sets its `mass`. One left out stays as it is; a copy this call made is given all three before it enters play.

Takes:

- `object` (body): the object, or a copy this call made
- `density` (number, optional): kilograms a cubic metre, from 0.1 to 100,000
- `friction` (number, optional): how much it grips, from 0 to 10
- `elasticity` (number, optional): how much it bounces, from 0 to 1

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the copy is not one this call made with `spawn` or `spawn_xyz`; or the object is flat, has no 3D physics body of its own, or is moved by the game itself; or the copy's kind has no 3D body; or a number is not finite or not in its range; or the density changes and the body's weight is fixed: it has a `mass` setting, or no solid shape to weigh; or a copy is not given all three; or the tick already set 4,096 things on copies, the most it can.

Added in script API 48.

## `game.massless(object)`

Whether an object's body adds no weight to what it is joined to, as Roblox's `Massless`; false for an object with no body.

Takes:

- `object` (object): the object

Returns `massless` (boolean): whether it weighs nothing joined.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 48.

## `game.set_massless(object, massless)`

Whether a 3D object's own body adds no weight to what it is joined to, as Roblox's `Massless`: a hat on a cart, or a sail on a raft. Alone, or anchored, it weighs what it weighs. A copy this call made may be given it before it enters play.

Takes:

- `object` (body): the object, or a copy this call made
- `massless` (boolean): true to add no weight

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the copy is not one this call made with `spawn` or `spawn_xyz`; or the object is flat, has no 3D physics body of its own, or is moved by the game itself; or the copy's kind has no 3D body; or the tick already set 4,096 things on copies, the most it can.

Added in script API 48.

## `game.gravity()`

The world's gravity, metres a second squared along each axis: the world's `gravity` setting until a script changes it. `workspace.Gravity` reads how hard it pulls down. From API 215, on a planet, where everything falls towards its middle (`gravity_towards`), it is straight down as hard as at the surface: what someone standing there feels.

Returns `x` (number): along x; `y` (number): up: negative pulls down; `z` (number): along z.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 48.

## `game.gravity_at(x, y, z)`

The gravity at a place, metres a second squared along each axis: towards a planet's middle and weaker the higher it is where everything falls towards a point, and `gravity`'s own numbers everywhere else. The way opposite it is the way up there.

Takes:

- `x` (number): the place, across, metres
- `y` (number): the place, up, metres
- `z` (number): the place, along, metres

Returns `x` (number): along x; `y` (number): along y; `z` (number): along z.

Stops with an error when it is called outside a hook, while the script loads; or a part of the place is not a finite number a place can hold.

Added in script API 215.

## `game.gravity_towards()`

The point everything falls towards, as a planet's or a moon's middle, and how far from it the ground is; nil where gravity pulls the same way everywhere.

Returns `x` (number or nil): the point, across, metres, or nil; `y` (number or nil): the point, up, metres; `z` (number or nil): the point, along, metres; `surface` (number or nil): how far from the point the pull is at its full strength, metres; 0 for a pull as strong at any distance.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 215.

## `game.set_gravity_towards(x, y, z, strength, [surface])`

Has everything in the region in play fall towards a point, as on a planet or a moon: people, cars, animals of the game's scripts and loose things stand, walk and drive all the way round it, each with its own way up, and cameras that follow them turn with it. With a `surface` the pull is `strength` that far from the point, weaker higher up as a real planet's is, and fades to nothing towards the middle; without one it is as strong at any distance. `set_gravity` puts back a pull the same everywhere. Water, roads, hill ground from `terrain`, and people and cars the engine drives stay for level worlds. It is saved with the game and comes back with a rollback.

Takes:

- `x` (number): the point, across, metres
- `y` (number): the point, up, metres
- `z` (number): the point, along, metres
- `strength` (number): how hard it pulls, metres a second squared, 0 to 1,000
- `surface` (number, optional): how far from the point the ground is, metres; left out or 0 for a pull as strong at any distance

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the game is flat; or a part of the point is not a finite number within 10,000 kilometres; or the strength is not a finite number from 0 to 1,000; or the surface is not a finite number from 0 to 10,000 kilometres.

Added in script API 215.

## `game.set_gravity(x, y, z)`

Sets the world's gravity, metres a second squared along each axis, as Roblox's `workspace.Gravity`: (0, -1.6, 0) for the Moon, (0, 0, 0) for space. Bodies, cars, what floats or catches the wind, and what breaks and its rubble follow it from the next physics step; a character feels its up and down part, and particles keep their own pull. It is saved with the game and comes back with a rollback. A flat game uses only x and y. From API 215, on a planet it puts back a pull the same everywhere (`set_gravity_towards` sets one towards a point).

Takes:

- `x` (number): along x
- `y` (number): up: negative pulls down
- `z` (number): along z

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or a part is not a finite number from -1,000 to 1,000.

Added in script API 48.

## `game.join(kind, a, b, [x], [y], [z], [axis_x], [axis_y], [axis_z], [other_x], [other_y], [other_z])`

Joins two bodies, as Roblox's constraints: `"weld"` holds them fast; `"hinge"` lets them turn about the axis, like a door; `"ball"` every way about the point, like a shoulder; `"slider"` slide along the axis, like a drawer; `"rope"` keeps the points no farther apart than they are now; `"spring"` pulls them back towards how far apart they are now. The point and the axis are in the first body's own space, metres; the other point, in the second's, is where the joint holds it, and when it is left out the second is held where it stands. Either body may be a copy this call made. The joint comes into play as the tick ends, is saved with the game and comes back with a rollback, and goes when either body leaves play. A spring starts with a stiffness of 100 and a damping of 5. From API 257 it joins two flat bodies too, and every other joint function works on that joint: only x and y count, a hinge turns in the plane, counterclockwise as angles grow, and needs no axis, and a hinge does a ball's job, so `"ball"` is refused.

Takes:

- `kind` (text): `weld`, `hinge`, `ball`, `slider`, `rope` or `spring`
- `a` (body): the first body, or a copy this call made
- `b` (body): the second body, or a copy this call made
- `x` (number, optional): the point across, 0 when left out
- `y` (number, optional): the point up
- `z` (number, optional): the point towards the viewer
- `axis_x` (number, optional): the axis across, 1 when left out
- `axis_y` (number, optional): the axis up, 0 when left out
- `axis_z` (number, optional): the axis towards the viewer
- `other_x` (number, optional): the other point across
- `other_y` (number, optional): the other point up
- `other_z` (number, optional): the other point towards the viewer

Returns `id` (number): the joint's id, a whole number.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the copy is not one this call made with `spawn` or `spawn_xyz`; or the kind is not one of the six; or a body has no physics body, or is the other body, or one is flat and the other 3D; or the kind is `ball` and the bodies are flat; or a number is not finite or past 10,000 either way, or the axis has no direction; or the scripts already made, removed or changed joints 512 times this tick (4,096 in the start-up step); or the game has made all the joints it can.

Added in script API 48.

## `game.unjoin(id)`

Removes a joint as the tick ends, as Roblox's `Destroy`; one already gone changes nothing. A joint from the scene comes back only with a rollback to before it went.

Takes:

- `id` (number): the joint

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a joint in play or one a script made with `join`; or the scripts already made, removed or changed joints 512 times this tick (4,096 in the start-up step).

Added in script API 48.

## `game.joints(object)`

The joints in play that hold an object, in id order, as of the start of this batch of scripts: the scene's and the scripts'. `part:GetJoints` reads them.

Takes:

- `object` (object): the object

Returns `ids` (any): a list of joint ids.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 48.

## `game.joint(id)`

A joint in play, as of the start of this batch of scripts, or nil: its kind, the two objects it holds, whether it is on, and what it reads now: a hinge's angle in degrees, a slider's place in metres, how far apart a rope's or a spring's points are, and 0 for a weld or a ball.

Takes:

- `id` (number): the joint

Returns `kind` (text or nil): `weld`, `hinge`, `ball`, `slider`, `rope` or `spring`; `a` (object or nil): the first body; `b` (object or nil): the second body; `enabled` (boolean or nil): whether it holds; `current` (number or nil): what it reads now.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a number.

Added in script API 48.

## `game.joint_settings(id)`

A joint's settings, or nil for one not in play: a hinge's limits in degrees or a slider's in metres (nil while it is free), a rope's or a spring's length in metres, and a spring's stiffness and damping. What a kind doesn't have is nil.

Takes:

- `id` (number): the joint

Returns `lower` (number or nil): the lower limit; `upper` (number or nil): the upper limit; `length` (number or nil): the length; `stiffness` (number or nil): newtons a metre; `damping` (number or nil): newton seconds a metre.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a number.

Added in script API 48.

## `game.joint_points(id)`

Where a joint in play holds its bodies, or nil: the point and the axis in the first body's own space, then the point in the second's, metres.

Takes:

- `id` (number): the joint

Returns `x` (number or nil): the point across; `y` (number or nil): the point up; `z` (number or nil): the point towards the viewer; `axis_x` (number or nil): the axis across; `axis_y` (number or nil): the axis up; `axis_z` (number or nil): the axis towards the viewer; `other_x` (number or nil): the other point across; `other_y` (number or nil): the other point up; `other_z` (number or nil): the other point towards the viewer.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a number.

Added in script API 48.

## `game.set_joint_enabled(id, enabled)`

Turns a joint off, so it holds nothing, or on again, as the tick ends, as Roblox's `Enabled`.

Takes:

- `id` (number): the joint
- `enabled` (boolean): true to hold

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a joint in play or one a script made with `join`; or the scripts already made, removed or changed joints 512 times this tick (4,096 in the start-up step).

Added in script API 48.

## `game.set_joint_limits(id, [lower], [upper])`

How far a hinge may turn, degrees, or a slider slide, metres, from where it was made, as the tick ends, as Roblox's `LimitsEnabled` with `LowerAngle` and `UpperAngle` or `LowerLimit` and `UpperLimit`. Both left out free it.

Takes:

- `id` (number): the joint
- `lower` (number, optional): the lower limit
- `upper` (number, optional): the upper limit

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a joint in play or one a script made with `join`; or the joint is not in play: it is gone, or comes into play as the tick ends and another call made it; or the joint is not a hinge or a slider; or a hinge's limits are not from -180 to 180 degrees, a slider's not from -10,000 to 10,000 metres, or the lower is above the upper; or the scripts already made, removed or changed joints 512 times this tick (4,096 in the start-up step).

Added in script API 48.

## `game.set_joint_length(id, length)`

A rope's length, or how long a spring rests, from 0 to 10,000 metres, as the tick ends, as Roblox's `Length` and `FreeLength`.

Takes:

- `id` (number): the joint
- `length` (number): metres

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a joint in play or one a script made with `join`; or the joint is not in play: it is gone, or comes into play as the tick ends and another call made it; or the joint is not a rope or a spring; or the length is not from 0 to 10,000; or the scripts already made, removed or changed joints 512 times this tick (4,096 in the start-up step).

Added in script API 48.

## `game.set_joint_spring(id, stiffness, damping)`

How hard a spring pulls and how much it damps, as the tick ends, as Roblox's `Stiffness` and `Damping`.

Takes:

- `id` (number): the joint
- `stiffness` (number): newtons a metre, from 0 to 1,000,000
- `damping` (number): newton seconds a metre, from 0 to 1,000,000

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a joint in play or one a script made with `join`; or the joint is not in play: it is gone, or comes into play as the tick ends and another call made it; or the joint is not a spring; or a number is not from 0 to 1,000,000; or the scripts already made, removed or changed joints 512 times this tick (4,096 in the start-up step).

Added in script API 48.

## `game.set_joint_twist(id, [lower], [upper])`

How far a ball joint may twist about its axis, degrees, from how it was made, as the tick ends, as Unity's `CharacterJoint` twist limits. Both left out free it.

Takes:

- `id` (number): the joint
- `lower` (number, optional): the least twist, from -180
- `upper` (number, optional): the most twist, up to 180

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a joint in play or one a script made with `join`; or the joint is not in play: it is gone, or comes into play as the tick ends and another call made it; or the joint is not a ball; or the twist is not from -180 to 180 degrees, or the lower is above the upper; or the scripts already made, removed or changed joints 512 times this tick (4,096 in the start-up step).

Added in script API 133.

## `game.set_joint_swing(id, way, [lower], [upper])`

How far a ball joint may lean its first way (1, about its own Y) or second way (2, about its own Z), degrees, from how it was made, as the tick ends, as Unity's `CharacterJoint` swing limits: a hip leans further forward than sideways. Each way is measured by itself, so a lean between the two can pass either. Both left out free it.

Takes:

- `id` (number): the joint
- `way` (number): 1 or 2
- `lower` (number, optional): the least lean, from -180
- `upper` (number, optional): the most lean, up to 180

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a joint in play or one a script made with `join`; or the joint is not in play: it is gone, or comes into play as the tick ends and another call made it; or the joint is not a ball; or the way is not 1 or 2; or the swing is not from -180 to 180 degrees, or the lower is above the upper; or the scripts already made, removed or changed joints 512 times this tick (4,096 in the start-up step).

Added in script API 133.

## `game.set_joint_motor(id, [stiffness], [damping], [force])`

Gives a hinge, slider or ball a servo, a muscle that pushes it towards its target and holds it there, as the tick ends, as Roblox's `ActuatorType = Servo`: how hard it pulls for each degree or metre off, how much it damps, and the most it pushes, newton metres or newtons, each 100, 5 and 200 when left out. A new servo's target is 0, how it was joined; one already there keeps its target. All three left out take the motor away.

Takes:

- `id` (number): the joint
- `stiffness` (number, optional): newton metres a radian, or newtons a metre, from 0 to 1,000,000; 100 when left out
- `damping` (number, optional): newton metre seconds a radian, or newton seconds a metre, from 0 to 1,000,000; 5 when left out
- `force` (number, optional): the most it pushes, from 0 to 1,000,000; 200 when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a joint in play or one a script made with `join`; or the joint is not in play: it is gone, or comes into play as the tick ends and another call made it; or the joint is not a hinge, a slider or a ball; or a number is not from 0 to 1,000,000; or the scripts already made, removed or changed joints 512 times this tick (4,096 in the start-up step).

Added in script API 133.

## `game.set_joint_target(id, a, [b], [c])`

Where a joint's servo pushes it, as the tick ends, without making the joint again, as Roblox's `TargetAngle`: a hinge's angle in degrees or a slider's place in metres in `a`, or a ball's turn about its own X, Y and Z in degrees. A target past a limit is held to it. On a joint with no motor it does nothing.

Takes:

- `id` (number): the joint
- `a` (number): a hinge's degrees, a slider's metres, or a ball's turn about X
- `b` (number, optional): a ball's turn about Y, 0 unless given
- `c` (number, optional): a ball's turn about Z, 0 unless given

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a joint in play or one a script made with `join`; or the joint is not in play: it is gone, or comes into play as the tick ends and another call made it; or the joint is not a hinge, a slider or a ball; or a target is not from -180 to 180 degrees, or -10,000 to 10,000 metres on a slider; or the scripts already made, removed or changed joints 512 times this tick (4,096 in the start-up step).

Added in script API 133.

## `game.joint_motor(id)`

A joint's servo and a ball's swings, or nil for one not in play: the servo's stiffness, damping and force, its target (a hinge's degrees or a slider's metres, then nil and nil; a ball's turn about X, Y and Z in degrees), then a ball's least and most lean its first way and its second, degrees. What the joint doesn't have is nil.

Takes:

- `id` (number): the joint

Returns `stiffness` (number or nil): the servo's stiffness; `damping` (number or nil): the servo's damping; `force` (number or nil): the most the servo pushes; `a` (number or nil): the target: degrees, metres, or a turn about X; `b` (number or nil): a ball's target turn about Y; `c` (number or nil): a ball's target turn about Z; `lower_1` (number or nil): a ball's least lean its first way; `upper_1` (number or nil): a ball's most lean its first way; `lower_2` (number or nil): a ball's least lean its second way; `upper_2` (number or nil): a ball's most lean its second way.

Stops with an error when it is called outside a hook, while the script loads; or the id is not a number.

Added in script API 133.
