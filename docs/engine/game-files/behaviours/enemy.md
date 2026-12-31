---
title: "Enemy (enemy)"
description: "Moves on its own: stands or patrols back and forth, and chases or runs from players who come near, or from whoever comes near of the kind its among settings name."
part: "game-files"
slug: "game-files/behaviours/enemy"
order: 444
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Enemy (enemy)

Moves on its own: stands or patrols back and forth, and chases or runs from players who come near, or from whoever comes near of the kind its among settings name. In 3D, a walking enemy needs a kinematic body and stands on a collider sized from its model when none is sized; it steps down drops no deeper than safe_drop and stops at deeper edges, is knocked back by hits and swims in deep water. A flyer keeps its own collider.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `among_carrying` | Among those carrying | a shared-state component's name, such as `health`; empty for any | `""` |  | With targets among: only bodies that carry this shared state, such as health or the game's own fighter; empty for any. The game must declare it. |
| `among_fallen` | Among the fallen | yes or no | `false` |  | With targets among: whether a body out of health (health.points at 0) still counts. Off, it turns from one it has downed to the next. |
| `among_object` | Among copies of | an object in the scene | none |  | With targets among: only this object and its copies; none for any. |
| `among_team` | Among team | one of `any`, `other`, `same`, `number` | `"any"` |  | With targets among: only bodies on a team, by their team.number. other takes any team but its own body's (its enemies), same its own (its friends), number the team among_team_number names, and any (the default) leaves teams out. A body on no team (team.number 0 or none) counts for neither other nor same. |
| `among_team_number` | Among team number | whole number, 0 to 9999 | `1` |  | With targets among and among_team number: the team it takes, 0 through 9999. |
| `breath` | Holds its breath for | number, 0 to 3600 | `30.0` |  | How long it stays under before it comes up for air, when it dives, in seconds: it turns for the surface in time to be up by then, however deep it went. 0 never needs air, as a fish. |
| `climb_out_height` | Highest climb out | number, 0 to 5 | `0.6` |  | The tallest edge it pulls itself up onto out of the water, in metres above the surface, when it swims. |
| `dive_depth` | Swims under at | number, 0 to 100 | `1.0` |  | How deep the top of it swims under the surface as it goes about, when it dives, in metres; never deeper than the water lets it. |
| `dives` | Dives | yes or no | `false` |  | Swims under the water rather than at its surface when it swims, as a fish, an otter, a diving bird or a shark does: it keeps dive_depth under as it goes about, dives after what it chases and down away from what it runs from, rests on the bottom, and comes up for air every breath seconds. Off, it swims at the surface. |
| `moves` | Moves | one of `across`, `any_direction` | `"across"` |  | Only left and right, for platformers, or in any direction, for top-down games and flyers. In 3D it walks along the ground, or flies in any direction. |
| `near_speed` | Chasing speed | number, 0 to 100 | `3.0` | yes | How fast it chases or runs away, in tiles (metres in 3D) a second. |
| `patrol_distance` | Patrol distance | number, 0.1 to 1000 | `4.0` |  | How far it walks before turning round, in tiles (metres in 3D). It also turns when something blocks it. In 3D it patrols the way it starts facing. |
| `personal_space` | Personal space | number, 0 to 4 | `1.1` |  | For walking chasers on shared 3D routes, the distance in metres from another chaser’s centre at which this one starts to step away. Zero turns off its step aside. |
| `safe_drop` | Deepest drop | number, 0 to 1000 | `3.0` |  | In 3D, the deepest drop in metres a walking enemy steps off. At a deeper edge, or one over nothing, it stops: a chaser whose target it can't reach waits there facing them and chases again once it can, and a patrol turns round. 1000 walks off every edge. One that falls out of the world, with no floor under it, leaves play unless it has lives. |
| `sight` | Sight | number, 0 to 1000 | `6.0` | yes | How near a player (or one of its targets) must be for it to notice, in tiles (metres in 3D). |
| `speed` | Walking speed | number, 0 to 100 | `2.0` | yes | How fast it patrols, in tiles (metres in 3D) a second. |
| `swim_depth` | Swims at | number, 0.05 to 1 | `0.55` |  | How much of its height is under the water while it swims along, from 0.05 to 1: lower floats it higher, as a dog paddles with its back out. It swims once the water is about this deep, and wades where it is shallower. |
| `swim_run_speed` | Fast swimming speed | number, 0 to 50 | `3.0` | yes | Its top speed swimming when it runs, flees or charges, in metres a second. |
| `swim_speed` | Swimming speed | number, 0 to 50 | `2.0` | yes | Its top speed swimming as it goes about, in metres a second. |
| `swims` | Swims | yes or no | `true` |  | Swims in water as it patrols, chases or runs, at swim_speed (swim_run_speed chasing or running away), with a dynamic body in 2D. In side-on 2D it floats, dives when dives is on and pulls out onto a bank no higher than climb_out_height; in top-down 2D it swims across deep water and wades in shallows. In 3D, a walking one with a kinematic body swims, rides waves and climbs out; a flyer never swims. Off, it moves as it does on dry ground and a side-on one sinks to the bottom. |
| `targets` | Goes for | one of `players`, `among` | `"players"` |  | Whom it chases or runs from: players, the nearest player in sight; or among, the nearest body in sight of the kind its among settings name (a team by team.number, what it carries, which object), kept until another comes in much nearer, as an AI character's among picks. |
| `tread_depth` | Floats at | number, 0.05 to 1 | `0.8` |  | How much of its height is under the water while it floats still, from 0.05 to 1. |
| `when_alone` | With no player near | one of `stand`, `patrol` | `"patrol"` |  | It stands still, or patrols back and forth. |
| `when_near` | When a player comes near | one of `ignore`, `chase`, `flee` | `"ignore"` |  | It keeps doing what it was doing, chases the nearest player (or of its targets), or runs away. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `swim.swimming` | changes it when carried | its own object | Says whether it is swimming, for scripts and move graphs. |
| `swim.depth` | changes it when carried | its own object | Says how far under the water the top of it is, for a script that drowns it. |
| `swim.under` | changes it when carried | its own object | Counts how long it has been under since it last had its head out, so one that dives comes up for air. |
| `enemy.direction` | keeps it; the object must carry it | its own object | Which way it is patrolling. |
| `enemy.walked` | keeps it; the object must carry it | its own object | How long it has walked this way. |
| `picked.chasing` | keeps it; the object must carry it (only with `targets` `among`) | its own object | Whom it chases or runs from among its targets, kept until another comes in much nearer. |
| `character.vx` | keeps it; the object must carry it (3D games only) | its own object | Remembers how fast a hit knocks it across, when the game moves it. |
| `character.vy` | keeps it; the object must carry it (3D games only) | its own object | Remembers how fast it falls, or a hit lifts it, when the game moves it. |
| `character.vz` | keeps it; the object must carry it (3D games only) | its own object | Remembers how fast a hit knocks it along, when the game moves it. |
| `reacts.about` | changes it when carried | its own object | Whom it goes for, so its reactions hear it notice and lose them. |
| `facing.x` | changes it when carried | its own object | Turns it left or right the way it moves. |
| `facing.y` | changes it when carried | its own object | Turns it up or down the way it moves. |
| `status.move_speed` | reads it when carried | its own object | Patrols, chases, runs and swims at that share of its speeds, while a lasting effect slows or speeds it; a patrol still turns after its distance, even when the slow starts or ends on the way. |
| `controls.held` | reads it when carried | its own object | Neither walks nor chases while it is held still. |
