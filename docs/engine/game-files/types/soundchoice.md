---
title: "SoundChoice"
description: "One sound a layer may pick."
part: "game-files"
slug: "game-files/types/soundchoice"
order: 355
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SoundChoice

One sound a layer may pick.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `event` | `SoundEventId` or null | no | Another of the game's sound events, played whole in its place. |
| `sound` | `AssetId` or null | no | One of the game's sounds or pieces of music. Give this or `event`. |
| `speed` | number | no | Its speed, multiplied in: 1 unless set. |
| `volume` | number | no | Its volume, multiplied in: 1 unless set. |
| `weight` | number | no | How often it is picked against the others, at random: 1 unless set. |
| `when` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `DialMatch` | no | Only picked while these dials match. |
