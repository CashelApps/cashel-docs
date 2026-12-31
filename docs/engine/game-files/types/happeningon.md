---
title: "HappeningOn"
description: "The event that makes a happening happen."
part: "game-files"
slug: "game-files/types/happeningon"
order: 245
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# HappeningOn

The event that makes a happening happen.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `event` | text | yes | The event's name, as a script hears it: one the engine raises (`eliminated`, `landed`), a behaviour's (`fired`, `broken`), a story's or a script's own (`mill_lit`). Not `heard`, which each listener has of its own. |
| `doer` | `HappeningDoer` | no | Who did it: `it`, the object the event is raised on, or `source`, the object the event comes from, and then the one it is raised on is where it happened. `it` unless set. |
