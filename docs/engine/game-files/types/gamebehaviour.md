---
title: "GameBehaviour"
description: "One behaviour the game declares for itself: what the inspector shows and the assistant sets, and the script that carries it out on every object that carries it."
part: "game-files"
slug: "game-files/types/gamebehaviour"
order: 235
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# GameBehaviour

One behaviour the game declares for itself: what the inspector shows and the assistant sets, and the script that carries it out on every object that carries it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `code` | `ScriptId` | yes | The script that carries it out. Its `on_tick`, `on_touch` and `on_event` run for every object that carries the behaviour, with that object as `self`, after the object's own script; like any object's script it has no `on_start`. It reads the behaviour's settings with `game.setting`. No object or rule may use it as its own script, and no other behaviour may share it. |
| `label` | text | yes | The name people see, one line of at most 64 bytes. |
| `description` | text | no | What it does, in plain words, at most 480 bytes. |
| `from` | `PluginId` or null | no | The plugin it came from, when the Studio copied it in from one; its kind is then named by the plugin. |
| `hears` | list of text | no | The world-wide events it hears (format 95), by name, at most 16: an event raised with no object to aim at, such as a plugin contract's `weather_rain`, which otherwise only rules hear, calls its `on_event` on every object carrying it, after the rules, in the order `game.objects` lists them. An event aimed at an object reaches that object's behaviours whatever this lists. |
| `moved` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `Key` | no | Settings renamed since an earlier version, old key to new: an object's settings written for an older version move over when the game takes a newer one. |
| `settings` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `GameSetting` | no | Its settings, by key, at most 32: what the inspector draws and the assistant sets. |
| `state` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `Component` | no | The shared state it keeps on its object, by component, at most 16 fields in all: declared for the game and carried by every object that carries the behaviour, so rollback, saved games and every player keep it. A game that declares a component of the same name keeps its own declaration. |
| `version` | whole number from 0 | no | Its version, from 1, raised when its settings change in a way that needs older settings moved over. Each object records the version its settings were written for. |
