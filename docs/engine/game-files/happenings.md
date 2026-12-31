---
title: "Happenings"
description: "The kinds of thing that can happen in a game, which its AI characters see, hear, remember, tell each other and pass on as news (from format 165): happenings/<id>.json, which set_happening adds or replaces by id and remove_happening takes away."
part: "game-files"
slug: "game-files/happenings"
order: 400
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Happenings

The kinds of thing that can happen in a game, which its AI characters see, hear, remember, tell each other and pass on as news (from format 165): `happenings/<id>.json`, which `set_happening` adds or replaces by id and `remove_happening` takes away. An id is 1 to 32 lower-case letters, digits or underscores, starting with a letter. One happens when a script calls `game.happen(name, by, at)`, or by itself each time the event its `on` names is raised.

```json happenings/mill_fire.json
{"seen": "set fire to the mill",
 "heard": "a bell ringing", "reach": 80,
 "importance": 200,
 "on": {"event": "mill_lit", "doer": "source"},
 "news": {"book": "village", "after_seconds": 600}}
```

- `seen`: what someone watching saw done, in the words that follow "I saw Tom", at most 48 bytes with no full stop. `heard`: what someone who only heard it heard, at most 48 bytes, with `reach`, how far its sound carries, 1 to 1000 metres (tiles in 2D). Without them nobody learns of it by ear.
- Whoever did it knows, whoever has them in view remembers who did what, and whoever is within `reach` and their own hearing with nothing solid between remembers what they heard and not who did it. Nobody else knows until someone who does tells them.
- `importance`: 0 to 255, how long and how readily it is remembered (left out, 128).
- `on`: `event` names any event a script can hear, the engine's own, a behaviour's, a story's or a script's. `doer` says who did it: `it`, the object the event is raised on (left out, `it`), or `source`, the object the event comes from, and then the one it is raised on is where it happened.
- `news`: `book` is a lore book that keeps reports (its `live`), `after_seconds` how long until it holds this one, 0 to 86400 (left out, 0). Its readers then say "People say someone was seen to set fire to the mill near the mill, yesterday", and never that they saw it. `names_doer` says who did it in place of "someone" (left out, no). The nearest named place within 200 metres is said with it.
- A game holds at most 64 happenings. News for a book the game doesn't have, or one with no `live`, is listed as a problem and never refuses a change.
