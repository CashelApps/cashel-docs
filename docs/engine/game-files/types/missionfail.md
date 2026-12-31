---
title: "MissionFail"
description: "What fails a mission, or one step of it."
part: "game-files"
slug: "game-files/types/missionfail"
order: 284
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MissionFail

What fails a mission, or one step of it.

One of: `down` (One of the crew (`who`) is down: out of health.); `caught` (One of the crew (`who`) is caught by the police, as the `wanted` behaviour counts arrests.); `destroyed` (An object leaves play or runs out of health: the getaway car is wrecked, the witness dies.); `wanted` (One of the crew (`who`) becomes wanted: a stealth job blown at `at_least` stars.); `left` (One of the crew (`who`) goes further than `beyond` from a place: abandoning the job.); `state` (A shared-state value passes a test: the alarm is raised, a story variable says the deal went wrong.).
