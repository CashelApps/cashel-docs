---
title: "read_game_json"
description: "Reads one of the open game's JSON files as a value, with no pages to join: studio.read_game_json({path = \"game.json\"}).materials."
part: "plugins"
slug: "plugins/studio-calls/read-game-json"
order: 59
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_game_json

Reads one of the open game's JSON files as a value, with no pages to join: `studio.read_game_json({path = "game.json"}).materials`. `part` reads one block of it, named as `read_game_file` names one: `{path = "game.json", part = "materials"}`, or an object of a scene by its id, `{path = "scenes/main.json", part = "player"}`. To look at every object of a scene, give `flat = true`: `{path = "scenes/main.json", flat = true}` lists them one after another, each before what it holds, without its `children` and with `under`, the id of the object that holds it. With `part` too, the list is that object and everything inside it. A value that nests more than 64 deep is refused, which a scene with objects 30 deep inside each other can reach: `flat` reads any scene. For a scene of many thousands of objects, page through them with `query_objects`. In Luau a list becomes a table from 1, an empty object one that is written back as an object, and `null` is nil. A file that isn't JSON, such as a script, is read as text with `read_game_file`. Held edits have not happened yet.

Needs `reaches.reads_game`. Since version 10.
