---
title: "Data assets"
description: "This guide gives a game its own kinds of data, such as weapons, items, enemies or quests, each made and changed in the Assets tab and read by scripts by name."
part: "making-games"
slug: "making-games/data-assets"
order: 100
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Data assets

This guide gives a game its own kinds of data, such as weapons, items, enemies or quests, each made and changed in the Assets tab and read by scripts by name. Read it when a game has many of the same sort of thing.

Data assets: things a game has many of, each kept as data its scripts read by name, such as weapons, items, enemies, spells, quests or levels. They are what Unity calls ScriptableObject assets, Unreal data assets and Godot custom Resources. Use them when a game has several of a thing with the same facts about each, in place of a long table in a script: the person sees each in the Assets tab, makes, copies and changes them there in a form, and a new one needs no code.

1. A kind says what each holds: `data_kinds/game.weapon.json`, whose id starts with `game.` for a kind of the game's own.

```json data_kinds/game.weapon.json
{"label": "Weapon", "icon": "bolt", "group": "Combat", "description": "Something to fight with.", "picture": "picture",
 "fields": {
  "damage": {"label": "Damage", "description": "Health one hit takes.", "kind": {"kind": "number", "min": 0, "max": 500}, "default": {"number": 10}},
  "reach": {"label": "Reach", "kind": {"kind": "number", "min": 0.5, "max": 20}, "default": {"number": 2}},
  "sound": {"label": "Swing sound", "kind": {"kind": "asset"}},
  "picture": {"label": "Picture", "kind": {"kind": "asset"}},
  "upgrades_to": {"label": "Upgrades to", "kind": {"kind": "data", "of": "game.weapon"}}
 }}
```

Fields are written as a behaviour's `settings` are, with limits, and may be any kind but an object. `picture` names the `asset` field whose picture each is shown with.

2. A data asset is one of a kind: `data/iron-sword.json`. A field it leaves out has the kind's default.

```json data/iron-sword.json
{"name": "Iron Sword", "kind": "game.weapon", "values": {"damage": 24, "reach": 2.5}}
```

Write the kind and its assets with write_game_file, or many at once in one apply_game_edits with `set_data_kind` and `set_data_asset`, which takes the same values. Rename one by changing its `name`: its id, the file's name, stays, so nothing that names it breaks. query_game lists them with its `overview`, and its `uses` says what names one. When a plugin that is on brings a kind, its id starts with the plugin's: make assets of it rather than a kind of your own, and leave the kind's file alone, since the plugin's next version replaces it.

3. Scripts read them by id or name, and never change them: `local sword = game.data("Iron Sword")` gives every value, defaults filled in, so `sword.damage` is 24; `game.data("Iron Sword", "damage")` gives one; `game.data_list("Weapon")` gives the ids of every Weapon in order; `game.data_name(id)` gives the name to show. When two kinds have an asset of the same name, name the kind too. Read a list once when the game starts and keep what you need. Anything that changes in play, such as a sword's wear, belongs in shared state.

4. A setting can ask for one kind: a chest's behaviour with `"holds": {"label": "Holds", "kind": {"kind": "data", "of": "game.weapon"}}` takes a Weapon and nothing else, and its script gets the id, for `game.data`.

A published game holds only the data it can reach: what an object, a setting or another asset names, and each a script names in quotes or lists by its kind. A script that builds a name from pieces, such as `"level_" .. n`, should list the kind instead, so every one of it is kept. Write that kind in quotes in `game.data_list` too: a kind held in a variable keeps every asset of every kind.

When a kind's fields change in a way older assets don't fit, raise its `version` and name each renamed field in `moved`, old key to new: `{"moved": {"power": "damage"}}`. Every asset of it moves over in the same change, and one Undo takes it all back.
