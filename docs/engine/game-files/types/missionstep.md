---
title: "MissionStep"
description: "One step of a mission."
part: "game-files"
slug: "game-files/types/missionstep"
order: 288
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MissionStep

One step of a mission.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `says` | text | yes | What the crew are told to do, as screens show it: "Get to the bank". 1 to 200 characters on one line. |
| `cutscene` | `Cutscene` or null | no | A cutscene the crew sees as the step starts. |
| `ends` | `MissionEnd` or null | no | How the mission ends once this step is done, `passed` or `failed`, in place of going on: one ending of several. It passes after its last step if absent. |
| `fails` | list of `MissionFail` | no | What fails the mission during this step only, up to 8. |
| `gives` | list of `MissionGive` | no | Items each of the crew is given, or has taken from them, as the step starts, up to 8: a quest's reward, the letter to carry, the coins a bribe costs. |
| `goals` | list of `MissionGoal` | no | What it takes to finish the step, up to 4. None: it finishes when its time is up, or when its cutscene ends. |
| `id` | `Key` or null | no | Its name, for a `then` or a `late` to go to: a lower-case word. |
| `late` | `Key` or null | no | The step to go to when this one's `seconds` run out before its goals are met, by id, in place of failing the mission: a story that goes on differently because the crew came too late. |
| `marker` | `ObjectId` or null | no | The object screens mark while the step is played (`{{ mission.marker }}`), such as the person to talk to. The first unmet goal's own object if absent; an item to `collect` marks none, so finding it stays the player's. |
| `needs` | `Needs` | no | Whether `all` its goals must be met (the default) or `any` one. |
| `on_done` | list of `MissionEffect` | no | Shared-state changes as the step is done, up to 8. |
| `on_start` | list of `MissionEffect` | no | Shared-state changes as the step starts, up to 8: an alarm that raises the crew's wanted level, a door that opens. |
| `seconds` | number or null | no | The step's own time limit in seconds, up to an hour; none if absent. A step with goals fails the mission when it runs out, or goes to its `late` step; one without them finishes. It starts counting once the step's cutscene is over. |
| `then` | `Key` or null | no | The step to go to once this one is done, by id, in place of the next in the list: how a branch joins the story again, or goes back to an earlier step. The `then` of the goal that finished it goes first. |
