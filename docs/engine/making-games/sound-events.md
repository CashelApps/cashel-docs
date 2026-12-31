---
title: "Sound events"
description: "A sound event is a sound written as data: a set of sounds picked at random or layered, dials that change it, loops and music that follows the beat."
part: "making-games"
slug: "making-games/sound-events"
order: 95
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Sound events

A sound event is a sound written as data: a set of sounds picked at random or layered, dials that change it, loops and music that follows the beat. This guide also brings in FMOD and Wwise projects. Read it for rich sound and music.

Sound events: a sound as game data, as Unreal's Sound Cue, Unity's Audio Random Container, Godot's AudioStreamRandomizer and FMOD's or Wwise's events. Each is a file `sound_events/<id>.json` (read and change it with the file tools, or the `set_sound_event` edit) and plays wherever a sound is named: an object's `sound_event` setting with its `play_on` (start, touch or loop; its own volume, playback_speed, roll-off and sound_group apply on top), a script's `game.play("footstep")` and a screen's `c-sound-focus`/`c-sound-choose`. A sound kept by a script (`Sound`) plays its lead sound, the first layer's first.

```json sound_events/footsteps.json
{"layers": [
  {"sounds": [
    {"sound": "step_grass_1", "when": {"surface": "grass"}},
    {"sound": "step_grass_2", "when": {"surface": "grass"}},
    {"sound": "step_stone_1", "when": {"surface": "stone"}}]},
  {"sounds": [{"sound": "thump"}], "volume": 0.4,
   "follow": {"speed": {"volume": [[0, 0.2], [6, 1]]}}}],
 "dials": {"surface": "ground.surface", "speed": "speed", "underwater": "player.underwater"},
 "while": [{"when": {"underwater": true}, "volume": 0.5, "speed": 0.8}],
 "vary_volume": 0.1, "vary_speed": 0.05}
```

`layers` play together, at most 8, each picking one of its `sounds` (at most 32) each time: `pick` `random` (by `weight`, never one of its last `avoid_repeats`, 1 unless set), `in_turn` or `shuffle`; `chance` 0 to 1 and `delay` up to 2 s. `vary_volume` and `vary_speed` stray each play (0.1 is 10%). A choice may name another `event`, played whole in its place, 4 deep; one play starts at most 32 sounds. `dials` (at most 8) say where each dial reads, never pushed: `speed` (how fast the object playing it moves) or a shared field `component.field` of that object, the shown player's for a script's, a screen's or a shot's. `when` keeps a layer or a sound for a dial's word, true/false or `[low, high]`; `follow` curves `[[dial, value], ...]` multiply a layer's volume and speed; `while` changes the whole event for a state (underwater: quieter, slower). A loop plays `start` once, its layers as voices from the object that hold their pick while `when` matches and follow the dials every tick, then `end` as it leaves play. `group` names a sound group (an object's mixer_group, or music, effects, ambience). A game holds 256; an event can't have an asset's name.

Music beats: an event with `music` {"tempo": 120, "beats_per_bar": 4, "first_beat": 0, "marks": {"drop": 32}} that plays is the music screens follow: a screen's game values hold `music` (event, beat, bar, beat_in_bar, tempo, beats_per_bar, mark (the last passed) and marks), drawn again once a beat, and null once the music ends (a loop as it leaves play, a one-off play after its sound); an element with `c-beat` (or `c-beat="bar"`, `"2"`) sends `@beat` on each beat, and `c-mark="drop"` (or a bare `c-mark`) sends `@mark`. Game rules never wait on them: they keep the tick clock, counting beats from 1 as that `music` does: seconds = ticks since the music started / tick rate, then beat = 0 before first_beat, else floor((seconds - first_beat) x tempo / 60) + 1.

Sound stays presentation only: dials are read, picks use their own random numbers, and a replay or an online game plays the same whatever it heard.

A person's FMOD Studio or Wwise project, or a folder of their sound files: import_sound_project reads FMOD's exported GUIDs.txt or Wwise's SoundbanksInfo.json and sound files' names, gives the set_sound_event edits and a report of what moved, changed or was left. Add the sounds first, named as the report says.
