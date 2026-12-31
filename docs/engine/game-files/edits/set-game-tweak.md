---
title: "set_game_tweak"
description: "Expose a gameplay field to the builder, or change its display or links."
part: "game-files"
slug: "game-files/edits/set-game-tweak"
order: 87
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_game_tweak

Expose a gameplay field to the builder, or change its display or links.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `id` | `TweakId` | yes | Its stable control ID. |
| `tweak` | `GameTweak` | yes | The field and presentation metadata. |
