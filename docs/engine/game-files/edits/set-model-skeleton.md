---
title: "set_model_skeleton"
description: "Keep a model's prepared hit skeleton (from format 61): the bones that carry its body and a hit shape round each, so hits can be judged against a character's limbs as it moves."
part: "game-files"
slug: "game-files/edits/set-model-skeleton"
order: 45
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_model_skeleton

Keep a model's prepared hit skeleton (from format 61): the bones that carry its body and a hit shape round each, so hits can be judged against a character's limbs as it moves. Only the Studio's own preparing sends it. Its `model` must be the content the model's record names, or the game doesn't use it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `asset` | `AssetId` | yes | The model asset it was prepared from. |
| `skeleton` | `ModelSkeleton` | yes | The skeleton. |
