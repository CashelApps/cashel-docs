---
title: "Police (police)"
description: "An officer or a police car: sees crimes, keeps a wanted one it sees hot, chases it (an officer on foot through orders to its creature, or go_to orders to its AI character that its scripts see as given by the game; a car through its driver's chase) and searches where it was last seen."
part: "game-files"
slug: "game-files/behaviours/police"
order: 468
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Police (police)

An officer or a police car: sees crimes, keeps a wanted one it sees hot, chases it (an officer on foot through orders to its creature, or `go_to` orders to its AI character that its scripts see as given by the game; a car through its driver's chase) and searches where it was last seen. It arrests by the chains of steps the game picks: arrest_on_foot for a wanted one on foot (held, the default, holds them within reach), and arrest_in_vehicle for one in a vehicle (never, the default; pinned; pinned_then_pulled; or steps written out). An officer riding a police car sees and pins with it. An arrest raises `arrested` on the one arrested, with the officer as the source.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `arrest_in_vehicle` | Arrest in a vehicle | an arrest chain: `never`, `held`, `pinned`, `pinned_then_pulled`, or steps in order from `pin`, `get_out`, `to_door`, `open_door`, `pull_out`, `hold` and `cuff`, split by commas, each with its seconds after it if it takes other than its usual time, ending with `cuff` | `"never"` |  | How it arrests a wanted one riding a vehicle, as a chain of steps: never doesn't; pinned has boxing their vehicle in for pin_seconds be the arrest; pinned_then_pulled pins it, gets out of its own vehicle, goes to their door, opens it, takes them out, holds and cuffs them; or write the steps. A suspect who gets free before the end (driving off, or out of reach) breaks the chain, and it starts again. |
| `arrest_on_foot` | Arrest on foot | an arrest chain: `never`, `held`, `pinned`, `pinned_then_pulled`, or steps in order from `pin`, `get_out`, `to_door`, `open_door`, `pull_out`, `hold` and `cuff`, split by commas, each with its seconds after it if it takes other than its usual time, ending with `cuff` | `"held"` |  | How it arrests a wanted one on foot, as a chain of steps: held holds them within reach for arrest_seconds and cuffs them; never doesn't arrest them; or write the steps, such as pin 1, hold 2, cuff for a top-down game's car cornered by patrol cars. |
| `arrest_seconds` | Arrest time | number, 0 to 30 | `1.0` | yes | How long it must hold them within reach, unless its chain gives its hold a time. |
| `arrest_within` | Arrests within | number, 0 to 10 | `1.5` |  | How near an officer must hold a wanted one to arrest them, in tiles (metres in 3D); 0 never arrests, as a car doesn't. |
| `chases_at` | Chases at | whole number, 1 to 5 | `1` |  | The fewest stars it chases someone for. |
| `pin_seconds` | Pin time | number, 0 to 30 | `2.0` | yes | How long a pin must hold, unless its chain gives its pin a time. |
| `pin_within` | Pins within | number, 0.5 to 30 | `6.0` | yes | How near it, or the vehicle it rides in, must stay to a stopped suspect's vehicle to pin it, in tiles (metres in 3D). |
| `sight` | Sight | number, 1 to 1000 | `40.0` |  | How far it sees, in tiles (metres in 3D), with nothing solid between. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `police.target` | keeps it; the object must carry it | its own object | Who it is after, plus one. |
| `police.close` | keeps it; the object must carry it | its own object | When its arrest step began to hold its target, plus one. |
| `police.chain` | keeps it; the object must carry it | its own object | Which arrest chain it works through: 0 none, 1 on foot, 2 in a vehicle. |
| `police.step` | keeps it; the object must carry it | its own object | The step of that chain it is on, from 0. |
| `police.step_at` | keeps it; the object must carry it | its own object | When it began that step, plus one. |
| `health.points` | reads it when carried | its own object | Out of health, it does nothing. |
| `ragdoll.limp` | reads it when carried | its own object | Knocked down, it does nothing. |
| `creature.order` | changes it when carried | its own object | An officer's creature is ordered to hunt or search. |
| `creature.order_target` | changes it when carried | its own object | Who the officer hunts. |
| `creature.order_x` | changes it when carried | its own object | Where the officer searches, across. |
| `creature.order_z` | changes it when carried | its own object | Where the officer searches, along. |
| `wanted.stars` | changes it when carried | the objects it acts on | An arrest ends the stars. |
| `wanted.seen` | changes it when carried | the objects it acts on | Seeing a wanted one keeps it hot. |
| `wanted.caught` | changes it when carried | the objects it acts on | An arrest is counted. |
| `wanted.caught_at` | changes it when carried | the objects it acts on | When it was arrested. |
