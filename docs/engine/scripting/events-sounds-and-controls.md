---
title: "Events, sounds and controls"
description: "These calls send and hear events, play sounds and read the player's controls: keys, mouse, gamepad and touch."
part: "scripting"
slug: "scripting/events-sounds-and-controls"
order: 9
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Events, sounds and controls

These calls send and hear events, play sounds and read the player's controls: keys, mouse, gamepad and touch. They also restart a scene, save or load the whole world, and call a tool of a connector the person added, such as their task list, so a game can use live data. Use them to react when something happens and to turn button presses into actions.

## `game.restart()`

Asks a game played alone to start again after this tick, from its document, keeping saved progress. A game that has changed scene starts again in its start scene, and one that never has in the scene it is in; to start a scene alone again, `game.load_scene(game.scene())` keeps what `game.keep` holds. Bind a declared input such as R with `if game.pressed(self, "restart") then game.restart() end`. The request is undone if its call or player action fails. It is refused during start-up and online, where the world is shared. A replay of the tick raises the same request. Like a screen's restart, it begins a new recording if one is running. Luau also names it `game:Restart()`.

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step; or only a game played alone can restart: online the world is shared; or this tick already made as many changes as it may.

Added in script API 96.

## `game.set_slow_motion(scale)`

Slows a single-player game against real time without changing the length or result of any tick. The scale is kept from 0.05 to 1. Give 1 to restore the game's pace. The slower of this request and an open screen wheel wins. An online game keeps its pace and reports the refusal while the script carries on. Replays and the Studio's checks still play the same ticks.

Takes:

- `scale` (number): the fraction of normal speed

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the scale is not a finite number; or this tick already made as many changes as it may.

Added in script API 166.

## `game.save_world(slot)`

Saves the whole world as it stands after this tick, on this device, under `slot` in place of any save of that name: what was built, dug, broken and dropped, where everyone is and every script's values. A game keeps 16 saves of at most 32 MB each. Nothing comes back: whether the device kept it is outside the game, so a replay plays the same; the game's screens show how it went as `game.saves`, `game.saving`, `game.loading` and `game.save_problem`. The request is undone if its call or player action fails. It is refused during start-up and online, where the world is shared and its server keeps it. A headless playtest keeps its saves in memory for that run only, and its replays and sync test put the same loads in place, so they can prove a save, a Continue or a rewind.

Takes:

- `slot` (event): the save's name, as screens list it

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step; or a save's name is 1 to 32 lower-case letters, digits or underscores; or only a game played alone can save its whole world from a script: online the world is shared and its server keeps it; or this tick already made as many changes as it may.

Added in script API 156.

## `game.load_world(slot)`

Puts the world saved under `slot` in place of the running one after this tick, as `game.save_world` kept it; when one tick asks for several loads, the last wins. The device's own save area (best scores, unlocks, options) stays as it is now. A save opens only under the same version of the game and of Cashel; otherwise the running world is left alone and `game.save_problem` says why. Nothing comes back: whether the device kept it is outside the game, so a replay plays the same; the game's screens show how it went as `game.saves`, `game.saving`, `game.loading` and `game.save_problem`. The request is undone if its call or player action fails. It is refused during start-up and online, where the world is shared and its server keeps it. A headless playtest keeps its saves in memory for that run only, and its replays and sync test put the same loads in place, so they can prove a save, a Continue or a rewind.

Takes:

- `slot` (event): the save's name

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step; or a save's name is 1 to 32 lower-case letters, digits or underscores; or only a game played alone can load its whole world from a script: online the world is shared and its server keeps it; or this tick already made as many changes as it may.

Added in script API 156.

## `game.remove_world_save(slot)`

Removes the world save called `slot` from this device after this tick. Nothing comes back: whether the device kept it is outside the game, so a replay plays the same; the game's screens show how it went as `game.saves`, `game.saving`, `game.loading` and `game.save_problem`. The request is undone if its call or player action fails. It is refused during start-up and online, where the world is shared and its server keeps it. A headless playtest keeps its saves in memory for that run only, and its replays and sync test put the same loads in place, so they can prove a save, a Continue or a rewind.

Takes:

- `slot` (event): the save's name

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step; or a save's name is 1 to 32 lower-case letters, digits or underscores; or only a game played alone can remove a save of its whole world from a script: online the world is shared and its server keeps it; or this tick already made as many changes as it may.

Added in script API 156.

## `game.emit(name, [target])`

Raises an event later this tick. Every rule's `on_event` hears it, and so does the target object's, if one is given. Events raised while handling events are heard in the same tick, in order.

Takes:

- `name` (event): the event's name
- `target` (object, optional): an object to tell as well

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the name is not 1 to 32 lower-case letters, digits or underscores; or the target does not exist; or the tick already raised its most events.

## `game.emit_with(name, data, [target])`

