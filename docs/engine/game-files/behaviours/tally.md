---
title: "Tally (tally)"
description: "Counts kills, deaths and assists for this body into bars the game names, and gives a player its place."
part: "game-files"
slug: "game-files/behaviours/tally"
order: 484
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Tally (tally)

Counts kills, deaths and assists for this body into bars the game names, and gives a player its place. Put it on every body that can be taken out or can take another out. The bars are `stat` bars, such as kills, or `score` for its points. A screen shows them with texts like {@me.kills.points} and {@me.tally.place}. Every hit counts for whoever landed it, and one from a bullet it fired, a trap it set down or an effect it gave counts for the body that made it. A player given a new body doesn't get the kills of what its old body left behind. A hazard nobody made, such as a spike the game placed, counts for nobody. The body that takes another out hears `took_out`, and the body taken out hears `out`.

Other name: `leaderstats`. Counts into bars named with `stat`; a screen shows them.

Other name: `scoreboard`. Counts into bars named with `stat`; a screen shows them.

Other name: `kda`. Counts into bars named with `stat`; a screen shows them.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `assists` | Assists go to | a name the game gives its shared state, such as `stamina`: 1 to 64 lower-case letters, digits or `_`, starting with a letter; empty for none | `""` |  | The bar that goes up by one when a body it hit just before is taken out by another. Empty counts none. |
| `credit_within` | Credit within | number, 0.1 to 60 | `5.0` |  | How long after a hit on this body its hitter still gets the kill or an assist when it runs out of health, in seconds. |
| `deaths` | Deaths go to | a name the game gives its shared state, such as `stamina`: 1 to 64 lower-case letters, digits or `_`, starting with a letter; empty for none | `""` |  | The bar that goes up by one each time its own health runs out. Empty counts none. |
| `kill_adds` | A kill adds | whole number, 0 to 1000000 | `1` |  | Points one kill adds to that bar. |
| `kills` | Kills go to | a name the game gives its shared state, such as `stamina`: 1 to 64 lower-case letters, digits or `_`, starting with a letter; empty for none | `""` |  | The bar that goes up when this body takes out another body that carries `tally`: a bar named with `stat`, such as kills, or `score` for its points. Empty counts none. |
| `ranks_by` | Ranked by | a name the game gives its shared state, such as `stamina`: 1 to 64 lower-case letters, digits or `_`, starting with a letter; empty for none | `""` |  | The bar a player's place is worked out from, the most first. Empty gives it no place. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `tally.was_out` | keeps it; the object must carry it | its own object | Whether its running out of health has been counted, so it is counted once. |
| `tally.lost` | keeps it; the object must carry it | its own object | Says its lives just took a life, or began the wait for one, so a life given back at once is still counted. |
| `tally.hurt_by1` | keeps it; the object must carry it | its own object | Its latest hitter. |
| `tally.hurt_by2` | keeps it; the object must carry it | its own object | The hitter before. |
| `tally.hurt_by3` | keeps it; the object must carry it | its own object | The one before that. |
| `tally.hurt_at1` | keeps it; the object must carry it | its own object | The tick that hitter last hit it. |
| `tally.hurt_at2` | keeps it; the object must carry it | its own object | The tick that hitter last hit it. |
| `tally.hurt_at3` | keeps it; the object must carry it | its own object | The tick that hitter last hit it. |
| `tally.place` | keeps it; the object must carry it | its own object | Its place among the players, from 1; 0 with none. |
| `tally.of` | keeps it; the object must carry it | its own object | How many players are placed. |
| `health.points` | reads it when carried | its own object | Counts it out when its health runs out. |
| `team.number` | reads it when carried | the objects it acts on | The sides of a body and its hitters: taking out your own side counts nothing. |
| `<kills>.points` | changes it when carried | its own object | The bar its kills go into. |
| `<deaths>.points` | changes it when carried | its own object | The bar its deaths go into. |
| `<assists>.points` | changes it when carried | its own object | The bar its assists go into. |
| `<ranks_by>.points` | reads it when carried | its own object | The bar its place is worked out from. |
