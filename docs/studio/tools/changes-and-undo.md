---
title: "Changes and undo"
description: "Every change lands in the game's change feed, which says who made it and why."
part: "tools"
slug: "tools/changes-and-undo"
order: 3
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Changes and undo

Every change lands in the game's change feed, which says who made it and why. These tools read the feed, number the steps inside one change and undo only the steps you pick. Use them when part of a change was right and part was not.

## `read_game_changes`

*Read the change feed.*

Lists the latest changes to the game, newest last: each change's id, who made it, why, what it did and whether it has been undone. `skip` reads further back, `object` keeps only the changes that touched one object and `since` only those made after one change (what changed since a version players have, whose change the message's Marketplace line names), so every change in the game's history can be found. Each change gives its first lines, cut short, and names a few of the objects it touched and how many more; `objects` lists them all, and read_game_change_steps every line.

What it changes: reads the game.

Input:

- `game` (text, required): The game.
- `limit` (whole number): At most this many of the latest changes; 10 if absent, at most 100.
- `object` (text): Only changes that touched this object (its id).
- `objects` (true or false): List every object each change touched; otherwise a few and how many more.
- `since` (text): Only the changes made after this one (a change's id), such as the change a version players have was built from: what changed since it.
- `skip` (whole number): Leave out this many of the newest changes first, to read further back: 10 reads the 10 before the latest 10.

## `read_game_change_steps`

*Read a change's steps.*

Numbers the steps of one change: each thing it did that can be undone on its own (an object made or deleted, one setting, behaviour, script, scene and so on), with the steps each needs undone with it and whether something has changed it again since, naming the later changes that touched it. The person can add a change to the chat from the Changes list; read it with this before doing anything with it.

What it changes: reads the game.

Input:

- `change` (text, required): The change's id, as read_game_changes or the person's message gives it.
- `from` (whole number): The first step to list; 1 if absent.
- `game` (text, required): The game.
- `limit` (whole number): At most this many steps; 100 if absent, at most 200.

## `take_back_game_steps`

*Take back some steps of a change.*

Undoes only the steps you pick of one change and keeps the rest: what those steps changed goes back as it was just before the change. It lands as one new change, checked like any edit and held for the person if it reaches beyond what start_game_request said it would change, so the person can undo it in one step and every later change stays. To redo some steps of an undo, take back those steps of the undo. Refused whole when a picked step needs a step you didn't pick, or when something it changed has changed again since: say so to the person and ask before picking more. `check_only` only says what it would change.

What it changes: changes the person's own game, live and undoable.

Input:

- `change` (text, required): The change's id.
- `check_only` (true or false): Only say what it would change, without changing anything.
- `game` (text, required): The game.
- `reason` (text, required): Why, in the person's terms, for the change feed.
- `steps` (list of whole number, required): The numbers of the steps to take back, as read_game_change_steps numbers them.
