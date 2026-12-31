---
title: "ActionRule"
description: "When one entry of an action set allows its acts."
part: "game-files"
slug: "game-files/types/actionrule"
order: 122
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ActionRule

When one entry of an action set allows its acts. `{}` is always.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `never` | true or false | no | Never: takes something out of a wider entry, as `"use:forge": {"never": true}` does beside `"use": {}`. |
| `when` | list of `ActionTest` | no | Tests of the game's own state, at most 8, which must all hold. They are read as the list of acts is made, and again as an act is taken, so a script or a rule turns an act on and off by setting the state. |
