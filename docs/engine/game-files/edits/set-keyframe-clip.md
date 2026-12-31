---
title: "set_keyframe_clip"
description: "Create or replace a keyframe clip: a clip written in the W3C Web Animations shape that an object plays by name through its animation setting or a script."
part: "game-files"
slug: "game-files/edits/set-keyframe-clip"
order: 61
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_keyframe_clip

Create or replace a keyframe clip: a clip written in the W3C Web Animations shape that an object plays by name through its `animation` setting or a script.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `clip` | `ClipId` | yes | The clip, by the name games play it by. |
| `definition` | `KeyframeClip` | yes | The whole clip. |
