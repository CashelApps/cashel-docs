---
title: "query_objects"
description: "Lists matching objects in the open game as data, including transforms and the immediate parent."
part: "plugins"
slug: "plugins/studio-calls/query-objects"
order: 44
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# query_objects

Lists matching objects in the open game as data, including transforms and the immediate parent. A 3D transform includes its holders. Give `behaviour` for the objects with one behaviour, or one of a plugin's as `cashel.river-tools.`, and its settings on each. Use the answer's `next` cursor with the same filters and fields until it is absent. The page belongs to the game version it read. Held edits have not happened yet.

Needs `reaches.reads_game`. Since version 4.

Answers `QueryObjectsAnswer` in each compiled helper:

- `text`: its words.
- `objects`, a list of a queried object: The objects on this page.
  - `id`, text: The object id.
  - `name`, text: The object's display name.
  - `kind`, text: The shape, model or plain object.
  - `parent`, a object parent: Its immediate parent.
    - `kind`, text: Scene or object.
    - `id`, text: The scene or holder id.
  - `position`, a list of a number: Position in world metres in 3D or authored coordinates in 2D.
  - `rotation`, a list of a number: Rotation in degrees, x, y and z.
  - `scale`, a list of a number: Scale along x, y and z.
  - `fields`, any JSON: Requested authored settings in the Game document's JSON forms.
  - `behaviours`, a list of a queried behaviour, not always: The behaviours `behaviour` matched, when it was given.
    - `id`, text: Its id on the object, as edits name it.
    - `kind`, text: Its type, as attach_behaviour takes it.
    - `settings`, any JSON: The settings the game gives it, in the Game document's JSON forms; one left out is at its default.
- `matched`, a whole number: Total objects matching the filters.
- `as_of`, text: The game version read.
- `next`, text, not always: The cursor to pass with the same filters and fields.
