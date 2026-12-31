---
title: "DataAsset"
description: "One data asset, such as Iron Sword: a kind and its values."
part: "game-files"
slug: "game-files/types/dataasset"
order: 215
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# DataAsset

One data asset, such as Iron Sword: a kind and its values.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `kind` | `DataKindId` | yes | The kind it is, such as `acme.combat.weapon`. |
| `name` | text | yes | The name people see and game code may ask for it by, one line of at most 64 bytes: `Iron Sword`. |
| `values` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `Value` | no | Its values, by its kind's field keys. A field it leaves out has the kind's default. |
| `version` | whole number from 0 | no | The version of its kind its values were written for. |
