---
title: "Match (match)"
description: "Plays the game in rounds between sides: a warm-up, then rounds that put every player back on their side's start point, a winner for each round, sides that swap at half time, and a match won by rounds."
part: "game-files"
slug: "game-files/behaviours/match"
order: 461
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Match (match)

Plays the game in rounds between sides: a warm-up, then rounds that put every player back on their side's start point, a winner for each round, sides that swap at half time, and a match won by rounds. Put it on the world object. A side is every player whose team number is 1 up to `sides`. A screen shows it with texts like {world.match.round}, {world.match.seconds} and {world.match.won1}; anything gives the live round to a side by setting match.give.

Other name: `game_mode`.

Other name: `round_manager`.

Other name: `team_match`.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `fallen_held` | The fallen are held | yes or no | `true` |  | Whether a player who is out is held still until they are back, looking around but not walking or acting. Off lets them move, as a ghost or a spectator the game makes itself. |
| `freeze` | Freeze | number, 0 to 60 | `0.0` |  | Seconds each round holds its players still at their start points before it goes live, as a shooter's buying time does. They can look around, talk and buy from a trader, but not walk, attack, build or change what they carry. 0 has none. |
| `overtime` | Overtime | yes or no | `true` |  | Whether sides level after the last of `rounds` play on until one leads. Off ends the match as a draw. |
| `returns` | The fallen return | one of `next_round`, `after`, `in_waves` | `"next_round"` |  | When a player who is out comes back: at the next round, a number of seconds after going out, or all together every so many seconds. |
| `returns_after` | Return after | number, 0.1 to 600 | `5.0` |  | The seconds for `returns` after and in_waves. |
| `round_over` | Round over | number, 0 to 60 | `3.0` |  | Seconds between a round's end and the next round. |
| `round_time` | Round time | number, 0 to 3600 | `0.0` |  | How long a live round lasts, in seconds. 0 has no limit. |
| `rounds` | Rounds | whole number, 0 to 999 | `0` |  | The most rounds played: after that many the side with the most rounds wins. 0 has no limit. |
| `rounds_to_win` | Rounds to win | whole number, 0 to 999 | `3` |  | Rounds a side wins to win the match. 0 never ends it this way. |
| `sides` | Sides | whole number, 1 to 8 | `2` |  | How many sides play. For every player for themselves, the number of players. |
| `swap_after` | Sides swap after | whole number, 0 to 999 | `0` |  | The round after which the sides swap ends, once, as at half time. 0 never swaps. |
| `time_up_side` | Time-up side | whole number, 1 to 8 | `2` |  | The side that wins when time runs out and `when_time_up` is side. |
| `warm_up` | Warm-up | number, 0 to 600 | `5.0` |  | Seconds before the first round goes live. |
| `when_time_up` | When time is up | one of `draw`, `most_points`, `side` | `"draw"` |  | Who wins a round whose time runs out: nobody, the side whose players have the most points, or the side `time_up_side` names, such as the defenders. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `match.phase` | keeps it; the object must carry it | its own object | Its phase: 0 warm-up, 1 live, 2 round over, 3 half time, 4 match over, 5 the freeze before a round goes live. |
| `match.round` | keeps it; the object must carry it | its own object | The round being played, from 1; 0 in the warm-up. |
| `match.until` | keeps it; the object must carry it | its own object | The tick the phase ends; 0 has no end. |
| `match.seconds` | keeps it; the object must carry it | its own object | Whole seconds left in the phase, rounded up, for showing. |
| `match.live_at` | keeps it; the object must carry it | its own object | The tick the round went live. |
| `match.entered` | keeps it; the object must carry it | its own object | How many sides had a player when the round went live. |
| `match.won1` | keeps it; the object must carry it | its own object | Rounds won by a side. |
| `match.won2` | keeps it; the object must carry it | its own object | Rounds won by a side. |
| `match.won3` | keeps it; the object must carry it | its own object | Rounds won by a side. |
| `match.won4` | keeps it; the object must carry it | its own object | Rounds won by a side. |
| `match.won5` | keeps it; the object must carry it | its own object | Rounds won by a side. |
| `match.won6` | keeps it; the object must carry it | its own object | Rounds won by a side. |
| `match.won7` | keeps it; the object must carry it | its own object | Rounds won by a side. |
| `match.won8` | keeps it; the object must carry it | its own object | Rounds won by a side. |
| `match.winner` | keeps it; the object must carry it | its own object | The side that won the last round; 0 while a round is live, or when nobody won it. |
| `match.champion` | keeps it; the object must carry it | its own object | The side that won the match; 0 while it is played, or for a draw. |
| `match.give` | keeps it; the object must carry it | its own object | Anything gives the live round to a side by setting it: -1 ends it with no winner, -2 plays it again. |
| `match.points1` | keeps it; the object must carry it | its own object | A side's points: the sum of its players' score points. |
| `match.points2` | keeps it; the object must carry it | its own object | A side's points: the sum of its players' score points. |
| `match.points3` | keeps it; the object must carry it | its own object | A side's points: the sum of its players' score points. |
| `match.points4` | keeps it; the object must carry it | its own object | A side's points: the sum of its players' score points. |
| `match.points5` | keeps it; the object must carry it | its own object | A side's points: the sum of its players' score points. |
| `match.points6` | keeps it; the object must carry it | its own object | A side's points: the sum of its players' score points. |
| `match.points7` | keeps it; the object must carry it | its own object | A side's points: the sum of its players' score points. |
| `match.points8` | keeps it; the object must carry it | its own object | A side's points: the sum of its players' score points. |
| `score.points` | reads it when carried | the objects it acts on | Adds up each side's players' points, for its points and a round whose time runs out. |
| `team.number` | changes it when carried | the objects it acts on | Gives a player with no side the side with the fewest players, and moves players a side up when sides swap. |
| `respawn.now` | changes it when carried | the objects it acts on | Asks every player to come back as a round begins, and the fallen when their wait is over. |
| `out.at` | changes it when carried | the objects it acts on | Says when a player went out of the round. |
| `controls.off_until` | changes it when carried | the objects it acts on | Holds every player still until the freeze ends, and one who is out until they are back. A script that holds one itself sets `controls.off`. |
| `controls.off` | reads it when carried | the objects it acts on | Held still by the game's own rules. |
| `controls.stunned` | reads it when carried | the objects it acts on | Held still by an effect. |
| `controls.held` | reads it when carried | the objects it acts on | Yes while anything holds a player still. |
