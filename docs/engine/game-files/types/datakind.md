---
title: "DataKind"
description: "One kind of data the game keeps, such as a Weapon: what each data asset of it holds."
part: "game-files"
slug: "game-files/types/datakind"
order: 217
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# DataKind

One kind of data the game keeps, such as a Weapon: what each data asset of it holds.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `label` | text | yes | The name people see, one line of at most 64 bytes: `Weapon`. |
| `description` | text | no | What it is for, in plain words, at most 480 bytes. |
| `fields` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `GameSetting` | no | Its fields, by key, at most 64: what the form draws, the assistant sets and game code reads. A field takes any kind of value but an object, since an asset stands in no scene. |
| `from` | `PluginId` or null | no | The plugin it came from, when the Studio copied it in from one; its id is then named by the plugin. |
| `group` | text or null | no | The heading it stands under where a person makes a new asset, one line of at most 64 bytes: `Combat`. Absent, it stands with the plugin's others. |
| `icon` | text or null | no | The Studio icon it is shown with, one lower-case word of at most 32 letters, digits and `-`: `sword`. |
| `moved` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `Key` | no | Fields renamed since an earlier version, old key to new: an asset written for an older version moves over when the game takes a newer one. |
| `picture` | `Key` or null | no | The field whose picture each asset is shown with, one of its `asset` fields. |
| `version` | whole number from 0 | no | Its version, from 1, raised when its fields change in a way that needs older assets moved over. Each asset records the version its values were written for. |
