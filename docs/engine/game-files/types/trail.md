---
title: "Trail"
description: "A trail recipe with Roblox Trail names in snake_case, in metres and seconds: the ribbon an object leaves as it moves, laid between points half its height above and below its middle."
part: "game-files"
slug: "game-files/types/trail"
order: 368
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Trail

A trail recipe with Roblox Trail names in snake_case, in metres and seconds: the ribbon an object leaves as it moves, laid between points half its height above and below its middle. Objects use it through their trail setting.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `brightness` | number | no | A multiplier on its light; above 1 glows. |
| `colour` | text matching `^#[0-9a-f]{8}$` or list of list | no | A colour "#rrggbbaa", or points [time, "#rrggbbaa"] over each piece's life, from 0 just laid to 1 gone. |
| `enabled` | true or false | no | Whether it is drawn. |
| `face_camera` | true or false | no | Whether it turns to face the camera. |
| `lifetime` | number | no | Seconds each piece lasts. |
| `light_emission` | number | no | 0 blends normally, 1 adds light. |
| `light_influence` | number | no | 0 unlit, 1 lit by the scene. |
| `max_length` | number | no | The longest it grows, metres; 0 for no limit. |
| `min_length` | number | no | Metres the object moves before a new piece is laid. |
| `name` | text | no | The name people see. |
| `texture` | text matching `^[A-Za-z0-9_-]{1,64}$` | no | A picture asset laid along it; plain colour when left out. |
| `texture_length` | number | no | Repeats along it for stretch, else metres a repeat covers. |
| `texture_mode` | text | no | stretch repeats the picture texture_length times along it; wrap every texture_length metres; static, on a trail, every texture_length metres where it was laid. |
| `transparency` | number or list of list of number | no | See-through, 0 solid and 1 clear, over each piece's life, from 0 just laid to 1 gone: a number, or up to 20 points [time, value, envelope?] with times from 0 to 1. |
| `width_scale` | number or list | no | Its width over each piece's life as a share of the object's height: a number or [time, value, envelope?] points. |
