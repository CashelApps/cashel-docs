---
title: "duplicate_objects"
description: "Duplicate the picked object trees beside their originals, with independent IDs."
part: "game-files"
slug: "game-files/edits/duplicate-objects"
order: 13
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# duplicate_objects

Duplicate the picked object trees beside their originals, with independent IDs. Children and attached data are copied. Object references inside the copy point at the copied objects, and other references keep their original targets.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `objects` | list of `ObjectId` | yes | The objects. A child inside another pick is copied with its parent. |
