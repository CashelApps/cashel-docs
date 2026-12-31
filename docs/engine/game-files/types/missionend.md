---
title: "MissionEnd"
description: "How a step that ends its mission ends it."
part: "game-files"
slug: "game-files/types/missionend"
order: 283
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MissionEnd

How a step that ends its mission ends it. Which of a story's own endings it was, such as "the mill burned", is a value the step's `on_start` effects write.

One of: `passed` (It is passed: its rewards are given and its holder's next mission follows.); `failed` (It is failed: what a failure costs is taken.).
