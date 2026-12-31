---
title: "VideoFacts"
description: "What the importer read from a video's file: its picture's size in pixels, how long it lasts, and the game's sound asset holding its sound, if it has one."
part: "game-files"
slug: "game-files/types/videofacts"
order: 377
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# VideoFacts

What the importer read from a video's file: its picture's size in pixels, how long it lasts, and the game's sound asset holding its sound, if it has one. A script's `VideoFrame` reads the length as `TimeLength` and the size as `Resolution`, and plays the sound from where the video shows.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `height` | whole number from 0 | yes | Its picture's height, in pixels. |
| `seconds` | number | yes | How long it lasts, in seconds: more than 0 and at most an hour. |
| `width` | whole number from 0 | yes | Its picture's width, in pixels. |
| `sound` | `AssetId` or null | no | The sound or music asset that holds its sound. |
