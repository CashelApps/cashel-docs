---
title: "Demands"
description: "A demand is something said to someone who may refuse, such as Halt, Hands up or Your purse."
part: "making-games"
slug: "making-games/demands"
order: 54
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Demands

A demand is something said to someone who may refuse, such as Halt, Hands up or Your purse. This guide covers how a player, a character or a script makes one, and how each character decides to give in, play for time, run, hide or fight. Read it for bandits, guards, police and anyone who can be frightened.

Demands: a player or a character tells someone what to do ("Your purse!", "Halt!", "Hands up!"), and whoever is told decides. A frightened traveller gives in, a stubborn one plays for time, one with a full purse runs, an angry one with a weapon fights. An order (`guide` `ai orders`) is the game moving its own character, which always does it; a demand is said to someone who may refuse. No model is asked, no script does the deciding, and everyone online sees the same answer.

## Telling someone

- A player's button: declare any of the inputs `demand_stop`, `demand_hands_up`, `demand_get_out`, `demand_get_down`, `demand_drop_it`, `demand_leave` and `demand_release`. Each tells whoever is most in front of the player within 40 metres, as an `order`; `demand_stop` holds up a hand too.
- A character: `{"demand": {"what": "stop", "of": "hero", "force": "threat"}}` in its `life.fight`, said as the tree comes to it and again every five seconds while it stays there.
- A script: `game.demand(from, to, what, force)`.

`what` is `stop` (stand still), `hands_up`, `get_out` (climb out of what they ride in), `get_down` (crouch), `drop_it` (let go of what is in their hands), `leave` (run off, then go back to their own day) or `release` (never mind, you may go). Whoever gives in does it by itself. Or `what` is a word of the game's own, such as `your_purse`: whoever gives in stands still, and your script does the rest. `force` is `ask`, `order` (the default), `threat` or `deadly`. Telling a vehicle tells everyone in it. Whoever is told knows from the voice where the one who told them stands, even behind them.

## Who gives in

Give a character `"gives_in": {}` in its `life`. One without it hears a demand and takes no notice, and so does an animal.

- What presses on it: 20 for each step of `force` above `ask`, 10 for each of the other side it can see or hear (4 at most, by `team.number`), its fear, and 15 for each time it has already played for time.
- What it holds out with: `nerve` (50 unless set), `stake` (what it has to lose, 0 unless set), `stake_adds` (a number its own body carries, `{"state": "pack.gold", "times": 2}`) and half its anger.
- Pressed as hard as it holds out, it gives in. Otherwise `stalls` (40 unless set), `runs` (40), `hides` (10) and `fights` (10) say how likely each is; set one to 0 and it never does that. It plays for time less the further it is from giving in, and fights only with a move that aims at or walks to someone.

So with `{}`, one person's `order` to a calm character is 30 against 50, and it doesn't give in; a `threat` from two of them is 60, and it does. `fear` and `anger` are its `life.feelings` of those names, if it has them (the `living routines` guide), so someone who was just frightened gives in sooner.

Told the same thing again, it changes nothing. It thinks again when pressed harder, when two more join in, or after playing for time for a few seconds. It goes back to its own day on `release`, or once it has seen and heard none of them for ten seconds. `game.order` and `game.order(who, "resume")` always win over a demand.

## Hearing the answer

On the next tick `on_event` hears `demanded` on whoever was told and `answered` on a character that decided, with who told them as the source. The note is the word for the first, and `comply`, `stall`, `flee`, `hide` or `fight` for the second. A player's character hears `demanded` too and never answers by itself: the game says what comes of it. `game.demand_of(character)` gives what it was told, by whom, how hard, its answer and for how many seconds, or nil.

## Worked: a bandit on a forest road

The bandit's `life`: `{"fight": {"first": [{"all": [{"near": {"object": "traveller", "metres": 8}}, {"demand": {"what": "your_purse", "of": "traveller", "force": "threat"}}, "hold"]}, "hold"]}}`

The traveller's: `{"feelings": {"fear": {"rest": 20}}, "gives_in": {"stake_adds": {"state": "pack.gold", "times": 2}, "runs": 80, "hides": 0, "fights": 0}}`

With 5 gold the traveller holds out with 60 against 70 and gives in; with 40 gold it is 130 against 70, and they run for it. The script hands the purse over: in `on_event`, when `name == "answered" and note == "comply" and game.demand_of(target) == "your_purse"`, move `pack.gold` from `target` to `source` and call `game.demand(source, target, "release")`.

## Worked: a camp guard

The guard's `life`: `{"fight": {"first": [{"all": [{"near": {"object": "hero", "metres": 12}}, {"demand": {"what": "stop", "of": "hero"}}, "hold"]}, "hold"]}}`. The player's game answers for the player: on `demanded` with the note `stop` show the guard's words, and if the hero is still walking towards the gate three seconds later, `game.order(guard, "attack", hero)`.

## Worked: a patrol officer the player plays

Declare `demand_stop`, `demand_hands_up` and `demand_release`. Townspeople take `"gives_in": {"nerve": 25}`, so an `order` is enough. A thief takes `{"nerve": 40, "stake_adds": {"state": "wanted.stars", "times": 15}, "runs": 80, "stalls": 20}`: the more they have done, the surer they are to run.

## Proving it

Play it with the button pressed or the script calling, once for someone who should give in and once for someone who shouldn't. `read_game_ai` with the `run` gives each character's `demand` at the end: `what`, `from`, `force`, `answer`, how many it saw (`seen`) and how often it played for time (`stalls`). If someone never answers, it has no `gives_in`, or the game gave it an order that tick. In a 2D game a character decides and the events are heard, but it doesn't act on it: have the script do that.
