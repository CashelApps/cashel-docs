---
title: "Held things, bones and named points"
description: "These calls find where a posed bone or a named point on a model is in the world, and what is held there."
part: "scripting"
slug: "scripting/held-things-bones-and-named-points"
order: 26
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Held things, bones and named points

These calls find where a posed bone or a named point on a model is in the world, and what is held there. They also put a thing in a hand or hang it on a point. Use them for weapons in hand, things carried on a back, and effects that come from a hand or a gun's muzzle.

## `game.bone_world(object, bone)`

Where one bone of an object's model is in the world this tick, and how it is turned: Roblox's `Bone.TransformedWorldCFrame`. The engine poses the model as the game has it: the clips it plays at this tick's time, the offsets scripts laid over its bones (`set_bone`) and its model's own rig controls, so every player's machine, a replay and a rollback read the same numbers. Use it for where a hand, a head or a foot is: a spark from a fist, a hat that follows a head, a footprint under a foot. It is as of the start of this batch of scripts: a bone a script turns this tick is posed with the turn from the next. It leaves out what is only drawn (feet meeting the ground, springy bones, a seated body), so it can be a hair's breadth from the picture. Nil when the model has no such bone, or the object shows no model. A read costs 2 µs, and 0.15 µs for each of the model's parts from its root down to that bone, once for the rest pose and once for each clip it plays, with a little for the parts it looks past: a foot costs hardly more on a character with fingers. The first read of an object in a call also pays 0.15 µs for each bone scripts turned, and something held pays for its holder's way to the hand. A call pays for a part once however many bones it reads. The sixth read that needs new parts of one object pays for all it has left, and so does the first on a model with rig controls of its own or one playing a keyframe clip of the game's. A tick's scripts read at most 1,024 posed bones and points.

Takes:

- `object` (object): the object
- `bone` (any): the bone's place, 0 to 1,023, or its name: 1 to 32 printable characters. One of the standard names finds that bone in any skeleton, whatever its model calls it: `hips`, `spine`, `chest`, `upperChest`, `neck`, `head`, and `leftShoulder`, `leftUpperArm`, `leftLowerArm`, `leftHand`, `leftUpperLeg`, `leftLowerLeg`, `leftFoot`, `leftToes` with their `right` ones

Returns `x` (number or nil): where it is, across, metres; `y` (number or nil): where it is, up; `z` (number or nil): where it is, towards the viewer; `qx` (number or nil): how it is turned, as a unit quaternion; `qy` (number or nil): the turn's second part; `qz` (number or nil): the turn's third part; `qw` (number or nil): the turn's fourth part.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play: nothing is posed or held yet; or the object does not exist (see `exists`); or the place is not a whole number from 0 to 1,023, or the name is not 1 to 32 printable characters; or the tick's scripts already read 1,024 posed bones and points; or the game is an online match, where bones and named points can't be read yet.

Added in script API 142.

## `game.point(object, name)`

Where a named point of an object's model is in the world this tick, and how it is turned: Roblox's `Attachment.WorldCFrame`. A point is found as hanging finds it: one of the model's own points (a part its maker named, such as `muzzle` on a rifle or `grip` on a sword), a bone of that name, or one of the standard points every character has (`rightGrip`, `leftGrip`, `back`, `hipLeft`, `hipRight`, `hat`), which the engine finds on any skeleton. Use it for where a muzzle flash, a shell, a thrown thing or a sword's trail starts, whatever the character is doing: `game.point(rifle, "muzzle")`, `game.point(hero, "rightGrip")`. Posed, charged and capped as `bone_world` is, as of the start of this batch of scripts. The last result is the place of the bone the point rides on, for `game.bone`, or nil for a point on a part the bone list doesn't name. Nil alone when the model has no such point, or the object shows no model.

Takes:

- `object` (object): the object
- `name` (text): the point's name, such as `rightGrip` or `muzzle`: 1 to 32 bytes

