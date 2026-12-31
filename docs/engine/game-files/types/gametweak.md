---
title: "GameTweak"
description: "A declaration in tweaks/<id>.json."
part: "game-files"
slug: "game-files/types/gametweak"
order: 239
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# GameTweak

A declaration in `tweaks/<id>.json`. A missing field or screen can be repaired after a game edit, so the declaration stays valid.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `kind` | `TweakKind` | yes | The expected scalar kind. The field supplies its current constraints. |
| `label` | text | yes | A one-line name shown to builders. |
| `target` | `TweakTarget` | yes | The authoritative gameplay field. |
| `group` | text or null | no | An optional group in the Game Tweaks tab. |
| `order` | whole number from 0 | no | Lower values appear first within the group. The control ID breaks ties. |
| `screens` | list of `TweakScreen` | no | Links supplied by the builder, in display order. |
| `unit` | text or null | no | An optional unit shown alongside the value. |
