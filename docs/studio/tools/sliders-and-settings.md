---
title: "Sliders and settings"
description: "Sliders let the builder tune how a game feels, such as its speed, jump height or gravity, without editing files."
part: "tools"
slug: "tools/sliders-and-settings"
order: 13
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Sliders and settings

Sliders let the builder tune how a game feels, such as its speed, jump height or gravity, without editing files. These tools read the sliders and the game's other exposed settings, and change one inside a request. Use them when the builder wants to try values rather than describe them.

## `read_game_sliders`

*Read the tuning sliders.*

Lists the sliders the person can use to tune how the game feels (speed, jump height, gravity and the like), generated from the behaviours in the game, with their ranges and current values.

What it changes: reads the game.

Input:

- `game` (text, required): The game.

## `read_game_tweaks`

*Read the game's tweaks.*

Reads a page of the game's exposed settings and generated sliders (`section` `controls`, the default), with their real values, defaults, linked screens and current revisions. To choose what to expose, read `section` `sources` for the fields that can be exposed, `behaviours` for the game's behaviours that can gain a new field, or `screens` for the screens a control can link to. For example, read `id` `dock-reward` to find its current value and revision. Give `objects` to see only those objects' entries.

What it changes: reads the game.

Input:

- `game` (text, required): The open game's stable ID.
- `id` (text): Look up one control by its stable ID.
- `limit` (whole number): Number of entries to return (1 to 100).
- `objects` (list): When present, only these objects' entries. An empty list has no matches.
- `offset` (whole number): Number of matching entries already read.
- `search` (text): Match a screen's ID or display name, case-insensitively (at most 128 bytes).
- `section` (one of several shapes): List to read.

## `edit_game_tweak`

*Change a game tweak.*

Within the current request, changes an exposed game field, or adds, updates or removes its control. Send the revision read_game_tweaks gave. `set` with `value` null goes back to the game's default. `put` can add a typed field to a game behaviour on the object in the same undo step. For example, `put` `dock-reward` with target dispatch / courier / reward to expose that existing field, then `set` it with its revision and {int: 75} to change the reward. Removing a control keeps the game's value.

What it changes: changes the person's own game, live and undoable.

Input:

- `change` (one of several shapes, required): The checked control change.
- `game` (text, required): The open game's stable ID.
