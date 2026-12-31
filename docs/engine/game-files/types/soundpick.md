---
title: "SoundPick"
description: "How a layer picks one sound from its set."
part: "game-files"
slug: "game-files/types/soundpick"
order: 361
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SoundPick

How a layer picks one sound from its set. A game that wants its own way keeps each sound of the set for a dial with `when`, a shared state field its own script sets, so the script picks which plays.

One of: `random` (At random, by weight, never one of the last `avoid_repeats` again while another can be picked (Unity's random container, Godot's "random, no repeats").); `in_turn` (Each in turn, from the first, round again after the last (Wwise's sequence container, Unity's sequential).); `shuffle` (Each once in a shuffled order before any plays again (FMOD's shuffle, Unity's shuffle).).
