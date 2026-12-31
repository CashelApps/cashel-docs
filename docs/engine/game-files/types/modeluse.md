---
title: "ModelUse"
description: "One model a made model's code brought in, such as a rifle a character holds, or one picture a drawing's code read: what it was loaded by and the exact file."
part: "game-files"
slug: "game-files/types/modeluse"
order: 294
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ModelUse

One model a made model's code brought in, such as a rifle a character holds, or one picture a drawing's code read: what it was loaded by and the exact file.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `file` | text | yes | The loaded file's hash: `sha256:` and 64 lower-case hex digits. |
| `name` | text | yes | The id the code loaded it by: a model asset's id in the same game, or a model's id in the person's assets library. |
| `library_version` | whole number from 1 or null | no | The version of the person's assets library model it came from, when it came from the library rather than the game's own assets. |
