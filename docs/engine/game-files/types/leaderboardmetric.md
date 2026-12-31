---
title: "LeaderboardMetric"
description: "An extra secondary metric column captured alongside a leaderboard run (such as deaths, coins, damage taken, or top speed)."
part: "game-files"
slug: "game-files/types/leaderboardmetric"
order: 261
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# LeaderboardMetric

An extra secondary metric column captured alongside a leaderboard run (such as deaths, coins, damage taken, or top speed).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `format` | `LeaderboardFormat` | yes | How the metric value is formatted for display. |
| `key` | `Key` | yes | Stable column key, unique within the leaderboard. |
| `label` | text | yes | Plain display label shown in the leaderboard table header. |
| `source` | `LeaderboardSource` | yes | Where the metric value is read from deterministic game state. |
| `suffix` | text or null | no | Optional unit suffix appended to the formatted metric value. |
