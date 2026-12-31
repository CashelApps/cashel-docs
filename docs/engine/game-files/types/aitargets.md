---
title: "AiTargets"
description: "Whom a character picks among: every object it sees now that passes each condition given."
part: "game-files"
slug: "game-files/types/aitargets"
order: 165
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiTargets

Whom a character picks among: every object it sees now that passes each condition given. At least one of `objects`, `carrying` and `team` is given, so a character never picks a wall or the floor. An aim's `among` aims at one of them; a move's `visible_among` sense holds while it sees any. A copy of a listed object counts as that object. The game must keep the state it reads (the component `carrying` names, and a whole-number `team.number` for `team`), or the game's problems say so.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `at_least` | `AiAtLeast` or null | no | With `carrying`, only those whose whole-number field of that component is at least a value: `{"field": "stars", "value": 1}` with `carrying` `wanted` takes those the police want, not everyone who carries the record. The game must declare the field as a whole number. |
| `carrying` | `Key` or null | no | Only objects that carry this shared-state component, such as `health`, `team` or the game's own `fighter`. |
| `fallen` | true or false | no | Whether one out of health (carrying `health` with its `points` at 0, fallen or waiting to come back) still counts. False unless set, so a fighter turns from an enemy it has downed to the next. |
| `objects` | list of `ObjectId` | no | Only these objects in its scene (and their copies), at most 64. Empty for any object that passes the other conditions. |
| `team` | `AiTeam` or null | no | Only objects on a team, by their `team.number` (a body with none is on no team): `other` for any team but the character's own body's, its enemies; `same` for its own, its friends; or `{"number": 2}` for that team. An object on no team counts for `other` and `same` never, and for `{"number": 0}` only. |
