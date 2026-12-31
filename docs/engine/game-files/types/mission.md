---
title: "Mission"
description: "One mission: a job, a heist or a quest, as data."
part: "game-files"
slug: "game-files/types/mission"
order: 280
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Mission

One mission: a job, a heist or a quest, as data.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `steps` | list of `MissionStep` | yes | Its steps, worked through in order: 1 to 32. |
| `title` | text | yes | Its name, as screens show it: "The Harbour Bank job". 1 to 80 characters on one line. |
| `again` | `Again` | no | Whether its holder offers it again once it is over: `never`, `after_fail` (only to try again after failing; the default) or `always` (a job taken again and again). |
| `alone` | true or false | no | Whether it keeps its crew to itself: no one on it takes another mission, and no one on another takes it, as a heist that mustn't run beside a race. False if absent: a player may be on as many missions as they take, a quest beside a job. |
| `crew` | `MissionCrew` or null | no | Who takes it: one player if absent, the one who starts it. |
| `fails` | list of `MissionFail` | no | What fails the whole mission at any step, up to 8. |
| `on_fail` | list of `MissionEffect` | no | What failing it costs or changes, up to 8. |
| `rest` | number or null | no | Seconds its result shows before its holder can offer a mission again, from 0 to 60; 5 if absent. |
| `rewards` | list of `MissionEffect` | no | What passing it gives, up to 8 shared-state changes: cash, a key item's count, a story variable. |
| `says` | text or null | no | What it is about in a line, shown when it is offered or taken. |
| `seconds` | number or null | no | The whole mission's time limit in seconds, up to an hour; none if absent. Running out fails it. It counts from when the mission is taken, through its cutscenes and any wait for another mission's; a step's own time counts only once its cutscene is over. |
| `then` | `MissionId` or null | no | The mission its holder offers next once this one is passed, by id: a story's next quest, a job chain's next job. |
