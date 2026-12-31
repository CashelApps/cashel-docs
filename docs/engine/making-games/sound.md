---
title: "Sound"
description: "This guide shows how scripts play sounds and change them while the game plays."
part: "making-games"
slug: "making-games/sound"
order: 94
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Sound

This guide shows how scripts play sounds and change them while the game plays. Read it when a game's sounds depend on what happens.

Sounds scripts play: use an object's sound for something heard at its location and a world sound for music heard everywhere. Creating a sound while a script loads costs its object's script some work every tick, so for many objects, make it in the call that first needs it. Use the game's own asset IDs, and ensure an asset has a recorded length when a script must react to its end or loop. Sounds are game state and are saved and rolled back. In a big world, a player hears only sounds near them, and one may start a moment late. The game keeps at most 4096 sounds and takes at most 2048 sound changes a tick; at most 48 are heard at once. A sound raises at most 16 `DidLoop`s per tick, and all sounds at most 256 events. For video shown together with its sound, a script can keep a VideoFrame on an object; the `videos` guide explains the screen. Read the `api` guide for the generated script API and its exact types and errors.

Music or an ambience heard from the start, in a game with rules or without: make it at the top level of any script, which runs once as the scripts load, never in `on_start` or `game.Loaded`, which only a rule's script may have. Its script needs no hook of its own, and the sound loops for the whole game.

```luau
-- scripts/garden.luau, on any object, such as the clock tower
local garden = Instance.new("Sound", game:GetService("SoundService"))
garden.Name = "Garden"
garden.SoundId = "ambience-sound"
garden.Looped = true
garden:Play()
```

Music assets play in stereo and cost almost no memory however long they are; make a long music track or background bed a music asset, never a sound. Sound effects are mono and are placed in the world.

Sound groups and ducking: an object with `mixer_group` is a sound group, as Roblox's SoundGroup; `mixer_volume` sets how loud it is, and `mixer_ducks` names a group it lowers while any of its sounds is heard, by `mixer_duck_db` (9 unless set), over `mixer_duck_attack` seconds (0.1) and back over `mixer_duck_release` (0.5). A sound plays in its object's `sound_group`, the group of every Sound its scripts make on it; unless set, music assets play in music, the world's own sounds in ambience and the rest in effects. For a character's speech heard over the music: an object `Speech` with `mixer_group` "speech" and `mixer_ducks` "music", and a child of the character, `Voice`, with `sound_group` "speech", holding the script that makes its lines. A child, because the character's footsteps play from the character itself and must not lower the music. A settings screen's slider is `c-setting="audio.groups.speech"`. A group's sounds slow and lower with the game's time scale (`mixer_follows_time`, on unless set, except in `music`); set it false to keep a group at its own pitch.

```luau
-- scripts/speak.luau, on the character's child Voice (sound_group "speech")
local line = Instance.new("Sound", script.Parent)
line.Name = "Line"
line.SoundId = "hello-line"
line:Play()
```

Places that sound like places: in a 3D game with rooms, halls, caves, tunnels or streets, set the world's `echo` to `automatic`. A small room then rings briefly, a hall or a tunnel for seconds, and open ground stays all but dry, from the place's own still walls, floors and ceilings, with no zones to mark out. `small_room`, `hall`, `cave` or `outdoors` fixes one place for the whole game instead, and `echo_strength` (1 unless set) is how loud. It echoes what keeps playing from an object: the sounds its scripts keep on it, its looping sound with a `roll_off_max`, cars and characters' voices. The music group, the world's own sounds, one-shots (`game.play` and an object's `play_on`) and a loop with no roll-off stay dry, so for a shot or a footstep that echoes, keep a Sound on the object and call its `Play`. A sound group sent through `game.show_sound` is heard with that effect alone.

Check how it sounds: after a playtest, give `replay_game_moment` the run and `mix` with a span of up to 15 seconds, and `line` for speech that must be understood. It says what is wrong, when and because of which sound. Clipping: turn down the loudest sounds, or their group's `mixer_volume`. A covered line: let the line's group duck the group that covers it (`mixer_ducks`, `mixer_duck_db`), or turn that one down. Music that starts over: start it once and change its volume after that, and wait a moment before a place's music leaves, so a player who steps back and forth in a doorway keeps the same song. A sound asked for and never heard comes with its reason: its asset is missing, it was too far (`roll_off_max`) or its group is silent. Then play the same inputs again and give the first run as `against`, to see what was put right and what is new. `listener` hears it from another place, such as inside the room and out on the path. `solo` and `mute` are only for the measurement, never in the game.
