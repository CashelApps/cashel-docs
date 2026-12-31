---
title: "list_game_files"
description: "Lists the game's files with their sizes."
part: "plugins"
slug: "plugins/studio-calls/list-game-files"
order: 5
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# list_game_files

Lists the game's files with their sizes. The game is a small folder of ordinary files: game.json (title, scene order, shared state, controls, rules, assets and materials), one scenes/\<scene>.json per scene, one scripts/\<script>.luau per Luau script, one modules/\<module>.luau per Luau module that scripts share with require, one lore/\<book>.json per lore book (what the game's people know in common, one fact a line) and, in a 3D game, one animations/\<clip>.json per keyframe clip (Web Animations JSON). Read and change them the way you would any project's files; each change becomes an ordinary checked, undoable edit.

Needs `reaches.reads_game`. Since version 1.

Answers `ListGameFilesAnswer` in each compiled helper:

- `text`: its words.
- `files`, a list of a game file: Every file of the game.
  - `path`, text: Its path, as read_game_file takes it.
  - `lines`, a whole number: How many lines it has.
  - `bytes`, a whole number: How many bytes it has.
