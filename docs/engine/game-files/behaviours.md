---
title: "Behaviours"
description: "Behaviours are ready-made pieces an object can carry, such as a door, a weapon or a pickup, each with settings to tune."
part: "game-files"
slug: "game-files/behaviours"
order: 425
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Behaviours

Behaviours are ready-made pieces an object can carry, such as a door, a weapon or a pickup, each with settings to tune. They are a toolkit for a game's own scripts, not a limit on what a game can do. These pages list every behaviour, its settings and the shared state it keeps.

Attach a behaviour to an object with `behaviour <id> <kind> v1` in the Game
document's text form, or an `attach_behaviour` edit, and change a setting
with `set <setting> = <value>` under it. A setting left out takes its
default. Settings marked **Feel** shape how the game plays, so the Studio
offers them as tuning sliders. Times are in seconds and distances in
tiles; the engine turns seconds into ticks each tick, so changing the
game's tick rate keeps them right.

These behaviours are a toolkit for a game's own code, not the limit on
what a game can do: a game's rules are its own scripts in Luau,
which run sandboxed while the game plays, and a behaviour saves writing
one where it already does the job.

A behaviour keeps everything it remembers between ticks in the object's
shared state, never in itself, so rollback, saved games and every player
carry it. The Game document refuses a behaviour on an object that
doesn't carry the state it must keep, and says which. State it only
changes when carried, or changes on the objects it acts on, is used when
it's there and skipped when it isn't.
