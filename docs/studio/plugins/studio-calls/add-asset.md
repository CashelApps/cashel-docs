---
title: "add_asset"
description: "Adds a model, picture, sound or video to the game: {file = \"models/stone.glb\"}, one of the plugin's own files by its path in the plugin's folder, or {name = \"stone.glb\", bytes = \"...\"}, a file the tool made, as base64: about 3 MB of file at most, since one call's arguments are at most 4 MB."
part: "plugins"
slug: "plugins/studio-calls/add-asset"
order: 51
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# add_asset

Adds a model, picture, sound or video to the game: `{file = "models/stone.glb"}`, one of the plugin's own files by its path in the plugin's folder, or `{name = "stone.glb", bytes = "..."}`, a file the tool made, as base64: about 3 MB of file at most, since one call's arguments are at most 4 MB. It is checked as a file the person brings in is, and held with the run's other changes. A game made with another engine takes `.glb`, `.png`, `.webp`, `.ktx2`, `.wav`, `.ogg`, `.ttf` and `.otf`, named in small letters. Works in every engine whose connection takes assets.

Needs `reaches.makes_assets`. Since version 6.

Takes:

- `bytes` (string or null): A file the tool made, as base64, in place of `file`.
- `file` (string or null): One of the plugin's own files, by its path in the plugin's folder.
- `name` (string or null): The asset's file name, needed with `bytes`; the file's own when absent.

Answers `AddAssetAnswer` in each compiled helper:

- `text`: its words.
- `asset`, text: What the game will know it by: an asset's id in a Cashel game, its path in another.
- `held`, a whole number: How many changes the run holds now.
