---
title: "Needs"
description: "Which of a step's goals finish it."
part: "game-files"
slug: "game-files/types/needs"
order: 299
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Needs

Which of a step's goals finish it.

One of: `all` (Every goal, each counted once it is met: visit two places in any order.); `together` (Every goal at the same moment: in the getaway car as it reaches the hideout, at the drop-off with no tail behind. Each is judged again every tick, except a `stay` or a `stop`, which counts once it has been held for its time.); `any` (Any one goal: the first met chooses where the mission goes next when it has a `then`.).
