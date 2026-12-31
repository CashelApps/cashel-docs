---
title: "ModelBone"
description: "One bone of a model's skeleton, such as \"Head\", which scripts find with FindFirstChild(\"Head\", true) and move with its Transform."
part: "game-files"
slug: "game-files/types/modelbone"
order: 289
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ModelBone

One bone of a model's skeleton, such as "Head", which scripts find with `FindFirstChild("Head", true)` and move with its `Transform`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | text | yes | Its name in the model file: 1 to 32 letters, digits, spaces or marks. |
| `parent` | text or null | no | The bone that holds it, listed before it; none for a root bone. |
