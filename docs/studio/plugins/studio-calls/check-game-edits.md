---
title: "check_game_edits"
description: "Checks a group of edits against the game without changing it: whether the grammar, the limits and the request's scope accept it, whether its scripts load, and what it would change, one plain line per edit, with notes worth fixing first, such as two placed objects, or an object and the ground…"
part: "plugins"
slug: "plugins/studio-calls/check-game-edits"
order: 8
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# check_game_edits

Checks a group of edits against the game without changing it: whether the grammar, the limits and the request's scope accept it, whether its scripts load, and what it would change, one plain line per edit, with notes worth fixing first, such as two placed objects, or an object and the ground, with faces lying on one another, which flicker as the camera moves. It takes exactly what apply_game_edits takes.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `edits` (array, required): The edits, in order, exactly as apply_game_edits takes them, in the Game document's edit grammar version 1.
- `experiment` (boolean): True marks a change you will take back (the `many chats` guide).
- `reason` (string, required): Why, in plain words, for the change feed.
- `reveal` (boolean): It finishes something worth showing in Watch mode, which gives it a slower, showier shot.
- `step` (integer or null): One-based plan step.
- `suggest`: When the change may be held for the person, what you suggest they answer and why, in one plain sentence they read on the held change: such as {"answer": "allow", "why": "AI 1 crashes into this barrier on every lap."}.
- `unused_only` (boolean): Keep the removals from query_game's unused list in one checked change.

Answers `CheckGameEditsAnswer` in each compiled helper:

- `text`: its words.
- `would_apply`, true or false: Whether the edits would apply: a refusal is the call's refusal.
- `beyond_request`, a list of text, not always: What the edits change beyond what was asked.
- `notes`, a list of text, not always: What to know about the edits.
- `waiting`, a list of text, not always: What the edits would wait on.
- `shader_notes`, a list of text, not always: What to know about the shaders they write.
- `changes`, a whole number, not always: How many changes the edits are applied as, when they are split.
