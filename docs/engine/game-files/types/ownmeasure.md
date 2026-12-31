---
title: "OwnMeasure"
description: "One measure of a script brain's own: something the game's script counts as the brain plays, such as hits or falls, and how much one of it counts in the brain's goal."
part: "game-files"
slug: "game-files/types/ownmeasure"
order: 314
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# OwnMeasure

One measure of a script brain's own: something the game's script counts as the brain plays, such as hits or falls, and how much one of it counts in the brain's goal.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | text | yes | Its name, as the script reports it and the brain's goal weighs it. |
| `weight` | number | yes | How much one of it counts in the brain's goal as it stands, from 0 (it doesn't matter) up. |
| `against` | true or false | no | Whether it counts against the brain: its weight is taken from the score for each one of it, rather than added. |
| `label` | text | no | Its name in the Studio, as what a person wants more of, such as "Hitting the target"; its name when empty. |
| `means` | text | no | What it counts and what one of it is worth, in plain words. |
| `most` | number or null | no | The most its weight may be set to; four times its weight when absent, or 4 for a weight of 0. |
