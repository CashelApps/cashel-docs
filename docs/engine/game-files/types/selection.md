---
title: "Selection"
description: "Which objects one edit changes together: a whole flower bed's clumps, say, rather than one edit for each."
part: "game-files"
slug: "game-files/types/selection"
order: 345
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Selection

Which objects one edit changes together: a whole flower bed's clumps, say, rather than one edit for each. It picks the objects that meet every condition it gives, and needs at least one. The edit is applied as one plain edit for each object picked, as the group reaches it, so objects an earlier edit in the group made are picked too, and undo, a request's scope and the change feed see each object.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `bound_to` | `AssetId` or null | no | The objects with this asset bound to one of their slots, such as every object showing one model. |
| `children_of` | `Parent` or null | no | The objects directly inside this scene or object, such as `{"object": "meadow"}`. |
| `ids` | list of `ObjectId` | no | These objects, by id. |
| `inside` | `Parent` or null | no | Every object inside this scene or object, however deep. |
