---
title: "CutsceneLine"
description: "One line of a cutscene, shown as a subtitle."
part: "game-files"
slug: "game-files/types/cutsceneline"
order: 212
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# CutsceneLine

One line of a cutscene, shown as a subtitle.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `says` | text | yes | The words: 1 to 200 characters on one line. |
| `second` | number | yes | When it shows, seconds into the cutscene. |
| `seconds` | number | yes | How long it shows, seconds; more than 0. |
| `who` | text or null | no | Who says it, as the subtitle names them. |
