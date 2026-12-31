---
title: "open_focus_viewer"
description: "Opens a Focus viewer: a close look at one thing on its own stage, or scene over the whole scene, with camera state outside the game."
part: "plugins"
slug: "plugins/studio-calls/open-focus-viewer"
order: 31
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# open_focus_viewer

Opens a Focus viewer: a close look at one thing on its own stage, or `scene` over the whole scene, with camera state outside the game. For scene, give subject {"scene":"\<id>"} and view {"view_of":"assistant"} for your own view, or `person` to read their current scene camera and chosen object. Give `viewer` (its kind, such as `object`), its `subject` (such as {"object": "hero"}) and, if wanted, `tick`, `part` and `view`; or give the `link` of a viewer someone shared with you. Leave `viewer` and `link` out to list the viewers and their keys. It returns the viewer's id, its address (the whole state as data, and as a text link you can put in chat), a plain summary, a reading under the game's own keys, findings about what would stop the thing showing, the viewer's action list and a picture of the thing on its stage (`picture` sets what is drawn, `none` for no picture). Set `size` to [width, height], up to [1920, 1080], and `clean` to true for a picture without outlines, grids or labels. In the model viewer, `part: {"node": "Head"}` frames a named node or bone close up. Read it again with read_focus_viewer and move it with control_focus_viewer. Opening a link only opens and shows: it never edits.

Needs `reaches.plays_tests`. Since version 1.

Takes:

- `clean` (boolean): Omit viewer grids, outlines and labels from the picture.
- `link` (string or null): A viewer link, `cashel://game-studio/focus/...`, in place of `viewer`, `subject`, `tick`, `part` and `view`.
- `part` (object): One thing inside the subject, under the viewer's part keys, such as `{"child": "arm"}`.
- `picture` (string or null): What to draw: `now` (one picture at the viewer's tick, the default), `reading` (that moment read in words in place of the picture: what is in view, what hides what and the light, measured from the frame `now` would draw), `angles` (a contact sheet of the subject from all round, in 3D games), `moments` (a contact sheet from the viewer's tick to `until`) or `none`.
- `show` (boolean): Also open the viewer's window in the Studio, when the person isn't playing.
- `size` (array or null): Picture width and height, each at least 16, at most [1920, 1080].
- `subject` (object): What it looks at, under the viewer's subject keys, such as `{"object": "hero"}`.
- `tick`: The tick it shows, or a span such as `[412, 470]` where the viewer supports one; the game's start if absent.
- `tiles` (integer or null): How many pictures a contact sheet holds, 2 to 16 (4 if absent), laid out in a grid up to 4 by 4, fitting inside `size` (1,280 by 720 pixels if absent).
- `until` (integer or null): The last moment of a sheet of moments, as a tick; the end of the viewer's tick range if absent.
- `view` (object): How it is shown, under the viewer's view keys, such as `{"background": "sky"}`; each key left out takes its default.
- `viewer` (string or null): The kind of viewer, such as `object`.

Answers `OpenFocusViewerAnswer` in each compiled helper:

- `text`: its words.
- `viewer_id`, text, not always: The viewer's id, as read_focus_viewer takes it.
- `viewer`, text, not always: What kind of viewer it is.
- `link`, text, not always: The viewer's link.
- `reading`, any JSON, not always: What it read.
- `findings`, a list of any JSON, not always: What it found.
- `viewers`, a list of any JSON, not always: The open viewers, when it was given none to open.
