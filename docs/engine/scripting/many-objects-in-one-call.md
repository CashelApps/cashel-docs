---
title: "Many objects in one call"
description: "These calls read or change the same thing on a whole list of objects in one call, such as every enemy's position or every car's speed."
part: "scripting"
slug: "scripting/many-objects-in-one-call"
order: 21
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Many objects in one call

These calls read or change the same thing on a whole list of objects in one call, such as every enemy's position or every car's speed. They do what the single-object calls do, item by item. Reach for them when a script handles crowds, swarms or traffic.

## `game.get_many(objects, field)`

A shared-state value of each object in a list, in one call: what `get` gives for each, in the list's order. A choice reads as its option's name, and a vector as two lists, the x of each and the y of each; a 3D vector as three lists and a colour as four, each from 0 to 1. Since script API 202 a text field reads as a list of text, at most 16,384 bytes of it in one call, each byte costing as `get`'s does. A field that points at another object isn't read this way, since a list has no room for a nil: read it one at a time with `get`. One call over many objects takes less time than a `get` call for each. It costs about 5 ns of work for each object.

Takes:

- `objects` (objects): the objects, up to 100,000
- `field` (field): the field, as `component.field`

Returns `values` (values): each object's value (for a vector, its x); `ys` (numbers or nil): for a vector, each object's y.

Stops with an error when it is called outside a hook, while the script loads; or the objects are not a list (a table); or a list holds more than 100,000 items; or an item of the objects is not an object, or names one that does not exist (see `exists`); or the game declares no such field; or an object does not carry the field.

Added in script API 58.

## `game.set_many(objects, field, values, [ys])`

Changes a shared-state value of each object in a list, in one call: what `set` does to each, in the list's order. `values` is a list with a value for each object, or one value for all of them; for a vector, `values` holds the x and `ys` the y. Since script API 202 a text field takes a list of text or one text for all, each checked and costing as `set`'s does; a 3D vector or a colour is set with `set_many_values`. Since script API 250 a field that points at another object takes a list of objects or one object for all; clear one with `set` and nil. It checks every object and value before it changes any, so a wrong object or value changes none of them; only a call that changes more than the game can hold stops part-way, as any setter does. It costs about 5 ns of work for each object.

Takes:

- `objects` (objects): the objects, up to 100,000
- `field` (field): the field, as `component.field`
- `values` (each_value): the new values, or one for all (for a vector, the x)
- `ys` (each_number, optional): for a vector, the y of each, or one for all

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the objects are not a list (a table); or a list holds more than 100,000 items; or a list beside the objects has a different length from them; or an item of the objects is not an object, or names one that does not exist (see `exists`); or the game declares no such field; or an object does not carry the field; or a value is the wrong kind, not finite, not whole for a whole-number field, or not one of a choice's options; or the value points at an object that is not in play.

Added in script API 58.

## `game.set_many_values(objects, field, values, [b], [c], [d])`

Changes a shared-state value of each object in a list, of any kind, in one call: what `set_value` does to each, in the list's order, and the kinds `set_many` has no room for. Each of `values`, `b` and `c` is a list with an item for each object or one number for all: a 3D vector's xs, ys and zs, or a colour's reds, greens and blues from 0 to 1, with `d` its opacity (solid when left out). Any other kind takes what `set_many` takes. It checks every object and value before it changes any, as `set_many` does. It costs about 5 ns of work for each object.

Takes:

- `objects` (objects): the objects, up to 100,000
- `field` (field): the field, as `component.field`
- `values` (each_value): the new values, or one for all (a vector's x, a colour's red)
- `b` (each_number, optional): a vector's y or a colour's green, of each or one for all
- `c` (each_number, optional): a 3D vector's z or a colour's blue, of each or one for all
- `d` (each_number, optional): a colour's opacity, of each or one for all; 1 when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the objects are not a list (a table); or a list holds more than 100,000 items; or a list beside the objects has a different length from them; or an item of the objects is not an object, or names one that does not exist (see `exists`); or the game declares no such field; or an object does not carry the field; or a value is the wrong kind, not finite, not whole for a whole-number field, or not one of a choice's options; or text longer than the field holds, or more than an object keeps.

Added in script API 202.

## `game.positions(objects)`

Where each object in a list is in 3D, in one call: what `position_xyz` gives for each, in the list's order, as three lists. A flat object's height is 0. It costs about 5 ns of work for each object.

Takes:

- `objects` (objects): the objects, up to 100,000

Returns `xs` (numbers): each object's x, across; `ys` (numbers): each object's y, up; `zs` (numbers): each object's z, towards the viewer.

Stops with an error when it is called outside a hook, while the script loads; or the objects are not a list (a table); or a list holds more than 100,000 items; or an item of the objects is not an object, or names one that does not exist (see `exists`).

Added in script API 58.

## `game.set_positions(objects, xs, ys, [zs])`

