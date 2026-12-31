---
title: "Creature kinds"
description: "A creature kind says how a 3D creature acts, such as a deer that runs from danger or a wolf that stalks and then charges."
part: "game-files"
slug: "game-files/creature-kinds"
order: 394
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Creature kinds

A creature kind says how a 3D creature acts, such as a deer that runs from danger or a wolf that stalks and then charges. The engine ships a few presets, and a game can copy them or make its own kinds as data. This page lists what a kind can set.

A 3D creature's kind says what it does, as data a game can read, copy and change (from format 85): a deer that runs from what it fears, a wolf that stalks and then charges, a zombie that searches where it heard a noise. The engine ships four presets, `prey`, `predator`, `zombie`, `companion`, and a game may hold its own kinds by name. The `creature` behaviour's `kind` setting names a game kind or a preset; a creature with no `kind` plays its `acts_like`. A game's kind named like a preset is used in its place. `set_creature_kind` adds or replaces a kind and `remove_creature_kind` takes it away; a creature whose `kind` names no kind is a problem, and plays its `acts_like` until it is fixed.
- What a kind is: `about` (plain words), `counts_as` (`prey`, `predator`, `zombie` or `companion`: what the others take it for), `hunts`, `fears` and `follows` (lists of `players`, the presets' names, each standing for every creature that counts as one, and the game's kind names; `hunts` left out, the creature's own `hunts` setting says), `needs` (`hunger` and `thirst`, each with its `start`), `picks` (`weakest` or `nearest`: which quarry it goes for), `joins` (what a mate is doing that it joins: `hunting`, `feed`, `investigate`, `search`), the yes-or-no habits `hunts_alone`, `calls`, `drifts`, `grazes`, `wades`, `surrounds`, `breaks_when_looking` and `remembers_places`, and the numbers `amble` and `search_pace` (fractions of its speed) and `search_spots`. The body's numbers, such as its speed, sight and hearing, stay the creature's own settings.
- What a kind does is four trees of choices, the shape other engines call a behaviour tree: `thinks` (each time it looks around), `errands` (when it is calm and awake), `hurt` (at once when it is hurt) and `hears` (at once when it hears a noise). A `first` tries its parts in order and takes the first that works; an `all` works when every part works, in order, and does the first doing it reaches; a `not` turns a check around. `selector`, `sequence` and `inverter` are the same words. The rest are checks, such as `sees_among` or `doing_for`, and doings, such as `flee`, `stalk`, `chase` or `search`; a doing is one of the moods a creature already shows, so saves and replays read it the same. Read a preset to see every word in use.
- A game holds at most 32 kinds. Each tree holds at most 256 parts, 8 deep, with at most 64 different checks. A doing that needs what a check finds (such as `flee feared` after `near_among`) must come after that check in an `all`; a doing that could fail, a word the moment can't give, or a list naming no kind is refused in plain words.
- A game moves to format 85 when it first holds a creature kind, in the same change; removing it keeps format 85.
- Each is the file `creature_kinds/<kind>.json`; writing the file sets the kind and deleting it removes it. In the text form each is a `creature-kind <kind>` block after the computes, holding the same JSON behind `| `.
