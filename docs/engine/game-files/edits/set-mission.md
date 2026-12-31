---
title: "set_mission"
description: "Create or replace one of the game's missions: a job, a heist or a quest as data, its steps worked through in order."
part: "game-files"
slug: "game-files/edits/set-mission"
order: 75
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_mission

Create or replace one of the game's missions: a job, a heist or a quest as data, its steps worked through in order. Each step has goals (reach, stay, collect, deliver, defend, escape, survive, ride, stop, removed or a shared-state value), its own time limit, fails, shared-state changes and a cutscene it plays. The whole mission has crew and roles, a time limit, fails, rewards and what failing costs. An object's `mission` behaviour offers and runs it. Kept as `missions/<mission>.json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `definition` | `Mission` | yes | The whole mission. |
| `mission` | `MissionId` | yes | The mission, by id. |
