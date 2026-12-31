---
title: "NetworkTraining"
description: "How training found a network."
part: "game-files"
slug: "game-files/types/networktraining"
order: 306
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# NetworkTraining

How training found a network.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `goal` | text | yes | The goal it was scored by, in words: its kind's named goal, such as `grip` or `drift`, then any measure weighed otherwise. |
| `rounds` | whole number from 0 | yes | Rounds of training it took. |
| `seed` | whole number from 0 | yes | The seed its training started from. |
| `notes` | text | no | Anything else worth knowing, in words. |
| `score` | number or null | no | Its best score, in the goal's own units. |
