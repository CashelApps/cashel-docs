---
title: "Weapon (weapon)"
description: "Shoots, swings or throws for the control that holds it, or by itself: a gun whose shots land at once, a melee swing, or a copy of another object fired or thrown."
part: "game-files"
slug: "game-files/behaviours/weapon"
order: 492
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Weapon (weapon)

Shoots, swings or throws for the control that holds it, or by itself: a gun whose shots land at once, a melee swing, or a copy of another object fired or thrown. On its own holdable object it fires for whoever holds it in hand, from their eyes towards the crosshair, and keeps its rounds when dropped. A hit on another player is judged as the shooter saw it, so a hit on screen lands even with network delay.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `aim` | Aim control | an input action's id | `"aim"` |  | The control held to aim it: its holder plays its clip set's aim clip while this or its fire control is held. |
| `aims_at` | Aims at | one of `facing`, `nearest_player` | `"facing"` |  | Who a weapon that fires by itself aims at: the way it faces, or the nearest player, a person's or an AI's, it may hurt who still has health and is within its `range` (its `reach` for melee). With nearest_player it holds its fire while no player is that near. A weapon a player holds goes on the way they look. For turrets, and for enemies that fight with a weapon. Other names: `target`, `targets`. Who a weapon that fires by itself aims at. |
| `arc` | Melee arc | number, 1 to 360 | `90.0` |  | How wide a melee swing sweeps, in degrees: 360 hits all round. |
| `auto_reload` | Reloads when empty | yes or no | `false` |  | Starts a reload as soon as the magazine is empty and there are rounds to load, whether the trigger is still pulled or not, as most shooters do. Off, it reloads by itself only when the trigger is pulled on an empty magazine. |
| `automatic` | Automatic | yes or no | `true` |  | Keeps firing while the control is held; off, it fires once for each press. |
| `blast` | Blast radius | number, 0 to 50 | `0.0` |  | How far from where its shot or copy ends everything with health is hurt, in metres; 0 is no blast. Walls shelter what is behind them. A copy's fuse is its `projectile` behaviour's `lifetime`. |
| `blast_least` | Blast damage at its edge | whole number, 0 to 100 | `25` |  | The share of its damage a blast does at its edge, in percent; it does all of it at the middle. |
| `blast_push` | Blast push | number, 0 to 1000000 | `0.0` |  | How hard its blast pushes bodies away and breaks breakable things, in newton-seconds at its middle, as `game.explode`'s pressure; 0 pushes and breaks nothing. |
| `break_push` | Break push | number, 0 to 1000000 | `5.0` |  | How hard each of a gun's shots pushes something breakable it meets, in newton-seconds: one at least as strong as its `break_strength` breaks, as a window shatters, so a shot goes on through a pane riding on a vehicle; a pane stronger than this, bulletproof glass, stops it. 5 breaks glass, ice and sand but not wood or stone; 0 breaks nothing. |
| `burst_shots` | Shots in a burst | whole number, 2 to 32 | `3` | yes | How many shots one pull of a burst weapon fires, `every` apart. |
| `burst_wait` | Wait after a burst | number, 0 to 60 | `0.3` | yes | How long a burst weapon waits after a burst before it can fire another, in seconds, on top of `every`. |
| `by_itself` | Fires by itself | yes or no | `false` |  | Fires whenever it is ready, with no control pressed, the way it faces unless `aims_at` says otherwise. For turrets and traps. Other names: `auto`, `autofire`. |
| `case` | Spent case | an object in the scene | none |  | What each shot throws out of the weapon's `eject` point: a spent case (a brass shell, a cartoon puff, a pixel spark) built along its length, front forward, in the game's own style; a template, like the flash. It flies out to the right and up, tumbling, and falls for `case_lasts` seconds. Its `start` sound plays as it leaves, so a clink can start after a short quiet beat. Drawn as built, never in the shot colour. |
| `case_lasts` | Spent case time | number, 0 to 10 | `0.6` |  | How long each case shows as it flies and falls, in seconds: short, so it is gone before it would reach the floor. |
| `case_speed` | Spent case speed | number, 0 to 50 | `2.5` |  | How fast each case leaves, in metres a second; each a little faster or slower than the next. |
| `charge_least` | Least charge | whole number, 0 to 100 | `25` | yes | The share of its damage, and of its copy's speed, a charge weapon fires with when let go at once, in percent; a full charge fires with all of it. |
| `charge_time` | Charge time | number, 0.05 to 60 | `1.0` | yes | How long a charge weapon is held to reach full charge, in seconds. |
| `clips` | Clip set | the start of clip names, such as `rifle` for `rifle_idle` and `rifle_fire`; empty for none | `""` |  | The start of the names of the clips its holder plays with it in hand, on the bones `mask` names while the legs walk and run on: `rifle` plays `rifle_idle` held, `rifle_aim` aiming, `rifle_fire` for each shot or swing, `rifle_reload` reloading, `rifle_equip` taken in hand and `rifle_holster` put away. A clip its holder's model lacks is skipped. On a character itself, the character plays them. |
| `damage` | Damage | whole number, 0 to 9999 | `20` | yes | How much health each shot, pellet, swing or fired copy takes from what it hits, before hit zones and armour. |
| `damage_type` | Damage type | a lower-case name the game makes up, letters, digits and `_`, such as `head` or `damage_bonus`; empty for none | `""` |  | The type of its damage, a name the game makes up, like fire or poison: what `resists`, and worn things with `resists`, take a share of. Empty is plain damage, which nothing resists. |
| `endless` | Endless spare rounds | yes or no | `true` |  | Reloading never runs out of spare rounds. |
| `every` | Time between shots | number, 0.02 to 60 | `0.1` | yes | The shortest time between two shots, swings or throws, in seconds. Other names: `fire_rate`, `rate_of_fire`. Shots a second become seconds between shots: fire_rate 10 is every 0.1. Other names: `cooldown`, `fire_interval`. Seconds between shots. |
| `falloff_from` | Damage falls from | number, 0 to 5000 | `0.0` |  | How far a gun's shot flies, in metres, before its damage starts to fall. |
| `falloff_least` | Least damage far away | whole number, 0 to 100 | `100` |  | The share of its damage a shot keeps from `falloff_to` on, in percent. |
| `falloff_to` | Damage least at | number, 0 to 5000 | `0.0` |  | How far a gun's shot flies, in metres, before its damage is at its least: it falls in a straight line from `falloff_from` to here. At or below `falloff_from`, damage never falls. |
| `fire` | Fire control | an input action's id | `"fire"` |  | The control that fires, swings or throws, for whoever controls it or holds it in hand. (Needed control when `by_itself` is `false`.) |
| `fires` | Fires | one of `trigger`, `burst`, `charge` | `"trigger"` |  | How a pull of its control fires a gun: trigger fires as `automatic` says; burst fires `burst_shots` shots for each pull, then waits `burst_wait`; charge builds while the control is held and fires when it is let go, harder the longer it was held. A melee weapon is always trigger. |
| `flash` | Muzzle flash | an object in the scene | none |  | What shows at the muzzle for a moment each time it fires or throws, its front forward, spun any way round. Its own light lights what is round it; its `start` sound plays there, as the impact object's plays where each shot strikes. |
| `flash_size` | Muzzle flash size | number, 0.01 to 100 | `1.0` |  | How big the flash is drawn, as a share of the flash object's own size. |
| `gives` | Gives the effect | an object in the scene | none |  | The effect it gives what it hits: the object that carries `effect`. What it hits needs `status`. A crate or car with `status` and no `health` is only given the effect: by a shot that ends on it or goes through it, a swing whose aim meets it first within reach, a fired copy that touches it, or a blast it is in and not sheltered from. |
| `hurts` | Hurts | one of `players`, `others`, `everyone`, `enemies`, `friends` | `"everyone"` |  | Who its hits hurt: players, everything but players, or everyone; enemies is everyone but its wielder's own team (a body with no team is hurt), and friends is only its wielder's own team. A team is `team.number`; 0 is none. Other names: `friendly_fire`, `team`. Choose who it hurts, not a yes-or-no flag. |
| `impact` | Impact mark | an object in the scene | none |  | What each shot, pellet or fired copy leaves where it strikes a wall, the ground or anything else that stays put: a decal or splat (a bullet hole, a paint splat, a scorch), built lying flat with its top facing up, in the game's own style and material. Make it a template, so it is never in play itself. It is turned to face out of the surface, spun any way round and kept as impact_lasts and marks_kept say, or until what it is on leaves play or breaks. A swing, and a strike on a body that moves, plays its sound only. |
| `impact_lasts` | Impact mark time | number, 0 to 3600 | `0.0` |  | How long each mark stays, in seconds; 0 keeps it until this weapon has left marks_kept newer marks. |
| `impact_size` | Impact mark size | number, 0.01 to 100 | `1.0` |  | How big each mark is drawn, as a share of the impact object's own size; each is a little bigger or smaller than the next. |
| `kind` | Kind | one of `hitscan`, `melee`, `projectile`, `thrown` | `"hitscan"` |  | How it hurts: a gun whose shots land at once (hitscan), a swing at what is in reach in front (melee), or a copy of another object fired straight (projectile) or thrown in an arc (thrown). Give a fired or thrown object the projectile behaviour and a moving body: what it strikes takes this weapon's damage, through hit zones and armour, credited to whoever fired it, and it stops there. |
| `knockback` | Knockback | number, 0 to 100 | `0.0` | yes | How hard each shot pushes each target away, in metres a second, once even when several pellets hit it. Each pellet still deals its own hit-zone damage; their combined damage judges a heavy hit. |
| `lob` | Throw angle | number, 0 to 89 | `15.0` |  | How far above the aim a thrown copy leaves, in degrees, so it flies in an arc. |
| `loudness` | Loudness | number, 0 to 2000 | `0.0` |  | How far its shot or throw is heard, in metres, by animals, AI characters and scripts that listen: a pistol about 150, a rifle 300, a bow 20. 0, the default, makes no noise anyone hears. |
| `magazine` | Rounds loaded | whole number, 0 to 9999 | `30` |  | How many rounds it holds when loaded; each shot or throw uses one. 0 needs none and never reloads. Other names: `clip_size`, `mag_size`. |
| `marks_kept` | Most marks kept | whole number, 1 to 512 | `128` |  | The most marks this weapon's shots leave at once: past them the oldest disappear. A game keeps 512 at most, of every weapon. |
| `mask` | Clip set bones | one of `none`, `upper_body`, `arms`, `left_arm`, `right_arm`, `head`, `legs` | `"upper_body"` |  | Which bones its clip set plays on in its holder's main hand, by the standard skeleton's groups, as a move graph's layers name them: `none` is every bone. |
| `most_struck` | Most struck by a swing | whole number, 1 to 32 | `1` |  | How many things one melee swing can hit, nearest first. Other names: `max_targets`, `cleave`. |
| `muzzle` | Where shots start | x, y and z, each -10 to 10 | `vec3(0.0, 0.6, 0.0)` |  | Where shots and swings start, in metres from the middle of what fires it, turned the way it looks: up a little for a character's eyes. Held in the hand of a player who sees through a camera, it shoots from their eyes towards the crosshair instead. A weapon in hand flashes, traces and throws its cases from its model's `muzzle` and `eject` points where the gun is drawn, posed by its holder's clips and rig controls; a model without them has them made at the front of its barrel and on its right side. |
| `object` | Fires | an object in the scene | none |  | The object a projectile or thrown weapon fires copies of. |
| `other_fire` | Other hand fire control | an input action's id | `"fire_other"` |  | The control that fires it while it is held in its holder's other hand, so two pistols fire one each. |
| `other_mask` | Clip set bones in the other hand | one of `none`, `upper_body`, `arms`, `left_arm`, `right_arm`, `head`, `legs` | `"left_arm"` |  | Which bones its clip set plays on in its holder's other hand, so two pistols each move their own arm. |
| `passes` | Goes through | whole number, 0 to 8 | `0` |  | How many bodies or thin walls one of a gun's shots or pellets goes through before it stops. |
| `passes_depth` | Thickest wall gone through | number, 0 to 2 | `0.0` |  | The thickest wall a shot goes through, in metres; 0 goes through bodies only. |
| `passes_keeps` | Damage kept going through | whole number, 0 to 100 | `50` |  | The share of its damage a shot keeps each time it goes through something, in percent. |
| `pellets` | Pellets | whole number, 1 to 32 | `1` |  | How many pellets each shot fires, each judged on its own, as a shotgun's. |
| `range` | Range | number, 0.1 to 5000 | `150.0` |  | How far a shot reaches, in metres. Walls and anything solid stop it sooner. |
| `reach` | Melee reach | number, 0.1 to 20 | `2.0` | yes | How far in front a melee swing reaches, in metres, from where it starts. |
| `recoil` | Recoil | number, 0 to 30 | `0.5` | yes | How far each shot kicks the aim up, in degrees. |
| `recoil_run` | Recoil run | whole number, 1 to 32 | `4` | yes | How many shots in a row kick the same way sideways. |
| `recoil_side` | Sideways recoil | number, 0 to 30 | `0.0` | yes | How far each shot kicks the aim sideways, in degrees: one way for the first `recoil_run` shots of a spray, the other way for the next, and so on, so a player can learn the pattern. |
| `recovery` | Recoil recovery | number, 0 to 720 | `10.0` |  | How fast the aim settles back after recoil, in degrees a second. |
| `reload` | Reload control | an input action's id | `"reload"` |  | The control that reloads. It also reloads by itself when fired empty, or as soon as it is empty with `auto_reload`. |
| `reload_time` | Reload time | number, 0 to 60 | `1.5` | yes | How long a reload takes, in seconds. |
| `rounds` | Rounds from the pack | an object in the scene | none |  | An `ammo` item its holder's pack carries that reloads it, one item for each round, instead of its own spare rounds. Empty reloads from its spare rounds. |
| `shot_colour` | Shot colour | x, y and z, each 0 to 1 | `vec3(1.0, 1.0, 1.0)` |  | The red, green and blue, each from 0 to 1, its marks, tracers and flashes are drawn in when they are in their own colour. |
| `spare` | Spare rounds | whole number, 0 to 99999 | `90` |  | How many spare rounds it starts with to reload from, unless they are endless. Other names: `reserve`, `reserve_ammo`, `ammo`. |
| `speed` | Projectile speed | number, 0 to 1000 | `40.0` | yes | How fast a projectile or thrown copy leaves, in metres a second. |
| `spread` | Spread | number, 0 to 45 | `0.5` | yes | How far a shot may stray from where it is aimed, in degrees. Every player's game strays the same way. |
| `spread_grows` | Spread growth | number, 0 to 45 | `0.0` | yes | How much its spread widens with each shot of a spray, in degrees. |
| `spread_most` | Most spread from firing | number, 0 to 45 | `5.0` | yes | The most firing widens its spread, in degrees. |
| `spread_moving` | Spread on the move | number, 0 to 10 | `0.0` | yes | How much its spread widens for each metre a second its wielder moves along the ground, in degrees. Fired from a seat with a seat_fire rule in a vehicle an AI drives, it widens with the ride too: the more the vehicle slides, bounces and speeds, scaled by its driver's driver_chaos (or driver_chase_chaos in a chase), so a calm driver adds nothing. |
| `spread_settles` | Spread settling | number, 0 to 720 | `10.0` | yes | How fast the spread that firing added settles back, in degrees a second. |
| `tinted` | Shots in their own colour | yes or no | `false` |  | Draws its marks, tracers and flashes in its shot colour, as a paintball gun's splats are its paint's: off draws them as their objects are built. |
| `tracer` | Tracer | an object in the scene | none |  | What each shot or pellet of a gun flies as, from the muzzle to where it ends: a thin glowing streak built along its length, its front forward, in the game's own style; a template, like the impact and flash. Its mark shows as it gets there. |
| `tracer_speed` | Tracer speed | number, 1 to 10000 | `400.0` |  | How fast a tracer flies, in metres a second. The shot itself lands at once: this is only how it looks. |
| `two_handed` | Needs both hands | yes or no | `false` |  | Whether it takes both hands to use, as a rifle, a shotgun or a bow does: a driver, whose other hand is on the wheel, can't use it from a driver's seat that says how its rider fires (seat_fire), and holds it until they get out. Off, as a pistol or a small machine gun, a driver fires it one-handed while steering. |
| `wind_up` | Melee wind-up | number, 0 to 10 | `0.25` | yes | How long a melee swing takes to land after the press, in seconds. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `weapon.ammo` | keeps it; the object must carry it | its own object | The rounds loaded. |
| `weapon.reserve` | keeps it; the object must carry it | its own object | The spare rounds. |
| `weapon.wait` | keeps it; the object must carry it | its own object | Counts down to the next shot or swing. |
| `weapon.reloading` | keeps it; the object must carry it | its own object | Counts down a reload. |
| `weapon.kick` | keeps it; the object must carry it | its own object | How far recoil has kicked the aim up. |
| `weapon.swing` | keeps it; the object must carry it | its own object | Counts down to a melee swing landing. |
| `weapon.swing_lag` | keeps it; the object must carry it | its own object | Used to judge a swing's hits fairly online. |
| `weapon.shots` | keeps it; the object must carry it | its own object | Counts the shots, for spread and effects. |
| `weapon.burst` | keeps it; the object must carry it | its own object | Counts the shots a burst still owes. |
| `weapon.charge` | keeps it; the object must carry it | its own object | Counts how long a charge weapon has been held. |
| `weapon.kick_side` | keeps it; the object must carry it | its own object | How far recoil has kicked the aim sideways. |
| `weapon.bloom` | keeps it; the object must carry it | its own object | How far firing has widened its spread. |
| `weapon.spray` | keeps it; the object must carry it | its own object | Counts the shots since its recoil and spread last settled, for its recoil pattern. |
| `look.yaw` | reads it when carried | its own object | Aims the way it looks. |
| `look.pitch` | reads it when carried | its own object | Aims up or down the way it looks. |
| `lock_on.target` | reads it when carried | its own object | Aims at what its player has locked on to. |
| `ragdoll.limp` | reads it when carried | its own object | Holds fire while its ragdoll is limp. |
| `ragdoll.down` | reads it when carried | its own object | Holds fire while it is down. |
| `team.number` | reads it when carried | the objects it acts on | The side of whoever hurts and of what is hit, for `hurts` `enemies` and `friends` and the world's `friendly_fire`. |
| `health.points` | changes it when carried | the objects it acts on | Takes health from what it hits. |
| `armour.points` | changes it when carried | the objects it acts on | Wears down the armour of what it hits. |
| `combat.hit_by` | changes it when carried | the objects it acts on | Says who hit them. |
| `tally.hurt_by1` | changes it when carried | the objects it acts on | Puts whom the hit counts for first among the three hitters a body's tally keeps. |
| `tally.hurt_by2` | changes it when carried | the objects it acts on | Moves the hitter before down one. |
| `tally.hurt_by3` | changes it when carried | the objects it acts on | Moves the one before that down, dropping the oldest. |
| `tally.hurt_at1` | changes it when carried | the objects it acts on | Says when it was hit. |
| `tally.hurt_at2` | changes it when carried | the objects it acts on | Moves that hitter's tick down with it. |
| `tally.hurt_at3` | changes it when carried | the objects it acts on | Moves that hitter's tick down with it. |
| `combat.last_hit` | changes it when carried | the objects it acts on | Says how hard they were hit. |
| `combat.zone` | changes it when carried | the objects it acts on | Says which part was hit. |
| `status.give` | changes it when carried | the objects it acts on | Gives its effect to what it hurts. |
| `status.giver` | changes it when carried | the objects it acts on | Says who gave the effect. |
| `status.damage_dealt` | reads it when carried | the objects it acts on | Each hit deals that share of its damage, by whoever fires, swings or throws it, read as it lands. |
| `status.damage_taken` | reads it when carried | the objects it acts on | What it hits takes that share of each hit, before its resistances and armour. |
| `ragdoll.limp` | changes it when carried | the objects it acts on | Knocks a ragdoll limp with a heavy hit. |
| `character.vx` | changes it when carried | the objects it acts on | Knocks a character back. |
| `character.vy` | changes it when carried | the objects it acts on | Lifts a character a little as it knocks it back. |
| `character.vz` | changes it when carried | the objects it acts on | Knocks a character back. |
| `aim.blocked` | changes it when carried | the objects it acts on | Says when cover would stop a shot from the weapon its player holds, for the crosshair to show. |
| `aim.spread` | changes it when carried | the objects it acts on | Says how wide the weapon its player holds would stray now, for the crosshair to show. |
| `controls.held` | reads it when carried | its own object | Fires nothing while what holds it is held still, and loses a charge or a burst under way. |
