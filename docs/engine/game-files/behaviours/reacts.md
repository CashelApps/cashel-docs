---
title: "Reaction (reacts)"
description: "One row of what a thing does when something happens to it: when it noticed someone, someone passed or bumped it, it was hurt, its blow landed or missed, it heard a noise or any event raised on it, it plays a sound, makes a noise others hear, does a body move, says a line, moves a feeling, takes…"
part: "game-files"
slug: "game-files/behaviours/reacts"
order: 473
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Reaction (reacts)

One row of what a thing does when something happens to it: when it noticed someone, someone passed or bumped it, it was hurt, its blow landed or missed, it heard a noise or any event raised on it, it plays a sound, makes a noise others hear, does a body move, says a line, moves a feeling, takes an order about them or starts talking to them, then rests. Only what the thing itself sensed sets it off. Give a thing one for each row: a pedestrian that glances at whoever passes, grumbles when bumped and runs from whoever hits it has three. Rows every thing of a kind shares can be written once as a reaction table (reactions/\<id>.json) that each plays with Reaction table. Works the same on an animal, an enemy, a car, an AI character or a prop, in 2D and 3D, though only an AI character senses passed and met. A row might not always run, so a feeling, order or noise that must happen belongs in a script. The world's reactions_per_second caps how many the scene makes.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `among_carrying` | Among those carrying | a shared-state component's name, such as `health`; empty for any | `""` |  | With from among: only bodies that carry this shared state, such as health or the game's own fighter; empty for any. The game must declare it. |
| `among_fallen` | Among the fallen | yes or no | `false` |  | With from among: whether a body out of health (health.points at 0) still counts. Off, it turns from one it has downed to the next. |
| `among_object` | Among copies of | an object in the scene | none |  | With from among: only this object and its copies; none for any. |
| `among_team` | Among team | one of `any`, `other`, `same`, `number` | `"any"` |  | With from among: only bodies on a team, by their team.number. other takes any team but its own body's (its enemies), same its own (its friends), number the team among_team_number names, and any (the default) leaves teams out. A body on no team (team.number 0 or none) counts for neither other nor same. |
| `among_team_number` | Among team number | whole number, 0 to 9999 | `1` |  | With from among and among_team number: the team it takes, 0 through 9999. |
| `chance` | Chance | number, 0 to 100 | `100.0` |  | How often it goes when set off, percent, drawn on the game's own dice so every player and replay agree: 100 every time, 30 about one time in three. |
| `cooldown` | Cooldown | number, 0 to 86400 | `0.0` |  | Seconds after this row went before it goes again: 120 for villagers who greet each other at most once every two minutes. 0 goes every time. |
| `cooldown_per` | Cooldown for | one of `row`, `person` | `"row"` |  | Whether its cooldown counts for the row as a whole (row) or for each person it is about apart (person): a shopkeeper greets each customer once every five minutes. With person and no cooldown it goes once for each person, for as long as it remembers them: up to 32 at once; past that, someone it met long ago may set it off again. |
| `feel` | Feel | feelings with a percent each, separated by commas, such as `anger 25, fear -10`; empty for none | `""` |  | Feelings of an AI character's living routine it moves, by percent of their range, scaled by each feeling's `temper`: anger 25 grows its anger by a quarter, fear -10, calm 5; up to four, separated by commas. Its fight tree and its choices read them. Empty moves none. |
| `from` | From | one of `anyone`, `players`, `characters`, `among` | `"anyone"` |  | Whom it is about: anyone (the default); players, a body a person plays; characters, an AI character's body; or among, the bodies its among settings name (a team by team.number, what they carry, which object). |
| `move` | Body move | a lower-case name the game makes up, letters, digits and `_`, such as `head` or `damage_bonus`; empty for none | `""` |  | A body word it does, at whom it is about: one of the engine's, such as glance, look, flinch, wave, point, cower, startle, taunt or shake_head, or one of the game's own. Empty does none. |
| `noise` | Noise | number, 0 to 2000 | `0.0` |  | How far off others hear it, metres (tiles in 2D) to ordinary ears: creatures that take fright or come to look, AI characters, scripts and other reactions that listen (heard). 0 makes none. |
| `order` | Order | one of `none`, `flee`, `follow`, `attack`, `hold` | `"none"` |  | An order an AI character takes about whom it is about, carried out with its own walking and moves as a script's game.order is, then it goes back to what it was doing: flee runs from them, follow goes after them, attack fights them, hold stands its ground. none takes no order. |
| `rest` | Rest | number, 0 to 3600 | `0.0` |  | Seconds after it last reacted, to this row or any other, before this row goes again. 0 goes every time. |
| `say` | Say | lines separated by `\|`, one picked each time, such as `Have at you!\|For the king!`; empty for none | `""` |  | Lines it says, one picked each time on the game's own dice, separated by \|, such as Have at you!\|For the king!; {name} becomes whom it is about. Only an AI character says them, as its own lines, heard on the tick it reacted, with every model off too. Empty says none. |
| `sound` | Sound | an asset | none |  | A sound it plays from where it stands, any of the game's sounds: a bark, a yelp, an alarm. Unset plays none. |
| `sound_far` | Sound heard to | number, 0 to 10000 | `40.0` |  | How far off its sound is still heard, metres (tiles in 2D): full within a tenth of that, fading out by it. 0 plays it as loud everywhere. |
| `table` | Reaction table | one of the game's reaction tables, by its id (`reactions/<id>.json`); empty for none | `""` |  | A reaction table it plays too, by its id: the rows of reactions/\<id>.json, written once for every thing of a kind (every guard dog, every car alarm). Its rows go after this behaviour's own row, which it has only when it sets When itself, up to 16 rows a thing. Empty plays none. |
| `talk` | Talk | yes or no | `false` |  | Whether an AI character starts talking to whom it is about, as game.speak does: its model's opening line, so two friends who meet greet and chat. With its models off it says nothing more than its say lines. |
| `volume` | Volume | number, 0 to 1 | `1.0` |  | How loud its sound plays, 0 to 1. |
| `when` | When | a lower-case name the game makes up, letters, digits and `_`, such as `head` or `damage_bonus`; empty for none | `"noticed"` |  | What sets it off: a happening (noticed: it saw someone for the first time; passed: someone an AI character's own look sees came within `within`; met: as passed, for another AI character of its own walking group (only an AI character raises passed and met); bumped: a body that moves walked or drove into it; hurt: it was struck; landed: its attack struck; missed: its attack struck nothing; dodged: an attack at it missed; signed: it saw a sign made at it; alerted, chasing, fleeing, following, lost, attacking, calling, calmed; spoken_to: someone talked to it), heard (a noise reached it), a weapon's news on it (swing: a melee swing starts, fired, hit, empty, reloaded), or an event of your game's own by its name: one a script raises on it, as game.emit("door_opened", door) does, or for everyone who has a row for it, as game.emit("storm") does. Fixed while the game plays: what the game listens out for is worked out as it opens. |
| `within` | Within | number, 0 to 1000 | `0.0` |  | Only when whom it is about (who it noticed, who hurt it, what made the noise) is this close, metres (tiles in 2D). 0 at any distance. For passed and met, how near they must come: 0 for 3 metres, a person walking past. Fixed while the game plays: what the game listens out for is worked out as it opens. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `reacts.last` | keeps it; the object must carry it | its own object | When it last reacted, so a row rests after it. |
| `reacts.about` | keeps it; the object must carry it | its own object | Whom it last went for, when it chases or runs from others, so a row hears it notice and lose them. |
