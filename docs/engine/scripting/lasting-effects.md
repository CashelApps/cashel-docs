---
title: "Lasting effects"
description: "A lasting effect is something that stays on an object for a while, such as poison, burning, a slow or a boost."
part: "scripting"
slug: "scripting/lasting-effects"
order: 18
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Lasting effects

A lasting effect is something that stays on an object for a while, such as poison, burning, a slow or a boost. These calls give an effect, end it and read how long it has left. What each effect does is set on its own object, so a script only names it.

## `game.give_effect(object, effect, [by])`

Gives a lasting effect, such as poison, burning, a slow or a boost, to an object with `status` at once, by the id of the object whose `effect` says what it does: as a hit whose `gives` names it would. A new effect takes an empty slot, or when all eight are full the one with least time left, never one that lasts until taken away or one a worn item gives; one the object carries already is refreshed, lengthened or stacked as the effect's `stacks` says, and one a worn item gives becomes this give's own, with its time, so taking the item off leaves it. The object hears `effect_started`, from `by`, with the effect's id as its note (none for an id longer than 32 characters), and `effect_ended` for one it replaced, later this tick. A script may give any number of effects in a tick, and `effect` reads one straight after. False, changing nothing, for an object without `status`, one leaving play, or one whose every slot holds an effect that lasts until taken away.

Takes:

- `object` (object): what to give it to
- `effect` (kind): the id of the effect's object, such as `poison`
- `by` (object, optional): who gave it, `effect_started`'s source: by default the object whose script calls, nobody for a rule

Returns `given` (boolean): whether the effect holds the object now.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, before play begins and nothing hears it: give or end an effect from on_tick; or the object does not exist (see `exists`); or the effect is not text naming an object with `effect`; or `by` does not exist; or the scripts already started or ended 1,024 effects this tick.

Added in script API 153.

## `game.end_effect(object, effect)`

Takes a lasting effect off an object at once, whatever time it has left, one that lasts until taken away too: a cure, a curse lifted, a boost ended early. The object hears `effect_ended`, with the effect's id as its note, later this tick, and the effect's scales are worked out again by the next tick; one a worn item gives starts again then while the item is still worn. False, changing nothing, when the object doesn't carry it, has no `status` or is leaving play.

Takes:

- `object` (object): what to take it off
- `effect` (kind): the id of the effect's object, such as `poison`

Returns `ended` (boolean): whether the object carried it.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, before play begins and nothing hears it: give or end an effect from on_tick; or the object does not exist (see `exists`); or the effect is not text naming an object with `effect`; or the scripts already started or ended 1,024 effects this tick.

Added in script API 153.

## `game.effect(object, effect)`

How long a lasting effect has left on an object, and its stacks, as this tick's calls have left it: a give or an end earlier in the tick included. Nil alone when the object doesn't carry it or has no `status`.

Takes:

- `object` (object): the object
- `effect` (kind): the id of the effect's object, such as `poison`

Returns `seconds` (number or nil): the seconds it has left, exactly: -1 for one that lasts until taken away or while a worn item gives it, 0 on the tick it runs out; `stacks` (integer or nil): its stacks, from 1.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the effect is not text naming an object with `effect`.

Added in script API 153.
