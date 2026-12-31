---
title: "MissionCrew"
description: "Who takes a mission together."
part: "game-files"
slug: "game-files/types/missioncrew"
order: 281
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MissionCrew

Who takes a mission together.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `max` | whole number from 0 or null | no | The most players who join it, from `min` to 8; `min` if absent. |
| `min` | whole number from 0 | no | The fewest players it starts with, from 1 to 8; 1 if absent. |
| `reach` | number or null | no | How near the holder another player must be to join when it starts, in metres (tiles in 2D), from 0 to 100,000; 10 if absent. 0 takes every player in the game, as a story's opening scene does. |
| `roles` | list of text | no | Names for the crew's roles, given in the order players join: the first joiner takes the first. Up to 8, each a lower-case word such as `driver`, `cracker` or `lookout`. |
