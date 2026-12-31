---
title: "Story beats"
description: "A beat is one part of a story, and the character in it improvises its lines toward a goal."
part: "making-games"
slug: "making-games/story-beats"
order: 185
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Story beats

A beat is one part of a story, and the character in it improvises its lines toward a goal. The story moves on only when a game event happens or time passes. Read this guide when a story should be told by AI characters but still follow a plan.

Story beats: a story a character plays part by part. Each part is a beat, a Yarn node (the `dialogue` guide) with a `beat:` header saying what its character is after in it, as a talking AI character's goal. Under it, each `tells:` header is one fact the character may tell in that beat (at most 8, each at most 200 bytes), and each `next:` header is one way on to another beat (at most 8): `next: Garrick_Clue on showed_badge` once the event `showed_badge` is aimed at the character or at no one (a command its story runs, a script's `game.emit`, or a happening it senses itself, such as `hurt`, `bumped` or `passed`, which the beat then has raised on it), and `next: Garrick_Clue after 120` once it has been in the beat 120 game seconds (an hour at most). The first way to happen wins. `speaks_first: yes` has a talking AI character speak to the nearest player in earshot as the beat starts, or as soon as one comes within its `talk.voice_range`. A beat's title is at most 32 bytes; a game has at most 256 beats.

```yarn dialogue/tavern.yarn
title: Garrick_Greeting
beat: Greet the stranger and size them up. Say nothing of the fire yet.
tells: Garrick has kept the Wren tavern for twenty years.
next: Garrick_Clue on showed_badge
next: Garrick_Clue after 120
speaks_first: yes
---
Garrick: Evening, stranger. What'll it be?
-> Show your badge
    <<showed_badge>>
    Garrick: Ah. You'd best sit down.
-> Just a drink
    Garrick: Coming right up.
===
title: Garrick_Clue
beat: Let slip a clue under pressure.
tells: A hooded figure ran from the mill.
---
Garrick: Keep your voice down.
===
```

The character: give it the `dialogue` behaviour with `story` set to its first beat and `beats` true, and list every command its beats run in its `commands`. It carries the `beat` state, which comes with `beats`: talking with it starts at the beat it is in, and saves, rollback, replays and every player of a shared world keep that beat. Scripts hear `beat_entered` and `beat_left`, aimed at the character with the beat's title as the note: open the cellar, start a mission or change the music there.

A talking AI character (the `ai players` guide's Talk section) talks freely within its beat: it knows the beat's goal, what it may tell and what earlier beats told. What later beats tell stays secret until the story reaches them (if a reply would give one away, the player hears one of the beat's own lines instead): write each fact in the beat that reveals it, never in its backstory. Nothing anyone says moves a beat on: a model's line runs no command and raises no event, and the `spoke` and `spoken_to` events every spoken line raises never move a beat, so a player can't talk a beat past its trigger, whatever they type. Only a choice in the story, a script's event, a happening or the beat's time does it.

With no model (the game's AI models off, or its `ai_detail` at low; the `character levels` guide) the same story plays: talking plays the beat's lines and choices, and a line typed to the character, or a beat that speaks first, is answered with one of the lines the beat's node gives that character outside its options (`Garrick: Evening, stranger.`), else its `talk.say`. Give every beat such a line. A character whose `model_enabled` is off answers no typed line but still plays its beats when talked to.

Checks: each write of a dialogue file reports a `next:` to a node that is no beat or no node, a beat in a node group and a title that isn't plain letters. read_game's notes name a character whose `beats` and `story` don't agree, a beat its character has no line of its own in, a beat nothing reaches, a `next:` waiting for `spoke` or `spoken_to`, a node with `tells:`, `next:` or `speaks_first:` but no `beat:`, and a command a beat's choices run that its character doesn't list. Prove it with a playtest: press talk through the choices, or `game.emit` the event, and read the character's `beat` state; a talk test's `talk.lines` (the `ai players` guide) give each line's `beat`, so a test that types the trigger's words shows the beat staying where it was.
