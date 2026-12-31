---
title: "GameHappening"
description: "One kind of thing that can happen in a game, which its people remember by how they learned it."
part: "game-files"
slug: "game-files/types/gamehappening"
order: 236
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# GameHappening

One kind of thing that can happen in a game, which its people remember by how they learned it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `seen` | text | yes | What someone watching saw the one who did it do, in the words that follow "I saw Tom": `"set fire to the mill"`, `"score a goal"`, `"take a deer by the river"`. At most 48 bytes, with no full stop. |
| `heard` | text or null | no | What someone who only heard it heard: `"a bell ringing"`. At most 48 bytes. Without it nobody learns of it by ear. |
| `importance` | whole number from 0 | no | How much it matters to whoever learns it, 0 through 255: what matters more is remembered longer and comes to mind sooner. 128 unless set. |
| `news` | `HappeningNews` or null | no | The live lore book it is reported in, so people who were not there learn of it. Without it only those who saw it, heard it or were told by someone know. |
| `on` | `HappeningOn` or null | no | An event that makes it happen, with no script: it happens every time that event is raised. Without it only a script's `game.happen` does. |
| `reach` | whole number from 0 | no | How far its sound carries, metres (tiles in 2D), 0 through 1,000. Someone hears it within this and their own hearing, with nothing solid between. 0 unless set. |
