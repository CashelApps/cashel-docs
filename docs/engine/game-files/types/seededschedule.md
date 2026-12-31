---
title: "SeededSchedule"
description: "Deterministic seeded-run schedule so every player gets the same RNG seed during each daily, weekly, monthly or seasonal window."
part: "game-files"
slug: "game-files/types/seededschedule"
order: 344
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SeededSchedule

Deterministic seeded-run schedule so every player gets the same RNG seed during each daily, weekly, monthly or seasonal window.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `period` | `LeaderboardReset` | yes | Cadence at which the shared seed rotates (never `never`). |
| `seed_salt` | text | no | Any text, to give this board seeds of its own. |
