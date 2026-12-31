---
title: "set_plugin_note"
description: "Note what the game took from a plugin: its name, version, maker, licence and hash, and the game files each part became."
part: "game-files"
slug: "game-files/edits/set-plugin-note"
order: 85
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_plugin_note

Note what the game took from a plugin: its name, version, maker, licence and hash, and the game files each part became. Only the Studio writes it, when it copies a plugin's parts in. Kept as `plugins/<plugin>.json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `note` | `PluginNote` | yes | The whole note. |
| `plugin` | `PluginId` | yes | The plugin, by id. |
