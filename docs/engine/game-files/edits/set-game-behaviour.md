---
title: "set_game_behaviour"
description: "Create or replace one of the game's own behaviours: a behaviour declared as data, its label, settings and the state it keeps, carried out by one of the game's scripts on every object that carries it."
part: "game-files"
slug: "game-files/edits/set-game-behaviour"
order: 83
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_game_behaviour

Create or replace one of the game's own behaviours: a behaviour declared as data, its label, settings and the state it keeps, carried out by one of the game's scripts on every object that carries it. Objects attach it by its kind as they attach a built-in one. Kept as `behaviours/<kind>.json`. A game's own kinds are `game.<name>`; a plugin's are named by the plugin.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `behaviour` | `GameBehaviour` | yes | The whole declaration. |
| `kind` | `BehaviourKind` | yes | The behaviour's kind, such as `game.bob`. |
