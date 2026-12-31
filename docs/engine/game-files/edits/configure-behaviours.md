---
title: "configure_behaviours"
description: "Change several settings of every behaviour of one kind attached to the objects objects picks, as configure_behaviour would on each."
part: "game-files"
slug: "game-files/edits/configure-behaviours"
order: 21
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# configure_behaviours

Change several settings of every behaviour of one kind attached to the objects `objects` picks, as `configure_behaviour` would on each. Picked objects without one are left alone; at least one must have it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `kind` | `BehaviourKind` | yes | Which behaviour, such as `character.move`. |
| `objects` | `Selection` | yes | The objects. |
| `settings` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `Value` or null | yes | The settings to change. |
