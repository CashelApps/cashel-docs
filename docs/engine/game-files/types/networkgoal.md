---
title: "NetworkGoal"
description: "What good means for one network when it is taught: the named goal of its kind it starts from, and how much each measure counts where it differs from that goal."
part: "game-files"
slug: "game-files/types/networkgoal"
order: 301
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# NetworkGoal

What good means for one network when it is taught: the named goal of its kind it starts from, and how much each measure counts where it differs from that goal. The engine's menu for its kind says which goals and measures there are and what each weight may be; a goal changes how a network is taught, never how it runs.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `like` | text or null | no | Which of its kind's named goals it starts from, such as `grip` or `drift` for a driver; its game's own when absent. |
| `weights` | map of number | no | How much each of its kind's measures counts, by the measure's name, for each one that differs from the goal it starts from. |
