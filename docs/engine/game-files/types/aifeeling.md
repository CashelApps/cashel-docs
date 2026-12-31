---
title: "AiFeeling"
description: "One feeling: where it rests, how fast it settles back there and how strongly what happens moves it."
part: "game-files"
slug: "game-files/types/aifeeling"
order: 137
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiFeeling

One feeling: where it rests, how fast it settles back there and how strongly what happens moves it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `rest` | whole number from 0 | no | Where it settles, out of 100. Default 0. |
| `says` | 3 × text or null | no | The words a line says it in, by thirds of its level: a little, plainly and strongly, each a word or short phrase for how it feels, as it would say it of itself, such as `["wary", "suspicious", "sure of treachery"]`. Absent, the engine uses its own words for the names it knows (anger, fear, joy, sadness, calm, surprise) and the name itself for any other. |
| `settles_per_minute` | whole number from 0 | no | How much it moves back towards its rest in a minute of play, out of 100, 0 through 6,000; 0 keeps it where it is put, as a grudge is kept. Default 20: a full feeling is gone in five minutes. |
| `start` | whole number from 0 or null | no | Where it starts, out of 100; absent, at its rest. |
| `temper` | whole number from 0 | no | How strongly what happens moves it, in percent, 0 through 1,000: 200 for someone twice as quick to it, 50 for someone half as quick. It scales a fight tree's `feel`; what a script sets and what an object offers are taken as written. Default 100. |