Raises an event that carries data: `emit`, with up to 1,024 bytes of text that `event_data` gives whoever hears it, such as who scored and how many, or which door to open. In Luau the data may also be a number, true or false, a `Vector3`, a `Color3`, an object or a table of them (a list, or text keys only), sent as JSON text behind one NUL byte and read back as it was given: the JSON names `$v`, `$c` and `$o` hold the Vector3s, Color3s and objects, a table's own name that starts with `$` is written with one `$` more, and an object that has left play reads back as nil. An event lasts one tick and is not saved: keep what must last in a value. In Luau the object to tell may be one the script holds, such as `workspace.Door`. The data costs 40 ns of work, and 1.6 ns more for each byte.

Takes:

- `name` (event): the event's name
- `data` (kept): the data, at most 1,024 bytes as text
- `target` (object, optional): an object to tell as well

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the name is not 1 to 32 lower-case letters, digits or underscores; or the data is not text (UTF-8), or is longer than 1,024 bytes; or the target does not exist; or the tick already raised its most events; or the tick's scripts already wrote 1 MiB of text; or in Luau, the data holds something JSON can't (a function, a number that isn't finite, a table with other keys, or a table more than 32 deep).

Added in script API 146.

## `game.event_data()`

The data the event the running `on_event` hears was sent with by `emit_with`, or nil when it has none and in any other call: in Luau as it was given (a table comes back as a new table each call, and an object that has left play as nil); in every other language as text. It costs 0.4 ns of work for each byte.

Returns `data` (kept or nil): the data, or nil.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 146.

## `game.event_hit()`

Tells an `on_event` hearing a weapon's `hit`, or the `eliminated` that follows it, who landed it and where: whoever fired the shot, swung or threw, or fired the copy that struck (the weapon itself when it fires by itself), then where it struck and the way the surface it struck faces there, at length one. The event's own source is the weapon and its target what was struck. Answers nothing but nil in any other call, and nil for who landed it once they left play in an earlier tick or when they are outside what the script can see. Whoever is leaving play this tick is still named, so a kill still names a fighter taken out later in the same tick. `game.kind`, `game.get` and `game.position` still read one leaving, but `game.exists` answers false for them and calls that act on an object, such as `game.emit` to them, refuse one leaving play, so check `game.exists(by)` before acting on them.

Returns `by` (object or nil): who landed it; `x` (number or nil): where it struck, across; `y` (number or nil): where it struck, up; `z` (number or nil): where it struck, towards the viewer; `nx` (number or nil): the way the surface faces, across; `ny` (number or nil): the way the surface faces, up; `nz` (number or nil): the way the surface faces, towards the viewer.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 95.

## `game.event_shot()`

Tells an `on_event` hearing a weapon's `hit`, or the `eliminated` that follows it, where the shot came from and the way it flew: the shooter's eyes or the weapon's muzzle for a straight shot or a swing, or where a fired or thrown copy was as the tick began, then the way it was going, at length one. With `game.event_hit` it gives the whole shot: from here, along this way, to there. Answers nothing but nil in any other call.

Returns `ox` (number or nil): where it came from, across; `oy` (number or nil): where it came from, up; `oz` (number or nil): where it came from, towards the viewer; `dx` (number or nil): the way it flew, across; `dy` (number or nil): the way it flew, up; `dz` (number or nil): the way it flew, towards the viewer.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 98.

## `game.touch_hit()`

Tells an `on_touch` how hard its two things met and where: how fast one was moving past the other along the line they met on, in tiles a second (metres a second in 3D), as physics found them and before it pushed them apart, then the point they met at (`z` is 0 in a flat game). It tells a smash from a tap: a ball dropped two metres meets the floor at about 6, one set down at under 1. Use it for a crate that cracks when thrown, a glass that breaks when dropped, damage from a thrown or falling thing or one swung on a joint, a knock as loud as it was hard, or sparks where two things met. A held weapon's swing never touches anything: hear it in `on_event` as the weapon's `hit`, with `game.event_hit`. Answers nothing but nil for a touch physics measured no strike for: a sensor's, or a 3D character walking into something; and in any other call.

Returns `speed` (number or nil): how fast they met; `x` (number or nil): where they met, across; `y` (number or nil): where they met, up; `z` (number or nil): where they met, towards the viewer.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 107.

## `game.call_tool(connector, tool, [arguments], [tag], [wait])`

Calls a tool of a connector the person added to the Studio (an MCP server: their CRM, task list, sheet or any other), so a game can read and change live data while it plays. It never waits: the call leaves as the tick ends, the game plays on, and the answer arrives a few ticks later as the event `tool_result`, which every rule's `on_event` and the calling object's hear, with the call's tag as the event's note; read it there with `game.tool_result()`. The game's world lists what it may call in its `connectors` setting, such as `notes: list_notes, add_note`; nothing else can be called, and the person allows each tool the first time. The arguments are the tool's own, a table in Luau or the JSON text of an object in every other language. Every call is answered exactly once. Where nothing carries calls out (a shared copy, a browser, an online match, a playtest with no stand-in answer) the answer is a failure, `offline`, on the next tick, so always give the game its own sample data to fall back on. Call when something happens (the game starts, a player acts, every minute), never every tick: at most 16 calls wait at once. Answers are recorded with the players' inputs, so a replay hears the same answers without calling again, and a saved game keeps the few it has not heard yet: a recording or a save of a game that calls holds the person's own data as the game heard it, so ask a tool for only what the game shows. A call a stopped script or a failed player's action made is never sent. It costs 2 µs of work and 3 ns for each byte.

Takes:

- `connector` (text): the connector's name, as the world's `connectors` setting lists it
- `tool` (text): the tool's name, as the connector names it
- `arguments` (json, optional): the tool's arguments: a table in Luau, the JSON text of an object elsewhere; none if left out
- `tag` (text, optional): up to 32 printable characters the `tool_result` event carries as its note, to tell calls apart
- `wait` (number, optional): seconds to wait for the answer, 1 to 300; 30 if left out. After it the answer is the failure `late`

Returns `filed` (boolean): true when the call was filed, false when 16 already wait for answers.

Stops with an error when it is called outside a hook, while the script loads; or the start-up step is running; or the connector or the tool is not text, or the world's `connectors` setting doesn't list it; or the arguments are not a JSON object, name an argument twice, or are longer than 16,384 bytes (16 KiB); or the tag is not text of up to 32 printable characters; or the wait is not a finite number.

Added in script API 102.

## `game.tool_result()`

Tells an `on_event` hearing `tool_result` what the tool answered: the tool's own answer, a value in Luau (a table, text, a number, true or false) or its JSON text in every other language. A connector the person added answers only in a game played alone, which is given up to 16,000 bytes: about 270 rows of four short fields at 60 ticks a second or 30; only the least `script_share`, 5, gives fewer, about 220 rows at 60 ticks a second. Online, where only the game's own services answer, a game is given about 120 rows at 60 ticks a second and twice that at 30. Luau reads it as `HttpService:JSONDecode` does: plain tables the script may sort and change, with each JSON null left out. Nil when the call failed: `game.tool_error()` then says why. A tool can also answer false, or nothing at all (JSON null, nil in Luau), so ask `game.tool_error()` whether the call failed, not whether the result is there. Answers nothing but nil in any other call. Connectors shape their answers their own way, so read only the fields the game needs and check each is there. Each call reads the answer again, which can cost up to half of the call's work, so ask once and keep the result in a local.

Returns `result` (json or nil): the tool's answer (JSON text in compiled languages), or nil.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 102.

## `game.tool_error()`

Tells an `on_event` hearing `tool_result` why the call has no answer: `offline` (nothing carries calls out where this game runs), `refused` (the person didn't allow the tool), `late` (no answer came within the call's wait), `too_long` (the tool ran, but its answer is more than the game reads in half a call or over 16,000 bytes: ask it for fewer rows or fields) or `failed`, alone or with which failure after it: `failed: no_connector` (the person has no connector of that name), `failed: no_tool`, `failed: sign_in` (the connector asks them to sign in again), `failed: unreachable`, `failed: bad_arguments`, `failed: tool_error` (the tool ran and said it failed), `failed: too_many`, `failed: not_json` or `failed: stopped`. It is always one of these words, never the connector's own message, which the person is shown instead. Nil when the tool answered, and in any other call. A game falls back to its own data on any of them.

Returns `reason` (text or nil): why the call failed, or nil.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 102.

## `game.compute_probes(compute, probes)`

Sends a compute the spots to look at on its next run, such as where the player's tools touch a floor a compute keeps clean: a list of numbers no longer than the compute's `read_back` probes list, whose rest is zeros. It never waits for the graphics card: the numbers go up as the tick ends, and the reading that used them carries the batch number this answers. Only a game whose every world plays alone (`offline_only`) has readings, and a script reaches only its own game's computes, or its own plugin's. A call a stopped script or a failed player's action made is never sent. It costs 2 µs of work and 10 ns for each number.

Takes:

- `compute` (text): the compute's id, whose `read_back` names a probes list
- `probes` (numbers): the numbers, at most as many as the compute's probes list holds

Returns `batch` (number): the batch's number, from 1 for each compute, which the reading that used it carries.

Stops with an error when it is called outside a hook, while the script loads; or the start-up step is running; or the compute is not text, or the game has no compute of that id that reads back; or the compute is another's: the game's from a plugin's script, or another plugin's; or the compute's `read_back` has no probes list; or the probes are not a list of finite numbers, or are more than the probes list holds.

Added in script API 164.

## `game.compute_reading(compute)`

The newest reading the game heard of one of its own computes: the numbers the compute left in the list its `read_back` names, as many as that list holds, read back from the graphics card without ever waiting for it. A reading arrives a frame or two after the run that made it and is heard between ticks, when the event `compute_read` comes with the compute's id as its note: every rule's `on_event` hears a game compute's, and an object's behaviour that `hears` it. The reading stays until a newer one is heard, so it can be read on any tick after. Use it to keep score of what only the card knows, such as how much of a floor is clean, never for something a player must react to in the same frame. A number the card left as no number (NaN or infinite) reads as 0. Readings are recorded and saved as the game heard them, so a replay and a load hear the same and never ask the card. Nil before the first reading, in a game that does not play alone, and when the game has no graphics card to ask (a test with no window). It costs 1.6 µs of work and 10 ns for each number.

Takes:

- `compute` (text): the compute's id

Returns `numbers` (numbers or nil): the reading's numbers, in the list's order; `tick` (number or nil): the tick the game heard it on; `run` (number or nil): which of the compute's runs made it, counted from 1; `batch` (number or nil): the batch of probes it used, as `game.compute_probes` answered it; 0 for none.

Stops with an error when it is called outside a hook, while the script loads; or the compute is not text, or the game has no compute of that id that reads back; or the compute is another's: the game's from a plugin's script, or another plugin's.

Added in script API 164.

## `game.compute_error(compute)`

Why the newest `compute_read` of a compute brought no reading, always one of four words: `late` (the reading came too late after its run, so it was dropped), `skipped` (readings came faster than the game could take them, so that run's was not read; read less often with `every`), `no_compute` (nothing can run the compute here: a browser without WebGPU, a test with no window, a game that draws no 3D scene yet, or a game that can be played online (one not set `offline_only`)) or `failed` (the card lost the compute, or it stopped running for going over its budget). The last good reading stays for `game.compute_reading`. One hearing can bring a reading and a word together, when a run as new as the reading's failed (such as the run whose numbers came back). Nil when the newest hearing brought only a reading, and before anything is heard.

Takes:

- `compute` (text): the compute's id

Returns `reason` (text or nil): why no reading came, or nil.

Stops with an error when it is called outside a hook, while the script loads; or the compute is not text, or the game has no compute of that id that reads back; or the compute is another's: the game's from a plugin's script, or another plugin's.

Added in script API 164.

## `game.live_input(name)`

The newest number the game heard of the device it runs on, by its name: an input the world lists in `live_inputs`, a dot and one of its numbers. Only a game set `offline_only` can list any. `microphone.loudness` (0 for silence to 1 for very loud), `microphone.pitch` (the note's height in hertz, 60 to 2,000; 0 when no clear note is heard), `microphone.clarity` (0 for noise to 1 for a pure note) and `microphone.band1` to `microphone.band8` (0 to 1, how loud the sound is around 63, 125, 250, 500, 1,000, 2,000, 4,000 and 8,000 hertz over the last half second); `clock.year`, `clock.month`, `clock.day`, `clock.weekday` (Monday is 1), `clock.hour` (0 to 23), `clock.minute` and `clock.season` (1 is spring, 4 is winter, as the north of the world has them) where the player is; `tilt.x` and `tilt.y` (-1 to 1: how a ball lying on the screen would roll, right and up; both 0 with the device flat, so take away how it was held at the start) and `tilt.shake` (0 to 1); `webcam.movement` (0 to 1, how much of the picture moves), `webcam.x` and `webcam.y` (-1 to 1: where it moves, right and up as the player sees themselves) and `webcam.light` (0 for dark to 1 for bright). The sound and the picture themselves are never given to a game, kept or sent: only these numbers are. The first read of a microphone, tilt or webcam number asks the player, so say first what it is for, and let the game be played without it too: a key or a button beside every live input. The loudness, pitch, clarity and tilt come up to 30 times a second, the webcam's 15, the bands 2. The numbers are recorded as key presses are, so a replay hears the same and never opens a microphone. Nil while the input isn't on, as `game.live_input_state` answers, and before its first number. It costs 1.65 µs of work.

Takes:

- `name` (text): the number's name, such as `microphone.loudness`

Returns `number` (number or nil): the newest number, or nil while the input isn't on.

Stops with an error when it is called outside a hook, while the script loads; or the name is not text, or no input has a number of that name; or the world doesn't list the input in `live_inputs`.

Added in script API 254.

## `game.live_input_state(input)`

How a live input stands, always one of four words: `asking` (the player hasn't been asked or hasn't answered), `on` (its numbers are coming), `refused` (the player said no, or turned it off) or `unavailable` (this device has none, a child's game keeps it off, the game can be played online, or nobody is playing, as in a test). It asks the player nothing, so a game can read it first and show why it wants the input. When it changes, the event `live_input` comes with the input's name as its note: every rule's `on_event` hears it, and an object's behaviour that `hears` it. After a no the game can't ask again by itself: only a button on its own screens that the player presses, with the action `live_ask('microphone')`, brings the question back. It costs 1.65 µs of work.

Takes:

- `input` (text): the input: `microphone`, `clock`, `tilt` or `webcam`

Returns `state` (text): how it stands.

Stops with an error when it is called outside a hook, while the script loads; or the input is not text, or there is no such live input; or the world doesn't list the input in `live_inputs`.

Added in script API 254.

## `game.play(sound, [volume])`

Plays a sound once. Sound never changes the game, so a game plays the same with the sound off. In a game of format 86 or later, a sound event's name plays the whole event: each layer picks one of its sounds by its dials, as the guide's "sound events" says.

Takes:

- `sound` (sound): the sound asset, or (format 86 on) a sound event
- `volume` (number, optional): 0 to 1; 1 if left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the game has no such sound; or the volume is not a finite number; or the tick already played its most sounds.

## `game.sound(name, [object])`

One of the sounds the game keeps, as Roblox's `Sound`, read by its object and its name, as of the start of this batch of scripts and with what this call has asked of it since: whether it plays, whether it is paused, whether it loops, its volume (0 to 10), its speed, seconds into it, its length in seconds (0 when the game doesn't know it), the distances it fades over, its `SoundId`, whether a script keeps it, and whether a script destroyed it. Nil when there is no sound of that name. An object's sound from the scene is called `Sound`, and plays as the scene says until a script changes it. A Roblox `Sound` (`Instance.new("Sound", part)`) calls this.

Takes:

- `name` (text): its name: 1 to 32 printable characters
- `object` (object, optional): the object it is on, or nil for the world's sounds, which play everywhere

Returns `playing` (boolean or nil): whether it plays now; `paused` (boolean or nil): whether it was paused part way; `looped` (boolean or nil): whether it starts again at its end; `volume` (number or nil): how loud, 0 to 10; `speed` (number or nil): how fast it plays: 2 is twice as fast and an octave higher; `time` (number or nil): seconds into the sound; `length` (number or nil): how long the sound lasts, seconds; 0 when unknown; `near` (number or nil): within this many metres it plays at full volume; `far` (number or nil): past this many metres it is silent; `sound` (sound or nil): its sound asset, or nil when it has none; `kept` (boolean or nil): whether scripts keep it, rather than the scene playing it; `gone` (boolean or nil): whether a script destroyed it, so it is no longer there.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the name is not 1 to 32 printable characters.

Added in script API 41.

## `game.set_sound(name, op, [object], [x], [y], [sound])`

Makes, plays, stops or changes one of the sounds the game keeps, as Roblox's `Sound` does. `op` says how: 1 plays it from its time, 2 stops it and moves it to its start, 3 pauses it, 4 resumes it, 5 sets its volume (`x`, 0 to 10), 6 its speed (`x`, 0 to 20), 7 whether it loops (`x` is 1 or 0), 8 moves it to a time (`x` seconds, 0 to 3,600), 9 sets the distances it fades over (`x` near and `y` far, metres, 0 to 100,000; a far of 0 is heard everywhere), 10 makes it anew with Roblox's settings and `sound`, replacing any of its name, 11 gives it another `sound` from its start, and 12 destroys it (`x` 1 remembers it as destroyed, so a sound made while the script loads, or the scene's, isn't made or played again). The engine keeps every sound as game state, so it plays on after the call, the same for every player, and is saved and rolled back. A sound on an object plays from where the object is and goes when the object does; a world's sound plays everywhere. Each player hears it mixed for where they are. A sound that ends raises `sound_ended_` and its name on its object, and one that loops `sound_looped_` and its name, noted with its sound asset; a world's sound raises them with no object, heard by rules.

Takes:

- `name` (text): its name: 1 to 32 printable characters
- `op` (integer): what to do, 1 to 12
- `object` (object, optional): the object it is on, or nil for the world's sounds
- `x` (number, optional): the first number the op takes
- `y` (number, optional): the second number the op takes
- `sound` (sound, optional): for ops 10 and 11, the sound asset, or nil for none

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the name is not 1 to 32 printable characters; or the op is not 1 to 12, a number is out of range, or the game has no such sound; or the tick already changed 2048 sounds.

Added in script API 41.

## `game.sounds([object])`

The names of the sounds an object has, or the world's with nil, up to 16 in name order: those scripts keep, with the ones this call made or destroyed since, and an object's sound from the scene, `Sound`; and how many more sound changes the tick can take, so a script can wait for a tick with room.

Takes:

- `object` (object, optional): the object, or nil for the world's sounds

Returns `names` (any): a list of names; `left` (integer): how many more sound changes this tick can take.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 41.

## `game.set_sound_input(name, input, value, [object])`

Sets input `input` of a sound the game keeps, from 0 to 1 and kept within, as Roblox's `Sound:SetInput` would: the live sound it plays (a recipe kept with `cashel.sound.live`) follows it, as a car's engine follows its `rpm`, so a beam can rise with its charge or a heartbeat with the player's health. The engine keeps the value with the sound as game state, so it is saved, rolled back and the same for every player, and a sound made anew starts with none. A sound keeps up to 8 inputs; a sound that isn't live keeps them and ignores them. The inputs change only what players hear, and what they hear never changes the game. Counted among the tick's sound changes.

Takes:

- `name` (text): the sound's name: 1 to 32 printable characters
- `input` (text): the input's name: a lower-case letter, then up to 15 more lower-case letters, digits or underscores, as the recipe names it
- `value` (number): the value, 0 to 1
- `object` (object, optional): the object it is on, or nil for the world's sounds

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the name is not 1 to 32 printable characters, or the input's name is not one an input can have; or the tick already changed 2048 sounds; or the sound already keeps 8 other inputs (a fault at the end of the call, as the engine keeps the sound).

Added in script API 173.

## `game.sound_input(name, input, [object])`

What input `input` of a sound the game keeps is set to: the value a script last set with `set_sound_input`, counting this call's own changes, or nil when none is set or there is no such sound. It is kept as a 32-bit number, so 0.1 reads back as 0.10000000149. What a car or the wind sets is only heard, never game state, so it isn't read here.

Takes:

- `name` (text): the sound's name: 1 to 32 printable characters
- `input` (text): the input's name
- `object` (object, optional): the object it is on, or nil for the world's sounds

Returns `value` (number or nil): the value, 0 to 1, or nil.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the name is not 1 to 32 printable characters, or the input's name is not one an input can have.

Added in script API 173.

## `game.held(object, action)`

Whether the player controlling an object holds an input action this tick. False if nobody controls it.

Takes:

- `object` (object): the object
- `action` (action): the input action

Returns `held` (boolean): whether it is held.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the game declares no such input action.

## `game.pressed(object, action)`

Whether the player controlling an object started holding an input action this tick.

Takes:

- `object` (object): the object
- `action` (action): the input action

Returns `pressed` (boolean): whether it was pressed.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the game declares no such input action.

## `game.released(object, action)`

Whether the controller of an object stopped holding an input action this tick. It reads every player, whatever their seat, and an AI that controls the object. False if nobody controls it.

Takes:

- `object` (object): the object
- `action` (action): the input action

Returns `released` (boolean): whether it was released.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the game declares no such input action.

Added in script API 28.

## `game.action_value(object, action)`

How far the controller of an object presses an input action, from 0 to 1. Keys read 0 or 1; a trigger, pedal or action pressed part way keeps its recorded amount even below the threshold for held. It reads every player, whatever their seat, and an AI that controls the object, the same way. Zero if nobody controls it.

Takes:

- `object` (object): the object
- `action` (action): the input action

Returns `value` (number): from 0 (not pressed) to 1 (fully pressed).

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the game declares no such input action.

Added in script API 28.

## `game.stick(object)`

The controller of an object's recorded movement stick this tick: each axis from -1 to 1, positive x to the right and positive y forward. It reads every player, whatever their seat, and an AI that controls the object. Zero, zero if nobody controls it.

Takes:

- `object` (object): the object

Returns `x` (number): how far right, from -1 to 1; `y` (number): how far forward, from -1 to 1.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 28.

## `game.look(object)`

The controller of an object's recorded mouse-look movement this tick, in whole pixels: positive x to the right and positive y down. It reads every player, including players past the eighth, and an AI that controls the object. Zero, zero if nobody controls it. This is movement, not the screen pointer's position or what it picks.

Takes:

- `object` (object): the object

Returns `x` (integer): pixels moved right this tick; `y` (integer): pixels moved down this tick.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 28.

## `game.pointer(player)`

A player's mouse pointer this tick: where it is, in screen points from the top left of a view 720 points high, the view's width, and its buttons as bits, 1 the left, 2 the right and 4 the middle. The pointer is input, so every machine reads the same one and a replay reads it again. A pointer locked for mouse look is in the middle of the view.

Takes:

- `player` (integer): the player, from 1

Returns `x` (number or nil): across from the left edge; nil while it is not over the view; `y` (number or nil): down from the top edge; nil while it is not over the view; `width` (number): the view's width; 0 while it is not over the view; `held` (integer): the buttons held; `pressed` (integer): the buttons that went down this tick; `released` (integer): the buttons that came up this tick; `moved` (boolean): whether it moved this tick.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 1 to 8.

Added in script API 20.

## `game.pick(player)`

What a player's mouse pointer points at, worked out by the engine before the scripts' calls, the same on every machine. In 3D a ray goes from the game's camera through the pointer and meets the first solid (a terrain for the ground, the World object for a block); in 2D it is the object drawn on top under the pointer. With nothing met, the object is nil and the hit is the ray's far end. Nothing at all when there is no ray: the pointer is not over the view, or a 3D game has no camera.

Takes:

- `player` (integer): the player, from 1

Returns `object` (object or nil): the object it points at; `x` (number or nil): where it meets the world, across; `y` (number or nil): where it meets the world, up; `z` (number or nil): where it meets the world, towards the viewer; `from_x` (number or nil): where the ray starts, across; `from_y` (number or nil): where the ray starts, up; `from_z` (number or nil): where the ray starts, towards the viewer; `direction_x` (number or nil): which way the ray goes, one long, across; `direction_y` (number or nil): which way the ray goes, up; `direction_z` (number or nil): which way the ray goes, towards the viewer; `distance` (number or nil): how far along the ray the hit is; 0 in 2D.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 1 to 8.

Added in script API 20.

## `game.pointers_changed()`

The players whose mouse pointer had a button go down or come up, or moved, this tick, as bits: 1 player 1, 2 player 2, 4 player 3 and so on. 0 on most ticks, so a script that hears clicks asks once instead of once a player.

Returns `players` (integer): the players, as bits.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 20.

## `game.start_job(name, [inputs], [ticks], [tag])`

Hands a piece of heavy maths to the background, so a game can carve a cave, lay out a level piece, search a route over a grid it hands in or grow a mesh's numbers without making a frame late. The job is the calling script's own `on_event`, run off the tick in a box of its own: it hears the event `job` with the job's name as the note, reads what it was given with `game.job_inputs()` and hands its answer in with `game.job_answer(answer)`. In the box it sees only its inputs: maths, `math.noise`, its own `game.random` (seeded from this call, the same on every machine), `game.tick` (the tick it was filed), `game.log` and plain tables; any other game function stops it with a plain reason. It never waits: the game plays on, and after the ticks given (a quarter of a second if left out) every rule's `on_event` and the calling object's hear `job_done`, with the job's tag as the note, and read the answer with `game.job_result()`, then change the world with ordinary game functions. Each machine works the job out from the same inputs, so every player, a replay and a rollback hear the same answer on the same tick; a saved game or world save keeps the jobs in flight as their inputs and the tick they are due. A job may do as much work as the world's `job_share` gives it over its ticks (25 percent unless the world says otherwise): more, and it stops, answered `too_much_work`. At most 8 are in flight at once. A job a stopped script or a failed player's action filed is never run. It costs 2 µs of work and 3 ns for each byte.

Takes:

- `name` (event): the job's name, which its `on_event` hears as the `job` event's note
- `inputs` (json, optional): what the job works from, up to 262,144 bytes: a table, number or true or false in Luau, which is written as JSON, or JSON text in every language; nil if left out
- `ticks` (number, optional): ticks until the answer is heard, from 1 up to 30 seconds of ticks; a quarter of a second if left out
- `tag` (text, optional): up to 32 printable characters the `job_done` event carries as its note, to tell jobs apart

Returns `filed` (boolean): true when the job was filed, false when 8 are in flight already.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step; or the name is not 1 to 32 lower-case letters, digits or underscores; or the inputs are not plain data or are longer than 262,144 bytes (256 KiB); or the ticks are not a finite number; or the tag is not text of up to 32 printable characters.

Added in script API 175.

## `game.job_result([from])`

Tells an `on_event` hearing `job_done` what the job answered: the value it handed to `game.job_answer`, a table, text, a number or true or false in Luau, its JSON text in every other language, read 16,000 bytes at a time from the byte `from`. Nil when the job has no answer: `game.job_error()` then says why. Nil in any other call.

Takes:

- `from` (number, optional): the byte of the JSON text to read a part from; left out, Luau reads it all as a value, and every other language reads from byte 1

Returns `result` (json or nil): the job's answer (a part of its JSON text in compiled languages), or nil.

Stops with an error when it is called outside a hook, while the script loads; or the byte is not a finite number.

Added in script API 175.

## `game.job_error()`

Tells an `on_event` hearing `job_done` why the job has no answer: `too_much_work` (it needed more work than its ticks allow: give it more ticks, less to do, or raise the world's `job_share`), `no_answer` (its `on_event` ended without `game.job_answer`), `too_long` (its answer is more than a call of the game reads), `out_of_memory` or `failed` (it raised an error or called a game function a job can't). The tick's report says why in full, with what the job logged. Nil when the job answered, or in any other call.

Returns `reason` (text or nil): why the job has no answer, or nil.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 175.

## `game.job_inputs([from])`

Gives a background job the inputs `game.start_job` handed it: a value in Luau, JSON text read 16,000 bytes at a time from the byte `from` in every other language. Nil outside a job's box.

Takes:

- `from` (number, optional): the byte of the JSON text to read a part from; left out, Luau reads it all as a value, and every other language reads from byte 1

Returns `inputs` (json or nil): the job's inputs (a part of their JSON text in compiled languages), or nil.

Stops with an error when it is called outside a hook, while the script loads; or the byte is not a finite number.

Added in script API 175.

## `game.job_answer(answer)`

Hands a background job's answer in: plain data the game reads with `game.job_result()` when it hears `job_done`, up to 262,144 bytes as JSON. A job hands in one answer; its `on_event` may go on to log, and ends.

Takes:

- `answer` (json): the answer: a table, number or true or false in Luau, which is written as JSON, or JSON text in every language

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called outside a background job's box; or the answer is missing, not plain data, or longer than 262,144 bytes (256 KiB); or the job has handed an answer in already.

Added in script API 175.

## `game.video_frame(name, [object])`

One of the videos the game keeps, as Roblox's `VideoFrame`, read by its object and its name, as of the start of this batch of scripts and with what this call has asked of it since: whether it plays, whether it loops, its volume (0 to 10), seconds into it, its video's length in seconds, its `Video`, its picture's width and height in pixels, and whether a script destroyed it. Nil when there is no video of that name. A `Sound` and a `VideoFrame` share names on an object: making either replaces the other. A Roblox `VideoFrame` (`Instance.new("VideoFrame", part)`) calls this.

Takes:

- `name` (text): its name: 1 to 32 printable characters
- `object` (object, optional): the object it is on, whose world screens show it, or nil for the world's videos, which the flat screens show and everyone hears

Returns `playing` (boolean or nil): whether it plays now; `looped` (boolean or nil): whether it starts again at its end; `volume` (number or nil): how loud its sound is, 0 to 10; `time` (number or nil): seconds into the video; `length` (number or nil): how long the video lasts, seconds; 0 when it has none; `video` (text or nil): its video's id, or nil when it has none; `width` (integer or nil): its picture's width, pixels; `height` (integer or nil): its picture's height, pixels; `gone` (boolean or nil): whether a script destroyed it, so it is no longer there.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the name is not 1 to 32 printable characters.

Added in script API 61.

## `game.set_video_frame(name, op, [object], [x], [video])`

Makes, plays, pauses or changes one of the videos the game keeps, as Roblox's `VideoFrame` does. `op` says how: 1 makes it anew with Roblox's settings (paused, not looping, volume 1) and `video`, replacing any sound or video of its name, 2 gives it another `video` from its start, 3 plays it on from where it is (from its start once it ended), 4 pauses it, 5 sets its volume (`x`, 0 to 10), 6 whether it loops (`x` is 1 or 0), 7 moves it to a time (`x` seconds, 0 to 3,600), and 8 destroys it (`x` 1 remembers it as destroyed, so a video made while the script loads isn't made again). Every video plays on after the call, the same for every player, and is saved and rolled back. A video on an object shows on that object's world screens and its sound plays from where the object is; a world's video shows on the flat screens and is heard everywhere. Each change counts against the tick's 2,048 sound changes. A video that ends raises `video_ended_` and its name on its object, one that loops `video_looped_` and its name, and playing and pausing raise `video_played_` and `video_paused_` and its name, each noted with its video; a world's video raises them with no object, heard by rules.

Takes:

- `name` (text): its name: 1 to 32 printable characters
- `op` (integer): what to do, 1 to 8
- `object` (object, optional): the object it is on, or nil for the world's videos
- `x` (number, optional): the number the op takes
- `video` (text, optional): for ops 1 and 2, the video's id, or nil for none

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the name is not 1 to 32 printable characters; or the op is not 1 to 8, a number is out of range, or the game has no such video; or the tick already changed 2048 sounds and videos.

Added in script API 61.

## `game.video_frames([object])`

The names of the videos an object has, or the world's with nil, up to 16 in name order: those the game keeps, with the ones this call made or destroyed since; and how many more sound and video changes the tick can take, so a script can wait for a tick with room.

Takes:

- `object` (object, optional): the object, or nil for the world's videos

Returns `names` (any): a list of names; `left` (integer): how many more sound and video changes this tick can take.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 61.

## `game.pressed_with(object, action)`

This tick's screen action arguments as JSON text in compiled languages or a read-only list in Luau, or nil when no screen sent the action. Reads the object's controlling player. In Luau returns a fresh read-only list, including an empty list for a screen action with no arguments; compiled languages return the same list as optional JSON text. Keyboard presses have no arguments. At most 8 actions and 8 arguments each fit 512 encoded bytes per player per tick, with at most 8 nesting levels. A repeated action in one tick keeps its last arguments. Inputs are untrusted choices: game scripts must validate item ids, prices and permissions. Arguments are part of the player's input, so a replay and every player online read the same ones.

Takes:

- `object` (object): the controlled object
- `action` (action): the input action

Returns `arguments` (json or nil): the screen action's argument list (JSON text in compiled languages), or nil.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the game declares no such input action.

Added in script API 94.
