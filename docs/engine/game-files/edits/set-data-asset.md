---
title: "set_data_asset"
description: "Create or replace one data asset (from format 163), such as Iron Sword, which game code reads by name."
part: "game-files"
slug: "game-files/edits/set-data-asset"
order: 108
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_data_asset

Create or replace one data asset (from format 163), such as Iron Sword, which game code reads by name. Kept as `data/<data_asset>.json`. Its values may be plain, such as `24.0`, `true` or `"sword-swing"`: each is read as its kind's field takes it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `data_asset` | `DataAssetId` | yes | The asset. |
| `definition` | `DataAsset` | yes | The whole asset: its name, its kind and its values. |
