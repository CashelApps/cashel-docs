---
title: "SoundEvent"
description: "One sound event."
part: "game-files"
slug: "game-files/types/soundevent"
order: 357
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SoundEvent

One sound event.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `layers` | list of `SoundLayer` | yes | The layers it plays together. |
| `dials` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to text | no | Where each dial reads from: `speed` (how fast the object it plays from moves, metres a second) or a shared state field of that object as `component.field`. A sound with no object, such as a script's `game.play`, reads them from the player this machine shows. |
| `end` | list of `SoundChoice` | no | Played once as a looping event stops. |
| `from` | `PluginId` or null | no | The plugin it was copied in from. |
| `group` | text or null | no | The sound group it plays in, by name: an object's `mixer_group`, or `music`, `effects` or `ambience`. Left out, it plays where its object's `sound_group` puts it, or by the built-in rule. |
| `imported` | text or null | no | The name it had in the sound project it was brought from, as the importer found it (`event:/Player/Footstep`). |
| `music` | `MusicTiming` or null | no | Its timing, when it is a piece of music whose beats screens follow. |
| `speed` | number | no | Its speed, multiplied in: 1 unless set. |
| `start` | list of `SoundChoice` | no | Played once as the event starts to loop, before its layers. |
| `vary_speed` | number | no | How far each play's speed may stray, 0 to 1: 0.05 plays it from 5% slower to 5% faster, and as much lower or higher. |
| `vary_volume` | number | no | How far each play's volume may stray, 0 to 1: 0.1 plays it from 10% quieter to 10% louder. |
| `volume` | number | no | Its volume, multiplied in: 1 unless set. |
| `while` | list of `SoundWhile` | no | Changes to the whole event while its dials match: states. |
