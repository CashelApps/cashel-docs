---
title: "AiNavigation"
description: "A sensed destination for an AI character's movement in a 3D game: one object, or whichever of a kind it saw, so a fighter closes in on the enemy it just lost sight of."
part: "game-files"
slug: "game-files/types/ainavigation"
order: 146
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiNavigation

A sensed destination for an AI character's movement in a 3D game: one object, or whichever of a kind it saw, so a fighter closes in on the enemy it just lost sight of.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `among` | `AiTargets` or null | no | Instead of one object, whichever it sees of these, the same selector an aim's `among` and the `visible_among` sense take: an enemy team, anything carrying a component, or one of a list. While it sees any, it walks to the one its aim among the same kind has picked (else the nearest, kept until another is much nearer), and when it sees none, to where it last saw that one, for `memory_ticks`. It forgets that place once it gets there and sees none, or once it sees that one no longer counts (downed, say). |
| `arrival_distance_mm` | whole number from 0 | no | Distance that counts as arrival, in millimetres; 1 through 100,000. Default 750. |
| `memory_ticks` | whole number from 0 | no | How long a last-sensed destination remains usable, in game ticks; 1 through 3,600. Default 600. |
| `target` | `ObjectId` or null | no | An object in the character's scene. Only its last-sensed position is used. Give this or `among`, not both. |