Moves each object in a list at once, in one call: what `set_position_xyz` does to each, in the list's order, or `set_position` without `zs`. Each of `xs`, `ys` and `zs` is a list with a number for each object, or one number for all of them. It checks every object and number before it moves any, so a wrong object or number moves none of them; only a call that changes more than the game can hold stops part-way, as any setter does. It costs about 5 ns of work for each object.

Takes:

- `objects` (objects): the objects, up to 100,000
- `xs` (each_number): across
- `ys` (each_number): up
- `zs` (each_number, optional): towards the viewer; without it each keeps its own

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the objects are not a list (a table); or a list holds more than 100,000 items; or a list beside the objects has a different length from them; or an item of the objects is not an object, or names one that does not exist (see `exists`); or a number, or an item of a list of them, is not a number, is not finite, or is too large.

Added in script API 58.

## `game.velocities(objects)`

How fast each object in a list moves in 3D, in one call: what `velocity_xyz` gives for each, in the list's order, as three lists. It costs about 5 ns of work for each object.

Takes:

- `objects` (objects): the objects, up to 100,000

Returns `xs` (numbers): each object's speed across; `ys` (numbers): each object's speed up; `zs` (numbers): each object's speed towards the viewer.

Stops with an error when it is called outside a hook, while the script loads; or the objects are not a list (a table); or a list holds more than 100,000 items; or an item of the objects is not an object, or names one that does not exist (see `exists`).

Added in script API 58.

## `game.set_velocities(objects, xs, ys, [zs])`

Sets how fast each object in a list moves, in one call: what `set_velocity_xyz` does to each, in the list's order, or `set_velocity` without `zs`. Each of `xs`, `ys` and `zs` is a list with a number for each object, or one number for all of them. It checks every object and number before it changes any, so a wrong object or number changes none of them; only a call that changes more than the game can hold stops part-way, as any setter does. It costs about 5 ns of work for each object.

Takes:

- `objects` (objects): the objects, up to 100,000
- `xs` (each_number): across
- `ys` (each_number): up
- `zs` (each_number, optional): towards the viewer; without it each keeps its own

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the objects are not a list (a table); or a list holds more than 100,000 items; or a list beside the objects has a different length from them; or an item of the objects is not an object, or names one that does not exist (see `exists`); or an object has no dynamic body; or a number, or an item of a list of them, is not a number, is not finite, or is too large.

Added in script API 58.

## `game.push_many(objects, xs, ys, [zs])`

Pushes each body in a list through its middle, in one call: what `push` does to each, in the list's order, kilogram metres a second along each world axis. Each of `xs`, `ys` and `zs` is a list with a number for each object, or one number for all of them; a flat object's z is left out. It checks every object and number before it pushes any, so a wrong one pushes none. A push of nothing is skipped and not counted; the rest count against the 1,024 pushes a tick may make, all of them together, so a list of more bodies than the tick has pushes left pushes none: set their speeds with `set_velocities` instead. In `on_before_step` the pushes go into this tick's physics step, so a tyre's grip or a rope's pull lands on the step that needs it.

Takes:

- `objects` (objects): the objects, up to 100,000
- `xs` (each_number): the push across
- `ys` (each_number): the push up
- `zs` (each_number, optional): the push towards the viewer; without it none

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the objects are not a list (a table); or a list holds more than 100,000 items; or a list beside the objects has a different length from them; or an item of the objects is not an object, or names one that does not exist (see `exists`); or the object has no physics body, or the game itself moves it: a character, a vehicle or its rider, something carried or on a path, the ground or a break; or the object is anchored, so physics holds it where it is; or a number, or an item of a list of them, is not a finite number from -1,000,000 to 1,000,000; or the pushes would pass the 1,024 the scripts may make in a tick.

Added in script API 160.

## `game.spins(objects)`

How fast each body in a list turns, in one call: what `spin` gives for each, in the list's order, as three lists, radians a second about each world axis; nought for an object with no body.

Takes:

- `objects` (objects): the objects, up to 100,000

Returns `xs` (numbers): each body's turn about x; `ys` (numbers): each body's turn about y; `zs` (numbers): each body's turn about z.

Stops with an error when it is called outside a hook, while the script loads; or the objects are not a list (a table); or a list holds more than 100,000 items; or an item of the objects is not an object, or names one that does not exist (see `exists`).

Added in script API 160.

## `game.set_spins(objects, xs, ys, zs)`

Sets how fast each body in a list turns, in one call: what `set_spin` does to each, in the list's order. Each of `xs`, `ys` and `zs` is a list with a number for each object, or one number for all of them; a flat object turns only about z. It checks every object and number before it changes any, so a wrong one changes none of them. An upright ragdoll's balance is one call a step.

Takes:

