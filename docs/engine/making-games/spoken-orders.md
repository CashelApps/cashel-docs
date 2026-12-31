---
title: "Spoken orders"
description: "This guide covers characters who do what someone asks them aloud: whom they obey, what they may be asked, groups of things such as any bench, and what they say when it can't be done."
part: "making-games"
slug: "making-games/spoken-orders"
order: 45
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Spoken orders

This guide covers characters who do what someone asks them aloud: whom they obey, what they may be asked, groups of things such as any bench, and what they say when it can't be done. Read it for a companion, a guard or a helper who takes orders in speech.

Spoken orders: a talking character does what someone asks it aloud, and says truly how it went. Asked to open a gate that is locked, a companion walks to it, finds it locked, tells whoever asked, and remembers it. A person says it in a talk box (the `talk box` guide), another character says it in a conversation, and a talk test says it for either. Every order it takes is an ordinary order, the same as a script's (`guide` `ai orders`).

## Who may ask

Set `talk.obeys` on its `set_ai_player`: `nobody` (the default), `anyone`, `players`, or some people, `{"players": true, "characters": ["mara"], "groups": ["crew"], "team": "same", "liked_above": 200}`. Anyone else is answered in words only. It needs a walking body and a walking map, and a `life` to use things (`{}` is enough).

## What it may be asked

By itself it is offered what it can do at that moment: follow whoever asks, or someone else it sees ("follow the man in black"); wait; carry on with its own day; go to a thing it sees, or a lore place it knows; use a thing that offers a use; attack someone it sees who is no friend; press one of its moves; make or point a sign; and its errands. What it could not even set out to do (a thing it has never seen, a move it hasn't got, an act a set turns off) is never offered to it. What it can only find out by going there, that the gate is locked or the bench is taken, is offered, tried and told of.

A thing takes part once it says how it is used:

- `offer_steps` on its 3D settings are the steps of one use. With no `offers`, nobody uses it unless told to: a gate, a lever, a lamp.
- A step that does one thing or its opposite names both ways: `"open/close 2"` for a gate, `"switch_on/switch_off 1"` for a boiler. "Open the gate" and "shut the gate" are then two different orders, and `game.doing(character).step` says which one it is at. When the game has a control of that name it is held for the seconds given; the gate's own script or rule does the rest.
- `offer_unless` says what stops a use and why, `"gate.locked: it is locked"`, and `offer_while` what it needs, `"coop.eggs: it has no eggs left"`. Each names a state the thing itself carries. A character finds out only by going there and trying, and the words after the colon are the ones it says.

## Groups of things

"Sit on a bench" in a square with six of them means the nearest one it sees that is open, has room and takes it. Things are one group by their kind, which is the id without its number (`bench_2` is a `bench`), by a word of their `ai_groups` ("seat, furniture"), or by a need they meet (`hunger`). Name copies plainly and most groups need no writing. It never knows of a bench it hasn't seen. In an errand, `{"use_any": "bench"}`, `{"walk_any": "door"}` and `{"carry_any": "crate"}` mean the nearest one as the step starts.

## Action sets

An action set is a list of what characters may be asked, written once and shared by any number of them. Add one with `set_action_set` in a request covering parts [ai], or write `action_sets/<id>.json`:

`{"edit": "set_action_set", "action_set": "companion_basics", "definition": {"description": "What any companion does when asked", "acts": {"follow": {}, "wait": {}, "carry_on": {}, "go": {}, "use": {}, "use:gate": {"when": [{"of": "gate", "state": "gate.powered"}]}, "attack": {"never": true}}, "errands": {"fetch_axe": {"says": ["bring me the axe"], "steps": [{"walk": "woodshed"}, {"carry": "axe"}, "give"]}}}}`

Then name it on each character: `"acts": ["companion_basics"]` in its `talk`, up to 8 sets. Such a character is offered only what an entry allows; one with no sets is offered all it can do.

- An entry is a kind of act (`follow`, `wait`, `carry_on`, `go`, `use`, `attack`, `move`, `sign`, `point`, `errand`), or `any` for the rest, or a kind and what it is about: `use:gate`, `go:bench`, `attack:wolf`, `move:jump`, `errand:fetch_axe`. The most particular one decides: the thing's id, its kind, its groups, the kind of act, then `any`.
- `{}` is always and `{"never": true}` is never. `when` holds up to 8 tests of the game's own state, all of which must pass: a yes, a number above 0, or `equals`, `at_least`, `at_most`. With no `of` the state is the character's own.
- So a script or a rule turns an act on and off in play by setting that state, and there is nothing else to call: set `gate.powered` to no, and "open the gate" is left out of what every companion is offered until it is yes again.
- With several sets an act is offered when any of them allows it. A set's errands are offered unless an `errand` entry says otherwise, and a character's own errand of the same name is used instead.

## How it went

Every order ends one of three ways: done; failed, with what stopped it (no way there, it is locked, full, shut, gone, taken from sight, not theirs to use, it took too long, it can't take it or hand it over); or put down (it was told something else, told to carry on, a fight came first, or a need did). The character remembers it, so asked "did you open the gate?" an hour later it says what happened, and it passes it on as gossip as it does any memory. A line that claims it did what it didn't do is never said.

It also says so by itself, once, to whoever asked, when they are near enough to hear: `talk.reports` is `failures` (the default: why it couldn't, or why it stopped), `everything` (that it is done too) or `nothing`. With a model it says it in its own words. With none, or in a game for children, write it lines, and it uses one:

`"say": {"order_failed": ["I can't {what}. {why}, {name}."], "order_stopped": ["I had to leave that, {name}. {why}."], "order_done": ["That's done, {name}."]}`

`{what}` becomes what it was told ("open the gate"), `{why}` what stopped it ("it is locked") and `{name}` whom it tells. With no lines it says a plain sentence of the same facts.

A new order always takes the place of the old one, which ends as put down. A character sees an order through whatever else happens unless its `life` has `"breaks_orders_for": ["fight", "need"]`: `fight` puts it down when its fight tree finds something to do, `need` when a need falls below `urgent_below`. Leave both off for a loyal guard; set both for a townsperson who has a life of their own. Before you set `need`, give the game something it can use for each of its needs: a need nothing meets stays urgent, and puts down every order it is given.

Scripts hear how every order ends as `order_done`, `order_failed` and `order_stopped` (`guide` `ai orders`), so a quest can move on when the gate is open, not when someone said it would be.

## Proving it

Read the game first: `read_game_ai` lists its action sets under `saved_setup.action_sets_in_game`, with who takes each and any entry that matches nothing in the game (`matches_nothing`). Then a talk test: ask for something it can do, something it can't (the locked gate), something its set leaves out, and something from a person it doesn't obey, a few seconds apart, and play on long enough for it to walk there and back. `talk.lines` shows the `act` each line chose; `read_game_ai` with the `run` gives each character's `last_orders`, how each ended and why, and `asked`, each entry on or off with the states it waits for and all it would offer a player at the end. Play it once with `ask_models` and once without: both must tell the same truth.
