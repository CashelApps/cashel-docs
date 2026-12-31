---
title: "Breaking things"
description: "These calls break objects into pieces at a point and set off blasts that push and break what is near."
part: "scripting"
slug: "scripting/breaking-things"
order: 15
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Breaking things

These calls break objects into pieces at a point and set off blasts that push and break what is near. They also find the pieces and clear the rubble away. Use them for explosions, smashed glass and walls that fall apart.

## `game.break_at(object, x, y, z, push_x, push_y, push_z)`

Breaks a 3D object that has a `breakable` setting: hits it at a point with a push, both in the world's space. A script's hit always breaks it, however soft; the push shapes the cracks and how fast the pieces fly. The break starts as the batch's calls end and its pieces come into play two ticks later, the same on every machine, when the engine raises the event `broken` on the object, with the object as its source: `game.pieces` lists the pieces then. A break that cuts only a chip or a dent leaves the object in play, as itself; otherwise it leaves play at the end of that tick. A tick starts at most 64 breaks, with blasts and hard knocks, and an object breaks at most 8 times.

Takes:

- `object` (object): the object
- `x` (number): where the hit lands, across, metres
- `y` (number): where the hit lands, up, metres
- `z` (number): where the hit lands, towards the viewer, metres
- `push_x` (number): the push across, newton-seconds
- `push_y` (number): the push up, newton-seconds
- `push_z` (number): the push towards the viewer, newton-seconds

Returns `started` (boolean): true when the break starts; false when the object is leaving play, is already breaking or has broken 8 times, or the tick has started all the breaks it may.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play, and breaking is part of play; or the object does not exist (see `exists`); or the object is flat, or has no `breakable` setting; or a number is not finite, or the push is more than 1,000,000 newton-seconds long.

Added in script API 19.

## `game.explode(x, y, z, radius, pressure)`

Sets off a blast as the batch's calls end, after their breaks, as Roblox's `Explosion` does: every object with a body within `radius` metres is pushed away, `pressure` newton-seconds at the centre falling to nothing at the edge, and a breakable object pushed past its strength breaks instead, raising `broken` when its pieces come. A tick sets off at most 16 blasts.

Takes:

- `x` (number): the centre, across, metres
- `y` (number): the centre, up, metres
- `z` (number): the centre, towards the viewer, metres
- `radius` (number): how far it reaches: more than 0, up to 1,000 metres
- `pressure` (number): its push at the centre: more than 0, up to 1,000,000 newton-seconds

Returns `turn` (integer): how many blasts the tick has set off, counting this one; 0 when it has set off 16 and this one does nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play, and breaking is part of play; or a number is not finite, or the radius or pressure is out of range.

Added in script API 19.

## `game.broken_from(object)`

The object a piece broke off; that object may have left play. Nothing for an object that is not a piece, such as a chipped object that stayed in play.

Takes:

- `object` (object): the object

Returns `from` (object or nil): the object it broke off.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 19.

## `game.pieces(object)`

The pieces that broke off an object and came into play this tick, in handle order: what its `broken` event brings. Empty on any other tick. A piece already leaving play is left out.

Takes:

- `object` (object): the object that broke

Returns `pieces` (objects): the pieces.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 19.

## `game.clear_debris([x0], [y0], [z0], [x1], [y1], [z1])`

Clears broken debris after this tick: the pieces that broke off things, lying, falling or waiting to fall, and the rubble heaped or landing, inside the box between two opposite corners, or everywhere when no corner is given. Call it when a level restarts, a yard is reset or a round ends, so old debris stops costing the tick. Rubble goes when any of it lies within the box; anything lying on what it clears falls. Clearing everywhere also clears the dust and every box asked that tick. A tick clears at most 16 boxes: a further box that tick does nothing, and the game's report says so. Pieces that stay objects of the game, the collectable ones, those of a thing a script hears break and those a building still holds up, are not debris: despawn them.

Takes:

- `x0` (number, optional): one corner, across, metres; leave all six out to clear everywhere
- `y0` (number, optional): that corner, up, metres
- `z0` (number, optional): that corner, along, metres
- `x1` (number, optional): the opposite corner, across, metres
- `y1` (number, optional): the opposite corner, up, metres
- `z1` (number, optional): the opposite corner, along, metres

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play, and breaking is part of play; or some of the six corners' numbers are given but not all, or one is not a finite number; or this tick already made as many changes as it may.

Added in script API 85.

## `game.damage(object, amount, [by])`

Hurts an object at once by the one sum every hit counts by, a touch's, a stomp's, a weapon's or a creature's bite's: whole points, halves up; scaled by the hitter's `status.damage_dealt` and the object's own `status.damage_taken`; then what it wears and its `armour` take their shares, as of a weapon's hit, and health takes the rest, never below 0. It is plain damage, which no `resists` changes. An object still safe after a hit (`health.safe` above 0) is not hit, as with a touch, and a hit that lands starts its `health` behaviour's `safe_time`. It answers the points health lost, and the object hears `damaged` later this tick from `by`, with those points as its note, as it hears every other hit; one that takes the last of its health is heard as `eliminated` too, said `script`, and the `health` behaviour removes it or takes a life as its `when_out` says. An object that keeps no `health.points`, such as a crate, loses nothing and hears the hit with 0, so its own script can break it; one leaving play is not hit. To build a rule of your own, read the same parts with `game.get` (`health.points`, `health.safe`, `armour.points`) and `game.setting` (`health`'s `safe_time`, `armour`'s `absorbs`) and set `health.points` yourself.

Takes:

- `object` (object): what to hurt
- `amount` (number): the damage in points, 0 to 1,000,000,000, rounded to whole points with halves up
- `by` (object, optional): who landed the hit: `damaged`'s source, and whose `status.damage_dealt` scales it; by default the object whose script calls, nobody for a rule

Returns `lost` (integer): the points the object's health lost: 0 while it was still safe, when what it wears or its armour took it all, or when it keeps no health.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play, and a hit is part of play; or the object does not exist (see `exists`); or the damage is not a number, not finite, or not from 0 to 1,000,000,000; or `by` does not exist; or the tick's scripts already raised more than 62 of the 64 events a tick can raise, and a hit is heard as up to 2.

Added in script API 203.