- `objects` (objects): the objects, up to 100,000
- `xs` (each_number): about x
- `ys` (each_number): about y
- `zs` (each_number): about z

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the objects are not a list (a table); or a list holds more than 100,000 items; or a list beside the objects has a different length from them; or an item of the objects is not an object, or names one that does not exist (see `exists`); or the object has no physics body, or the game itself moves it: a character, a vehicle or its rider, something carried or on a path, the ground or a break; or the object is anchored, so physics holds it where it is; or a number, or an item of a list of them, is not a finite number from -1,000 to 1,000.

Added in script API 160.

## `game.resting_on(objects)`

What each body in a list rests on, as the last physics step left it, in one call: the object under it, the one with the smallest handle when it rests on several, `-1` for ground that is no object (the world's ground or terrain), or `-2` when nothing holds it up or it has no body. A body rests on what touches it from below, so a wheel on a road gives the road, and one in the air gives `-2`. In a 2D game a `moving` body never touches a `static` one or the ground, so it gives `-2` over them. Read it in `on_after_step` for this tick's step.

Takes:

- `objects` (objects): the objects, up to 100,000

Returns `under` (numbers): each body's support: an object's handle, -1 or -2.

Stops with an error when it is called outside a hook, while the script loads; or the objects are not a list (a table); or a list holds more than 100,000 items; or an item of the objects is not an object, or names one that does not exist (see `exists`).

Added in script API 160.

## `game.drive_many(vehicles, [throttles], [steers], [brakes], [handbrake], [gears], [clutches], [boost], [dives])`

Takes the controls of every vehicle in a list, in one call: what `drive` does to each, in the list's order. Each of the number controls is a list with a number for each vehicle, or one number for all of them, and left out or nil lets go of that control on every vehicle; the handbrake and the boost are one flag for all. It checks every vehicle and value before it drives any, so a wrong one drives none of them. A call drives at most 10,000 vehicles; when the script's call has already made so many other changes that the vehicles' don't fit, it stops with an error and drives none. Many racers steered by the game's code are one call a tick. It costs about 0.3 µs of work and 0.5 µs for each vehicle.

Takes:

- `vehicles` (objects): the 3D vehicles, up to 10,000
- `throttles` (each_number, optional): each from -1 (full back) to 1 (full ahead)
- `steers` (each_number, optional): each from -1 (full left) to 1 (full right)
- `brakes` (each_number, optional): each from 0 to 1
- `handbrake` (boolean, optional): held on all of them while true
- `gears` (each_number, optional): each a whole number from -1 (reverse) to 10
- `clutches` (each_number, optional): each from 0 to 1
- `boost` (boolean, optional): held on all of them while true
- `dives` (each_number, optional): each from -1 (full up) to 1 (full down)

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, before play begins; or the objects are not a list (a table); or a list holds more than 100,000 items; or the list holds more than 10,000 vehicles; or a list beside the objects has a different length from them; or an item of the objects is not an object, or names one that does not exist (see `exists`); or a vehicle is flat; or a number, or an item of a list of them, is not a number or not finite, a flag is not true or false, or a gear is not a whole number from -1 to 10; or this tick already made as many changes as it may.

Added in script API 87.

## `game.nearest(x, y, z, reach, [component], [sight], [ignore])`

The object nearest a 3D point within a distance, or nil: the first one `nearby_xyz` would list, optionally only one carrying a component. With `sight`, only one in sight by the sight rule the engine's AI characters see by: a ray from the point to the object's middle (its collider's, else its model's, else its place) meets nothing solid on the way. An object's own script asking from its object's exact place looks from its eyes, as an AI does; any other point looks from that point. A flat object looks from its place and is looked at there. Neither the looker's body nor the object's blocks the line; their other parts and everything else solid in play do. Objects in `ignore` are never the answer, and rays pass through them. Each object it tries, nearest first until one is in sight, casts one of the 1,024 rays a batch of scripts may cast, so a look over many hidden objects can spend them all: keep the reach short. It costs what `nearby_xyz` does to look, without the 60 ns for each object it finds; with `sight`, 20 ns for each object it finds, and what each ray costs. An object the scene puts inside another is found where it is drawn, as `nearby_xyz` finds it.

Takes:

- `x` (number): across
- `y` (number): up
- `z` (number): towards the viewer
- `reach` (number): the distance, 0 or more
- `component` (component, optional): only objects carrying this
- `sight` (boolean, optional): when true, only an object in sight of the point
- `ignore` (objects, optional): up to 32 objects that are never the answer, which rays pass through

Returns `object` (object or nil): the nearest object; `distance` (number or nil): how far it is from the point.

Stops with an error when it is called outside a hook, while the script loads; or the point or reach is not a finite number, or the reach is negative; or the game declares no such component; or the ignore list is not a list of up to 32 objects; or the scripts cast more than 1,024 rays in one batch of scripts; or the engine couldn't cast the ray.

Added in script API 58.
