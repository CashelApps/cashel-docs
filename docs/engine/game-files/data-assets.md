---
title: "Data assets"
description: "Things a game keeps as data and its scripts read by name (from format 163), such as its weapons, items or enemies: Unreal's data assets, Unity's ScriptableObject, Godot's custom Resource."
part: "game-files"
slug: "game-files/data-assets"
order: 401
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Data assets

Things a game keeps as data and its scripts read by name (from format 163), such as its weapons, items or enemies: Unreal's data assets, Unity's `ScriptableObject`, Godot's custom `Resource`. A kind of data says what each holds: `data_kinds/<kind>.json`, which `set_data_kind` adds or replaces and `remove_data_kind` takes away. A data asset is one of a kind: `data/<id>.json`, which `set_data_asset` adds or replaces by id and `remove_data_asset` takes away.

```json data_kinds/game.weapon.json
{"label": "Weapon",
 "fields": {
  "damage": {"label": "Damage", "kind": {"kind": "number", "min": 0, "max": 500}, "default": {"number": 10.0}},
  "swing": {"label": "Swing sound", "kind": {"kind": "asset"}}}}
```

```json data/iron-sword.json
{"name": "Iron Sword", "kind": "game.weapon", "version": 1,
 "values": {"damage": 24.0, "swing": "sword-swing"}}
```

- A kind of the game's own is `game.<name>`; one a plugin brings is named by the plugin, `acme.combat.weapon`, so two plugins may each have a Weapon. `label` is what people see, `group` the heading it stands under, `icon` one icon word, `version` starts at 1.
- `fields`: at most 64, each written as one of a behaviour's `settings`: a `label`, a `kind` with its limits, a `description` and a `default`. Any kind of value but an object, since a data asset stands in no scene. A field of the kind `{"kind": "data", "of": "game.weapon"}` takes one data asset of that kind and nothing else, and a behaviour's setting may be one too: a chest's `holds`. `picture` names the `asset` field each is shown with.
- A data asset gives its `name`, its `kind` and `values` by field; a field it leaves out has the kind's default. It comes to at most 12288 bytes, a kind's defaults to at most 3072 together, and a game keeps at most 4096 of them and 64 kinds.
- To change a kind so that older assets no longer fit, raise its `version`, list each renamed field in `moved` (old key to new) and change the assets in the same group. A change that leaves an asset with a value its kind has no field for, or can't take, is refused, as is removing a kind while an asset of it is left.
- Scripts read them with `game.data`, `game.data_list` and `game.data_name`. They are the same for every player and never change while the game plays; what changes belongs in shared state.
