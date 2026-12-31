---
title: "TweakTarget"
description: "An individually addressable gameplay field."
part: "game-files"
slug: "game-files/types/tweaktarget"
order: 375
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# TweakTarget

An individually addressable gameplay field.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `key` | `Key` | yes | The setting within that object or behaviour. |
| `object` | `ObjectId` | yes | The object owning the setting or attached behaviour. |
| `behaviour` | `BehaviourId` or null | no | An attached behaviour's stable instance ID. Absent for an object setting. |
