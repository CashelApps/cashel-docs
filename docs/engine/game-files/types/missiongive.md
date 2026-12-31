---
title: "MissionGive"
description: "Items a step gives to each of the crew, or takes from them."
part: "game-files"
slug: "game-files/types/missiongive"
order: 285
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MissionGive

Items a step gives to each of the crew, or takes from them. What a pack has no room for lies at its carrier's feet, up to 200 stacks of it; what is taken is only ever what they carry.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `item` | `ObjectId` | yes | The item, as the object that declares it. |
| `count` | whole number | no | How many, up to 100,000; less than 0 takes away. 1 if absent. |
