---
title: "OwnMoment"
description: "One moment a script brain was recorded in: what the game's script fed it at one telling time while it was taught."
part: "game-files"
slug: "game-files/types/ownmoment"
order: 315
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# OwnMoment

One moment a script brain was recorded in: what the game's script fed it at one telling time while it was taught.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | text | yes | The moment in plain words, such as "bearing high, closing low". |
| `senses` | list of number | yes | Each of the brain's own senses then, in their order. |
| `lists` | list of list of number | no | Each of the brain's own lists then, in their order: each thing's numbers after the last one's. |
