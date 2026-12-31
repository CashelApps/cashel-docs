---
title: "set_sound_event"
description: "Create or replace one of the game's sound events: what its sounds do, as data the engine plays."
part: "game-files"
slug: "game-files/edits/set-sound-event"
order: 93
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_sound_event

Create or replace one of the game's sound events: what its sounds do, as data the engine plays. Kept as `sound_events/<event>.json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `definition` | `SoundEvent` | yes | The whole event. |
| `event` | `SoundEventId` | yes | The event. |
