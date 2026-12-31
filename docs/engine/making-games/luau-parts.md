---
title: "Luau parts"
description: "This guide covers parts made from Luau scripts, the way Roblox scripts make and change parts, including highlighting them."
part: "making-games"
slug: "making-games/luau-parts"
order: 18
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Luau parts

This guide covers parts made from Luau scripts, the way Roblox scripts make and change parts, including highlighting them. Read it when a script should build or mark objects as the game plays.

Making and highlighting parts in Cashel. For a part copied into play: place and configure a copy before parenting it into the world, so it does not appear at the origin. For highlighting an object: use a scene setting for a highlight present from the start, or a script for one that changes during play. Every name a script may call is in the `api` guide, generated from the engine: read `api` for its pages and `api <name>` (such as `api game.spawn` or `api Part.Touched`) for one name's exact type, parameters and errors, and never write a call it doesn't have.
