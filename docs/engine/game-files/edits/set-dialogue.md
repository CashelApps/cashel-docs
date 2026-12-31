---
title: "set_dialogue"
description: "Create or replace one of the game's Yarn Spinner story files (from format 47): dialogue/<dialogue>.yarn, in standard Yarn Spinner 3, kept exactly as written."
part: "game-files"
slug: "game-files/edits/set-dialogue"
order: 77
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_dialogue

Create or replace one of the game's Yarn Spinner story files (from format 47): `dialogue/<dialogue>.yarn`, in standard Yarn Spinner 3, kept exactly as written. A character starts a conversation at the node its dialogue behaviour's `story` setting names; every file is checked together, so a jump may reach a node in another file.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `dialogue` | `DialogueId` | yes | The file, by its name under `dialogue/`. |
| `text` | text | yes | The whole new Yarn source. |
