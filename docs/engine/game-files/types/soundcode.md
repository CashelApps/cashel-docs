---
title: "SoundCode"
description: "The code that made a sound written as code: a Python recipe of numpy and cashel.sound."
part: "game-files"
slug: "game-files/types/soundcode"
order: 356
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SoundCode

The code that made a sound written as code: a Python recipe of numpy and `cashel.sound`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `language` | text | yes | The recipe's language: `python`. |
| `recipe` | text | yes | The recipe's hash, `sha256:` and 64 lower-case hex digits: its file is kept beside the game, as a model recipe's is. |
| `versions` | map of text | yes | The versions the run recorded, by name, such as `made` and `sound`. |
| `live` | list of text or null | no | For a sound that plays live (from format 57): the names of the inputs the game drives it with, in the patch's order, such as `speed` and `load`. Its file keeps the patch itself. Absent for a sound made once, and on every sound made before. |
