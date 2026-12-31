---
title: "configure_behaviour"
description: "Change several settings of one attached behaviour at once."
part: "game-files"
slug: "game-files/edits/configure-behaviour"
order: 20
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# configure_behaviour

Change several settings of one attached behaviour at once. A missing value (`null`) puts that setting back to its default.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `behaviour` | `BehaviourId` | yes | The attached behaviour. |
| `object` | `ObjectId` | yes | The object. |
| `settings` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `Value` or null | yes | The settings to change. |
