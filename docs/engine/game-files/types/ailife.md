---
title: "AiLife"
description: "A character's living routine: what keeps it busy while no model is asked anything."
part: "game-files"
slug: "game-files/types/ailife"
order: 142
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiLife

A character's living routine: what keeps it busy while no model is asked anything.  Its needs fall by the hour of the world's clock (or of play, with no clock). It meets them by using objects whose `offers` say they meet them: it picks one near, walks there, waits while the object is full, and takes the object's steps. Its day plan sends it to work, to eat and to bed at their hours; a need below `urgent_below` still comes first. A fight tree, when it has one, takes over while it works. Its day goes on while no player is near.  Its feelings are numbers kept the same way: what happens moves them, each settles back to its rest, and they shape what it chooses, how it fights and what it says.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `breaks_orders_for` | list of `AiOrderBreak` | no | What makes it put down what it was told to do (from format 150): `fight` when its fight tree finds something to do, `need` when one of its needs is below `urgent_below`. The order ends as stopped, with which of the two it was. Neither unless set: it sees an order through. |
| `day_plan` | list of `AiPlanBlock` | no | What it does at each hour, at most 48 blocks in order of `from`. Each block lasts until the next starts, and the last runs past midnight to the first. |
| `feelings` | map of `AiFeeling` | no | Its feelings by name, a lower-case word such as `anger`, `fear` or `trust`; at most 16, and never a word one of its needs has. Each is a number out of 100 that settles back to its `rest`. A fight tree's `feel`, a use of an object whose `offers` names it and a script's `game.set_need` move one; a fight tree's `feeling_above` and `feeling_below`, a move's `when_feeling` and the lines it speaks read it. |
| `fight` | `AiFightNode` or null | no | Its fight tree (at most 64 nodes, 8 deep): absent, it doesn't fight unless its moves say so. |
| `gives_in` | `AiGivesIn` or null | no | How it gives in when someone tells it what to do (from format 165): a script's `game.demand`, a player's `demand_hands_up` and its like, or another character's fight tree. Absent, it takes no notice. |
| `likes` | map from text matching `^[A-Za-z0-9_-]{1,64}$` to whole number | no | How much it likes objects by id, in percent from -100 (never uses it) to 100 (counts it twice); at most 64. |
| `needs` | map of `AiNeed` | no | Its needs by name, a lower-case word such as `hunger`, `rest` or `fun`; at most 16. Objects' `offers` name the same words. |
| `rethink_seconds` | whole number from 0 | no | Seconds between its thinks while it is busy, 1 through 60. Default 2. |
| `rides` | list of `AiRide` | no | The rides it takes to a place further than `rides_from` metres, in the order it prefers them: `bus` waits at the nearest stop of a bus route that goes nearer, and `taxi` waves one down at the kerb. Empty, it always walks. |
| `rides_from` | whole number from 0 | no | How far, in metres, a place must be before it takes a ride there, 20 through 10,000. Default 150. |
| `urgent_below` | whole number from 0 | no | A need below this, out of 100, is met before its plan. Default 15. |
