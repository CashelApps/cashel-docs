---
title: "create_scene"
description: "Create an empty scene."
part: "game-files"
slug: "game-files/edits/create-scene"
order: 5
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# create_scene

Create an empty scene.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | text | yes | Its name. |
| `scene` | `SceneId` | yes | A new id. |
| `at` | whole number from 0 or null | no | Where it goes among the scenes; the end if absent. |
