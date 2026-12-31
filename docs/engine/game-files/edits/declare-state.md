---
title: "declare_state"
description: "Declare a shared-state component."
part: "game-files"
slug: "game-files/edits/declare-state"
order: 47
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# declare_state

Declare a shared-state component. A field that holds text, a 3D vector or a colour (from format 79), or points at an object (from format 175), moves the game to that format.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `component` | `Key` | yes | A new key. |
| `declaration` | `Component` | yes | Its declaration. |
