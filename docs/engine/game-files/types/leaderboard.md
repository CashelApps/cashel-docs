---
title: "Leaderboard"
description: "One declared leaderboard of a game (leaderboards/<id>.json)."
part: "game-files"
slug: "game-files/types/leaderboard"
order: 255
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Leaderboard

One declared leaderboard of a game (`leaderboards/<id>.json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `better` | `LeaderboardBetter` | yes | Whether lower or higher scores rank first. |
| `format` | `LeaderboardFormat` | yes | How scores are formatted for display. |
| `name` | text | yes | Display title shown in Studio, finish screens and the Marketplace. |
| `source` | `LeaderboardSource` | yes | Where the primary score is read from deterministic game state. |
| `allow_save` | true or false | no | Whether a run on this board may start from a saved game state. Defaults to `false` so leaderboard runs start clean from tick 0. |
| `featured` | true or false | no | Whether this board is featured on the Marketplace game page. |
| `ghost` | `LeaderboardGhostConfig` or null | no | How this board's ghosts are kept and drawn, where it has any. |
| `medals` | `LeaderboardMedals` or null | no | Optional medal targets (`bronze`, `silver`, `gold`, `author`). |
| `metrics` | list of `LeaderboardMetric` | no | Extra secondary metric columns captured alongside each run. |
| `replay` | `LeaderboardReplayPolicy` | no | Replay verification policy for this board. |
| `reset` | `LeaderboardReset` | no | Optional calendar reset cadence. |
| `seeded` | `SeededSchedule` or null | no | Optional deterministic seeded-run schedule. |
| `suffix` | text or null | no | Optional custom unit suffix appended after formatted scores. |
| `tie_breaker` | `LeaderboardSource` or null | no | Optional secondary tie-breaker score source. |
| `tie_breaker_better` | `LeaderboardBetter` or null | no | Ranking direction for `tie_breaker`; defaults to `better` when omitted. |
| `trigger` | `LeaderboardTrigger` | no | When the engine captures a run's score on this board. |
