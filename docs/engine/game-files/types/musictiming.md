---
title: "MusicTiming"
description: "A piece of music's timing: what the engine raises its beats and marks by (Godot's bpm and bar_beats, FMOD's tempo markers, Unreal's Quartz clocks)."
part: "game-files"
slug: "game-files/types/musictiming"
order: 298
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MusicTiming

A piece of music's timing: what the engine raises its beats and marks by (Godot's `bpm` and `bar_beats`, FMOD's tempo markers, Unreal's Quartz clocks).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `tempo` | number | yes | Beats a minute, 20 to 400. |
| `beats_per_bar` | whole number from 0 | no | Beats a bar, 1 to 16: 4 unless set. |
| `first_beat` | number | no | Seconds into the music of its first beat: 0 unless set. |
| `marks` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to number | no | Named moments, seconds into the music, such as `{"drop": 32}`. |
