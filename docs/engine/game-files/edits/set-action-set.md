---
title: "set_action_set"
description: "Create or replace one of the game's action sets (from format 150): what characters who name it may be asked to do."
part: "game-files"
slug: "game-files/edits/set-action-set"
order: 100
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_action_set

Create or replace one of the game's action sets (from format 150): what characters who name it may be asked to do. Kept as `action_sets/<action_set>.json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `action_set` | `ActionSetId` | yes | The set. |
| `definition` | `ActionSet` | yes | The whole set. |
