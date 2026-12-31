---
title: "ungroup_object"
description: "Remove a plain group object, putting its children where it was."
part: "game-files"
slug: "game-files/edits/ungroup-object"
order: 16
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ungroup_object

Remove a plain group object, putting its children where it was.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `group` | `ObjectId` | yes | The group. It must have no script, settings, behaviours, state or assets of its own. |
