---
title: "check_motion_library"
description: "Checks a move graph state's motion library (its motion_matching, in Unreal Pose Search's words) on a model, changing nothing: reads its clips from the model and the game's keyframe clips, works out from each clip's feet how fast it carries the character (metres a second) and turns it (degrees a…"
part: "plugins"
slug: "plugins/studio-calls/check-motion-library"
order: 16
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# check_motion_library

Checks a move graph state's motion library (its `motion_matching`, in Unreal Pose Search's words) on a model, changing nothing: reads its clips from the model and the game's keyframe clips, works out from each clip's feet how fast it carries the character (metres a second) and turns it (degrees a second, left above 0), names in `problems` a moving clip whose feet never stand still long enough to say (blocky and cartoon legs that swing through the ground), to be given its `speed`, says which moments it lacks by its clips' tags (`idle`, `loop`, `start`, `stop`, `turn`), and drives the model round a trial course of starts, stops, turns on the spot both ways, a walking turn and a run at its looping clips' speeds, drawn by motion matching as the game shows it, saying how far a standing foot slid at worst and in all, beside the same drawn by its idle and looping clips blended by speed. It also gives the movement feel numbers (`acceleration`, `braking` and their smoothings) that match its start and stop clips, so the capsule moves as the feet do (guide: `movement feel`). A good library slides a third of a stride or less at worst and well under its clips. When the object playing the graph shows locomotion `warps` (the state's own `warps` winning), it drives the course again through them, measures a course of strafes and speed changes with them and without, and lists in `covers` what they cover so the library needs no clips for it. `library` checks one before it is saved; `model` picks the model, else the first object playing the graph's. A clip the model and game lack, or a bone the schema follows that the model lacks, is named. A library may hold tags of its own, tagged ranges, notifies, mirroring, more channels, a chooser of databases and tag queries (format 41): it also reports each clip's mirroring and database, each tag's moments, what each rule lets be searched, what can never be searched or played, what mirroring added and what a search costs a character a tick. Works on a starter model, a model made as code or the person's own imported model whose file is kept beside the game.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `graph` (string, required): The move graph, by its id (`animations/<graph>.graph.json`).
- `library` (object or null): A library to check in place of the state's own, written as its `motion_matching` is ({"animations": [...], "schema"?: ..., "search"?: ...}, and since format 41 its own tags, tagged `ranges`, `notifies`, `mirror`, `curves`, more channels, a `chooser` of databases and `tag_queries`), to try one before saving it.
- `model` (string or null): The model to check it on, by its asset id; if absent, the model of the first object whose `animation` names the graph.
- `state` (string or null): The state drawn by motion matching, by name; the first one holding a library if absent.

Answers `CheckMotionLibraryAnswer` in each compiled helper:

- `text`: its words.
- `state`, text: The state it checked.
- `model`, text: The model.
- `check`, any JSON: What the check found.
