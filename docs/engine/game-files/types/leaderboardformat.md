---
title: "LeaderboardFormat"
description: "How a leaderboard formats scores for players in HUDs, finish screens, Studio and the Marketplace."
part: "game-files"
slug: "game-files/types/leaderboardformat"
order: 257
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# LeaderboardFormat

How a leaderboard formats scores for players in HUDs, finish screens, Studio and the Marketplace. A game that wants its own units sets `suffix` on the leaderboard or metric.

One of: `time_ms` (Time in seconds formatted to milliseconds (`1:23.456`).); `time_sec` (Time in seconds formatted to whole seconds (`1:23`).); `integer` (Rounded whole number with thousands separators (`12,450`).); `decimal` (Two decimal places (`123.45`).); `distance_m` (Distance in metres (`1,250.5 m`), unless overridden by `suffix`.); `percent` (Percentage with one decimal place (`98.5%`).).
