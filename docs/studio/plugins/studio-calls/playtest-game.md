---
title: "playtest_game"
description: "Step 3: plays the game with no window, holding scripted controls and optionally with the explorer, route, collect, wander, team or AI practice player (route, collect and team players jump gaps, ride moving platforms and use launch pads where the walking map finds no way), then checks what must…"
part: "plugins"
slug: "plugins/studio-calls/playtest-game"
order: 20
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# playtest_game

Step 3: plays the game with no window, holding scripted controls and optionally with the explorer, route, collect, wander, team or AI practice player (route, collect and team players jump gaps, ride moving platforms and use launch pads where the walking map finds no way), then checks what must be true: reaching or nearing places and objects, touching, collecting, surviving, shared-state values, what a pack holds (`holds`), order (`before`), what must `never` happen, screen text, sounds and script work. Name objects, not guessed coordinates. A `batch` plays many varied runs and returns only the failures, each with the `variant` that replays it; `pictures` returns a strip of the checks' moments, on player 1's screen or the `pictures_player`'s; take it only to see a failure or to judge looks. The `tests` guide has the details, what the answer holds among them. For mouse games, `pointer` steps move, press, release, or click an object by stable id or unique exact name through the running camera; explorer and route agents can click named targets in turn. read_game_ai discovers moves and setup for temporary AI practice; AI seats cannot overlap scripted or reserved human seats. The answer's run id is what replays, screenshots, films and the sync test take. Read its logs, by script and line, instead of adding temporary debug state. Never reads or changes the person's real save. Playing costs the person time: play once, when a change that could break the game is whole, not after every edit, and never for a look, a name or the plan alone. finish_game_request plays again itself what a later change left unproved. Set `look_only` for a run that only looks into a problem, such as trying out a check before trusting it: it proves nothing. `traffic` finds jams, `routes` AI drivers and characters that didn't get where they were sent, and `camera_counts` and `sample_camera` what the camera did wrong.

Needs `reaches.plays_tests`. Since version 1.

Takes:

- `after_win_seconds` (number or null): Play on this many game seconds after the win; past `seconds`, the run is incomplete.
- `agent`: Built-in player to run alongside scripted inputs.
- `ai_detail` (string or null): Override the game's AI level with off, auto, low, medium, high or ultra.
- `ai_human_seats` (array): Human seats, default `[1]`, `[]` for all AI.
- `ask_models` (boolean): Characters with `model_enabled` ask the model at its usual cost, in real time while waiting.
- `batch`: Parallel variants.
- `budget_seconds` (number or null): Wall-clock limit in seconds, 1 to 300.
- `camera_counts` (boolean): Counts the 3D camera's inside, hidden-player and jump steps.
- `cheats` (array): Dev menu cheats: `<object>.<setting>=<value>` sets a setting for this run, another word presses that control on the first tick.
- `compute_readings` (array): Stand-ins for computes' `read_back`.
- `expect` (array): What must be true for the playtest to pass.
- `follow_restarts` (integer): Follow up to this many `game.restart()` calls (1 to 8).
- `inputs` (array): Controls to hold, and when.
- `live_inputs` (array): Stand-ins for the world's `live_inputs`.
- `look_only` (boolean): Investigate without keeping checks as proof.
- `part` (string or null): End `playthrough` at this part, which every run must reach without loss.
- `pictures` (boolean): Camera strip of checks and first failure.
- `pictures_player` (integer or null): HUD and camera player, from 1.
- `playthrough` (boolean): Test the declared ending from the real start with an empty save.
- `pointer` (array): Timed screen pointer moves, button edges and named-object clicks.
- `pointer_view` (array or null): View in pixels, default 1280 by 720.
- `prop_checks` (array): 3D bases and joints.
- `routes`: Rank stuck, slow or lost AI drivers and walkers, missed stops and bad parking.
- `sample_camera`: How long the camera keeps objects in frame, past its edge or behind a wall, at `pointer_view`'s screen.
- `sample_object` (string or null): Record this player, or with `sample_physics` this placed body, each tick, up to 600, or 180 with `sample_physics`.
- `sample_physics` (boolean or null): Add `physics_samples` for `sample_object`: velocity, collider boxes, overlaps and wheel contacts.
- `scene` (string or null): The scene to start in, by id; the one the game starts in if absent.
- `screens` (array): Timed screen steps.
- `seconds` (number, required): How long to play, in game seconds, up to 3600.
- `shape` (string or null): A player's screen instead of `pointer_view`, at its layout size and scale.
- `start_at` (string or null): Start player 1 beside this player start, checkpoint, arrival or marker (id or exact name), facing its way.
- `starting_save` (object): Temporary save for this run, empty by default.
- `talk` (array): Lines to AI characters.
- `tool_answers` (array): Stand-ins for `game.call_tool`.
- `traffic`: Rank stuck cars and stalled or growing queues with fixes.
- `variant`: Replay a failed batch variant.

Answers `PlaytestGameAnswer` in each compiled helper:

- `text`: its words.
- `run`, text, not always: The run's id, for replay_game_moment and the others, for one play.
- `scene`, text, not always: The scene it played, for one play.
- `ticks`, a whole number, not always: How many ticks it played, for one play.
- `seconds`, a number, not always: How many seconds it took.
- `passed`, true or false, not always: Whether every check passed, for one play.
- `checks`, a list of a play check, not always: The checks it made, for one play.
  - `check`, text: What it checked.
  - `passed`, true or false: Whether it passed.
  - `detail`, text: What it found.
- `problems`, a list of text, not always: What went wrong, in words.
- `notes`, a list of text, not always: What to know, in words.
- `runs`, a whole number, not always: How many runs a batch played.
- `failures`, a list of any JSON, not always: The batch's runs that failed.
