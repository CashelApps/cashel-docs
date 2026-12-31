---
title: "edit_build_files"
description: "Changes the copy a build is made from, in a publish step of a game made with another engine."
part: "plugins"
slug: "plugins/studio-calls/edit-build-files"
order: 53
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# edit_build_files

Changes the copy a build is made from, in a publish step of a game made with another engine. The person's own project stays as it is. `leave_out = {"js/cheats.js"}` leaves files out. `set = {{path = "data/settings.json", at = "/debug", value = false}}` sets a number or a yes or no that a `.json` file already has, by the keys that lead to it. `write = {{path = "addons/<plugin id>/build.json", contents = "..."}}` writes a `.json`, `.txt` or `.csv` file in the plugin's own folder. A step can't write code. One call changes all it asks or nothing, and a step that fails stops the build.

Needs `reaches.changes_game`. Since version 6.

Takes:

- `leave_out` (array): Files to leave out, up to 256.
- `set` (array): Values to set, up to 256.
- `write` (array): Data to write in the plugin's own folder, up to 256 files.

Answers `EditBuildFilesAnswer` in each compiled helper:

- `text`: its words.
- `changed`, a list of text: What changed, a line each.
- `more`, a whole number, not always: How many more lines there are.
