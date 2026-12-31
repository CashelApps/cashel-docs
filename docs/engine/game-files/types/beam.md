---
title: "Beam"
description: "A beam recipe with Roblox Beam names in snake_case, in metres: a ribbon from the object naming it to the object its beam_to setting names."
part: "game-files"
slug: "game-files/types/beam"
order: 176
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Beam

A beam recipe with Roblox Beam names in snake_case, in metres: a ribbon from the object naming it to the object its beam_to setting names. Objects use it through their beam setting.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `brightness` | number | no | A multiplier on its light; above 1 glows. |
| `colour` | text matching `^#[0-9a-f]{8}$` or list of list | no | A colour "#rrggbbaa", or points [time, "#rrggbbaa"] along it, from 0 at its first end to 1 at its second. |
| `curve_size0` | number | no | How far its curve leaves its first end along that object's x axis, metres. |
| `curve_size1` | number | no | How far its curve comes into its second end against that object's x axis, metres. |
| `enabled` | true or false | no | Whether it is drawn. |
| `face_camera` | true or false | no | Whether it turns to face the camera. |
| `light_emission` | number | no | 0 blends normally, 1 adds light. |
| `light_influence` | number | no | 0 unlit, 1 lit by the scene. |
| `name` | text | no | The name people see. |
| `segments` | whole number from 1 | no | How many straight pieces its curve is cut into. |
| `texture` | text matching `^[A-Za-z0-9_-]{1,64}$` | no | A picture asset laid along it; plain colour when left out. |
| `texture_length` | number | no | Repeats along it for stretch, else metres a repeat covers. |
| `texture_mode` | text | no | stretch repeats the picture texture_length times along it; wrap every texture_length metres; static, on a trail, every texture_length metres where it was laid. |
| `texture_speed` | number | no | Repeats a second its picture slides along it. |
| `transparency` | number or list of list of number | no | See-through, 0 solid and 1 clear, along it, from 0 at its first end to 1 at its second: a number, or up to 20 points [time, value, envelope?] with times from 0 to 1. |
| `width0` | number | no | Its width at its first end, metres. |
| `width1` | number | no | Its width at its second end, metres. |
| `z_offset` | number | no | Metres drawn towards the camera. |
