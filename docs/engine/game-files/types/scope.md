---
title: "Scope"
description: "What a group says it will touch: a Focus window's feature, or the objects a mark or request was about."
part: "game-files"
slug: "game-files/types/scope"
order: 338
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Scope

What a group says it will touch: a Focus window's feature, or the objects a mark or request was about.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `label` | text | yes | What the scope is, in plain words, such as "the run cycle". |
| `objects` | list of `ObjectId` | yes | The objects in scope. Their descendants, and the assets, scripts and modules only they use, are in scope too. |
