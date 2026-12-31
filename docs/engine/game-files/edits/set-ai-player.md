---
title: "set_ai_player"
description: "Create or replace a saved AI character bound to a scene object and seat."
part: "game-files"
slug: "game-files/edits/set-ai-player"
order: 71
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_ai_player

Create or replace a saved AI character bound to a scene object and seat.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `definition` | `AiPlayer` | yes | Entire typed character setup, with no model keys or saved memories. |
| `player` | `AiPlayerId` | yes | Stable character identity. |
