---
title: "Placing"
description: "This guide puts things near something else, such as a car next to the player or crates by a gate, using find_spot to find a clear place."
part: "making-games"
slug: "making-games/placing"
order: 138
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Placing

This guide puts things near something else, such as a car next to the player or crates by a gate, using find_spot to find a clear place. Read it whenever you place things by what is near them.

Putting things near something: when the person asks for a car next to the player, crates by the gate or a start point where the camera looks, call find_spot first, then write the object at the place and rotation it answers with apply_game_edits. Name the anchor as the person did (`near`: an object's name, `player`, a `point` or `view`: `person` for where their scene camera looks) and the thing as an object to copy, a model or a size. find_spot looks at the scene as it starts, so it sees the sculpted ground, walls, road lanes, water and the walking map, in 2D and 3D: its spot stands on the ground, touches nothing solid and has a clear line from the anchor. Use `count` for a row of things, so each gets its own place. When nothing fits it says why (too steep, blocked by which object, no ground, off the road): move the anchor, widen `reach`, shrink the thing or ask the person, and never write an object into a place find_spot refused.
