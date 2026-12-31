---
title: "SoundLayer"
description: "Sounds played together: one picked from its set each time."
part: "game-files"
slug: "game-files/types/soundlayer"
order: 360
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SoundLayer

Sounds played together: one picked from its set each time.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `sounds` | list of `SoundChoice` | yes | The set it picks from. |
| `avoid_repeats` | whole number from 0 | no | How many of the last picks a random pick avoids while another can be picked, 0 to 8: 1 unless set. |
| `chance` | number | no | The chance it plays at all each time, 0 to 1: 1 unless set. |
| `delay` | number | no | Seconds after the event starts that it plays, 0 to 2. |
| `follow` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `DialFollow` | no | How dials turn its volume and speed, by dial. |
| `pick` | `SoundPick` | no | How it picks: `random` unless set. |
| `speed` | number | no | Its speed, multiplied in: 1 unless set. |
| `volume` | number | no | Its volume, multiplied in: 1 unless set. |
| `when` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `DialMatch` | no | Only played while these dials match. |
