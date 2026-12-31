---
title: "edit_scene"
description: "Changes objects read_scene listed: {edits = {{object = \"ledge\", position = {4, 0, 0}, values = {speed = 3}}}}, up to 256 at once and 10,000 in one run."
part: "plugins"
slug: "plugins/studio-calls/edit-scene"
order: 47
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# edit_scene

Changes objects `read_scene` listed: `{edits = {{object = "ledge", position = {4, 0, 0}, values = {speed = 3}}}}`, up to 256 at once and 10,000 in one run. Give only what changes, from each object's `can_change`; an object with `can_rename` also takes a new `name`. They are held, and when the run finishes they are made as one change named `<plugin name>: <tool label>`, which one Undo takes back. In a game made with another engine the person sees that change and says yes before it is kept. A run that fails changes nothing. It changes objects that are there; it adds and removes none. Works in every engine whose connection can edit a scene.

Needs `reaches.changes_game`. Since version 6.

Takes:

- `edits` (array, required): Each object's changes, up to 256.
