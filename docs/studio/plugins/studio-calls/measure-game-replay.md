---
title: "measure_game_replay"
description: "Replays a playtest run's inputs and reports what the game's simulation cost this computer's processor, starting from the run's temporary starting_save as the playtest did: the setup, each tick and each state check, as the median, 95th and 99th percentile and slowest, in milliseconds."
part: "plugins"
slug: "plugins/studio-calls/measure-game-replay"
order: 26
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# measure_game_replay

Replays a playtest run's inputs and reports what the game's simulation cost this computer's processor, starting from the run's temporary starting_save as the playtest did: the setup, each tick and each state check, as the median, 95th and 99th percentile and slowest, in milliseconds. Its `slowest_ticks` name the five slowest ticks, each with when in play it fell (`second`), its time and where that went (`parts`: named parts of the game's step, such as ai, animation, cars, physics and scripts; `tick_parts` says what each is), its busiest scripts, what came into play, left, broke or touched, and the objects and bodies in play, so a spike can be traced to its tick and its cause. `tick_parts` adds the same parts up over the whole run, busiest first and leaving out the very first tick, as each part's average milliseconds a tick (`ms_per_tick`), its share (`percent`) and what it is (`what`), and the answer names the biggest in plain words, so a big game's tick cost can be diagnosed without a native profiler; read_live_performance names the same parts while the person plays. It says whether every state check matched the playtest and whether the run is from the game as it is now; its timings are for comparing runs with each other. Nothing is drawn, so it is not a frame rate; measure_game_frames measures drawing. For a single replay, the time budget (`max_milliseconds`, 1 to 120000 and 120000 if absent) starts with the ticks after set-up. Set-up is timed on its own. A replay can be refused if reading its inputs alone takes this long. A replay that still runs out of time stops between ticks and says how many ticks of the run it replayed; that answer is incomplete and the end state was not checked. A run longer than max_ticks is refused, never measured in part. Times vary between replays: compare several before calling a change faster. With `compare_with_current` it proves a script change instead: it replays the run on the game as it played and as it is now, in turns (`rounds`), each script timed, and says keep (faster beyond the replays' own spread, and every state check matched, so the same game) or revert, with each script's time and work before and after. The comparison shares one time budget across every round of both games, including set-up. Run run_game_tests too before keeping it. It doesn't count as a playtest or a sync test.

Needs `reaches.plays_tests`. Since version 1.

Takes:

- `compare_with_current` (boolean): Replay the run on the game as it played and on the game as it is now, in turns, each script timed, to prove a script change: keep it only when the scripts got faster beyond the replays' own spread and every state check still matched, so it is the same game; otherwise put the old scripts back.
- `max_milliseconds` (integer): Time budget in milliseconds (1 to 120000, default 120000).
- `max_ticks` (integer): The longest run measured, warm-up included: 1 to 36000, default 3600 (60 s at 60 ticks a second).
- `rounds` (integer): Rounds each game is replayed when comparing, taking turns: 2 to 5, default 3.
- `run` (string or null): The kept playtest run; the latest if absent.
- `warmup_ticks` (integer): Ticks at the start replayed and checked but left out of the tick timings.

Answers `MeasureGameReplayAnswer` in each compiled helper:

- `text`: its words.
- `run`, text: The run.
- `from_starting_save`, true or false, not always: Whether it played from the starting save.
- `matches_current_document`, true or false, not always: Whether the run is of the game as it is.
- `profile`, any JSON, not always: Where the time went.
- `compare`, any JSON, not always: The comparison, given `compare_with_current`.
