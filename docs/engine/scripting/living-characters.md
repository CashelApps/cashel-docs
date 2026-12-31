---
title: "Living characters"
description: "These calls work with living characters: their needs, such as hunger or sleep, what they are doing, where they look, how they react and what they say."
part: "scripting"
slug: "scripting/living-characters"
order: 22
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Living characters

These calls work with living characters: their needs, such as hunger or sleep, what they are doing, where they look, how they react and what they say. They also give AI characters orders, such as go somewhere, follow someone or flee. Use them for townsfolk, guards, animals and rivals.

## `game.need(object, need)`

How met one of a living character's needs is, 0 (desperate) to 100 (met), as the last tick ended: a saved AI character whose `life` keeps needs such as `hunger` or `rest`, which fall by the hour and rise as it uses what objects offer. Nil when the object has no living routine or no need of that name, and on a player's own machine in a big shared world, where AI characters don't run. Every machine reads the same.

Takes:

- `object` (object): the character
- `need` (event): the need's name, as its life names it, such as `hunger`

Returns `level` (number or nil): 0 to 100.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the need's name is not 1 to 32 lower-case letters, digits or underscores starting with a letter.

Added in script API 78.

## `game.set_need(object, need, level)`

Sets one of a living character's needs, 0 (desperate) to 100 (met), as the tick ends, so its next thought weighs the new level: a meal a script hands it, a fright that tires it. It falls by the hour from there as usual. A character with no need of that name, or no living routine, is left as it is. It belongs to play: the start-up step comes before the characters live, so a need starts where its life's `start` says.

Takes:

- `object` (object): the character
- `need` (event): the need's name, such as `hunger`
- `level` (number): 0 to 100

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or the object is leaving play; or the need's name is not 1 to 32 lower-case letters, digits or underscores starting with a letter; or the level is not a number from 0 to 100; or this tick already made as many changes as it may.

Added in script API 78.

## `game.doing(object)`

What a living character is doing, as the last tick ended: its day plan's words for the hour, such as `baking`; where its use of something has got to, `going` on the way and then each step of the object's "how to use me" list, such as `queue`, `buy` or `eat`; and the object it uses or is going to. Each is nil when there is none: no plan, or nothing in use. Nil alone when the object has no living routine, and on a player's own machine in a big shared world.

Takes:

- `object` (object): the character

Returns `plan` (text or nil): its plan's words for the hour; `step` (text or nil): `going`, or the step of the object's list it is on; `using` (object or nil): the object it uses or is going to.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 78.

## `game.gesture(object, sign, [at])`

Makes a sign at someone: `wave`, `hail` (an arm out for a taxi or a bus), `rude` (the middle finger), `thumbs_up`, `fist` (shaken) or `point`, from the next tick on, aimed at `at` when given. Any character makes it, and a car whose driver does; a seated rider's sign is its car's, its arm showing it out of the window. A 3D model with a clip named for the sign plays it; one without has its arm raised and its hand shaped by the engine. A sign lasts its own length (a second and a half to three); asked for again while it shows, at the same one, it holds on, so a script that asks every tick holds it up. AI characters and AI drivers within 60 metres who face it and see it through a clear line read it, and the next tick raises `gesture` on its maker (source: who it is aimed at) and, the first tick each sees it, `gestured_at` on whoever it is aimed at and `saw_gesture` on each other who sees it (source: its maker), each with the sign as its note. It is saved with the game and comes back with a rollback.

Takes:

- `object` (object): who makes it: a character or a car
- `sign` (text): `wave`, `hail`, `rude`, `thumbs_up`, `fist` or `point`
- `at` (object, optional): who it is aimed at

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or the object is leaving play; or the sign is not one of the six; or this tick already made as many changes as it may.

Added in script API 82.

## `game.react(object, word, [at], [strength])`

