---
title: "inspect_motion_matching"
description: "Says why a motion-matched character played what it played (in Unreal's words, the Pose Search debugger), changing nothing: give object (its id or name) and a kept playtest run (the newest if absent), with from_tick and to_tick (a minute at most), and the run is played again from its start with…"
part: "plugins"
slug: "plugins/studio-calls/inspect-motion-matching"
order: 17
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# inspect_motion_matching

Says why a motion-matched character played what it played (in Unreal's words, the Pose Search debugger), changing nothing: give `object` (its id or name) and a kept playtest `run` (the newest if absent), with `from_tick` and `to_tick` (a minute at most), and the run is played again from its start with that character posed as the game shows it, each search recorded: it picks what the game picks. The answer is a short table: searches and jumps a second; each clip's share of the time; the clips never picked; the pick's mean and worst cost by channel (`trajectory`, `facing`, and each bone's `position` and `velocity`) with the tick of the worst; the worst foot slide with its foot, ticks, the clip playing and the channel its pick cost most in; and the three searches that came closest to picking another moment, with the channel that decided each. Give `tick` for that tick's search in full: why it searched, the cost of playing on with its bias, the best few candidates' costs by channel, the rules in force and the path asked for beside the picked moment's. With no run, give `graph` (and `state`, `model` or a `library` to try) to read the same table round check_motion_library's trial course, `from_tick` and `to_tick` narrowing it. To see it, open the animation viewer on the object: its reading and overlay show the search at the playhead, drawn over the character as its motion matching posed it, and `mark` carries it into the chat; take_game_screenshot and film_game_shot take `motion_matching` to draw it over a picture or a film. Read the `motion matching` guide for how to read it and fix what it finds.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `from_tick` (integer or null): The first tick to look at, of the run or the trial course; 0 if absent.
- `graph` (string or null): With no run: the move graph whose state's library is driven round the trial course, as check_motion_library drives it.
- `library` (object or null): A library to drive in place of the state's own, written as its `motion_matching` is.
- `model` (string or null): The model to drive it on; the first object playing the graph's if absent.
- `object` (string or null): The character in the run, by its object id or name.
- `run` (string or null): A kept playtest run, by its id; the newest when `object` is given and this is absent.
- `state` (string or null): That graph's state; the first holding a library if absent.
- `tick` (integer or null): One search in full: the newest at or before this tick, with every candidate's cost by channel.
- `to_tick` (integer or null): The last tick to look at, of the run or the trial course; in a run at most a minute after `from_tick`, and the run's end or that minute if absent; round the trial course, its end if absent.

Answers `InspectMotionMatchingAnswer` in each compiled helper:

- `text`: its words.
- `state`, text, not always: The state, for the graph.
- `model`, text, not always: The model, for the graph.
- `object`, text, not always: The object, for a run.
- `run`, text, not always: The run.
- `table`, any JSON: The table it matched against.
- `strip`, a list of any JSON: Each tick's match.
- `jump_ticks`, a list of a whole number: The ticks where the motion jumped.
- `replay_matched`, true or false, not always: Whether the run's replay matched it.
