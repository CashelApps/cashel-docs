---
title: "Templates"
description: "A template is an object kept out of play so scripts, spawners and tools can copy it, like Roblox's ServerStorage."
part: "making-games"
slug: "making-games/templates"
order: 55
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Templates

A template is an object kept out of play so scripts, spawners and tools can copy it, like Roblox's ServerStorage. This guide shows how to make and copy templates. Read it before spawning enemies, pickups or anything made many times.

Templates: keep what a game copies out of play, as Roblox's ServerStorage does. Set `template` on an object and it, with everything it holds, is never in play itself, wherever it sits in the scene: it isn't drawn, simulated or heard, runs no script, takes no physics body, stands in no walking map, and nobody can see, hit, ride or pick it up. Its copies come into play and play as any copy does, with its script, behaviours, shared state, model and look: from a script, `ServerStorage.Log:Clone()` with the copy's `Position` and then its `Parent` set to `workspace`, or `game.spawn` and `game.spawn_xyz` with its id; from a `spawner` behaviour's `object`; as the pieces a `build.tool` places; as what a creature `leaves`; and as a kind of thing scattered over the terrain. Each copy has its own copies of the parts the template holds, and its script reaches them by name: `script.Parent:WaitForChild("Sword")` at the top of the script, then `sword.Color` or any other property in play, or `game.children(self)` for every part it holds, so a hit can flash one foe's shell and no other's. `ServerStorage` and `ReplicatedStorage` find a template before an object in play of the same name, and `workspace` finds only its copies, so a template can sit next to what uses it, with no store far off, out of sight or under the ground. Make a template of each original that is there only to be copied: the logs, stones and berries players gather, a campfire and its flames, building pieces, bullets and arrows, the enemies a wave sends, the deer a herd grows by, a raft or a car players make. Keep an object in play instead when the game starts with one standing there: copy that one. A template can't hold the world settings or be water. Setting `template` needs game format 31, which saving one moves the game to. Turning it on while the game runs takes the object out of play and keeps the copies made of it; turning it off brings it in.
