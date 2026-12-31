---
title: "SoundFacts"
description: "What the importer read from a sound's file, so the game knows how long it lasts without opening the file: a script's Sound reads it as TimeLength, and one that plays once ends, and says so, when it has played that long."
part: "game-files"
slug: "game-files/types/soundfacts"
order: 359
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SoundFacts

What the importer read from a sound's file, so the game knows how long it lasts without opening the file: a script's `Sound` reads it as `TimeLength`, and one that plays once ends, and says so, when it has played that long.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `seconds` | number | yes | How long it lasts, in seconds: more than 0 and at most an hour. |
