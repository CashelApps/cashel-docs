---
title: "OwnList"
description: "One list of nearby things a script brain notices, such as the enemies a guard sees: the game's script hands over as many things as there are, nearest first, each the same few numbers."
part: "game-files"
slug: "game-files/types/ownlist"
order: 313
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# OwnList

One list of nearby things a script brain notices, such as the enemies a guard sees: the game's script hands over as many things as there are, nearest first, each the same few numbers.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | text | yes | Its name, as the brain's list layer and `game.brain_notice` name it. |
| `senses` | list of `OwnSense` | yes | What the script gives of each thing, in order: 1 to 16, each a number scaled to about -1 to 1. |
| `means` | text | no | What the things are, in plain words, such as "the enemies it sees". |
| `most` | whole number from 0 or null | no | The most things the brain may take in at once, the first ones the script hands over: 1 to 16, 16 when absent. |
