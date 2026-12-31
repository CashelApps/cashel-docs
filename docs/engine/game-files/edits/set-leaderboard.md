---
title: "set_leaderboard"
description: "Create or replace one of the game's declared leaderboards (from format 127)."
part: "game-files"
slug: "game-files/edits/set-leaderboard"
order: 97
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_leaderboard

Create or replace one of the game's declared leaderboards (from format 127). Kept as `leaderboards/<leaderboard>.json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `definition` | `Leaderboard` | yes | The whole leaderboard declaration. |
| `leaderboard` | `LeaderboardId` | yes | The leaderboard id. |
