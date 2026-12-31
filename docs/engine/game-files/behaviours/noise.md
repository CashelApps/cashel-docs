---
title: "Noise (noise)"
description: "Makes a noise creatures hear, such as a car alarm, a generator or an engine: always, or only while it moves."
part: "game-files"
slug: "game-files/behaviours/noise"
order: 464
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Noise (noise)

Makes a noise creatures hear, such as a car alarm, a generator or an engine: always, or only while it moves. Zombies come to look, prey looks up or runs. In a game where something hears happenings, AI characters, scripts and reaction rows (`reacts`, when `heard`) hear it too.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `every` | Every | number, 0.05 to 600 | `1.0` |  | How often it sounds, in seconds. |
| `reach` | Carries | number, 0 to 2000 | `40.0` |  | How far the noise carries, in metres, to a creature with ordinary hearing. |
| `when` | When | one of `always`, `moving` | `"always"` |  | Always, or only while it moves faster than a slow walk. |
