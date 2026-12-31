---
title: "Timers"
description: "A timer counts down a number of ticks and then says it is done."
part: "scripting"
slug: "scripting/timers"
order: 10
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Timers

A timer counts down a number of ticks and then says it is done. Start one, ask how long is left, and check when it ends. Use timers for cooldowns, delays, respawns and anything that should happen later.

## `game.start_timer(object, field, ticks)`

Starts a timer that ends a number of ticks from now. A timer is a whole-number field that holds the tick it ends on, so it is shared state like any other and survives a rollback.

Takes:

- `object` (object): the object
- `field` (field): a whole-number field to keep the timer in
- `ticks` (integer): how many ticks from now, 0 or more

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object does not carry the field; or the field is not a whole-number field; or the ticks are not a whole number 0 or more; or the field's range cannot hold the tick the timer ends on.

## `game.timer_left(object, field)`

How many ticks are left on a timer; 0 once it has ended.

Takes:

- `object` (object): the object
- `field` (field): the timer's whole-number field

Returns `ticks` (integer): ticks left.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object does not carry the field; or the field is not a whole-number field.

## `game.timer_done(object, field)`

Whether a timer has ended. A timer never started has ended.

Takes:

- `object` (object): the object
- `field` (field): the timer's whole-number field

Returns `done` (boolean): whether it has ended.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object does not carry the field; or the field is not a whole-number field.