Returns `x` (number or nil): where it is, across, metres; `y` (number or nil): where it is, up; `z` (number or nil): where it is, towards the viewer; `qx` (number or nil): how it is turned, as a unit quaternion; `qy` (number or nil): the turn's second part; `qz` (number or nil): the turn's third part; `qw` (number or nil): the turn's fourth part; `bone` (integer or nil): the place of the bone it rides on.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play: nothing is posed or held yet; or the object does not exist (see `exists`); or the point's name is not 1 to 32 bytes of text; or the tick's scripts already read 1,024 posed bones and points; or the game is an online match, where bones and named points can't be read yet.

Added in script API 142.

## `game.point_names(object)`

The names of the points an object's model has: the ones its maker named, in the model's order, then the standard character points the engine filled in, up to 64. An empty list for a model with none, or an object that shows no model. Read one's place with `game.point`.

Takes:

- `object` (object): the object

Returns `names` (any): a list of names.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 142.

## `game.holder(thing)`

What a held thing hangs on: its holder, the point of the holder's model it hangs on, and which hand that is, `hand` or `other_hand` as `game.hold` names them, or nil for a thing put away there (a rifle on a back). Nil alone for a thing that hangs on nothing, and for one a character put down on something that moves, such as a raft's deck, which rides it held by nobody until it is picked up or `game.unhang` frees it. A thing a first-person player holds in view, on their camera, names their character as its holder. It is as of the start of this batch of scripts.

Takes:

- `thing` (object): the thing

Returns `holder` (object or nil): what it hangs on; `point` (text or nil): the point it hangs on; `hand` (text or nil): `hand` or `other_hand` when it is in one.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 142.

## `game.holdable(object)`

Whether an object is made to be held: one with the `holdable` behaviour, which a character's hands pick up, swap, put away and throw, and which `game.hold` takes. Roblox's `Tool`.

Takes:

- `object` (object): the object

Returns `holdable` (boolean): whether hands take it.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 142.

## `game.grip(thing)`

How a hanging thing sits on its point: how far it is nudged from the point, along the point's axes, and how it is turned there. A thing in a hand starts with its `holdable` behaviour's `hand_position` and `hand_turn`, and one put away with its `stow_position` and `stow_turn`. Nil for a thing that hangs on nothing, and for one riding a moving deck it was put down on, which sits on none of the deck's points until `game.unhang` frees it. It is as of the start of this batch of scripts. A `Tool`'s `Grip` reads it.

Takes:

- `thing` (object): the thing

Returns `x` (number or nil): where it is, across, metres; `y` (number or nil): where it is, up; `z` (number or nil): where it is, towards the viewer; `qx` (number or nil): how it is turned, as a unit quaternion; `qy` (number or nil): the turn's second part; `qz` (number or nil): the turn's third part; `qw` (number or nil): the turn's fourth part.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 142.

## `game.looked_at(viewer, thing)`

How far off a viewer's look a thing is: the angle between the way the viewer looks and the line from its eyes to the thing's place, in degrees from 0 (dead ahead, under the crosshair) to 180 (straight behind), and the metres along that line. The way it looks is its `look` state's turn and tilt when it keeps one, as a player's character does, else the way it faces across the ground. It is the test a pack whose `pick` is `looked_at` picks things up by: of the things in its reach, the one with the fewest degrees, the nearer of two as near it. A game that picks its own way (a door to open, a target to lock on to, a thing to describe) asks it for each candidate and takes the best. It is as of the start of this batch of scripts. Nil when this world can't tell.

Takes:

- `viewer` (object): the 3D object that looks
- `thing` (object): the 3D object looked for

Returns `degrees` (number or nil): how far off the look, 0 to 180; `metres` (number or nil): how far from the viewer's eyes.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or either object is not a 3D one.

Added in script API 201.

## `game.set_down(holder, thing)`

Sets a thing down as a pack does, as this batch of scripts ends: a step ahead of the way the holder looks, on the top of whatever is under there (the floor, a table, a step, a moving deck) no more than a metre below the holder's feet, short of a wall in the way, or a step to its right, its left or behind it when the way ahead is blocked or drops away, standing on its own underside (see `underside`) and turned the way the holder faces. It is let go of if it hangs, and stands still there, whatever body it has (a pack drops a thing whose body falls from where it is held instead). Answers where, found as the batch began; nil when there is nowhere, no step clear of the holder's body (boxed in by walls) or nothing under any, or the tick has asked for all the hold changes it may, and then nothing changes. It works with no `pack` at all, so a game that carries things its own way puts them down by the pack's rule. It pays for the rays it may cast.

