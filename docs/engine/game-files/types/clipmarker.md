---
title: "ClipMarker"
description: "A named moment in one of a model's animations, such as the frame where a foot lands."
part: "game-files"
slug: "game-files/types/clipmarker"
order: 188
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ClipMarker

A named moment in one of a model's animations, such as the frame where a foot lands.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `clip` | text | yes | The animation it belongs to: one of the model's `animations`. |
| `name` | text | yes | What scripts call it, such as "Footstep": 1 to 32 letters, digits, spaces or marks. |
| `seconds` | number | yes | When it happens, in seconds into the animation. |
