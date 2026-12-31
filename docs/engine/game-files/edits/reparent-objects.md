---
title: "reparent_objects"
description: "Move objects, with everything inside them, to a new parent."
part: "game-files"
slug: "game-files/edits/reparent-objects"
order: 14
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# reparent_objects

Move objects, with everything inside them, to a new parent.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `objects` | list of `ObjectId` | yes | The objects, in the order they should end up. |
| `parent` | `Parent` | yes | The new parent. |
| `at` | whole number from 0 or null | no | Their position among the parent's other children; the end if absent. |
