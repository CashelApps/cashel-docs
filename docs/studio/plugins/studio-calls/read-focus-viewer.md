---
title: "read_focus_viewer"
description: "Reads what an open Focus viewer shows now: a plain summary; the reading, with the subject's settings, state and behaviours under the Game document's own keys; findings, each with a stable rule, a plain cause, a suggestion naming the game's own keys and the address it is about (left out when it…"
part: "plugins"
slug: "plugins/studio-calls/read-focus-viewer"
order: 32
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_focus_viewer

Reads what an open Focus viewer shows now: a plain summary; the reading, with the subject's settings, state and behaviours under the Game document's own keys; findings, each with a stable `rule`, a plain `cause`, a `suggestion` naming the game's own keys and the address it is about (left out when it is the viewer's own); and the names of the viewer's actions, which opening it describes with their arguments. Ask for a picture with `picture`: `now`, or a contact sheet, one image of several labelled tiles (2 to 16, fitting within `size` or 1,280 by 720 by default), of `angles` (the subject from all round, in 3D) or of `moments` (from the viewer's tick to `until`, or to the end of its tick range). Set `size` up to [1920, 1080] and `clean` to true for bigger pictures without outlines, grids or labels. Read the reading first: a picture is for what a reading can't say, and one sheet shows more than several separate pictures. Use it after a change to see what the thing does now. For an effect comparison, `version` reads one candidate without changing the selected version or the game.

Needs `reaches.plays_tests`. Since version 1.

Takes:

- `clean` (boolean): Omit viewer grids, outlines and labels from the picture.
- `picture` (string or null): What to draw: `none` (the default), `now` (one picture at the viewer's tick), `reading` (that moment read in words in place of the picture, measured from the frame `now` would draw), `angles` (a contact sheet of the subject from all round, in 3D games) or `moments` (a contact sheet from the viewer's tick to `until`).
- `size` (array or null): Picture width and height, each at least 16, at most [1920, 1080].
- `tiles` (integer or null): How many pictures a contact sheet holds, 2 to 16 (4 if absent), laid out in a grid up to 4 by 4, fitting inside `size` (1,280 by 720 pixels if absent).
- `until` (integer or null): The last moment of a sheet of moments, as a tick; the end of the viewer's tick range if absent.
- `version` (integer or null): Read one of an effect's trial versions without moving or editing it.
- `viewer_id` (string, required): The viewer's id, from `open_focus_viewer`.

Answers `ReadFocusViewerAnswer` in each compiled helper:

- `text`: its words.
- `viewer_id`, text, not always: The viewer's id, as read_focus_viewer takes it.
- `viewer`, text, not always: What kind of viewer it is.
- `link`, text, not always: The viewer's link.
- `reading`, any JSON, not always: What it read.
- `findings`, a list of any JSON, not always: What it found.
- `viewers`, a list of any JSON, not always: The open viewers, when it was given none to open.
