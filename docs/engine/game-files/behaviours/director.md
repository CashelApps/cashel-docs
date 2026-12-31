---
title: "Director (director)"
description: "Now and then stages one of the game's situations near a player, out of sight, and takes it away when it is over: wolves near a camp, a merchant on the road, a call a few streets away."
part: "game-files"
slug: "game-files/behaviours/director"
order: 441
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Director (director)

Now and then stages one of the game's situations near a player, out of sight, and takes it away when it is over: wolves near a camp, a merchant on the road, a call a few streets away.

Other name: `event_director`.

Other name: `encounter_spawner`.

Other name: `random_events`.

Other name: `world_events`.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `every` | Every | number, 10 to 3600 | `180.0` |  | The usual time between one start and the next try, in seconds. A pause can be a good deal shorter or longer than this. |
| `leaves_at` | Leaves at | number, 50 to 2000 | `400.0` |  | A situation with no player this near its place for 30 seconds is over, and once it is over its things go at once when no player is this near them, in tiles (metres in 3D). |
| `most_running` | Most at once | whole number, 1 to 4 | `1` |  | The most situations it has out at once. |
| `reach_least` | Nearest | number, 5 to 200 | `60.0` |  | The nearest to any player a situation is staged, in tiles (metres in 3D). |
| `reach_most` | Furthest | number, 5 to 200 | `150.0` |  | The furthest from the player it is staged for, in tiles (metres in 3D). |
| `situations` | Situations | up to 16 of the game's situations, by id, with commas between them, such as `wolves, merchant`; empty for every one | `""` |  | Which of the game's situations (set_situation) it stages, by id with commas between them, such as `wolves, merchant`. Empty takes every one the game has. |
| `unseen` | Out of sight | yes or no | `true` |  | Its things only appear where no player can see them. No for a view from above, where everything on the screen is seen: they then come and go only `reach_least` or more from every player, so set that past the screen's edge. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `health.points` | reads it when carried | the objects it acts on | One of a situation's things out of health no longer counts as there. |
| `mission.status` | reads it when carried | the objects it acts on | Whether the mission a situation's holder offers is passed, failed or closed. |
| `mission.ended` | reads it when carried | the objects it acts on | When that mission was last passed or failed. |
| `director.off` | keeps it; the object must carry it | its own object | Yes holds it quiet: a script sets it for a cutscene, a boss fight or a safe zone. What is out already plays on. |
| `director.next_at` | keeps it; the object must carry it | its own object | The tick of its next try, plus one; 0 before it has drawn one. |
| `director.started` | keeps it; the object must carry it | its own object | How many situations it has started. |
| `director.turn` | keeps it; the object must carry it | its own object | How many tries it has made. |
| `director.run_1` | keeps it; the object must carry it | its own object | The first situation it has out, by its id's number; 0 is none. |
| `director.since_1` | keeps it; the object must carry it | its own object | The tick the first one started. |
| `director.away_1` | keeps it; the object must carry it | its own object | Seconds in a row no player has been near the first one. |
| `director.x_1` | keeps it; the object must carry it | its own object | The first one's place across, in whole tiles (metres in 3D), for a map marker. |
| `director.y_1` | keeps it; the object must carry it | its own object | The first one's place up. |
| `director.z_1` | keeps it; the object must carry it | its own object | The first one's place in depth, in 3D. |
| `director.run_2` | keeps it; the object must carry it | its own object | The second situation it has out, the same way. |
| `director.since_2` | keeps it; the object must carry it | its own object | The tick the second one started. |
| `director.away_2` | keeps it; the object must carry it | its own object | Seconds in a row no player has been near the second one. |
| `director.x_2` | keeps it; the object must carry it | its own object | The second one's place across. |
| `director.y_2` | keeps it; the object must carry it | its own object | The second one's place up. |
| `director.z_2` | keeps it; the object must carry it | its own object | The second one's place in depth. |
| `director.run_3` | keeps it; the object must carry it | its own object | The third situation it has out, the same way. |
| `director.since_3` | keeps it; the object must carry it | its own object | The tick the third one started. |
| `director.away_3` | keeps it; the object must carry it | its own object | Seconds in a row no player has been near the third one. |
| `director.x_3` | keeps it; the object must carry it | its own object | The third one's place across. |
| `director.y_3` | keeps it; the object must carry it | its own object | The third one's place up. |
| `director.z_3` | keeps it; the object must carry it | its own object | The third one's place in depth. |
| `director.run_4` | keeps it; the object must carry it | its own object | The fourth situation it has out, the same way. |
| `director.since_4` | keeps it; the object must carry it | its own object | The tick the fourth one started. |
| `director.away_4` | keeps it; the object must carry it | its own object | Seconds in a row no player has been near the fourth one. |
| `director.x_4` | keeps it; the object must carry it | its own object | The fourth one's place across. |
| `director.y_4` | keeps it; the object must carry it | its own object | The fourth one's place up. |
| `director.z_4` | keeps it; the object must carry it | its own object | The fourth one's place in depth. |
