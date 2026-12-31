---
title: "SmallNetwork"
description: "One small network: a few fully connected layers of numbers an AI agent runs, by the names of what it takes in and gives."
part: "game-files"
slug: "game-files/types/smallnetwork"
order: 354
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SmallNetwork

One small network: a few fully connected layers of numbers an AI agent runs, by the names of what it takes in and gives.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `agent` | `NetworkAgent` | yes | What kind of thing runs it, whose senses and actions its inputs and outputs name. |
| `inputs` | list of text | yes | The senses it notices, in order, each one of its kind's by name. |
| `layers` | list of `NetworkLayer` | yes | Its layers from its inputs to its outputs; every layer but the last clips below zero (ReLU). |
| `outputs` | list of text | yes | The actions it nudges, in order, each one of its kind's by name. |
| `about` | text | no | What it is for, in words: who runs it and what it was trained for. |
| `goal` | `NetworkGoal` or null | no | What good means when it is taught, where that differs from its game's own goal for its kind. |
| `own` | `NetworkOwn` or null | no | A script brain's own menu: the senses the game's script feeds it, the actions it gives back and the measures the script scores it by, each by a name of its own. Only a `script` brain has one, and every one does. |
| `trained` | `NetworkTraining` or null | no | How it was trained, when training made it. |
