---
title: "Race (race)"
description: "Counts this racer's laps and how far round the course it has gone, and gives it its position in the race and its finishing place."
part: "game-files"
slug: "game-files/behaviours/race"
order: 470
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Race (race)

Counts this racer's laps and how far round the course it has gone, and gives it its position in the race and its finishing place. Put it on every racer: AI drivers, players, or anything a script moves round the course. The course is laid as roads or lanes for cars, buses, bikes or trams (a running track, a horse course or a river race too): the lanes on from the start line, or the game's race track (a road with `road_track`). A screen shows {@me.race.position}/{@me.race.of}, {@me.race.laps} and {@me.race.place}. The racer hears `lap` as it does each lap, with no source, and `finished` as it finishes.

Other name: `race position`. Puts racers in order round the roads' course.

Other name: `lap counter`. Puts racers in order round the roads' course.

Other name: `leaderboard`. Puts racers in order round the roads' course.

Other name: `standings`. Puts racers in order round the roads' course.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `laps` | Laps | whole number, 1 to 999 | `3` |  | How many laps finish the race on a course that comes back round to its start line. A course with ends is raced once, from its start line to its end. |
| `reach` | On the course within | number, 0.5 to 200 | `12.0` |  | How far from the course's middle a racer is still on it, in metres, or tiles in 2D: half the road's width and a little more. Further off, it keeps its place until it is back. |
| `start` | Start line | an object in the scene | none |  | An object placed on the course where the race starts, facing the way it is raced (in 2D, turned 0 faces up the screen): the lane beside it that runs that way, and the lanes on from it, going straight on at every junction, are the course, round and back to it for laps. A course that turns at a junction is laid as its own road or lanes, or a race track. Racers with the same start line race each other. Empty races on the game's race track, a road whose `road_track` is circuit or sprint. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `race.known` | keeps it; the object must carry it | its own object | Whether it has been found on its course. Set it to no to race again from where it is. |
| `race.distance` | keeps it; the object must carry it | its own object | How far it has gone from the start line, in centimetres: negative behind it, back the wrong way included. |
| `race.laps` | keeps it; the object must carry it | its own object | Laps it has done, each counted once. |
| `race.position` | keeps it; the object must carry it | its own object | Its position in the race now, from 1: those finished in the order they finished, then the rest by how far they have gone. |
| `race.of` | keeps it; the object must carry it | its own object | How many racers are in its race. |
| `race.place` | keeps it; the object must carry it | its own object | The place it finished in, from 1; 0 until it finishes. |
| `race.wrong_way` | keeps it; the object must carry it | its own object | Whether it is going the wrong way round the course. |
