---
title: "read_game"
description: "Reads the game in its plain-text form."
part: "plugins"
slug: "plugins/studio-calls/read-game"
order: 3
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_game

Reads the game in its plain-text form. When the message already holds a short summary of the game, read only what it doesn't say. To find objects, scripts or what uses what, ask query_game first. Ask only for what the request needs: the outline, one part, some scenes or some objects. Read the `inputs` part for `touch_needs`, including action ids a finger cannot press and whether the camera needs mouse movement. Give `find` a few words to look up the settings, asset slots and behaviours the engine offers, with their ranges; `catalogue` lists them all, which is long. A very large exact behaviour has `next_find_cursor`: repeat the same `find` with it as `find_cursor` and join the catalogue fragments. Mixed reads keep the game slice and give `find_follow_up` for reading a large search alone without `catalogue`. Give `guide` alone to read one of the Studio's guides instead: `edits` (every edit apply_game_edits takes), one edit's kind for its whole shape, or a guide's topic. A guide over 6 KB gives its opening and its sections' names: read those you need with `sections`, or all of it with `whole`. Give `screens` `values` to list screen value names; narrow them with `objects` (object ids) or `text` (words), and pass `next` as `cursor` to read another page.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `catalogue` (boolean): Also list what the engine offers: every object setting, asset slot and behaviour, with their settings and ranges.
- `cursor` (string or null): With screens `values`, continue from its `next` cursor.
- `find` (array): Look up what the engine offers by a few words, such as ["suspension", "wheel"]: only the object settings, asset slots and behaviours with a word starting with one of them in their name or description, with their ranges.
- `find_cursor` (string or null): Continue a large exact `find` result with the returned `next_find_cursor`.
- `guide` (string or null): Read one of the Studio's guides instead of the game: `edits` lists every edit apply_game_edits takes with its fields, an edit's kind such as `set_material` gives its whole shape, a topic such as `sky and weather` gives that guide, and `references` lists worked examples of great-looking models, materials and effects to learn from when stuck.
- `limit` (integer or null): With screens `values`, at most this many names per page (1 to 200).
- `objects` (array): Only these objects, by id, with their children.
- `parts` (array): The parts to read; just the outline if absent.
- `scenes` (array): Only these scenes, by id.
- `screens` (string or null): `check` checks the screens (or give one's id); `values` lists the names they can use.
- `section` (string or null): With `guide`: only this section of it, as query_game `guides` names one; of an edit's shape, a definition by its name or one field as `Material/trim`.
- `sections` (array): With `guide`: these sections of it, by the names its outline lists (at most 8).
- `text` (string or null): With screens `values`, match these words in value paths.
- `whole` (boolean): With `guide`: all of it, not its outline.

Answers `ReadGameAnswer` in each compiled helper:

- `text`: its words.
- `scenes`, a list of a game scene, not always: The game's first 20 scenes, in order, when it reads the game rather than a guide or its screens.
  - `id`, text: Its id, as edits and other calls name it.
  - `name`, text: Its name, as the person sees it.
- `more_scenes`, a whole number, not always: How many scenes there are past the ones `scenes` names.
- `cut`, true or false, not always: Whether the game's text was cut short to fit.
- `problems`, a list of text, not always: What is wrong in the game, in words.
- `waiting`, a list of text, not always: What the game waits on, such as a model still being made.
