---
title: "replay_game_moment"
description: "Replays a playtest run exactly up to a moment and reports where things were (in 3D, how they were turned too, as a glTF quaternion), their shared state, what each pack carries (pack: slot, item, count, uses left, in hand), what stopped each AI driver blocked by something other than a car an AI…"
part: "plugins"
slug: "plugins/studio-calls/replay-game-moment"
order: 25
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# replay_game_moment

Replays a playtest run exactly up to a moment and reports where things were (in 3D, how they were turned too, as a glTF quaternion), their shared state, what each pack carries (`pack`: slot, item, count, uses left, in hand), what stopped each AI driver blocked by something other than a car an AI drives (`stopped_by`: what it stopped for ahead of it, an object or a road face too steep to drive, how steep and how far ahead, in words with the fix to try), exact save text and the script functions waiting (`waiting`: script, line, objects, for what) at that moment, to see why a check failed. Starts from the run's temporary starting_save. Reports each recorded pointer's screen position, shape, held buttons and fresh press/release edges at that moment. Lists originals and runtime copies by uid and document source; a copy of a template that brought the objects it holds lists their uids (`brought`), and each of them names it (`brought_by`). Page with objects_from and checks_from; checks_kind selects play or sync. Diagnostic pages use faults_from, fault_text_from, logs_from and profile_from, with explicit continuation cursors and omitted counts. To compare moments of one run, list up to 8 in `moments`, each with its own at_second, objects and reading: one replay reaches them all, each answered as a call for it alone, the run's own pages once beside them. `posed` reads named bones and points (up to 16) on each object reported, where the game posed them: position and glTF quaternion, null for a name it hasn't. `clearance` replays a span of the run on its own (leave at_second and moments out) and reports, for named bones or points of one object, the lowest signed height over the terrain under them, with its point, tick and second, ticks below the ground and off it, and the span read: points times ticks stay within sample_limit (default 20000, at most 50000), and a span it cuts says where to resume. Use `find` on its own with a kept playtest to get the first tick where an object exists or its numeric state reaches a threshold. Set `crossing` to require that the same instance was on the other side the tick before. Use `mix` on its own to hear up to 15 seconds of the run as the player does and learn what is wrong with the sound: how loud it is, whether it clips, what covers a spoken `line`, music that starts over, sounds asked for and never heard, and each volume that moved and came back. `solo`, `mute` and `listener` change only what is measured, and `against` compares it with an earlier run.

Needs `reaches.plays_tests`. Since version 1.

Takes:

- `at_second` (number or null): The moment, in seconds from the start.
- `check_text_from` (integer): Byte offset within the first detail or record_text, as fragment_kind names.
- `checks_from` (integer): First check in the original play result to read.
- `checks_kind` (string or null): Which retained checks to read: play (default), sync or sync advice.
- `clearance`: Find how close points of one object come to the terrain over a span of the run.
- `fault_text_from` (integer): Byte offset within the first fault's text, for an oversized reason.
- `faults_from` (integer): First retained script fault to read.
- `find`: Search a kept playtest for the first tick in a span where an object (including a copy) exists or a numeric state test is true.
- `logs_from` (integer): First retained log line to read.
- `mix`: Hear a span of the run and judge its sound: how loud it is, what clips, what covers a spoken line, music that starts over and sounds asked for that never played.
- `moments` (array): Up to 8 moments of this run, read in one replay to the latest and answered in the order given, each as a call for it alone.
- `objects` (array): Document sources to report, including copies; all objects if absent.
- `objects_from` (integer): First runtime object in the sorted page.
- `posed` (array): Named bones or points (up to 16) to read on each object reported, where the game poses them.
- `profile_from` (integer): First script work row to read.
- `reading` (boolean): Also read the player's view at that moment: what is in view, each object's share, place, distance and brightness, what hides what, how light it is and the screens as roles and names, measured from the frame a picture would draw.
- `report_field` (string or null): Retained report list to page: notes, problems, players, dropped, not_covered, characters or talk_lines.
- `report_from` (integer): First item in the selected retained report list.
- `report_text_from` (integer): Byte offset in its first serialized JSON record, as the page names.
- `run` (string, required): The playtest run.
- `state_from` (integer): First shared-state field in each object's page.
- `state_text_from` (integer): Byte offset within the first state's text value, if it is large.
- `uid` (integer or null): Select one stable runtime id, including a copy, for its state pages.

Answers `ReplayGameMomentAnswer` in each compiled helper:

- `text`: its words.
- `run`, text: The run it replayed.
- `tick`, a whole number, not always: The tick it replayed to.
- `exact`, true or false, not always: Whether the replay matched the run exactly.
- `hash`, text, not always: A fingerprint of the game at that tick, the same on every machine, so two replays can be compared by it.
- `objects`, a list of any JSON, not always: The objects at that tick.
- `moments`, a list of any JSON, not always: Each moment, given `moments`.
- `reading`, any JSON, not always: What it read of the picture there.
- `read_more`, text, not always: How to read more, in words.
