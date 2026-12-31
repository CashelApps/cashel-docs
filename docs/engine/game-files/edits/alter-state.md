---
title: "alter_state"
description: "Change a component's declaration."
part: "game-files"
slug: "game-files/edits/alter-state"
order: 48
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# alter_state

Change a component's declaration. Starting values for fields it no longer has are dropped from every object. A field that holds text, a 3D vector or a colour, or points at an object, moves the game to that kind's format, as declaring one does.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `component` | `Key` | yes | The component. |
| `declaration` | `Component` | yes | The whole new declaration. |
