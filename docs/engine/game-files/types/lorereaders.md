---
title: "LoreReaders"
description: "Who knows a lore book."
part: "game-files"
slug: "game-files/types/lorereaders"
order: 272
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# LoreReaders

Who knows a lore book. A character knows it when any part names it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `characters` | list of `AiPlayerId` | no | These characters, by id, at most 256, each named once. |
| `everyone` | true or false | no | Every AI character. False unless set. |
| `groups` | list of text | no | The characters whose `movement.group` is one of these, at most 16, each one line of at most 64 bytes and named once. |
| `teams` | list of whole number from 0 | no | The characters on one of these teams, by their body's `team.number`, at most 16, each 0 through 9,999 and named once. |
