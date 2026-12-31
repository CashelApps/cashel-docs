---
title: "Creature (creature)"
description: "A wild animal, a zombie or a companion that lives on its own: prey grazes and runs from danger, a predator stalks, attacks and gives up, a zombie follows noise and sight, and a companion keeps near its player."
part: "game-files"
slug: "game-files/behaviours/creature"
order: 437
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Creature (creature)

A wild animal, a zombie or a companion that lives on its own: prey grazes and runs from danger, a predator stalks, attacks and gives up, a zombie follows noise and sight, and a companion keeps near its player. Creatures of one kind near each other move as a herd, pack or horde. In 3D, it walks on the ground with a kinematic body, which follows the ground and turns the way it goes, and a collision shape: one showing a model that sets no collider size stands on a capsule as wide as the model's narrower side and as tall as the model, from the model's feet up. A dynamic or static body, no body or a collider of none leaves it unable to walk. Past the world's `far_beyond` from every player it costs less and may act a little differently, and plays in full again near a player or when something happens to it.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `acts_like` | Acts like | one of `prey`, `predator`, `zombie`, `companion` | `"prey"` |  | Prey (a deer or rabbit: grazes, notices danger and runs), a predator (a wolf or bear: stalks, charges, bites, gives up and goes home), a zombie (shambles about, follows noise and sight, never runs away) or a companion (a dog, a horse or a pet: keeps near the nearest player it notices, walks or runs after them by the walking map, stands by them and steps out of their way; it hunts nothing, nothing hunts it, and hurt it shies off a moment and comes back). |
| `among_carrying` | Among those carrying | a shared-state component's name, such as `health`; empty for any | `""` |  | With hunts among: only bodies that carry this shared state, such as health or the game's own fighter; empty for any. The game must declare it. |
| `among_fallen` | Among the fallen | yes or no | `false` |  | With hunts among: whether a body out of health (health.points at 0) still counts. Off, it turns from one it has downed to the next. |
| `among_object` | Among copies of | an object in the scene | none |  | With hunts among: only this object and its copies; none for any. |
| `among_team` | Among team | one of `any`, `other`, `same`, `number` | `"any"` |  | With hunts among: only bodies on a team, by their team.number. other takes any team but its own body's (its enemies), same its own (its friends), number the team among_team_number names, and any (the default) leaves teams out. A body on no team (team.number 0 or none) counts for neither other nor same. |
| `among_team_number` | Among team number | whole number, 0 to 9999 | `1` |  | With hunts among and among_team number: the team it takes, 0 through 9999. |
| `attack_damage` | Attack damage | whole number, 0 to 999 | `1` |  | How much health each bite or strike takes. |
| `attack_every` | Time between attacks | number, 0.1 to 60 | `1.0` | yes | The shortest time between two bites or strikes, in seconds. |
| `attack_reach` | Attack reach | number, 0.2 to 20 | `1.6` |  | How near its quarry must be for it to bite or strike, in metres: across between their middles, and up or down between the nearest parts of their bodies. |
| `awake` | Awake | one of `always`, `day`, `night` | `"always"` |  | When it is about: always, by day (it sleeps at night) or by night. A sleeping creature sees and hears only what comes near. |
| `body_lasts` | Body lasts | number, 0 to 3600 | `60.0` |  | How long its body lies where it fell before leaving play, in seconds. |
| `breaks_through` | Breaks through | yes or no | `true` |  | While it hunts, or a zombie goes to look, it bangs on a door, barricade or wall in its way until it gives way. Only things with health give way, and the banging carries. |
| `breath` | Holds its breath for | number, 0 to 3600 | `30.0` |  | How long it stays under before it comes up for air, when it dives, in seconds: it turns for the surface in time to be up by then, however deep it went. 0 never needs air, as a fish. |
| `charge_distance` | Charges when this near | number, 0 to 500 | `10.0` |  | A predator creeps up on its quarry until this near, in metres, then charges. |
| `climb_out_height` | Highest climb out | number, 0 to 5 | `0.6` |  | The tallest edge it pulls itself up onto out of the water, in metres above the surface, when it swims. |
| `day_length` | Length of a day | number, 1 to 1440 | `24.0` |  | How long a whole day and night last, in minutes of play, when the world keeps no clock of its own; a world's clock wins. |
| `dive_depth` | Swims under at | number, 0 to 100 | `1.0` |  | How deep the top of it swims under the surface as it goes about, when it dives, in metres; never deeper than the water lets it. |
| `dives` | Dives | yes or no | `false` |  | Swims under the water rather than at its surface when it swims, as a fish, an otter, a diving bird or a shark does: it keeps dive_depth under as it goes about, dives after what it chases and down away from what it runs from, rests on the bottom, and comes up for air every breath seconds. Off, it swims at the surface. |
| `field_of_view` | Field of view | number, 10 to 360 | `220.0` |  | How wide it sees, in degrees: about 300 for a deer, 180 for a wolf, 120 for a zombie. Anything very near is noticed whichever way it faces. |
| `flee_distance` | Runs when this near | number, 0 to 500 | `12.0` |  | Prey runs when danger comes this near, in metres; further away it only watches. |
| `give_up` | Gives up after | number, 0 to 3600 | `20.0` |  | A predator stops a hunt after this long and goes home; a zombie stops looking for what it heard or lost sight of. In seconds; 0 never gives up. |
| `gives` | Gives the effect | an object in the scene | none |  | The effect it gives what it hurts: the object that carries `effect`. Its target needs `status`. A bite gives it as it lands, such as bleeding from a zombie's bite; a bite on something still safe from the last, and banging on a door or wall, give nothing. |
| `hearing` | Hearing | number, 0 to 4 | `1.0` | yes | How keen its ears are: 1 hears a noise as far as it carries, 2 twice as far, 0 hears nothing. |
| `herd` | Herd | whole number, 0 to 999 | `1` |  | Creatures that act alike, and play the same kind, with the same herd number are one herd, pack or horde when near each other. Give two kinds of deer, or two rival packs, different numbers. |
| `herd_range` | Herd range | number, 0 to 100 | `8.0` |  | Others of its kind this near are its herd, pack or horde: it keeps near them, and a fright, a quarry or a find spreads between them. In metres; 0 lives alone. |
| `home_range` | Home range | number, 0 to 1000 | `20.0` |  | How far from home it wanders while calm, in metres. Home is where it first stood. |
| `hungry_after` | Goes hungry after | number, 0.5 to 1440 | `8.0` |  | How long it takes to go from full to starving, in minutes of play. |
| `hunts` | Hunts | one of `players`, `animals`, `both`, `among` | `"players"` |  | What a predator or zombie goes after: players, animals (other creatures that act like prey) or both; or among, any body it notices of the kind its among settings name (a team by team.number, what it carries, which object), such as zombies after anyone on another team carrying health (zombies carry health too, so give the horde a team of its own) or a guard dog that leaves its own team alone. Among, it keeps its quarry until another comes in much nearer, as an AI character's among picks. Prey runs from players, predators and zombies. |
| `hunts_as_team` | Hunts as a team | yes or no | `true` |  | A predator's pack fans out round its quarry, waits for its mates before charging, and cuts off the way it runs. |
| `hunts_by` | Hunts by | one of `stalking`, `lurking` | `"stalking"` |  | How a predator hunts: stalking (it creeps up on what it sees, then charges) or lurking (an ambush hunter, as an alligator, a pike or a big cat at a waterhole: hungry, it lies in wait by water it knows, where others come to drink, or at home; in water it floats low with its eyes out, or on the bottom if it dives; it is hard to see until close, and bursts at quarry that comes within charge_distance, giving up after give_up seconds and going back to wait). |
| `keeps_near` | Keeps this near | number, 0.5 to 50 | `2.5` | yes | A companion goes after its player once further from them than this, in metres, and stands by them once within it. |
| `kind` | Kind | one of the game's creature kinds, by name (`creature_kinds/<kind>.json`), or a preset: `prey`, `predator`, `zombie` or `companion`; empty for none | `""` |  | The creature kind it plays, by name: one of the game's own kinds (each in creature_kinds/\<kind>.json, saying whom it hunts, fears and follows, its needs and how it decides, in trees of checks and doings) or a preset, prey, predator, zombie or companion, which plays as acts_like does and a game can copy and change. Its body numbers (speeds, sight, distances, attacks) stay these settings. Left empty, or naming a kind the game doesn't have, it plays acts_like. |
| `leash` | Strays at most | number, 0 to 10000 | `80.0` |  | A predator gives up a hunt that takes it this far from home, in metres. 0 has no limit. |
| `leaves` | Leaves when killed | an object in the scene | none |  | What it leaves where it falls when its health runs out, such as meat, hide or bone for players to pick up. Give it health that stays when out, so the body can be found. |
| `leaves_count` | How many it leaves | whole number, 0 to 20 | `1` |  | How many of that it leaves. |
| `lives_in` | Lives in | one of `land`, `water`, `both` | `"land"` |  | Where it is at home: land (it keeps out of deep water, swimming it only to save a long way round), water (a fish: it wanders, rests and runs only where it can swim, goes round the shore as a wall, and flops back in when stranded) or both (an otter, an alligator, a hippo or a duck: in and out of the water as it likes, wandering, resting and hunting in either). Water and both need swims on. |
| `needs` | Gets hungry and thirsty | yes or no | `true` |  | Prey grazes and goes down to water it knows; a predator hunts when hungry, lets prey be once it has eaten, and eats its kill with its pack. |
| `personal_space` | Personal space | number, 0 to 4 | `1.1` | yes | Distance in metres from another creature’s centre at which this one starts to step away. Increase it to spread a herd, lower it for a tighter group or use zero to stop stepping apart. This leaves its collider alone. |
| `run_costs` | Running costs | number, 0 to 1000000 | `10.0` | yes | Points a second running takes from that bar. |
| `run_speed` | Running speed | number, 0 to 50 | `7.0` | yes | How fast it runs away or charges, in metres a second. Other name: `sprint_speed`. Metres a second in 3D, tiles a second in 2D. |
| `run_spends` | Running spends | a name the game gives its shared state, such as `stamina`: 1 to 64 lower-case letters, digits or `_`, starting with a letter; empty for none | `""` |  | The bar running takes from, such as stamina: a stat on the same object. With too little left it walks until the bar holds a second's worth again. Empty runs for free. |
| `safe_drop` | Deepest drop | number, 0 to 1000 | `3.0` |  | The deepest drop in metres it steps off. At a deeper edge, or one over nothing, it stops, facing its way, and goes on once its way leads somewhere it can stand. 1000 walks off every edge. One that falls out of the world, with no floor under it, leaves play unless it has lives. |
| `searches` | Searches | yes or no | `true` |  | A predator or zombie that finds nothing where it heard something searches round it, further out each time, before it gives up. |
| `sight` | Sight | number, 0 to 500 | `25.0` | yes | How far it sees, in metres. |
| `start_hour` | Time at the start | number, 0 to 24 | `8.0` |  | The hour of the day when the game starts, from 0 to 24, when the world keeps no clock of its own. Day is 6 to 18. |
| `straight_ways` | Straight ways | yes or no | `false` |  | It heads straight for where it is going, turning only at corners, the shortest way. Set it on every new creature; off, its way may bend a little where it needn't. |
| `swim_depth` | Swims at | number, 0.05 to 1 | `0.6` |  | How much of its height is under the water while it swims along, from 0.05 to 1: lower floats it higher, as a dog paddles with its back out. It swims once the water is about this deep, and wades where it is shallower. |
| `swim_run_speed` | Fast swimming speed | number, 0 to 50 | `2.2` | yes | Its top speed swimming when it runs, flees or charges, in metres a second. |
| `swim_speed` | Swimming speed | number, 0 to 50 | `1.2` | yes | Its top speed swimming as it goes about, in metres a second. |
| `swims` | Swims | yes or no | `true` |  | Swims in any water too deep to wade, as a deer crosses a river or a dog paddles: once the water is as deep as where it swims along it floats with its head out and strokes the way it is going, at swim_speed (swim_run_speed when it runs or charges), carried by the current and lifted by the waves, stands again where its feet touch, and pulls itself out onto a bank or edge no more than climb_out_height above the water. Prey and predators go round deep water on a walking map unless the way round is much longer; zombies wade straight in. It plays its model's swim clip swimming along and tread floating still, when the model has them. Off, it sinks and walks along the bottom. |
| `thirsty_after` | Goes thirsty after | number, 0.5 to 1440 | `6.0` |  | How long it takes to go from no thirst to parched, in minutes of play. |
| `tread_depth` | Floats at | number, 0.05 to 1 | `0.8` |  | How much of its height is under the water while it floats still, from 0.05 to 1. |
| `walk_speed` | Walking speed | number, 0 to 50 | `1.5` | yes | How fast it wanders, stalks and goes to look, in metres a second. |
| `walls_block_sight` | Walls block sight | yes or no | `true` |  | It sees only what nothing solid hides. |
| `young` | Young | yes or no | `false` |  | A young one keeps close to the nearest grown one of its herd, and hunters pick it out. The herd's leader is its eldest grown one. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `swim.swimming` | changes it when carried | its own object | Says whether it is swimming, for scripts and move graphs. |
| `swim.depth` | changes it when carried | its own object | Says how far under the water the top of it is, for a script that drowns it. |
| `swim.under` | changes it when carried | its own object | Counts how long it has been under since it last had its head out, so one that dives comes up for air. |
| `creature.mood` | keeps it; the object must carry it | its own object | What it is doing. |
| `creature.timer` | keeps it; the object must carry it | its own object | How long it has been doing it. |
| `creature.target` | keeps it; the object must carry it | its own object | What it runs from or hunts. |
| `creature.goal_x` | keeps it; the object must carry it | its own object | Where it is heading, across. |
| `creature.goal_y` | keeps it; the object must carry it | its own object | Where it is heading, up. |
| `creature.goal_z` | keeps it; the object must carry it | its own object | Where it is heading, along. |
| `creature.home_x` | keeps it; the object must carry it | its own object | Where it lives, across. |
| `creature.home_y` | keeps it; the object must carry it | its own object | Where it lives, up. |
| `creature.home_z` | keeps it; the object must carry it | its own object | Where it lives, along. |
| `creature.homed` | keeps it; the object must carry it | its own object | Whether it has taken a home. |
| `creature.unseen` | keeps it; the object must carry it | its own object | How long since its quarry was last seen, by it or its herd. |
| `creature.cooldown` | keeps it; the object must carry it | its own object | Counts down to its next attack, or until it hunts or looks again. Below zero it counts up to the moment its bite lands, its attack clip's `hit` marker. |
| `creature.hunger` | keeps it; the object must carry it | its own object | How hungry it is. |
| `creature.thirst` | keeps it; the object must carry it | its own object | How thirsty it is. |
| `creature.felt` | keeps it; the object must carry it | its own object | The health it last felt, so it knows when it is hurt. |
| `creature.foe` | keeps it; the object must carry it | its own object | Who last hurt it. |
| `creature.foe_age` | keeps it; the object must carry it | its own object | How long since it was hurt. |
| `creature.danger_x` | keeps it; the object must carry it | its own object | Where it last met danger, across. |
| `creature.danger_z` | keeps it; the object must carry it | its own object | Where it last met danger, along. |
| `creature.danger_age` | keeps it; the object must carry it | its own object | How long since it met danger. |
| `creature.knows` | keeps it; the object must carry it | its own object | Which places it knows: water, food; and whether it ran on its last move, when running spends a bar. |
| `creature.water_x` | keeps it; the object must carry it | its own object | The water it knows, across. |
| `creature.water_z` | keeps it; the object must carry it | its own object | The water it knows, along. |
| `creature.food_x` | keeps it; the object must carry it | its own object | The food it knows, across. |
| `creature.food_z` | keeps it; the object must carry it | its own object | The food it knows, along. |
| `creature.search_x` | keeps it; the object must carry it | its own object | The middle of where it searches, across. |
| `creature.search_z` | keeps it; the object must carry it | its own object | The middle of where it searches, along. |
| `creature.searched` | keeps it; the object must carry it | its own object | How many places it has searched. |
| `creature.stuck` | keeps it; the object must carry it | its own object | How long it has pushed without getting anywhere. |
| `creature.order` | keeps it; the object must carry it | its own object | An order a script gives it: 1 look, 2 hunt, 3 run, 4 move home, 5 calm down. |
| `creature.order_x` | keeps it; the object must carry it | its own object | The place the order names, across. |
| `creature.order_z` | keeps it; the object must carry it | its own object | The place the order names, along. |
| `creature.order_target` | keeps it; the object must carry it | its own object | The object the order names. |
| `character.vx` | keeps it; the object must carry it | its own object | Remembers how fast a hit knocks it across, when the game moves it. |
| `character.vy` | keeps it; the object must carry it | its own object | Remembers how fast it falls, or a hit lifts it, when the game moves it. |
| `character.vz` | keeps it; the object must carry it | its own object | Remembers how fast a hit knocks it along, when the game moves it. |
| `health.points` | reads it when carried | its own object | Falls when its health runs out, and feels each hurt. |
| `health.points` | changes it when carried | the objects it acts on | Bites take health from what it attacks, and from doors and walls it breaks through. |
| `health.safe` | changes it when carried | the objects it acts on | What it bites can't be hurt again for a moment. |
| `status.give` | changes it when carried | the objects it acts on | Its bites give their effect to what they hurt. |
| `status.giver` | changes it when carried | the objects it acts on | Says who gave the effect. |
| `tally.hurt_by1` | changes it when carried | the objects it acts on | Puts whom the hit counts for first among the three hitters a body's tally keeps. |
| `tally.hurt_by2` | changes it when carried | the objects it acts on | Moves the hitter before down one. |
| `tally.hurt_by3` | changes it when carried | the objects it acts on | Moves the one before that down, dropping the oldest. |
| `tally.hurt_at1` | changes it when carried | the objects it acts on | Says when it was hit. |
| `tally.hurt_at2` | changes it when carried | the objects it acts on | Moves that hitter's tick down with it. |
| `tally.hurt_at3` | changes it when carried | the objects it acts on | Moves that hitter's tick down with it. |
| `<run_spends>.points` | changes it when carried | its own object | The bar running takes from. |
| `status.move_speed` | reads it when carried | its own object | Walks, runs, swims and dives at that share of its speeds. With `status` on it, its lasting effects set this too. |
| `controls.held` | reads it when carried | its own object | Neither walks, turns nor bites while it is held still. |
| `status.damage_dealt` | reads it when carried | its own object | Bites and bangs for that share of its damage. |
| `status.damage_taken` | reads it when carried | the objects it acts on | What it bites or bangs on takes that share of the bite. |
