---
title: "Brains for anything"
description: "A brain is a small network an object uses to choose what to do, and these calls run one the game's own script feeds."
part: "scripting"
slug: "scripting/brains-for-anything"
order: 27
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Brains for anything

A brain is a small network an object uses to choose what to do, and these calls run one the game's own script feeds. The script tells it what the object notices, reads back what it chose and scores how well it did, so it gets better. Use them for a turret, a goalkeeper, a pet or a boss that learns.

## `game.brain_act(object, senses)`

Runs an object's script brain: a brain for anything, such as a turret that leads a moving target, a goalkeeper, a pet or a fish. The object takes one of the game's small networks whose agent is `script` through its `brain` behaviour; that brain's file names its own senses and actions under `own`. Each tick the script works out what the object notices, each a number scaled to about -1 to 1, and hands over one for every sense `own.senses` lists, in that order, whether or not the brain's layers use it. It gets back one number for each of `own.actions`, in their order, to act on: each from minus its `most` to its `most`, times how much the object's `lead` dial lets the brain lead, and 0 for one the brain doesn't control. A brain only nudges: add what comes back to what the script works out by hand, so the object still does something sensible before it is taught. Every number is 0 while the world's `learned_brains` is off or the lead is 0, so the script then acts exactly by hand. An object whose `brain` behaviour names no brain, or one the game doesn't hold (taken away, say), gets 32 zeros back for any list of up to 32 numbers, so its script acts by hand then too, and the game's problems say why. It gives the same answer on every machine, so the game still replays, rolls back and plays online exactly. A run is paid for from the script's budget by the brain's size, and one batch of script calls runs at most 4,096.

Takes:

- `object` (object): the object whose brain to run
- `senses` (numbers): what it notices this tick: one number for each of the brain's own senses, in `own.senses`' order, at most 32

Returns `actions` (numbers): one number for each of the brain's own actions, in `own.actions`' order; 32 zeros with no brain that runs.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no `brain` behaviour, or its behaviour names a brain of another kind, such as an AI driver's; or the senses are not a list, or not one number for each of the brain's own senses (at most 32 with no brain that runs); or a sense is not a finite number; or one batch of script calls ran more than 4,096 brains.

Added in script API 143.

## `game.brain_score(object, measure, [amount])`

Says how much of one of an object's script brain's measures just happened, such as a hit, a metre kept from a wall or a fall: the brain's file names its measures under `own.measures`, each with its weight, and its goal weighs them. This is how the game says what good means for a brain of its own. It counts only while the Studio teaches the brain in the game's own scenes; in ordinary play it changes nothing, and it is never part of a save, a replay or a rollback. Report things as they happen, and report the same things whether or not the brain leads, so a brain is scored against acting by hand. With no brain that runs, it does nothing.

Takes:

- `object` (object): the object whose brain did it
- `measure` (text): one of the brain's own measures, by name
- `amount` (number, optional): how much of it, 1 unless given, at most 1,000,000 either way

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no `brain` behaviour, or its behaviour names a brain of another kind, such as an AI driver's; or the measure is not text, or not one of the brain's own measures; or the amount is not a finite number, or is past 1,000,000 either way.

Added in script API 143.

## `game.brain_notice(object, list, things)`

Says what is near an object now, for its script brain: the balls in the air round a goalkeeper, the enemies a turret sees, the shoal round a fish, however many there are. The brain's file names each of its lists under `own.lists`, with the senses each nearby thing has. Hand over each thing's numbers, scaled to about -1 to 1, one thing after another, the nearest first; a list of nothing is an empty list. The object's next `brain_act` in the same tick reads it, up to the most things the brain's list says it may, and a list nothing was handed over in that tick counts as empty, so call this each tick before `brain_act`. It copes with one or with many, and the order only matters past the most it reads. It does nothing for an object with no brain that runs.

Takes:

- `object` (object): the object whose brain it is for
- `list` (text): one of the brain's own lists, by name
- `things` (numbers): each nearby thing's numbers in the list's `senses`' order, one thing after another and the nearest first, at most 1,024 numbers

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no `brain` behaviour, or its behaviour names a brain of another kind, such as an AI driver's; or the list's name is not text, or not one of the brain's own lists; or the things are not a list, are not a whole number of things, or are more than 1,024 numbers; or a number of the list is not a finite number.

Added in script API 219.

## `game.brain_forget(object)`

Empties what an object's script brain remembers, so it next acts as at its first moment. A brain with a memory layer carries a few numbers of its own from moment to moment, such as where it last saw someone; the engine keeps them for each object, saves them and replays them with the game, and drops them once the brain has not run for 30 seconds or the object goes. Call this when the object starts afresh, such as when it comes back to life or a round begins again. It does nothing for a brain that remembers nothing, or with no brain that runs.

Takes:

- `object` (object): the object whose brain forgets

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no `brain` behaviour, or its behaviour names a brain of another kind, such as an AI driver's.

Added in script API 219.

## `game.brain_dials(object)`

The dials of an object's `brain` behaviour, for a script that acts for it: its skill from 0 to 1 (1 unless set), how much its brain leads from 0 to 1, how often it slips up from 0 to 3 and how many seconds slower it is to react. The engine applies only the lead, scaling what `brain_act` gives back; the skill, mistakes and reaction are for the script to act on as fits what the object does, such as aiming a little wide at low skill. Nil alone for an object with no `brain` behaviour.

Takes:

- `object` (object): the object

Returns `skill` (number or nil): how well it does, 0 to 1; `lead` (number or nil): how much its brain leads, 0 to 1; `mistakes` (number or nil): how often it slips up, 0 to 3; `reaction` (number or nil): how much slower it reacts, seconds.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 143.
