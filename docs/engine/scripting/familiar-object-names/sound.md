---
title: "Sound"
description: "A sound that plays from an object, or everywhere, as Roblox's: Instance.new(\"Sound\", part), made in a call or while the script loads; a scene object's own sound, part:FindFirstChild(\"Sound\"); or another found by its name in a call."
part: "scripting"
slug: "scripting/familiar-object-names/sound"
order: 73
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Sound

A sound that plays from an object, or everywhere, as Roblox's: `Instance.new("Sound", part)`, made in a call or while the script loads; a scene object's own sound, `part:FindFirstChild("Sound")`; or another found by its name in a call. The engine keeps every sound as game state, over `game.sound`, `game.set_sound` and `game.sounds`: it plays on after the call that started it, the same for every player, follows its object as the object moves, and is saved and rolled back with the game, and each player hears it mixed for where they are. An object has one sound of each name. One made while the script loads plays from the first tick its object is in play, and stays on that object, by its name, for the whole game, as scripts keep nothing between calls. That costs its object's script some work every tick, so for many objects, make it in the call that first needs it. A tick takes at most 2,048 sound changes, each `Play`, `Stop` or setting one, and a game keeps at most 4,096 sounds.

- `.SoundId` (string, settable): The id of one of the game's sounds, such as `"engine"`, or `""` for none: `""` until set. Setting it moves it to the new sound's start.
- `.Volume` (number, settable): How loud, from 0 to 10: 0.5 until set. Above 1 it is heard at full volume further away, but never louder than 1.
- `.PlaybackSpeed` (number, settable): How fast it plays, from 0 to 20: 2 plays twice as fast and an octave higher, as an engine revs. 1 until set.
- `.Looped` (boolean, settable): Whether it starts again at its end: false until set.
- `.Playing` (boolean, settable): Whether it plays. Setting it true plays on from where it is, as `Resume`; false stops it there, as `Pause`.
- `.TimePosition` (number, settable): How far into its sound it is, seconds, up to 3,600. Setting it moves it there, and `Play` starts there from then on.
- `.TimeLength` (number): How long its sound lasts, seconds; 0 while the game doesn't know.
- `.IsPlaying` (boolean): Whether it plays.
- `.IsPaused` (boolean): Whether it doesn't play, as Roblox's: paused, stopped or never played.
- `.IsLoaded` (boolean): True: the game's sounds are loaded before it runs.
- `.RollOffMinDistance` (number, settable): Within this many metres of the listener it plays at full volume, up to 100,000: 10 until set.
- `.RollOffMaxDistance` (number, settable): Past this many metres from the listener it is silent, fading out over the last quarter before it, up to 100,000: 10,000 until set. 0 is heard everywhere.
- `.Parent` (any, settable): The object it plays from as the object moves: an object in play, `script.Parent` or a scene object such as `workspace.Car`; or `workspace` or `SoundService` for one heard everywhere. One made while the script loads keeps its `Parent` once the game runs; moving one in a call takes its sound, as it plays, to its new place.
- `.Name` (string, settable): Its name on its object, 1 to 32 letters, digits, spaces or marks: `Sound` until set. A new sound replaces one of its name.
- `.ClassName` (string): `Sound`.
- `.Ended` (event): When it reaches its end and stops, with its `SoundId`: heard on its object, or in a rule for a sound heard everywhere. Connect while the script loads, once its `Parent` is set.
- `.DidLoop` (event): Each time it starts again at its end, with its `SoundId`, heard as `Ended` is.
- `:Play()`: Plays it from the `TimePosition` a script last set, 0 unless one did, as Roblox's.
- `:Stop()`: Stops it and moves it back to its start.
- `:Pause()`: Stops it where it is.
- `:Resume()`: Plays it on from where it is.
- `:SetInput(name: string, value: number)`: Sets input `name` of the live sound it plays (a recipe kept with `cashel.sound.live`), 0 to 1 and kept within, as a car's engine follows its `rpm`: a beam that rises with its charge, a radio's tuning, a heartbeat with the player's health. Kept with the sound in play, so a save, replay or rollback plays on as set; a sound keeps up to 8 inputs, and one that isn't live ignores them. In a call, on a Sound with a `Parent` in play.
- `:GetInput(name: string)`: What a script set input `name` to with `SetInput`, or nil. Kept as a 32-bit number, as a sound's inputs are, so 0.1 reads back as 0.10000000149.
- `:Destroy()`: Stops it and takes it off its object; its `Parent` then reads nil. One made while the script loads, or the scene's, stays gone for the whole game.
- `:IsA(class: string)`: True for `"Sound"` and `"Instance"`.
