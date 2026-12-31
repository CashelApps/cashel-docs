---
title: "Screens and sound"
description: "Settings for what shows on the screen and what is heard: text, sound in the scene, sound events and sound groups."
part: "game-files"
slug: "game-files/3d-settings/screens-and-sound"
order: 418
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Screens and sound

Settings for what shows on the screen and what is heard: text, sound in the scene, sound events and sound groups.

## Natural sounds

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `sound_distance` | Sound half-volume distance | `number 1.0 100000.0` | no | Distance in metres where a natural sound reaches half its authored volume, 100 normally; fades smoothly beyond it. |
| `wind_sound_speed` | Full-volume wind speed | `number 0.01 200.0` | no | Local wind speed in metres per second for full wind-loop volume, 30 normally. |

## Screen and sound

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `size` | Screen size | `vector 0.01 10000.0 step 0.01` | `game.set_size`, `Part.Size` | A screen overlay's width and height in pixels; world objects use their 3D scale. |
| `layer` | Layer (higher is drawn on top) | `int -100 100` | yes | The screen overlay's draw order, counted as a 2D game's HUD layers are: a higher layer is drawn on top. |
| `ui` | Drawn on the screen, not in the world | `bool` | no | Whether it is part of the screen overlay, such as a score. |
| `text` | Text | `text 200` | yes | Text it shows on the screen. `{object.component.field}` shows a fixed object's value, such as `{hero.score.points}`. `{@me.component.field}` shows the viewing player's original object's value for a multiplayer HUD; offline views use player 1 and watchers show `?`. Either form takes `\|none\|one\|more` for a word for 0, 1 and on. |
| `text_size` | Text size | `number 0.01 500.0` | yes | How big its text is. |
| `text_font` | Text font | `text 64` | yes | The font its `text` is written in: `studio` (Outfit, clean letters with small letters and accents), `pixel` (blocky 5x7 capitals, for pixel art) or the family name of one of the game's own font assets, as a screen's `font-family` names it. Empty, it is the world object's `text_font`, which is also the font of every other plain text, note and subtitle; with neither set, a pixel-art game writes in `pixel` and every other in `studio`. `text_size` stays the height of the capital letters. Plain text is placed a letter at a time, left to right, so words in Arabic, Hebrew or another script that joins or reorders its letters need a screen. Only looks change. |
| `anchor` | Screen corner or edge it is placed from | `choice top_left top top_right left centre right bottom_left bottom bottom_right` | yes | Where on the screen its position is measured from. |
| `play_on` | When its sound plays | `choice never start touch loop wind natural thunder` | yes | Never, at the start, on touch, or a loop. wind loops with the wind where the listener is; natural plays when something in this fire and flow area catches fire or is pushed by shaking or lightning; thunder plays after lightning strikes, once its sound has had time to reach the listener. Bind your own sound asset. |
| `volume` | Volume | `number 0.0 1.0` | `game.set_sound`, `Sound.Volume` | How loud its sound is, from 0 to 1. |

## Scene sound

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `playback_speed` | Sound speed | `number 0.0 20.0` | `game.set_sound`, `Sound.PlaybackSpeed` | How fast its sound plays, 1 normally: 2 plays it twice as fast and an octave higher, as a script's Sound.PlaybackSpeed. |
| `roll_off_min` | Sound full-volume distance | `number 0.0 100000.0` | `Sound.RollOffMinDistance` | Within this many metres of the listener its sound plays at full volume, 10 normally; it fades with distance past it. |
| `roll_off_max` | Sound silent distance | `number 0.0 100000.0` | `Sound.RollOffMaxDistance` | Past this many metres from the listener its sound is silent. 0, normally, is heard everywhere at its volume. |

## Sound events

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `sound_event` | Sound event | `text 64` | yes | The sound event it plays when its play_on says, in place of its sound: one of the game's sound_events by id, which picks one sound of each layer's set at random, in turn or shuffled, plays its layers together, and follows the dials it reads (its speed, its shared state). As it loops, its start sound plays first and its end sound as it leaves play. Its other sound settings (volume, playback_speed, roll-off, sound_group) apply on top. |

## Sound groups

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `sound_group` | Sound group | `text 32` | no | The sound group its sound, and every Sound its scripts make on it, plays in, as a script's Sound.SoundGroup: the name of a group an object declares with mixer_group, or music, effects or ambience. Unless set, music assets play in music, the world's own sounds in ambience and everything else in effects. |
| `mixer_group` | Declares a sound group | `text 32` | no | Makes this object a sound group of this name, as Roblox's SoundGroup or Unity's mixer group: lower-case letters, digits and underscores. Sounds whose sound_group is this name play through it. Naming music, effects or ambience sets that built-in group's volume and ducking. |
| `mixer_volume` | Sound group volume | `number 0.0 1.0` | no | How loud this sound group is, from 0 to 1. |
| `mixer_ducks` | Sound group it lowers | `text 32` | no | The sound group this one lowers while any of its sounds is heard (ducking): speech lowering music. |
| `mixer_duck_db` | How far it lowers it | `number 0.0 60.0` | no | How far it lowers that group, in decibels: 9 unless set. |
| `mixer_duck_attack` | How fast it lowers it | `number 0.0 5.0` | no | How long the lowering takes, in seconds: 0.1 unless set. |
| `mixer_duck_release` | How fast it comes back | `number 0.0 10.0` | no | How long the group takes to come back once the sounds end, in seconds: 0.5 unless set. |

## Sound time scale

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `mixer_follows_time` | Slows with the game | `bool` | no | Whether this sound group's sounds slow down and speed up with the game's time scale (game.set_time_scale, a screen's slow motion), lower in pitch as the game slows, as in a bullet-time moment. True unless set, except for music, which keeps its own pace unless its group sets it true. Set false for a group that should sound the same at any speed, such as a menu's sounds or a narrator. |
