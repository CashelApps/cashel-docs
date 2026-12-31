---
title: "NetworkOwn"
description: "A script brain's own menu: what the game's own script feeds it, what it gives back and what the script scores it by, each by a name the game chooses, with plain words a person and the assistant read it by."
part: "game-files"
slug: "game-files/types/networkown"
order: 305
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# NetworkOwn

A script brain's own menu: what the game's own script feeds it, what it gives back and what the script scores it by, each by a name the game chooses, with plain words a person and the assistant read it by. The engine builds the brain's menu from it, so a script brain is read, run, taught and explained as every other kind is.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `actions` | list of `OwnAction` | yes | What it gives the script back, in the order `game.brain_act` lists them: 1 to 32. |
| `senses` | list of `OwnSense` | yes | What the script feeds it each tick, in the order the script lists them to `game.brain_act`: 1 to 32, each a number scaled to about -1 to 1. |
| `lists` | list of `OwnList` | no | The lists of nearby things the script hands it with `game.brain_notice`, however many things there are: at most 4 (from format 136). |
| `measures` | list of `OwnMeasure` | no | What the script scores it by with `game.brain_score`, each with its weight in the brain's goal: at most 16. A brain with none can't be taught yet. |
| `moments` | list of `OwnMoment` | no | Moments the Studio recorded while it was taught, which it is explained by: at most 16, each the senses the script fed it at one telling time. |
