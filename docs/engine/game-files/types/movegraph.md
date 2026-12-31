---
title: "MoveGraph"
description: "A move graph in the shape of Unity's Animator Controller (Godot's names are taken too): parameters, layers of states (each a clip or a blend tree) and transitions with conditions, exit times and fades in seconds."
part: "game-files"
slug: "game-files/types/movegraph"
order: 297
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MoveGraph

A move graph in the shape of Unity's Animator Controller (Godot's names are taken too): parameters, layers of states (each a clip or a blend tree) and transitions with conditions, exit times and fades in seconds. The engine sets the standard parameters each tick; any other is the object's value of that name, which scripts set with obj:SetAttribute.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `layers` | list of object | yes | Its layers, the first the whole body: each a name, a default_state, its states and transitions, and for a later one the weight and mask it plays over the ones before with. |
| `masks` | map of object | no | Masks of the game's own bones (Unity's Avatar Mask), by name, for what the built-in masks can't name: just the tail, one finger or a third arm. A later layer plays on one by naming it as its mask, such as a tail wag over the walk. |
| `parameters` | list of object | no | The values its transitions and blend trees read, each a name, a type (float, int, bool or trigger) and an optional default. |
