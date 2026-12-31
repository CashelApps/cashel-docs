---
title: "LeaderboardReplayPolicy"
description: "Whether submissions to a leaderboard require a deterministic replay check."
part: "game-files"
slug: "game-files/types/leaderboardreplaypolicy"
order: 262
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# LeaderboardReplayPolicy

Whether submissions to a leaderboard require a deterministic replay check.

One of: `proven` (Cashel plays the run again and it scores the same (`Proven` badge).); `best_effort` (Replay attached and verified when possible; unverified runs still rank with an `Unverified` badge.); `none` (Score-only board without replay proof (never earns a `Proven` badge).).
