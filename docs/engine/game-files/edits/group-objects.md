---
title: "group_objects"
description: "Put objects inside a new, plain group object, which takes the place of the first of them."
part: "game-files"
slug: "game-files/edits/group-objects"
order: 15
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# group_objects

Put objects inside a new, plain group object, which takes the place of the first of them.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `group` | `ObjectId` | yes | A new id for the group. |
| `name` | text | yes | The group's name. |
| `objects` | list of `ObjectId` | yes | The objects, in the order they should end up. |
