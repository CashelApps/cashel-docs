---
title: "GameSetting"
description: "One setting of a game behaviour."
part: "game-files"
slug: "game-files/types/gamesetting"
order: 238
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# GameSetting

One setting of a game behaviour.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `kind` | `FieldKind` | yes | What values it accepts. |
| `label` | text | yes | The name people see, one line of at most 64 bytes. |
| `default` | `Value` or null | no | The value it has when an object doesn't set it. Absent, an object that doesn't set it reads nothing. |
| `description` | text | no | What it changes, in plain words, at most 480 bytes. |
