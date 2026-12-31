---
title: "GhostLook"
description: "Visual look used to draw rival ghosts on a leaderboard."
part: "game-files"
slug: "game-files/types/ghostlook"
order: 240
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# GhostLook

Visual look used to draw rival ghosts on a leaderboard. A game that wants its own ghost appearance sets `shader` on the board's `ghost` block to one of the game's own shaders.

One of: `translucent` (Semi-transparent tinted silhouette of the actor.); `wireframe` (Crisp wireframe outline.); `fresnel` (Rim-lit hologram that fades when close to the player camera.); `silhouette` (Flat solid silhouette.).
