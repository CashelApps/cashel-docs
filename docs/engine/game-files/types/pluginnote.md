---
title: "PluginNote"
description: "What a game took from one plugin: which plugin, at which version, under which licence, and each part with the game files it became."
part: "game-files"
slug: "game-files/types/pluginnote"
order: 326
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# PluginNote

What a game took from one plugin: which plugin, at which version, under which licence, and each part with the game files it became.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `hash` | text | yes | The SHA-256 of the plugin as it was taken, 64 lower-case hex digits: the same plugin at the same version always has the same. |
| `licence` | text | yes | Its licence, as its manifest gives it, one line of at most 64 bytes. |
| `maker` | text | yes | Who made it, one line of at most 64 bytes. |
| `name` | text | yes | The plugin's name, one line of at most 64 bytes. |
| `version` | text | yes | The version taken, `MAJOR.MINOR.PATCH` with an optional `-label`. |
| `assets` | list of `AssetId` | no | The assets its library brought, by their id in the game (format 110): its models, pictures, sounds, music, videos and fonts. |
| `materials` | list of `MaterialId` | no | The materials its library brought, by their id in the game (format 110). |
| `parts` | map of `NotedPart` | no | The parts taken, by the part's id in the plugin. |
| `ported_from` | `PortedFrom` or null | no | The open-source work the plugin is a port of (format 176): the game's credits name its makers and carry its licence's words for as long as the game holds the plugin. |
| `template` | true or false | no | The game started from this template. |
| `trial` | `Trial` or null | no | The Studio's own mark on an add-on the game only tries, never written by hand: while it is there, nothing holding what the add-on brought leaves the Studio. |
