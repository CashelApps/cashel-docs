---
title: "set_creature_kind"
description: "Create or replace one of the game's creature kinds: how a kind of creature decides, which a creature behaviour's kind plays."
part: "game-files"
slug: "game-files/edits/set-creature-kind"
order: 91
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_creature_kind

Create or replace one of the game's creature kinds: how a kind of creature decides, which a `creature` behaviour's `kind` plays. Kept as `creature_kinds/<kind>.json`. One named like a preset (`prey`, `predator`, `zombie`, `companion`) takes its place.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `definition` | `CreatureKind` | yes | The whole kind. |
| `kind` | `CreatureKindId` | yes | The kind, by name. |
