---
title: "Ending"
description: "How a game ends: how it is won, and perhaps lost, or, for a game with no ending, what a full session of it is."
part: "game-files"
slug: "game-files/types/ending"
order: 227
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Ending

How a game ends: how it is won, and perhaps lost, or, for a game with no ending, what a full session of it is. Every check is judged from the game's own state as it plays, from its real start. From format 38, a check may also be overtaking (`passes`) or how much of an item something carries (`holds`), in a win, goals, loss or `before`.

One of: `win` (The game is won when every check in `win` has come true, and lost when one in `lose` comes true first.); `session` (The game has no ending, as a survival or sandbox game: a full session is `seconds` of play in which every one of `goals` comes true and none of `lose` does, such as ten minutes alive with a shelter built.).
