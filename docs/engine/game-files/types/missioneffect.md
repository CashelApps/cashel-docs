---
title: "MissionEffect"
description: "One shared-state change a step or a result makes: set a value, add to it or raise it to at least a value, on the crew, the holder or an object."
part: "game-files"
slug: "game-files/types/missioneffect"
order: 282
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MissionEffect

One shared-state change a step or a result makes: set a value, add to it or raise it to at least a value, on the crew, the holder or an object. Values are kept to the field's range.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `component` | `Key` | yes | The shared-state component. |
| `field` | `Key` | yes | The field. |
| `object` | `Target` | yes | Whose state: `crew` (each of the crew), `holder` or an object's id. |
| `add` | number or null | no | Add this to it (less than 0 takes away). |
| `at_least` | number or null | no | Raise it to at least this. |
| `set` | `EffectValue` or null | no | Set it to this: a number, yes or no, or a choice's word. |
