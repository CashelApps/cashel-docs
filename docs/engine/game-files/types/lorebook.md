---
title: "LoreBook"
description: "One lore book: facts a game's people know in common, and who knows them."
part: "game-files"
slug: "game-files/types/lorebook"
order: 269
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# LoreBook

One lore book: facts a game's people know in common, and who knows them.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `facts` | list of `LoreFact` | no | What it says, one plain fact a line, at most 1,024. |
| `known_by` | `LoreReaders` | no | Who knows it. Absent, nobody does, and then only the characters that name it in their `talk.reads` know it. |
| `knows_places` | true or false | no | Whether its readers also know the scene's named places (its markers), told with the way there from where they stand. False unless set. |
| `live` | whole number from 1 or null | no | How many reports of the game's happenings it keeps, 1 through 256: the news its readers know. A happening goes in when its `news` names this book, and the oldest report goes when a new one finds no room. Without it the book holds only its facts. |