Plays a body word on any character or creature, on any skeleton, from the next tick on: a reaction (`flinch`, `stagger`, `step_aside`, `brace`, `cower`, `startle`, `dodge_left`, `dodge_right`, `duck`, `turn_to`), a small sign (`nod`, `shake_head`, `shrug`, `bow`, `salute`, `beckon`, `stop`, `hands_up`, `clap`, `cheer`, `laugh`, `taunt`, `facepalm`), one of the six signs `game.gesture` makes, a look (`look`, `glance`), a fidget (`shift`, `stretch`, `yawn`, `scratch`, `look_around`, `check_watch`, `shiver`) or one of the game's own words (the world's `body_words`). It plays towards `at` when given, or for a flinch, a stagger or a dodge, away from it. `strength`, 0 to 100, scales how far the body goes, how long it lasts and how far a word that moves the character moves it. `stagger`, `step_aside` and the dodges move the character through its own mover, so it stops at walls and never steps off a ledge; `brace` and `cower` hold on while they are asked for again. A word that matters as much as the word being played, or more, takes its place (a stagger over a flinch, a flinch over a nod, anything over a fidget), and one that matters less is not played. The same word asked for again starts over only when it is asked for more strongly. It is saved with the game and comes back with a rollback, and other characters see it as they see a sign: they hear `saw_gesture` or `gestured_at` with the word as the note, and the one playing it hears `gesture`.

Takes:

- `object` (object): who plays it: any character or creature
- `word` (text): the body word: one of the engine's 38 or one the game declared
- `at` (object, optional): who or what it is towards, or away from
- `strength` (number, optional): how strongly, 0 to 100; 100 when not given

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or the object is leaving play; or the word's name is not 1 to 32 lower-case letters, digits or underscores starting with a letter; or the word is neither the engine's nor one the game declared; or the strength is not a number from 0 to 100; or this tick already made as many changes as it may.

Added in script API 112.

## `game.reacting(object)`

The body word a character or creature is playing as the last tick ended, as `game.react`, players, AI characters and the engine's reflexes play them: its name, such as `flinch` or `nod`, who or what it is towards (nil for no one) and its strength, 0 to 100. Nil alone when it plays none. The fidgets a world's `fidgets` draws are each player's own device's and never game state, so they are never reported.

Takes:

- `object` (object): the character or creature

Returns `word` (text or nil): the body word's name; `at` (object or nil): who or what it is towards; `strength` (number or nil): how strongly, 0 to 100.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 112.

## `game.look_at(object, [target], [seconds], [strength])`

Asks a character to look at another object: its eyes, head and chest turn to it over whatever it is doing, and follow it as it moves, from the next tick on. It looks for `seconds` (nil until told otherwise, at most 600) and as strongly as `strength` (0 to 1, nil for a full look). A nil or left-out target stops it looking; a new one takes the place of the last. Any character, 2D or 3D, takes it as game state, though a 2D sprite game draws no looks yet. It is saved with the game, comes back with a rollback and reaches every player, so they all see the boss look at the player who taunted it.

Takes:

- `object` (object): who looks
- `target` (object, optional): what it looks at; nil stops it looking
- `seconds` (number, optional): for how long, more than 0; nil until told otherwise
- `strength` (number, optional): how strongly, from 0 to 1; nil for a full look

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or the object is leaving play; or the target is the object itself; or the seconds are not a number more than 0 or nil; or the strength is not a finite number or nil; or this tick already made as many changes as it may.

Added in script API 113.

## `game.look_at_xyz(object, x, y, z, [seconds], [strength])`

Asks a character to look at a place, metres in 3D and tiles in 2D (z 0): its eyes, head and chest turn to it over whatever it is doing, from the next tick on. It looks for `seconds` (nil until told otherwise, at most 600) and as strongly as `strength` (0 to 1, nil for a full look), and a new look takes the place of the last; `look_at` with no target stops it. As with `look_at`, a 2D sprite game draws no looks yet. It is saved with the game, comes back with a rollback and reaches every player.

Takes:

