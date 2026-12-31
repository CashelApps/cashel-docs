---
title: "AiKin"
description: "One of a character's kin: another AI character of the game, and who they are to it."
part: "game-files"
slug: "game-files/types/aikin"
order: 141
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiKin

One of a character's kin: another AI character of the game, and who they are to it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `is` | text | yes | Who they are to it, said as it: "my sister", "my boss". |
| `who` | `AiPlayerId` | yes | The other character, by its id among the game's AI characters. |
