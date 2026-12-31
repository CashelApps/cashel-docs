---
title: "Dialogue"
description: "A game's conversations and branching stories are written as Yarn Spinner files."
part: "game-files"
slug: "game-files/dialogue"
order: 403
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Dialogue

A game's conversations and branching stories are written as Yarn Spinner files. Each file is kept exactly as written, and a character starts a conversation at the node its dialogue behaviour names. This page covers how dialogue files are stored and how large they may be.

A game's conversations and branching stories are Yarn Spinner 3 files (from format 47): `set_dialogue` writes one whole, by its id, and `remove_dialogue` takes it away. Each is the file `dialogue/<dialogue>.yarn`, kept exactly as written: writing the file sets it and deleting it removes it. The Studio and the engine compile every dialogue file together, so a `<<jump>>` reaches a node in any of them, and a character starts a conversation at the node its dialogue behaviour's `story` setting names.
- A game holds at most 128 dialogue files, each at most 262144 bytes, with line breaks and tabs as its only control characters. A game moves to format 47 when it first saves one, in the same change; removing or undoing every one keeps format 47.
- In the text form, `dialogue <id>` blocks follow the models' shapes, before the scenes, and hold the story behind `| `.
