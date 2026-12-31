---
title: "Fixed camera (camera.fixed)"
description: "Stays at a set distance and direction from the players and looks at them: straight above for a top-down game, up and behind for the classic three-quarter view, or back along z for a side-scroller drawn in 3D."
part: "game-files"
slug: "game-files/behaviours/camera-fixed"
order: 432
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Fixed camera (camera.fixed)

Stays at a set distance and direction from the players and looks at them: straight above for a top-down game, up and behind for the classic three-quarter view, or back along z for a side-scroller drawn in 3D. Starts where the camera object is put and glides to its place in the first moments of play, so put the camera object at its offset from where the players start. Put it on the camera object, with no body.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `follows` | Follows | one of `players`, `player_1`, `player_2`, `player_3`, `player_4` | `"players"` |  | Every player, keeping the middle of them all in view, or one player. |
| `follows_seat` | Player seat | whole number, 0 to 1008 | `0` |  | A declared player seat to follow, including seats past the eighth. 0 uses the Follows choice. |
| `frame` | Keeps in view | one of `midpoint`, `all_players` | `"midpoint"` |  | What it keeps in the picture. Midpoint stays at its offset from the middle of the players. All players also pulls back along its offset, as far as max_zoom_out, until every player it follows is in the picture, as a co-op game on one screen needs. |
| `frame_aspect` | Fit picture shape | number, 0.5 to 4 | `1.7778` |  | With frame all_players: the picture's width divided by its height that players are fitted into. 1.7778 is 16:9; a narrower window shows less at the sides. |
| `frame_fov` | Fit field of view | number, 10 to 120 | `60.0` |  | With frame all_players: the camera object's fov, up and down, in degrees. Set it to the same number as the camera's fov; a smaller number pulls back further than needed. |
| `frame_margin` | Picture margin | number, 0 to 0.45 | `0.15` |  | With frame all_players: how much of the picture at each edge it keeps clear of players, as a share of the picture's half width and half height. More keeps players further from the edge but pulls back sooner. |
| `height` | Looks at height | number, -10 to 10 | `0.0` | yes | How far above the players' feet the point it looks at is, in metres. It sits at its offset from that point, so a camera from the side can look at their middle. |
| `highest` | Highest look-at point | x, y and z, each -10000 to 10000 | `vec3(10000.0, 10000.0, 10000.0)` |  | The highest x, y and z the point it looks at may reach. Not used where gravity pulls towards a point, as on a round planet. |
| `lag` | Smoothing | number, 0 to 5 | `0.15` | yes | How long it takes to catch up, in seconds. 0 keeps it fixed on its target. |
| `lowest` | Lowest look-at point | x, y and z, each -10000 to 10000 | `vec3(-10000.0, -10000.0, -10000.0)` |  | The lowest x, y and z the point it looks at may reach, in metres: with highest, a box the view stays inside, so it never shows past the edge of the level. Not used where gravity pulls towards a point, as on a round planet. |
| `max_zoom_out` | Farthest pull-back | number, 1 to 20 | `4.0` |  | With frame all_players: the most it pulls back, in times its offset's length. More shows players further apart but makes them small. |
| `offset` | Where it sits | x, y and z, each -10000 to 10000 | `vec3(0.0, 12.0, 8.0)` |  | Where it sits from the players across, up and back, in metres. |
