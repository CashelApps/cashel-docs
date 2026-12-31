---
title: "Game Tweaks"
description: "Game Tweaks let a builder pick up to 256 gameplay values, such as a jump height or a timer, and show them as simple controls."
part: "game-files"
slug: "game-files/game-tweaks"
order: 392
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Game Tweaks

Game Tweaks let a builder pick up to 256 gameplay values, such as a jump height or a timer, and show them as simple controls. Each tweak points at one setting on an object or behaviour and can link to the screens that show it. This page covers how tweaks are declared and stored.

A builder can expose up to 256 gameplay fields. `set_game_tweak` stores a declaration by stable ID in `tweaks/<id>.json`; `remove_game_tweak` removes the control and preserves the game setting. The declaration has a label, expected scalar kind (integer, number, bool, choice or text) and a target containing object, optional attached behaviour and setting key. Group, unit, order and up to 16 screen links are optional. A link names a screen and may name an authored HTML element ID. Use `set_setting` to edit the value or remove its override. Broken links stay editable. In canonical text a `tweak <id>` block holds the same JSON. The first declaration moves the game to format 81.
