---
title: "Creature kinds"
description: "This guide describes how a kind of animal decides, as data the game reads, copies and changes: whom it hunts, fears and follows."
part: "making-games"
slug: "making-games/creature-kinds"
order: 178
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Creature kinds

This guide describes how a kind of animal decides, as data the game reads, copies and changes: whom it hunts, fears and follows. Read it before adding animals or monsters.

Creature kinds: how a kind of creature decides is data the game holds, one file `creature_kinds/<kind>.json` each (up to 32). A `creature` behaviour plays one through its `kind` setting, naming one of the game's kinds or a preset the engine ships: `prey`, `predator`, `zombie` and `companion`, each playing as the `acts_like` of its name does (a `companion` follows only players' characters). A creature with no `kind` plays its `acts_like` alone. Its body numbers stay its settings (speeds, `sight`, `flee_distance`, `charge_distance`, attacks), so one kind serves big and small creatures alike.

Read a preset with read_game_file `creature_kinds/prey.json` (or `predator`, `zombie`, `companion`) even before the game has one: that is the way to see the words in use. To make a new kind, start the request with `affects.parts` naming `ai` (a kind is part of the game's AI), write a copy under its own name (`creature_kinds/guard_dog.json`) and change what the person asked for; written under a preset's own name it takes the preset's place for every creature naming it. A game with a kind is written as game format 85 or newer, which writing one sets.

A kind says `about` (a line on what it is like), `counts_as` (whether prey fear it and predators hunt it), whom it `hunts`, `fears` and `follows` (each a list of `players`, the presets' names, each standing for everything that counts as one, and the game's kind names), its `needs` (`hunger` and `thirst`, each with the `start` it starts at out of 100), and a few ways it goes about things: `picks` `nearest` or `weakest`, `joins` (what of its herd's it joins in), `hunts_alone`, `calls`, `drifts`, `grazes`, `wades`, `surrounds`, `amble`, `search_pace`, `search_spots`. Then up to four trees, one for each moment it makes up its mind: `thinks` at each look, `errands` after it while it is free, `hurt` the moment it is hurt and `hears` the moment it hears a noise. A tree is written in the same words as an AI character's sheet: `first` tries each in turn until one holds, `all` needs each to hold in turn, `not` turns one round (in behaviour tree words, a selector, a sequence and an inverter, which the file also takes), with checks such as `sees_among`, `near_among`, `need_below`, `doing` (what it is doing now, such as `rest` or `chase`), `doing_for`, `herd_doing` and `chance`, and doings such as `flee`, `chase`, `stalk`, `investigate`, `search`, `feed`, `wander`, `go_home`, `go_to_bed`, `lie_in_wait` and `go_on`. A doing always works: what it needs (someone seen, a place) is a check written before it in the same `all`, and writing the file refuses one that could fail, a tree over 256 parts or 8 deep, or one asking over 64 checks.

Set `hunger` or `thirst` under an object's `state creature` to start it with a value different from that field's declared default. For example, `set thirst = 95` starts a thirsty deer without setting its home. Needs at their declared defaults start at staggered amounts based on the creature's kind or preset.

Prove a kind as any creature: playtest_game a small scene with what it hunts or fears in sight, and read a creature's `creature` state with replay_game_moment (its `mood` is the number of what it is doing). A creature naming a kind the game neither has nor ships is listed as a problem and plays its `acts_like`. A crowd of the game's own kind costs about what one of the presets costs.
