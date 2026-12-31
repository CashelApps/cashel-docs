---
title: "describe_scene"
description: "Say what a scene is for, in place of what it said: what is absent is taken away."
part: "game-files"
slug: "game-files/edits/describe-scene"
order: 10
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# describe_scene

Say what a scene is for, in place of what it said: what is absent is taken away. Its name and what is in it stay.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `scene` | `SceneId` | yes | The scene. |
| `description` | text or null | no | What it is for, in one plain line. |
| `kind` | `Key` or null | no | What kind of place it is, in a word of the game's own, such as `menu` or `level`, which scripts read. |
