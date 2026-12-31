---
title: "Mission (mission)"
description: "Offers one of the game's missions (set_mission) and runs it for the crew who take it: a job, a heist or a quest, step by step, with its goals, fails, time limits, rewards and cutscenes."
part: "game-files"
slug: "game-files/behaviours/mission"
order: 462
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Mission (mission)

Offers one of the game's missions (set_mission) and runs it for the crew who take it: a job, a heist or a quest, step by step, with its goals, fails, time limits, rewards and cutscenes. A payphone, a quest giver or the world holds one. A step can branch to another, come too late or end the mission passed or failed, so one mission holds a whole story. Each step's words show as the crew's note, and a screen text shows a player's own mission with {mission}, {mission.title} and {mission.time}, and every mission they are on with {missions}: a player may be on several at once, unless one keeps its crew `alone`. A script, a click or a dialogue takes it for a player by setting its `mission.crew_1` to their handle plus one while it waits, its `mission.status` 0.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `control` | Control | an input action's id | `"talk"` |  | The control that takes the mission nearby, and skips a cutscene. (Needed control.) |
| `mission` | Mission | one of the game's missions, by id; empty for none | `""` |  | The mission it offers, by id; it goes on to the mission's `then` once that is passed. |
| `reach` | Reach | number, 0.1 to 100 | `2.5` |  | How near a player must be to take it, in tiles (metres in 3D). |
| `starts` | Starts | one of `on_press`, `when_near`, `at_start`, `when_asked` | `"on_press"` |  | When a player near it presses the control, as soon as one comes near, at once whenever it waits, with the first players in play wherever they are, as a story's opening does, or only when asked: a script, a click or a dialogue names its crew. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `health.points` | reads it when carried | the objects it acts on | A crew member out of health is down. |
| `ragdoll.down` | reads it when carried | the objects it acts on | A crew member knocked out for good is down. |
| `wanted.stars` | reads it when carried | the objects it acts on | How wanted each of the crew is. |
| `wanted.caught_at` | reads it when carried | the objects it acts on | When each of the crew was last arrested. |
| `mission.status` | keeps it; the object must carry it | its own object | Where its mission is: 0 waiting to be taken, 1 being played, 2 passed, 3 failed (each result shows until it offers again), 4 over for good. |
| `mission.which` | keeps it; the object must carry it | its own object | Which mission it offers or runs now; 0 is the one its `mission` setting names. |
| `mission.step` | keeps it; the object must carry it | its own object | The step being played, from 0. |
| `mission.started` | keeps it; the object must carry it | its own object | The tick the mission started. |
| `mission.step_started` | keeps it; the object must carry it | its own object | The tick the step being played, and its cutscene, started. |
| `mission.skipped` | keeps it; the object must carry it | its own object | The tick after the one the step's cutscene was skipped on, when it ends; 0 if it wasn't skipped. |
| `mission.met` | keeps it; the object must carry it | its own object | The step's goals met so far, one bit each: 1 the first, 2 the second, 4 the third, 8 the fourth. |
| `mission.since_1` | keeps it; the object must carry it | its own object | The tick goal 1 began holding plus one, for a goal held for a time (stay, stop); 0 while it doesn't hold. |
| `mission.since_2` | keeps it; the object must carry it | its own object | The same for goal 2. |
| `mission.since_3` | keeps it; the object must carry it | its own object | The same for goal 3. |
| `mission.since_4` | keeps it; the object must carry it | its own object | The same for goal 4. |
| `mission.crew_1` | keeps it; the object must carry it | its own object | The first crew member to join: their handle plus one, 0 for an empty place. A crew member's role is the role of their place. |
| `mission.crew_2` | keeps it; the object must carry it | its own object | The second crew member to join, the same way. |
| `mission.crew_3` | keeps it; the object must carry it | its own object | The third crew member to join, the same way. |
| `mission.crew_4` | keeps it; the object must carry it | its own object | The fourth crew member to join, the same way. |
| `mission.crew_5` | keeps it; the object must carry it | its own object | The fifth crew member to join, the same way. |
| `mission.crew_6` | keeps it; the object must carry it | its own object | The sixth crew member to join, the same way. |
| `mission.crew_7` | keeps it; the object must carry it | its own object | The seventh crew member to join, the same way. |
| `mission.crew_8` | keeps it; the object must carry it | its own object | The eighth crew member to join, the same way. |
| `mission.ended` | keeps it; the object must carry it | its own object | The tick the mission was passed or failed. |
