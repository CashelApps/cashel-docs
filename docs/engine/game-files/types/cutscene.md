---
title: "Cutscene"
description: "A cutscene: camera shots in film words, characters drawn walking where they are told and lines shown on the screen, played for a mission's crew as a step starts."
part: "game-files"
slug: "game-files/types/cutscene"
order: 211
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Cutscene

A cutscene: camera shots in film words, characters drawn walking where they are told and lines shown on the screen, played for a mission's crew as a step starts. It is drawn only: the game goes on underneath it, unchanged, and every computer shows it the same way.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `shots` | list of `CutsceneShot` | yes | The shots, one after another: 1 to 16, adding up to at most 120 seconds, the cutscene's length. |
| `fade_in` | number or null | no | Seconds of fade from black at its start; 0 if absent. |
| `fade_out` | number or null | no | Seconds of fade to black at its end; 0 if absent. |
| `holds_controls` | true or false | no | Whether the crew's controls are held while it plays, so no one walks off during it; true if absent. |
| `lines` | list of `CutsceneLine` | no | Lines shown on the screen as subtitles, up to 64. |
| `moves` | list of `CutsceneMove` | no | Characters and things drawn moving along a path, up to 16. |
| `skippable` | true or false | no | Whether a player may skip it with the holder's skip control; true if absent. |
