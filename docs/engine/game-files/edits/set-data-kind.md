---
title: "set_data_kind"
description: "Create or replace one of the game's kinds of data (from format 163), such as a Weapon: what each data asset of it holds."
part: "game-files"
slug: "game-files/edits/set-data-kind"
order: 106
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_data_kind

Create or replace one of the game's kinds of data (from format 163), such as a Weapon: what each data asset of it holds. Kept as `data_kinds/<data_kind>.json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `data_kind` | `DataKindId` | yes | The kind: `game.<name>`, or one a plugin brought. |
| `definition` | `DataKind` | yes | The whole kind. |
