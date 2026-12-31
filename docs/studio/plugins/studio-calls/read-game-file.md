---
title: "read_game_file"
description: "Reads one of the game's files, whole or from line offset for limit lines."
part: "plugins"
slug: "plugins/studio-calls/read-game-file"
order: 6
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_game_file

Reads one of the game's files, whole or from line `offset` for `limit` lines. To find something, ask query_game first and read only the lines it points to, giving its `as_of`: the answer says if the file changed since. A scene file is {"name": ..., "children": [...]}, a JSON tree of nodes like a glTF or three.js scene: each node has an id, a name, its settings as its own properties ("position": [0.0, 2.5]), and optionally script, behaviours (each with a type and settings), state, bind (asset slots) and children. read_game with `find` looks up the settings and behaviours the engine offers.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `as_of` (string or null): The version a line number came from (query_game's `as_of`, or an earlier page's): the answer says whether the file changed since.
- `limit` (integer or null): At most this many lines; the rest of the file if absent.
- `offset` (integer or null): The first line to read, counting from 1; the start if absent.
- `part` (string or null): One block of a JSON file read whole by name, in place of `offset` and `limit`: a path of up to 16 keys (`state/health`, `materials/brick`), or in a scene an object's id first (`player`, `player/state`), looked for before a key of the same name.
- `path` (string, required): The file, such as `scenes/main.json`.

Answers `ReadGameFileAnswer` in each compiled helper:

- `text`: its words.
- `path`, text: The file's path.
- `content`, text: The lines it read.
- `from`, a whole number: The first line it read, from 1.
- `lines`, a whole number: How many lines the file has.
- `cut`, true or false: Whether there is more after what it read.
- `as_of`, text: The game's version it read.
- `next_offset`, a whole number, not always: Where to read on from, when there is more.
- `since_as_of`, text, not always: `unchanged`, `changed` or `unknown`: the file since the `as_of` it was given.
