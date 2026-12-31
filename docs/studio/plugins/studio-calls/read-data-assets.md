---
title: "read_data_assets"
description: "Lists the game's data assets, a page at a time, with the fields of their kinds: {kind = \"weapon\"} gives those of the plugin's own kind of data with that part's id, {kind = \"game.weapon\"} those of one of the game's own, {name = \"sword\"} those whose id or name holds the word, and {asset =…"
part: "plugins"
slug: "plugins/studio-calls/read-data-assets"
order: 55
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_data_assets

Lists the game's data assets, a page at a time, with the fields of their kinds: `{kind = "weapon"}` gives those of the plugin's own kind of data with that part's id, `{kind = "game.weapon"}` those of one of the game's own, `{name = "sword"}` those whose id or name holds the word, and `{asset = "iron-sword"}` one, by id or name, or none when the game hasn't it. Changes the run holds are in what it gives. Works in every engine.

Needs `reaches.reads_game`. Since version 8.

Takes:

- `asset` (string or null): Only this asset, by its id or its name.
- `cursor` (string or null): The page before's `next`.
- `kind` (string or null): Only assets of this kind: the part's id of one of the plugin's own, or a kind's whole id.
- `limit` (integer or null): At most this many assets in a page, up to 256.
- `name` (string or null): Only assets whose id or name holds this.

Answers `ReadDataAssetsAnswer` in each compiled helper:

- `text`: its words.
- `kinds`, a list of a data kind: The kinds asked for: every one the game has, or the one `kind` or `asset` names.
  - `id`, text: Its id, for `edit_data_assets`' `kind`: `acme.combat.weapon`.
  - `label`, text: Its name, as the person sees it.
  - `version`, a whole number: Its version.
  - `fields`, a list of a data field: Its fields, by key.
    - `field`, text: Its key in an asset's `values`.
    - `label`, text: Its name, as the person sees it.
    - `takes`, text: What it takes: `bool`, `int`, `number`, `text`, `choice`, `colour`, `asset`, `data` and the like.
    - `min`, a number, not always: The least a number may be.
    - `max`, a number, not always: The most a number may be.
    - `most_letters`, a whole number, not always: The most characters a text may be.
    - `options`, a list of text, not always: The words a choice is one of.
    - `of`, text, not always: The kind of data asset it takes, when it takes one.
    - `default`, any JSON, not always: The value an asset has when it sets none.
- `assets`, a list of a data asset: The assets on this page, by id.
  - `id`, text: Its id, which stays when it is renamed.
  - `name`, text: Its name, as the person sees it.
  - `kind`, text: The id of its kind.
  - `version`, a whole number: The version of its kind it was written for.
  - `values`, any JSON: Every value it has, by field, with its kind's default for each field it sets none of.
  - `own`, a list of text: The fields it sets itself.
- `matched`, a whole number: How many assets match in all.
- `next`, text, not always: The cursor for the next page, asked with the same words.
- `code`, text, not always: How the game's own code reads them, when its engine has a way.
- `problems`, a list of text, not always: Files of assets that can't be read as they are, with why.
