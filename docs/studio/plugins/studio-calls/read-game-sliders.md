---
title: "read_game_sliders"
description: "Lists the sliders the person can use to tune how the game feels (speed, jump height, gravity and the like), generated from the behaviours in the game, with their ranges and current values."
part: "plugins"
slug: "plugins/studio-calls/read-game-sliders"
order: 11
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_game_sliders

Lists the sliders the person can use to tune how the game feels (speed, jump height, gravity and the like), generated from the behaviours in the game, with their ranges and current values.

Needs `reaches.reads_game`. Since version 1.

Answers `ReadGameSlidersAnswer` in each compiled helper:

- `text`: its words.
- `sliders`, a list of a game slider: Every slider, with its setting, range and value.
  - `label`, text: What it tunes, such as "Player: Walking speed".
  - `object`, text: The object.
  - `behaviour`, text, not always: The attached behaviour, for a behaviour's setting.
  - `setting`, text: The setting's key.
  - `min`, a number: The smallest value.
  - `max`, a number: The largest value.
  - `step`, a number, not always: The step, when the setting has one.
  - `value`, a number, not always: The value set now, none at its default.
  - `unit`, text, not always: The unit its value is in, such as "m/s".
  - `default`, a number, not always: What it acts with while unset.
  - `default_from`, text, not always: Where its default comes from, when the game decides it.
