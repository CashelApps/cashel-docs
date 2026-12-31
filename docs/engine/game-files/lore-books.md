---
title: "Lore books"
description: "A lore book is a set of plain facts the people in a game know, one line each."
part: "game-files"
slug: "game-files/lore-books"
order: 389
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Lore books

A lore book is a set of plain facts the people in a game know, one line each. It says who knows each fact, so AI characters can talk about their world and stay consistent. This page covers how to write a lore book and who can read it.

A lore book is what a game's people know in common (from format 40): plain facts, one line each, and who knows them. `set_lore` adds or replaces one by its id and `remove_lore` takes it away. Its `definition` holds `known_by`, who knows it: `everyone` (every AI character), `groups` (the characters whose `movement.group` is one of these), `teams` (the characters whose body's `team.number` is one of these) and `characters` (these characters by id); a character knows it when any part names it, and with none of them only the characters naming it in their `talk.reads` know it. `knows_places` (default false) says its readers also know the scene's named places (its markers), told with the way there from where they stand. `live`, 1 through 256 (from format 165), makes it keep that many of the latest reports of the game's happenings, below, so its readers know the news. `facts` lists what it says, each a plain string, such as `"The mill burned down last winter."`, or `{"fact": "The miller hid the flour.", "secret": true}` for one its readers know but never give away.
- A book holds at most 1024 facts, each one nonempty line of at most 240 bytes with no control characters. Its `known_by` names at most 16 groups (each one line of at most 64 bytes, as `movement.group`), 16 teams (each 0 through 9999) and 256 characters, each once. A game holds at most 64 lore books, with at most 1048576 bytes of facts among them. A book naming a character the game doesn't have, and a character whose `talk.reads` names a book the game doesn't have, are listed as the game's problems but never refuse a change.
- A game moves to format 40 when it first holds a lore book or a character first sets `talk.reads` or `talk.knows_places`, in the same change; removing them keeps format 40.
- Each is the file `lore/<book>.json`, one fact a line; writing the file sets the book and deleting it removes it. In the text form each is a `lore <id>` block after the small networks, holding the same JSON behind `| `.
