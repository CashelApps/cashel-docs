---
title: "CreatureNear"
description: "near_among: the nearest it notices of a set is within so many metres."
part: "game-files"
slug: "game-files/types/creaturenear"
order: 205
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# CreatureNear

`near_among`: the nearest it notices of a set is within so many metres.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `among` | `CreatureSet` | yes | Whom. |
| `metres` | number or null | no | How near, in metres, above 0 and at most 1,000. Left out, its object's own distance: `charge_distance` for those it hunts, `flee_distance` for those it fears (twice that for whoever hurt it) and `keeps_near` for those it follows. |
