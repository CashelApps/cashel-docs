---
title: "remove_screen"
description: "Delete a game screen, or the shared style sheet."
part: "game-files"
slug: "game-files/edits/remove-screen"
order: 30
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# remove_screen

Delete a game screen, or the shared style sheet. A screen that still has its script can't be deleted: remove the script first.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `screen` | `ScreenId` | yes | The screen. |
