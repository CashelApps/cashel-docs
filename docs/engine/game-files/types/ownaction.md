---
title: "OwnAction"
description: "One action of a script brain's own: a number the brain gives the game's script back, for the script to act on."
part: "game-files"
slug: "game-files/types/ownaction"
order: 312
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# OwnAction

One action of a script brain's own: a number the brain gives the game's script back, for the script to act on.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | text | yes | Its name, as the brain's `outputs` list it. |
| `down` | text | no | Its move down, such as "turn right". |
| `most` | number | no | The most it is either way: the script reads it from `-most` to `most`, 1 unless given. |
| `up` | text | no | Its move up, in plain words, such as "turn left". |
