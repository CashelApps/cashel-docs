---
title: "set_network"
description: "Create or replace one of the game's small networks: the learned feel of its AI agents, its inputs and outputs by name and its layers of units, each with a bias and one weight from each of the layer's inputs."
part: "game-files"
slug: "game-files/edits/set-network"
order: 73
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_network

Create or replace one of the game's small networks: the learned feel of its AI agents, its inputs and outputs by name and its layers of units, each with a bias and one weight from each of the layer's inputs. Kept as `networks/<network>.json`; a training tool writes the numbers it finds back with this edit.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `definition` | `SmallNetwork` | yes | The whole network. |
| `network` | `NetworkId` | yes | The network, by id. |
