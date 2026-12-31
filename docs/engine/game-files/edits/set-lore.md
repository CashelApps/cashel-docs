---
title: "set_lore"
description: "Create or replace one of the game's lore books: what its people know in common, plain facts one line each, and who knows them."
part: "game-files"
slug: "game-files/edits/set-lore"
order: 79
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_lore

Create or replace one of the game's lore books: what its people know in common, plain facts one line each, and who knows them. Kept as `lore/<book>.json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `book` | `LoreId` | yes | The book, by id. |
| `definition` | `LoreBook` | yes | The whole book. |
