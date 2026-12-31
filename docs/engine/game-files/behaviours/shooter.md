---
title: "Shooter (shooter)"
description: "Fires copies of another object, such as arrows or fireballs, the way it faces, at the nearest player, or at whoever is nearest of the kind its among settings name."
part: "game-files"
slug: "game-files/behaviours/shooter"
order: 478
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Shooter (shooter)

Fires copies of another object, such as arrows or fireballs, the way it faces, at the nearest player, or at whoever is nearest of the kind its among settings name. Its shots count their kills for whoever fires them, spare that side when `friendly_fire` is off and deal by that body's `damage_dealt`, unless the shot carries its own `tally`, `team` or `status`. In 3D, a turret whose shots should know hit zones, armour and who fired is a `weapon` with `by_itself` and `aims_at`.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `aim` | Aims | one of `facing`, `nearest_player`, `among` | `"facing"` |  | The way it faces (in 3D, the way it looks if it has mouse look), at the nearest player in range, or among: at the nearest body in range of the kind its among settings name (a team by team.number, what it carries, which object), kept until another comes in much nearer, as an AI character's among picks. A turret that shoots only the other team aims among with among_team other. |
| `among_carrying` | Among those carrying | a shared-state component's name, such as `health`; empty for any | `""` |  | With aim among: only bodies that carry this shared state, such as health or the game's own fighter; empty for any. The game must declare it. |
| `among_fallen` | Among the fallen | yes or no | `false` |  | With aim among: whether a body out of health (health.points at 0) still counts. Off, it turns from one it has downed to the next. |
| `among_object` | Among copies of | an object in the scene | none |  | With aim among: only this object and its copies; none for any. |
| `among_team` | Among team | one of `any`, `other`, `same`, `number` | `"any"` |  | With aim among: only bodies on a team, by their team.number. other takes any team but its own body's (its enemies), same its own (its friends), number the team among_team_number names, and any (the default) leaves teams out. A body on no team (team.number 0 or none) counts for neither other nor same. |
| `among_team_number` | Among team number | whole number, 0 to 9999 | `1` |  | With aim among and among_team number: the team it takes, 0 through 9999. |
| `by_itself` | Fires by itself | yes or no | `false` |  | Fires whenever it is ready, with no control pressed. For turrets and enemies. Other names: `auto`, `autofire`. |
| `fire` | Fire control | an input action's id | `"fire"` |  | The control that fires, for the player who controls it. (Needed control when `by_itself` is `false`.) |
| `object` | Fires | an object in the scene | none |  | The object it fires copies of. Give that object the projectile behaviour. |
| `range` | Range | number, 0 to 1000 | `12.0` |  | How near a player (or one of its kind, aiming among) must be for it to aim at them, in tiles (metres in 3D). |
| `reload` | Time between shots | number, 0.02 to 60 | `0.4` | yes | The shortest time between two shots, in seconds. Other name: `fire_rate`. Shots a second become seconds between shots: fire_rate 10 is reload 0.1. Other names: `cooldown`, `interval`. Seconds between shots. |
| `speed` | Shot speed | number, 0 to 1000 | `12.0` | yes | How fast its shots fly, in tiles (metres in 3D) a second. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `shooter.wait` | keeps it; the object must carry it | its own object | Counts down to the next shot. |
| `picked.shooting` | keeps it; the object must carry it (only with `aim` `among`) | its own object | Whom it shoots at among its kind, kept until another comes in much nearer. |
| `facing.x` | reads it when carried | its own object | Fires left or right the way it faces. |
| `facing.y` | reads it when carried | its own object | Fires up or down the way it faces. |
| `look.yaw` | reads it when carried | its own object | In 3D, fires the way it looks. |
| `look.pitch` | reads it when carried | its own object | In 3D, fires up or down the way it looks. |
| `health.points` | reads it when carried | its own object | Holds its fire while it is out of health. |
| `controls.held` | reads it when carried | its own object | Holds its fire while it is held still. |
