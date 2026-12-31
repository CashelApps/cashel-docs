---
title: "read_build_files"
description: "Lists the files of the copy a build is made from, 200 at a time, in a publish step of a game made with another engine: {name = \"debug\"} gives those whose path holds the word, and next is the next page's cursor."
part: "plugins"
slug: "plugins/studio-calls/read-build-files"
order: 52
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_build_files

Lists the files of the copy a build is made from, 200 at a time, in a publish step of a game made with another engine: `{name = "debug"}` gives those whose path holds the word, and `next` is the next page's `cursor`. `{paths = {"data/settings.json"}}` gives the text of up to 32 of them, 512 KB in all. Files the earlier steps left out aren't there, and files an assistant may never read, such as saved passwords, aren't listed.

Needs `reaches.reads_game`. Since version 6.

Takes:

- `cursor` (integer or null): The page before's `next`.
- `name` (string or null): Only files whose path holds this.
- `paths` (array or null): The files to read, up to 32.

Answers `ReadBuildFilesAnswer` in each compiled helper:

- `text`: its words.
- `files`, a list of a build file: The files.
  - `path`, text: Its path in the project.
  - `size`, a whole number, not always: Its bytes, in a list of files.
  - `contents`, text, not always: What it says, when asked by `paths`.
- `matched`, a whole number, not always: How many files fit in all, in a list of files.
- `next`, a whole number, not always: The next page's `cursor`, when there is one.
