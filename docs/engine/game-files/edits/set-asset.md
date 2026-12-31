---
title: "set_asset"
description: "Create or replace an asset reference and its provenance."
part: "game-files"
slug: "game-files/edits/set-asset"
order: 56
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_asset

Create or replace an asset reference and its provenance.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `asset` | `AssetId` | yes | The asset. |
| `record` | `AssetRecord` | yes | The whole record. |
