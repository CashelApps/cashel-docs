---
title: "read_game_ai"
description: "Reads saved AI characters, declared input moves and available seats in a scene, up to 12 animals with their roles and suggested movement goals (see the animals guide), and the game's brains (the small networks objects take through the brain behaviour, such as an AI driver's or an AI fighter's)."
part: "plugins"
slug: "plugins/studio-calls/read-game-ai"
order: 7
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_game_ai

Reads saved AI characters, declared input moves and available seats in a scene, up to 12 animals with their roles and suggested movement goals (see the `animals` guide), and the game's brains (the small networks objects take through the brain behaviour, such as an AI driver's or an AI fighter's). Name a brain to read, in plain words, which of what it notices move each of its actions (for a driver: throttle, brake, handbrake, steering; for a fighter: aim_lead, aim_side, aim_up, strafe, advance) most and which way, what its first layer's units listen to, what it makes of the lists of nearby things it notices and what it remembers and for how long, where it has them, and how to repair it in networks/\<id>.json. It lists the game's lore books (what its people know in common: facts and secrets counted, who knows each) and, for each character, the books it knows, with a set_lore edit example, and its action sets (what characters may be asked aloud to do, with who takes each and any entry that matches nothing). Name a player to read its full declaration, or a kept run to inspect its final decision summaries, route and aim states, any order it was given (what it was told, how it is getting on and who gave it), its `last_orders` (how each ended and why) and, for one that takes orders in speech, `asked` (what it may be asked now, each entry of its action sets on or off), as they were at that moment of the run, and each character's `now`: what it would be told is true right now. Includes ordinary set_ai_player edit examples and, for supported controls, sensed-target navigation and human-style aiming examples through apply_game_edits or game.json's ai_players; these changes use the existing request, scope and undo checks. A playtest can still use a temporary AI practice player (playtest_game). disclosure gives factual AI-content notes for this scene: model use, declared actions and dialogue checks, with voice and child-audience settings explicitly unknown when the game records none. Follow disclosure.next_after using disclosure_after, then repeat for every scene; name a player for one full declaration and report. These facts are for drafting notices, not publishing or legal approval. Name the people's seats in human_seats: a character there is marked stands_aside. No model calls are made by this read.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `brain` (string or null): One of the game's brains by id (`networks/<id>.json`), to read what moves each of its actions most and what its units listen to, in plain words, and how to repair it.
- `disclosure_after` (string or null): Continue the factual AI-content report after this character ID in the selected scene.
- `human_seats` (array): The seats people hold, each one of the scene's players (1 to its highest `player`, past the eighth too); player 1 if absent.
- `person` (integer or null): One of a town's people by number, from 1, to read their sheet (name, places by role, household and day) and what they would say of their life: as the run's end has them with `run`, else as play starts.
- `player` (string or null): One saved AI character by ID, to read its full declaration.
- `run` (string or null): Inspect a kept playtest's saved definitions and final decision summaries, replaying only its recorded inputs, with each character's `now`: what it would be told is true right now.
- `scene` (string or null): The scene; the scene the game starts in if absent.

Answers `ReadGameAiAnswer` in each compiled helper:

- `text`: its words.
- `scene`, text, not always: The scene it read the AI players of.
- `brain`, text, not always: The taught brain it read, given `brain`.
- `in_words`, text, not always: The taught brain in words, given `brain`.
- `brains`, a list of any JSON, not always: The game's taught brains.
- `seats`, a list of any JSON, not always: The seats AI players and people take.
- `moves`, a list of any JSON, not always: The moves AI players may make.
- `inspection`, any JSON, not always: What a run's AI players knew and did, given `run`.
