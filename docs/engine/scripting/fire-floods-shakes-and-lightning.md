---
title: "Fire, floods, shakes and lightning"
description: "These calls start natural events at a place inside a natural area: a fire, a flood of liquid, a ground shake or a lightning strike."
part: "scripting"
slug: "scripting/fire-floods-shakes-and-lightning"
order: 25
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Fire, floods, shakes and lightning

These calls start natural events at a place inside a natural area: a fire, a flood of liquid, a ground shake or a lightning strike. The area then plays the event out by its own settings. Use them for disasters, spells and weather that hurts.

## `game.ignite(x, y, z, [heat])`

Lights the ground at a place inside a natural area (an object with `natural_area`), as adding 1 to the area's `natural.ignite` after setting its cell does. `heat` is how hot, 10000 unless given. Answers false, and does nothing, when no natural area holds the place. An area takes one of these a tick, and one place: every request it takes in a tick goes to the last call's cell, with its numbers.

Takes:

- `x` (number): the place, across, metres
- `y` (number): the place, up, metres
- `z` (number): the place, towards the viewer, metres
- `heat` (number, optional): how hot: 0 to 1,000,000, 10,000 unless given, kept whole in the area's `natural.amount`

Returns `started` (boolean): whether a natural area held the place and took the request: false when none did, or its `natural.active` is false.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play, and natural events are part of play; or a part of the place or a number is not a number, not finite or too large; or the area does not carry the `natural` state's fields the request writes (`x` and `z`, whole numbers from 0 to 15; `amount` for ignite; `amount` and `heat` for pour; `strength`, a number, for shake and strike; and its counter, a whole number of at least three values), or one is of another kind or range.

Added in script API 128.

## `game.pour(x, y, z, [amount], [heat])`

Pours liquid (water, or lava when `heat` is high) at a place inside a natural area (an object with `natural_area`), as adding 1 to the area's `natural.pour` after setting its cell does. `amount` is how much, 1000 unless given. Answers false, and does nothing, when no natural area holds the place. An area takes one of these a tick, and one place: every request it takes in a tick goes to the last call's cell, with its numbers.

Takes:

- `x` (number): the place, across, metres
- `y` (number): the place, up, metres
- `z` (number): the place, towards the viewer, metres
- `amount` (number, optional): how much, millimetres of liquid: 0 to 1,000,000, 1,000 unless given, kept whole
- `heat` (number, optional): how hot the liquid is: 0 to 1,000,000, 10,000 unless given, kept whole

Returns `started` (boolean): whether a natural area held the place and took the request: false when none did, or its `natural.active` is false.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play, and natural events are part of play; or a part of the place or a number is not a number, not finite or too large; or the area does not carry the `natural` state's fields the request writes (`x` and `z`, whole numbers from 0 to 15; `amount` for ignite; `amount` and `heat` for pour; `strength`, a number, for shake and strike; and its counter, a whole number of at least three values), or one is of another kind or range.

Added in script API 128.

## `game.shake(x, y, z, [strength])`

Shakes the ground from a place inside a natural area (an object with `natural_area`), pushing and breaking what stands on it, as adding 1 to the area's `natural.shake` after setting its cell does. `strength` is how hard, 100 unless given. Answers false, and does nothing, when no natural area holds the place. An area takes one of these a tick, and one place: every request it takes in a tick goes to the last call's cell, with its numbers.

Takes:

- `x` (number): the place, across, metres
- `y` (number): the place, up, metres
- `z` (number): the place, towards the viewer, metres
- `strength` (number, optional): how hard: 0 to 100,000, 100 unless given

Returns `started` (boolean): whether a natural area held the place and took the request: false when none did, or its `natural.active` is false.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play, and natural events are part of play; or a part of the place or a number is not a number, not finite or too large; or the area does not carry the `natural` state's fields the request writes (`x` and `z`, whole numbers from 0 to 15; `amount` for ignite; `amount` and `heat` for pour; `strength`, a number, for shake and strike; and its counter, a whole number of at least three values), or one is of another kind or range.

Added in script API 128.

## `game.strike(x, y, z, [strength])`

Strikes a place inside a natural area (an object with `natural_area`) with lightning, lighting fuel there, as adding 1 to the area's `natural.strike` after setting its cell does. `strength` is how hard, 100 unless given. Answers false, and does nothing, when no natural area holds the place. An area takes one of these a tick, and one place: every request it takes in a tick goes to the last call's cell, with its numbers.

Takes:

- `x` (number): the place, across, metres
- `y` (number): the place, up, metres
- `z` (number): the place, towards the viewer, metres
- `strength` (number, optional): how hard: 0 to 100,000, 100 unless given

Returns `started` (boolean): whether a natural area held the place and took the request: false when none did, or its `natural.active` is false.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play, and natural events are part of play; or a part of the place or a number is not a number, not finite or too large; or the area does not carry the `natural` state's fields the request writes (`x` and `z`, whole numbers from 0 to 15; `amount` for ignite; `amount` and `heat` for pour; `strength`, a number, for shake and strike; and its counter, a whole number of at least three values), or one is of another kind or range.

Added in script API 128.
