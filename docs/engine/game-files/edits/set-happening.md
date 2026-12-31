---
title: "set_happening"
description: "Create or replace one kind of thing that can happen in the game (from format 165), which its people see, hear, remember and pass on."
part: "game-files"
slug: "game-files/edits/set-happening"
order: 104
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_happening

Create or replace one kind of thing that can happen in the game (from format 165), which its people see, hear, remember and pass on. Kept as `happenings/<happening>.json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `definition` | `GameHappening` | yes | The whole happening. |
| `happening` | `HappeningId` | yes | The happening, 1 to 32 lower-case letters, digits or underscores starting with a letter. |
