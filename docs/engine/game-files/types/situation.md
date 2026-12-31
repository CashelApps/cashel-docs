---
title: "Situation"
description: "A group of the game's own things that may turn up near a player, staged by a director behaviour or by game.stage."
part: "game-files"
slug: "game-files/types/situation"
order: 350
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Situation

A group of the game's own things that may turn up near a player, staged by a `director` behaviour or by `game.stage`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `cast` | list of `CastEntry` | yes | What appears, 1 to 16 entries and at most 32 copies in all: `[{"copy": "wolf", "count": 3, "needs": "walkable"}, {"copy": "deer_carcass", "within": 6}]`. The first entry's place is the situation's place, and the rest stand round it. Every copy finds a place or none appears. |
| `over` | `SituationOver` | yes | What ends it: `{"gone": "wolf"}`, `{"mission": "caller"}` or `{"seconds": 120}`. |
| `longest` | number | no | It is over anyway after this many seconds, 1 to 3600 (600 unless set). |
| `weight` | whole number from 1 | no | How often it is picked against the others, 1 to 100 (1 unless set): one of weight 2 comes twice as often as one of weight 1. |