Takes:

- `holder` (object): the 3D object setting it down
- `thing` (object): the 3D object set down

Returns `x` (number or nil): where it is set down, across; `y` (number or nil): where, up; `z` (number or nil): where, towards the viewer.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play: nothing is posed or held yet; or the object does not exist (see `exists`); or either object is not a 3D one; or the holder and the thing are one object.

Added in script API 201.

## `game.underside(thing)`

How far the lowest point of a thing's shapes is below its place, turned as it is now, in metres: what it stands on when set down, wherever its model's origin is. Less than nothing when its shapes all sit above its place; nil for a thing with no shapes. Set a thing on a surface whose top is at `y` at `y + game.underside(thing)`. It is as of the start of this batch of scripts, and pays as a ray does.

Takes:

- `thing` (object): the 3D object

Returns `metres` (number or nil): how far below its place.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the thing is not a 3D one.

Added in script API 201.

## `game.hang(thing, holder, point)`

Hangs any 3D object on a named point of another's model, where it rests: a hat on `hat`, a lantern on `hipLeft`, a scope on a rifle's `sight`, a shield on `back`. It follows the point from then on, lets go of whatever else it hung on, and its body stops colliding until it is let go. It needs no `holdable` behaviour and is in no hand: for a hand, use `hold`, which also puts away what the hand held. It happens as the batch's calls end. Nothing happens when it can't hang there: the holder hangs on the thing, 16 things hang on the holder already, things would hang more than 4 deep, or the thing is part of something else, such as a car's wheel or a seated rider. A tick asks for at most 256 hold changes, with `unhang` and `set_grip`.

Takes:

- `thing` (object): what to hang: a 3D object
- `holder` (object): what it hangs on: a 3D object
- `point` (text): the point's name, such as `back` or `rightGrip`: 1 to 32 bytes

Returns `asked` (boolean): false when either is leaving play, or the tick's hold changes are spent.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play: nothing is posed or held yet; or the object does not exist (see `exists`); or the holder or the thing is not a 3D object; or the thing and the holder are the same object; or the point's name is not 1 to 32 bytes of text.

Added in script API 142.

## `game.unhang(thing)`

Lets go of a hanging thing where it is: it stops following its holder, and its body collides again if it did before it was hung, so a thing with a body falls from the hand. Give it a speed with `set_velocity_xyz` or a `push` on a later tick to throw it. It happens as the batch's calls end; a thing that left a hand then hears `unequipped`. It also frees a thing a character put down on something that moves, such as a raft's deck, which rides it until it is picked up: freed, it stays where it is as the deck moves on.

Takes:

- `thing` (object): the thing

Returns `asked` (boolean): false when it hung on nothing as the batch began, is leaving play, or the tick's hold changes are spent.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play: nothing is posed or held yet; or the object does not exist (see `exists`).

Added in script API 142.

## `game.set_grip(thing, x, y, z, qx, qy, qz, qw)`

Nudges a hanging thing from the point it hangs on: a move along the point's axes and a turn there, as Roblox's `Tool.Grip`, until it is hung or held again. Use it to fit one thing to one holder in play (a long sword held lower, a torch tilted forward); a thing's usual hold belongs in its `holdable` behaviour's `hand_position` and `hand_turn`, which every holder then gets. It happens as the batch's calls end.

Takes:

- `thing` (object): the thing
- `x` (number): the move across the point, metres
- `y` (number): the move up the point
- `z` (number): the move along the point
- `qx` (number): the turn, as a unit quaternion
- `qy` (number): the turn's second part
- `qz` (number): the turn's third part
- `qw` (number): the turn's fourth part

Returns `asked` (boolean): false when it hung on nothing as the batch began, or rode a moving deck it was put down on (free it with `game.unhang` first), is leaving play, or the tick's hold changes are spent.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play: nothing is posed or held yet; or the object does not exist (see `exists`); or a number is not finite, the move is more than 10,000 metres on an axis, or the turn is not a unit quaternion.

Added in script API 142.
