---
title: "read_scene"
description: "Lists a scene's objects, a page at a time: {name = \"platform\"} gives those whose id or name holds the word, {scene = \"cave\"} another scene than the one the game starts in."
part: "plugins"
slug: "plugins/studio-calls/read-scene"
order: 46
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_scene

Lists a scene's objects, a page at a time: `{name = "platform"}` gives those whose id or name holds the word, `{scene = "cave"}` another scene than the one the game starts in. Each object's `position` is its own, beside its parent, and is what `edit_scene` writes; `at` is where that puts it in the scene. Ask again with `next` as `cursor` until it is absent. Changes the run holds haven't happened yet. Works in every engine whose connection shows a scene.

Needs `reaches.reads_game`. Since version 6.

Takes:

- `cursor` (string or null): The page before's `next`.
- `limit` (integer or null): At most this many objects in a page.
- `name` (string or null): Only objects whose id or name holds this.
- `scene` (string or null): A scene's id; the one the game starts in when absent.

Answers `ReadSceneAnswer` in each compiled helper:

- `text`: its words.
- `scene`, text: The id of the scene it read.
- `name`, text: That scene's name.
- `dimension`, a whole number: 2 or 3.
- `up`, a list of a number: Which way is up: `{0, 1, 0}`, or `{0, -1, 0}` where y goes down the screen.
- `unit`, text: What a position counts in: `metres`, `pixels` or `units`.
- `scenes`, a list of a listed scene: The game's scenes, in order.
  - `id`, text: Its id, for `read_scene`'s `scene`.
  - `name`, text: Its name.
- `objects`, a list of a scene object: The objects on this page.
  - `id`, text: Its id, for `edit_scene`.
  - `name`, text: Its name, as the person sees it.
  - `kind`, text: What sort of thing it is, in its own engine's word.
  - `parent`, text, not always: The id of the object that holds it, when one does.
  - `position`, a list of a number: Its own position beside its parent, x, y and z (z is 0 in 2D): what `edit_scene` writes.
  - `at`, a list of a number, not always: Where that puts it in the scene, x, y and z, when the engine's connection can tell.
  - `size`, a list of a number, not always: Its size, when it says one.
  - `color`, text, not always: Its colour as `#rrggbb`, when it says one.
  - `values`, any JSON: The game's own numbers, words and switches on it, by name.
  - `can_change`, a list of text: What `edit_scene` can change on it: `position` and names in `values`.
  - `can_rename`, true or false, not always: True when `edit_scene` can give it another `name`. Some engines' scenes find an object by its name, so theirs stays.
- `matched`, a whole number: How many objects match in all.
- `as_of`, text: The version of the game it read.
- `next`, text, not always: The cursor for the next page, with the same `scene` and `name`.
