---
title: "bind_asset"
description: "Bind an asset to one of an object's slots, or clear the slot."
part: "game-files"
slug: "game-files/edits/bind-asset"
order: 58
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# bind_asset

Bind an asset to one of an object's slots, or clear the slot.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `object` | `ObjectId` | yes | The object. |
| `slot` | `Key` | yes | The slot, such as `sprite`. |
| `asset` | `AssetId` or null | no | The asset, or none to clear the slot. |
