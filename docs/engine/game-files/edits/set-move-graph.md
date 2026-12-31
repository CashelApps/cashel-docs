---
title: "set_move_graph"
description: "Create or replace one of a 3D game's move graphs: a character's parameters, layers of states (each a clip or a blend tree of clips) and transitions in the shape of Unity's Animator Controller, which an object plays by name through its animation setting."
part: "game-files"
slug: "game-files/edits/set-move-graph"
order: 63
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_move_graph

Create or replace one of a 3D game's move graphs: a character's parameters, layers of states (each a clip or a blend tree of clips) and transitions in the shape of Unity's Animator Controller, which an object plays by name through its `animation` setting. Kept as `animations/<graph>.graph.json`, so its id is never one of the game's keyframe clips'.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `definition` | `MoveGraph` | yes | The whole graph. |
| `graph` | `ClipId` | yes | The graph, by the name objects play it by. |
