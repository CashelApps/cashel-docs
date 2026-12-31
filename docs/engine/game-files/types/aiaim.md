---
title: "AiAim"
description: "Human-style aim for an AI character's declared action in a 3D game: at one object, or at whichever it sees of a kind, so a shooter's fighter takes on whoever it meets."
part: "game-files"
slug: "game-files/types/aiaim"
order: 130
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiAim

Human-style aim for an AI character's declared action in a 3D game: at one object, or at whichever it sees of a kind, so a shooter's fighter takes on whoever it meets.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `among` | `AiTargets` or null | no | Instead of one object, whichever it sees now of these: an enemy team, anything carrying a component, or the nearest of a list. It keeps its target while it still sees it and it still counts, unless another comes in much nearer (by `pick`); then it picks again, and each new target starts its reaction and swing afresh, at its skill. |
| `pick` | `AiPick` | no | How it picks a new target among `among`: `nearest` (the default), or `nearest_to_aim`, the one its look need turn least to reach. Only with `among`. |
| `skill` | whole number from 0 | no | Skill from beginner (0) through expert (100), within human limits. Default 50; this does not enable beyond-human aim. |
| `target` | `ObjectId` or null | no | One object in the character's scene, which it must actually see. Give this or `among`, not both. |