- `object` (object): who looks
- `x` (number): the place's x
- `y` (number): the place's y
- `z` (number): the place's z; 0 in 2D
- `seconds` (number, optional): for how long, more than 0; nil until told otherwise
- `strength` (number, optional): how strongly, from 0 to 1; nil for a full look

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or the object is leaving play; or x, y or z is not a finite number; or the seconds are not a number more than 0 or nil; or the strength is not a finite number or nil; or this tick already made as many changes as it may.

Added in script API 113.

## `game.walk_toward(character, x, z, [speed], [y])`

Walks a 3D character to a place on the ground as a stick held that way would: from the next tick its own `character.move` walks it, so it slides along walls, steps up kerbs and stairs, turns to face its way and plays its walk or run, and is never placed through anything. `speed` is in metres a second (nil or 0 for its own `walk_speed`; faster than that it runs, up to its `run_speed`). The walk lasts until it is within 0.3 m of the place, a new call asks another, or 8 seconds pass (Roblox's `MoveTo` gives up after eight too), so a script that walks a character on and on calls it each tick or each second; then it slows to a stop. It answers how far the character has left to go across the ground, metres, as the batch began: 0 once it is there (it stops). It walks only a character no player, AI or routine moves, and answers nil and walks nowhere while the character sits, is dead or lies limp. Luau's `Humanoid:MoveTo(position)` and `Humanoid:Move(direction)` call it. It is saved with the game and comes back with a rollback. Since script API 215 `y` says where on a round planet the place is, whose ground is all round it: the character walks the shortest way round to the ground over or under it, and what is left is the straight line there. Left out, the place is on the character's own half of the planet, its top or its underside. A world whose gravity pulls one way everywhere makes nothing of it.

Takes:

- `character` (object): who walks
- `x` (number): the place's x, metres
- `z` (number): the place's z, metres
- `speed` (number, optional): metres a second, more than 0; nil or 0 for its own walking speed
- `y` (number, optional): the place's y on a round planet, metres; nil for the character's own half of it

Returns `left` (number or nil): metres left to go across the ground, 0 once there; nil when it can't walk now.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or x, y or z is not a finite number; or the speed is not a number of 0 or more, or nil; or the object is not a 3D character with the character.move behaviour, or is leaving play; or the character is a player's own, plays on a control channel, is an AI character or lives by a routine; or this tick already made as many changes as it may.

Added in script API 204.

This form since script API 215.

## `game.jump(character)`

Has a 3D character jump at the next tick, as its player's press of jump would: from the ground, in the air when its `character.move` allows another jump there, up out of the water or off a ladder. It keeps the walk `game.walk_toward` gave it, so walking on and jumping together clears a gap. It jumps only a character no player, AI or routine moves, and answers whether it could be asked: false, and no jump, while the character sits, is dead or lies limp. A press in the air that nothing can come of is spent, as a player's is. Luau's `humanoid.Jump = true` calls it.

Takes:

- `character` (object): who jumps

Returns `asked` (boolean): whether it can be asked now: not while it sits, is dead or lies limp.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or the object is not a 3D character with the character.move behaviour, or is leaving play; or the character is a player's own, plays on a control channel, is an AI character or lives by a routine; or this tick already made as many changes as it may.

Added in script API 214.

## `game.move_character(character, x, y, z, [facing_x], [facing_z], [crouched])`

Moves a 3D character itself for its next step, at a velocity of the script's own in metres a second, in place of the walk, jump or fall it would have had: what a dash, a roll, a slide, a vault, a wall run, a zipline or a grapple is written over. The step goes through the character's own `character.move`, so walls stop it, steps, slopes and moving floors carry it, a loose thing in its way is pushed, and its camera, clips and footsteps follow. No gravity is added: a move that falls gives a falling `y` itself. It lasts that one step, so call it each tick for as long as the move lasts; once you stop, the character walks, runs or falls on from the speed it was left with, which `game.velocity_xyz` reads and `game.set_velocity_xyz` sets. It moves any character, a player's own, an AI's and one that lives by a routine too, and takes it off a ladder and out of the water. With `facing_x` and `facing_z` it turns to face that way as it goes, whichever way it moves; left out, it faces as its walking would, and one whose `facing` is `look` always faces where it looks. `crouched` lowers its body, as crouching does, to go under a beam. It answers whether it could be asked: false, and no step, while the character sits, is dead or lies limp. The last one asked for in a tick is the one it takes. On a round planet the velocity is the world's too, so up is the way opposite `game.gravity_at` there, and the way to face is taken along the ground it stands on. It is saved with the game and comes back with a rollback.

Takes:

- `character` (object): who moves
- `x` (number): how fast across, metres a second
- `y` (number): how fast up, metres a second
- `z` (number): how fast towards the viewer, metres a second; the three together are held to 1,000
- `facing_x` (number, optional): the way to turn to, across; with `facing_z`, a direction of any length
- `facing_z` (number, optional): the way to turn to, towards the viewer; 0 and 0, or neither, to face as its walking would
- `crouched` (boolean, optional): true to lower its body for the step, as crouching does

Returns `asked` (boolean): whether it can be asked now: not while it sits, is dead or lies limp.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or a part of the velocity or the facing is not a finite number, or one part of the facing is given without the other; or crouched is not true, false or nil; or the object is not a 3D character with the character.move behaviour, or is leaving play; or this tick already made as many changes as it may.

Added in script API 244.

## `game.use_object(character, thing)`

Has a 3D character use a door, a drawer, a lid or a switch, an object whose `use_as` is set, exactly as a player beside it who presses its control does: it walks the last step to where the thing is best used from, turns to it, reaches the nearer hand to its handle, and the thing opens, shuts when it stands open, or is touched. Any character may be asked: a villager, an AI character or a player's own, which its player can't steer until its hand lets go. It must already be near: walk it there first with `game.walk_toward`, or `game.order` and `go_to` for an AI character. It answers whether the character was asked: no while it sits, is dead or lies limp. What came of it the thing hears on the next tick: `used` as the hand opens, shuts or touches it, with `open`, `shut` or `touch` as its text and the character as its source, or `use_refused` with why not (it is locked, taken, too far away, or has something in its way).

Takes:

- `character` (object): who uses it
- `thing` (object): what it uses, an object with `use_as` set

Returns `asked` (boolean): whether it was asked: no while it sits, is dead or lies limp.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or either is not in 3D, or is leaving play; or both are the same object; or this tick already made as many changes as it may.

Added in script API 212.

## `game.order(object, order, [target], [distance], [move])`

Gives an AI character an order, as the tick ends, in place of the one it holds: `go_to` something, `follow` someone, `attack` someone, `flee` from something, `use` an object that says how it is used, `hold` where it stands, or `resume` what it did before. An order is the character's own to carry out, on every machine the same: it walks its own navigation map with its own body, and knows only what it has sensed. Told to attack or follow someone it has not seen, it waits (`unseen`), walks to where it last sensed them when they slip away (`lost`), and acts only while it senses them; a thing the game's document placed that never moves is known to `go_to` and `flee` by where it was put. `go_to` ends when it arrives, `attack` when its target falls or leaves play, `flee` when it is clear, and `use` when it has used the object once; `follow` and `hold` stand until another order or `resume`. The next tick raises `order_done` on the character as an order ends, or `order_failed` when it can't be carried out, with the object it was about as the source. While it holds an order its routine, day plan and needs wait, and its fight tree still picks its moves and signs but not where it walks. The order is saved with the game and comes back with a rollback. A creature takes `go_to`, `attack`, `flee`, `hold` and `resume` the same way, as its `creature.order`, by its own nature, and raises no order events.

Takes:

- `object` (object): the AI character or creature
- `order` (text): `go_to`, `follow`, `attack`, `flee`, `use`, `hold` or `resume`
- `target` (object, optional): what it is about: needed by every order but `hold` and `resume`, which take none
- `distance` (number, optional): how near counts, 0.1 to 1000 metres: where `go_to` and `hold` stop, how far behind `follow` keeps, how near `attack` strikes from and how far `flee` runs; the order's own when left out (1, 0.5, 3, 2 and 20)
- `move` (action, optional): for `attack`, the move it makes, one of the character's AI moves; its first move that aims or closes in when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or the object is leaving play; or the order is not one of the seven; or the order needs a target and has none, or takes none and has one; or the target is the object itself; or the distance is not a number from 0.1 to 1000, or the order keeps none; or the move is not an input action the game declares, or the order is not `attack`; or the object is no AI character or creature; or the object is a creature and the order is `follow` or `use`; or this tick already made as many changes as it may.

Added in script API 115.

## `game.order_place(object, order, x, y, z, [distance])`

Gives an AI character an order about a place, as `game.order` gives one about an object: `go_to` the place, `hold` it (walk there and stay until another order), or `flee` from it. The place is in metres, y up, as `game.position_xyz` answers; the character walks to the nearest ground its navigation map reaches, and `order_failed` says `no_way` when it can get no nearer for half a minute. A creature goes to look at the place, makes it its home or runs from it.

Takes:

- `object` (object): the AI character or creature
- `order` (text): `go_to`, `hold` or `flee`
- `x` (number): the place's x, in metres
- `y` (number): its height
- `z` (number): its z
- `distance` (number, optional): how near counts, 0.1 to 1000 metres; the order's own when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or the object is leaving play; or the order is not `go_to`, `hold` or `flee`; or a part of the place is not a number within 100,000 metres of the world's middle; or the distance is not a number from 0.1 to 1000; or the object is no AI character or creature; or this tick already made as many changes as it may.

Added in script API 115.

## `game.order_routine(object, x, y, z, [wait])`

Changes the routine an AI character walks: a list of places it goes round, waiting at each, in place of the one its game gave it, until another order or `resume`. Each call adds one place: the first call in a tick starts a new routine as the tick ends, and each call after it in the same tick adds the next place, up to 16. It walks them in order and round again, as it walks its own. The routine is saved with the game and comes back with a rollback.

Takes:

- `object` (object): the AI character
- `x` (number): the place's x, in metres
- `y` (number): its height
- `z` (number): its z
- `wait` (number, optional): how long it waits there, 0 to 86,400 seconds; none when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or the object is leaving play; or a part of the place is not a number within 100,000 metres of the world's middle; or the wait is not a number from 0 to 86,400; or the object is no AI character, or is a creature; or this tick already made as many changes as it may.

Added in script API 115.

## `game.order_of(object)`

The order an AI character holds, as the last tick ended, and how it is getting on: `going` on the way, `there` when it has arrived or keeps its place, `unseen` while it waits to sense who it is about, `lost` while it walks to where it last sensed them, `acting` while it attacks or uses, and `blocked` while it can get no nearer. With them come the object the order is about and who gave it, nil for an order the game's scripts gave. Nil alone when it holds no order, for an object that is no AI character, and on a player's own machine in a big shared world.

Takes:

- `object` (object): the AI character

Returns `order` (text or nil): `go_to`, `follow`, `attack`, `flee`, `use`, `hold` or `routine`; `state` (text or nil): `going`, `there`, `unseen`, `lost`, `acting` or `blocked`; `target` (object or nil): the object it is about; `by` (object or nil): who gave it, when a character did.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 115.

## `game.demand(from, to, what, [force])`

Someone tells someone else what to do, as the tick ends, and leaves them to decide: `stop`, `hands_up`, `get_out` of what they ride in, `get_down`, `drop_it`, `leave`, or `release`, which takes back what was asked before; or any word of the game's own, such as `your_purse`. `force` is how hard they press: `ask`, `order`, `threat` or `deadly`. The one told hears `demanded` on the next tick, with who told them as the source and the word as its note, whoever they are: a player's character too, whose game decides what comes of it. An AI character whose life has a `gives_in` weighs who asks, how many stand with them, its own nerve, fear and anger and what it has to lose, and does as it is told, plays for time, runs, hides or fights: the same on every machine. One of the seven it carries out itself: it holds still, puts its hands up, climbs out, lets go of what it holds. For a word of the game's own it stands still and the game does the rest. It hears `answered` on the tick after it decides, with who told it as the source and `comply`, `stall`, `flee`, `hide` or `fight` as its note. Told the same again it changes nothing; it decides again when pressed harder, when at least two more stand against it, or when it has played for time long enough. An order from `game.order` comes before a demand and ends it. A character with no `gives_in`, and a creature, only hears the event.

Takes:

- `from` (object): who demands it
- `to` (object): who is told: a character, or a vehicle, whose riders are all told
- `what` (text): `stop`, `hands_up`, `get_out`, `get_down`, `drop_it`, `leave`, `release` or a word of the game's own
- `force` (text, optional): `ask`, `order`, `threat` or `deadly`; `order` when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or the one who demands is leaving play; or `to` is `from` itself; or what is demanded is not 1 to 32 lower-case letters, digits or underscores starting with a letter; or the force is not one of the four; or this tick already made as many changes as it may.

Added in script API 242.

## `game.demand_of(object)`

What an AI character was told to do and how it answers, as the last tick ended: the word, who told it, the hardest it has been pressed, its answer and how many seconds ago it answered so. `comply` does as it was told, `stall` plays for time, and `flee`, `hide` and `fight` are what they say. It goes on until it is released, until it has seen none of them for ten seconds, or until `game.order` gives it something else. Nil alone when it is doing nothing about a demand, for anything that is no AI character with a `gives_in`, and on a player's own machine in a big shared world.

Takes:

- `object` (object): the AI character

Returns `what` (text or nil): what it was told to do; `from` (object or nil): who told it; nil once they are out of play; `force` (text or nil): `ask`, `order`, `threat` or `deadly`; `answer` (text or nil): `comply`, `stall`, `flee`, `hide` or `fight`; `since` (number or nil): how many seconds ago it answered so.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 242.

## `game.happen(name, by, [at])`

Says that one of the game's own happenings has happened, as the tick ends: a mill set on fire, a goal, a robbery. The game names each in its `happenings` and says what a witness saw, what someone round the corner heard and how far it carries. Every AI character who sees who did it remembers it, one who only hears it knows what they heard and not who did it, and each may tell someone else. A happening with `news` is also what everyone who knows its lore book has heard said, a while later. It is placed at `at` when given, and where `by` is otherwise. At most 16 are remembered a tick.

Takes:

- `name` (event): the happening's id, as the game's `happenings` declare it
- `by` (object): who did it
- `at` (object, optional): what or whom it happened to, or where; the same as `by` when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or the name is not 1 to 32 lower-case letters, digits or underscores starting with a letter; or the game declares no happening of that name; or this tick already made as many changes as it may.

Added in script API 242.

## `game.speak(object, to, [moment])`

An AI character speaks first to someone, as the tick ends: a player's character or another AI character, who answers, and the conversation goes on in turns as the characters' own `talk` says. With `moment`, it says one of the lines its builder wrote for that moment in its `talk.say`, such as `thanks` or `hurt`, picked the same on every machine, with `{name}` as the game's name for whom it speaks to, and asks no model: its `any` lines when it has none for the moment, and with neither it speaks as if no moment were named. Without one it opens as its own talk makes a line: a model's line where its level of the world's `ai_detail` allows one, else its own `greeting`, else a nod. Everyone in earshot hears it, and it is shown in screens' `game.heard` and raises `spoke` and `spoken_to` like any other line. While its conversation waits on another line it speaks once that has been said; nothing is said when the object is no AI character, whom it speaks to is out of earshot, or it already waits for a turn there. The words are never game state, and a replay says again what was said.

Takes:

- `object` (object): the AI character who speaks
- `to` (object): whom it speaks to: a player's character or another AI character
- `moment` (event, optional): a moment its `talk.say` keeps lines for, such as `thanks`

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or it is called in the start-up step; or the object is leaving play; or `to` is the object itself; or the moment's name is not 1 to 32 lower-case letters, digits or underscores starting with a letter; or this tick already made as many changes as it may.

Added in script API 138.
