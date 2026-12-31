---
title: "CutsceneShot"
description: "One shot of a cutscene: a film's shot without its game speed, since a cutscene never changes how fast the game runs."
part: "game-files"
slug: "game-files/types/cutsceneshot"
order: 214
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# CutsceneShot

One shot of a cutscene: a film's shot without its game speed, since a cutscene never changes how fast the game runs.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `camera` | `FilmCamera` | yes | The camera: the game's own, follow, orbit, still or path, as films take it. |
| `seconds` | number | yes | How long it lasts, from 0.25 to 120 seconds. |
| `blend` | number or null | no | Seconds to ease from the shot before rather than cut; a cut if absent. |
| `lens_mm` | number or null | no | The lens in millimetres on a full-frame camera, 8 to 400: 24 wide, 35 natural (the default), 50 close to the eye, 85 a portrait lens. |
| `roll` | number or null | no | Tilts the picture, degrees, -45 to 45; 0 if absent. |
| `shake` | number or null | no | Handheld shake, 0 (steady) to 1 (running); 0 if absent. |
| `to_lens_mm` | number or null | no | The lens at the shot's end, for a zoom. |
