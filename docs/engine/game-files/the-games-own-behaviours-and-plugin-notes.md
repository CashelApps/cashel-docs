---
title: "The game's own behaviours and plugin notes"
description: "A game can declare behaviours of its own, written as data and carried out by one of its scripts."
part: "game-files"
slug: "game-files/the-games-own-behaviours-and-plugin-notes"
order: 391
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# The game's own behaviours and plugin notes

A game can declare behaviours of its own, written as data and carried out by one of its scripts. Objects attach and set them just like the built-in behaviours. This page also covers behaviours copied in from plugins, and the notes that say which plugin each came from.

A game may declare behaviours of its own (from format 80): a behaviour as data, carried out by one of the game's scripts on every object that carries it, which objects attach, set and carry as they do a built-in one. `set_game_behaviour` adds or replaces one by its `kind` and `remove_game_behaviour` takes it away. A game's own kinds are `game.<name>`, such as `game.bob`; a plugin's behaviour, copied in by the Studio, is named by the plugin and the part, such as `acme.rivers.floats`, and says which plugin it came from in `from`. Its `behaviour` holds `label`, `version` (from 1, default 1), `description`, `code` (the script that carries it out), `settings` (by key, each with a `label`, a `kind` as shared state's, a `description` and a `default`), `state` (the shared state it keeps, by component, declared for the game and carried by every object that carries the behaviour unless the game declares the component itself) and `moved` (settings renamed since an earlier version, old key to new). Its script's `on_tick`, `on_touch` and `on_event` run for each object that carries it, with that object as `self`, after the game's rules and the object's own script, and read its settings with `game.setting`; like any object's script it has no `on_start`.
- A game holds at most 64 behaviours of its own; each declares at most 32 settings, keeps at most 16 fields of shared state (yes or no, whole numbers, numbers and 2D vectors) and names at most 32 moved settings; its label is one line of at most 64 bytes and its description at most 480 bytes. No two behaviours run the same script, no rule runs a behaviour's script and no object uses one as its own script; a behaviour whose script the game doesn't have is a problem.
- A plugin's note says what the game took from one plugin: its `name`, `version` (`MAJOR.MINOR.PATCH`), `maker`, `licence`, `hash` (the plugin's SHA-256) and `parts`, each by the part's id with its `kind` and the game `files` it became, each with its SHA-256. `set_plugin_note` and `remove_plugin_note` write it; the Studio writes it when it copies a plugin's parts in. A game notes at most 64 plugins, each with at most 64 parts of at most 16 files. A behaviour from a plugin the game has no note of is listed as a problem but never refuses a change.
- A game moves to format 80 when it first holds a behaviour of its own or a plugin's note, in the same change; removing them keeps format 80.
- A behaviour's `hears` (from format 95) lists at most 16 world-wide events by name, 1 to 32 lowercase letters, digits and `_` each: an event raised with no object to aim at (`game.emit` or `game.emit_with` without a target), which otherwise only rules hear, then calls its `on_event` on every object that carries it, after the rules and in the order `game.objects` lists them, within the tick's events and work budget. This is how one plugin's behaviour hears another plugin's contract, such as `weather_rain`. An event aimed at an object reaches that object's behaviours whatever they list. A game moves to format 95 when one of its behaviours first hears an event.
- Each behaviour is the file `behaviours/<kind>.json` and each note the file `plugins/<plugin>.json`; writing a file sets it and deleting it removes it. In the text form each is a `game-behaviour <kind>` or `plugin <id>` block after the lore books, holding the same JSON behind `| `.
