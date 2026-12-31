---
title: "edit_data_assets"
description: "Makes, changes, copies and deletes data assets, up to 256 at once: {edits = {{kind = \"weapon\", name = \"Iron Sword\", values = {damage = 24}}}}."
part: "plugins"
slug: "plugins/studio-calls/edit-data-assets"
order: 56
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# edit_data_assets

Makes, changes, copies and deletes data assets, up to 256 at once: `{edits = {{kind = "weapon", name = "Iron Sword", values = {damage = 24}}}}`. `kind` makes one, `copy_of` copies one, and `asset` changes one, by its id or name, or deletes it with `delete = true`. `update = true` with `kind` and `name` changes the asset of that name when there is one, so a table read again makes no second copy. Give only the values that differ from the kind's defaults. A picture, sound or model is an asset's id in a Cashel game and a file's path in another engine's, as `add_asset` answers. All of them are made or none is, and they are held with the run's other changes. A kind of the plugin's own that the game hasn't taken yet is taken in the same change. Works in every engine.

Needs `reaches.changes_game`. Since version 8.

Takes:

- `edits` (array, required): Each asset's change, up to 256, made in order.

Answers `EditDataAssetsAnswer` in each compiled helper:

- `text`: its words.
- `held`, a whole number: How many changes the run holds now.
- `assets`, a list of text: The id of the asset each edit made, changed or deleted, in the order given.
