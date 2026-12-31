---
title: "The Studio calls a plugin may make"
description: "A plugin changes a game through the Studio's own tools, the same ones the assistant uses, so every change is checked and can be undone."
part: "plugins"
slug: "plugins/studio-calls"
order: 2
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# The Studio calls a plugin may make

A plugin changes a game through the Studio's own tools, the same ones the assistant uses, so every change is checked and can be undone. This page lists every call a plugin may make, and each one has a page with what it takes and what it gives back. The list only grows, so a call is never taken away or renamed.

Version 21 of the list. A plugin works through the Studio's own
tools, the same ones the assistant has, so it changes a game in the same
checked and undoable way, plus a few calls only plugins need. The list only
ever grows: a call is never taken away or renamed, and a plugin names the
lowest version it needs in `needs.studio_tools`.

## How a part makes them

- **A boxed Luau part** calls `studio.<name>({ ... })` and gets the answer
  as Luau values; a refusal is an error raised where the call was made,
  which `pcall` can catch. `studio.d.luau` has the types.
- **A compiled part** imports the helper for its language: `studio.ts`
  for AssemblyScript, whose functions take and give JSON text, and
  `studio.rs` for Rust, `cashel_plugin.h` for C and C++ and `studio.zig`
  for Zig, where each call takes its arguments as a struct named after it
  and gives its answer typed (a Studio tool's answer as a struct named
  after it, with its words, a field for each part listed under the call
  below and all it says; what `apply_game_edits` held; or a JSON value),
  with a refusal's words when it is refused. `studio.ts` has a class for
  each Studio tool's answer too, read from the call's JSON text with
  `<Call>Answer.read(answer)`. A part that sends many edits fills the helper's list,
  which writes each one as it is added, and hands them over in one call.
  Each helper reads and writes JSON with nothing past its language's own
  standard library, so a part's build needs no other package.
  `cashel-studio plugin new --lang <language>` starts a plugin with a tool
  and a behaviour in that language and a `build.sh` that builds them. It
  may use 128-bit SIMD, which gives the same bits on every machine:
  AssemblyScript's `--enable simd`, Rust's `-C target-feature=+simd128`, C's
  `-msimd128` or Zig's `-mcpu=generic+simd128`. Relaxed SIMD is refused.
- **A free part's own program** has each call as an MCP tool of the same
  name, less the boxed-only ones.

Every call works on the open game: a Studio tool's `game` is filled in, and
another game is refused. A call needs the plugin's `cashel-plugin.json` to
list what it reaches under `reaches`, with a reason the person reads.

A plugin that declares `needs.studio_tools` can call tools up to that version.
`cashel-studio plugin check` warns about named Luau calls that need a newer version.
If the requirement is omitted, the plugin uses the current call list and still gets
the check's version warnings.

## A boxed part's run

A tool part defines `function run(input)`. `input` is `{arguments, handed,
caller}`: the tool's arguments as its input schema says, what the button's
socket handed (always `game`, and `object` or `item` where the socket hands
one), and who pressed or called it (`person`, `assistant` or
`outside_agent`). What `run` returns is what the tool says: text, or a
table whose `says` text is its words, with its other keys as data. Empty
words for a press that changed nothing show the person no notice.

- Edits sent with `apply_game_edits` are held and applied as one change
  when the run finishes, named `<plugin name>: <tool label>`, which one Undo
  takes back. Reads during the run see the game as it was when it started.
- Words on a screen a run writes, or one of the plugin's own `screen` parts,
  always show. In a game with no font, the Studio puts a plain one in with
  the same change. A run's change also brings any family of its font library
  that the screen names in `font-family`; with no internet the words show in
  the plain one, and the answer says which family is missing. A game whose
  fonts were chosen keeps them, so a plugin never has to ask for a font.
- Store and panel writes are kept only once the run finishes and its
  change is made. A run that fails, runs out of work, memory or time, asks
  the person something, or whose change is refused keeps none of them.
- A play or test run it starts keeps its results in the game's Studio
  notes, as the assistant's would, even when the run then fails; that never
  changes the game.
- A run has no clock and no random source but `studio.random`, seeded
  from the plugin, the tool, its arguments and what was handed, so the same
  press makes the same edits on every machine.
- A part keeps no state of its own between runs: keep it with
  `write_store`.

## Files that come in

An `importer` part is run once for each file it reads, with its own
options as `input.arguments`:

- `input.handed.file` is the file: `name`, `ending` (`.dialogue`), `size`
  in bytes, and `text`, or base64 `data` when it isn't plain text. A file
  is at most 4 MB, and a part never learns what folder it came from.
- `input.handed.again` is there when the file came in before: the
  `options` it ran with, and `made`, a list of `{what, id}` it made then
  that is still in the game (`more` counts those a very long list leaves
  out). Change those in place of making them again.

An `import_rule` with `code` is run on each file it covers, once the
Studio has read it: `input.handed.file` holds the file always as base64
`data`, with its `kind` (`picture`, `model` or `sound`) and the `asset` it
became. In a game made with another engine there is no `asset` yet: give
the file back under the same `name` with `add_asset` to change it. A
`maker` is handed nothing but its options.

## The game being played

These need `needs.sockets` 31. A tool the person runs may answer, beside
its `says`:

- `tells`, up to 8 of `{event, data, object}`, to raise the plugin's own
  events in the game they are playing: those a `provides` contract marks
  `from_studio`, with `reaches.tells_play`. One's `data` is at most 1024
  bytes, so send an id. The behaviours that list the event in `hears` do
  the rest. The saved game never changes.
- `opens`, one thing to open in the Studio, such as
  `{asset = "iron_sword"}`, `{object = "hero"}` or
  `{file = "scripts/door.luau"}`.

An answer whose `tells` or `opens` isn't one of these is refused, and the
run keeps nothing. A part in `game.play` or `game.play.drawings` gets
`input.handed.play` with `reaches.reads_play`: `playing`, `seconds` and
`reports`, what the plugin's events said, newest first, each with its
`event`, `seconds`, `data` and the `object` that raised it.

- A run has a work budget of 5000 million units (a little more than the
  4,000 million a game's start-up step gets), at most 10,000 Studio calls,
  each charging some work, and 30 seconds in all, counting the
  time its calls take. A Luau part has 32 MB of memory; a compiled
  part has up to 96 MB, or what it sets with `--maximumMemory`. One
  call's arguments are at most 4 MB,
  and 32 MB in all for a run. It plays the game, runs its tests, takes
  pictures or makes models, pictures and materials at most 8 times, and
  asks for at most 4 fonts, each playtest at most 10 seconds. A playtest, test run, sync test or make
  lets the person carry on with the game meanwhile, and is held to what
  the run has left less 2 seconds: with less than 3 seconds left it is
  refused. Running out of any stops it with a
  plain reason, and the Studio carries on.

## Work that takes longer than one run

A tool may work in steps (sockets version 34). It does a part of the work
and answers `{ more = ... }` with what it needs to go on, any value up to
the size of an answer. The Studio lets the person carry on with the game and
runs the tool again at once with the same input, that value as
`input.handed.more` and the count of steps so far as `input.handed.step`,
until a step answers without `more`. That answer is what the tool says.

```luau plugin-tool
-- One step's work, which has to fit in one run.
local function wins_of(level)
	local wins = 0
	for battle = 1, 100 do
		if (battle * 7) % 10 >= level then wins += 1 end
	end
	return wins
end

function run(input)
	local at = input.handed.more or { level = 1, wins = {} }
	at.wins[at.level] = wins_of(at.level)
	studio.show_progress({ done = at.level / 5, words = `Level {at.level} of 5` })
	if at.level < 5 and not input.handed.last then
		at.level += 1
		return { more = at }
	end
	-- The last step. A change to the game goes here.
	return `Won out of 100, first level to last: {table.concat(at.wins, ", ")}.`
end
```

- Each step is a run with all of the limits above to itself. A press takes at
  most 300 steps and goes on for 120 seconds, and then runs one more, handed
  `last = true`, which ends with what it has.
- A step that goes on changes nothing: no edits, no `write_store`, no
  `write_panel`. The last step makes the press's one change, which one Undo
  takes back, and a press cancelled before it leaves nothing behind.
- Any step may offer a file (`studio.offer_file`). The person sees them all
  once the last step ends.
- The person may change the game between two steps, so the last one reads
  again what it is about to change.
- A tool that asks the person something asks it in its first step: their
  answer runs the tool again from the start.
- A stage's try-out, a check and a tool another plugin runs take one step, so
  a tool tried out (`input.handed.trying`) shows what it can in one.

## Working in every engine

The Studio also opens games made with three.js, Babylon.js, Godot and other
engines. Nine calls mean the same in all of them, so one plugin can read and
change a Cashel game, a three.js game and a Godot game with the same code:
`read_project`, `read_scene`, `edit_scene`, `try_play`, `run_saved_test`, `take_picture`, `add_asset`, `read_data_assets` and `edit_data_assets`. Start with these, and use a Cashel call only for something they
can't do: the first one makes the plugin work in Cashel games only.

```luau plugin-tool
function run(input)
  -- Every platform, a metre or a unit higher, as one change with one Undo.
  local scene = studio.read_scene({ name = "platform" })
  local edits = {}
  for _, object in scene.objects do
    local x, y, z = table.unpack(object.position)
    table.insert(edits, { object = object.id, position = { x, y + scene.up[2], z } })
  end
  if #edits == 0 then return "This scene has no platforms." end
  studio.edit_scene({ edits = edits })
  return `Raised {#edits} platforms.`
end
```

- Say which engines the plugin works in with `needs.engines`:
  `{ "any": "0.0.0" }` for every engine, or the ids it was made for, such as
  `{ "three": "0.170.0", "godot": "4.3.0" }`. With none it works in Cashel
  games. It needs `needs.studio_tools` 6 or more, and 8 for
  `read_data_assets` and `edit_data_assets`.
- `cashel-studio plugin check` reads the plugin's code, sockets and parts and
  says which engines it works in. It refuses `any` when a part needs a Cashel
  game, naming the part, what it uses and what to use instead.
- A plugin's own window, tab, palette entries and `/` commands show in every
  engine, and so do its buttons on a scene's objects and on assets, where the
  connection has that tab. Other tabs' sockets and stages are Cashel's own.
- No connection does everything. `read_project` gives what this game's
  connection answers (`can`) and what it can't, with the reason (`cannot`). A
  tool that needs something it can't do has its button off with that reason, so
  it never stops halfway. A tool that calls `read_project` keeps its button on
  and chooses what to do itself.
- In a Cashel game a change is made when the run finishes. In another engine's
  game the person sees the change first and says yes before it is kept. Both
  are one step in the game's history, named after the plugin, which one Undo
  takes back.
- A part never gets the project's folder, a path on the person's computer or
  its code: only what these calls say.

## Loading the plugin's own files

A boxed Luau part can split its code into the plugin's own Luau files
with `require`, as a Luau or Roblox project does:

- `require("@kit/Name")` is `kit/Name.luau`, the folder the
  familiar-names kit puts its files in.
- `require("./name")` and `require("../name")` are from the requiring
  file's own folder; any other name is from the plugin's folder, such as
  `require("studio/shared/util")`.
- A name without `.luau` or `.lua` gets `.luau`. Only files inside the
  plugin's folder load, named as text: a name made while the part runs,
  or a path outside the folder, is refused.
- Each file runs once in a run, the first time it is required, and
  gives every caller the same value. As a part keeps no state, the files
  run afresh on the next run.
- A part requires at most 256 files, and the part and its files are at
  most 4 MB together. A file that makes a `require` of its own (`local
  function require`) keeps it, and none of its names load the plugin's files.

## The calls

| Call | Needs | Works in | Since | Boxed only |
| --- | --- | --- | --- | --- |
| [`read_game`](https://docs.cashel.io/studio/plugins/studio-calls/read-game/) | `reaches.reads_game` | Cashel | 1 |  |
| [`query_game`](https://docs.cashel.io/studio/plugins/studio-calls/query-game/) | `reaches.reads_game` | Cashel | 1 |  |
| [`list_game_files`](https://docs.cashel.io/studio/plugins/studio-calls/list-game-files/) | `reaches.reads_game` | Cashel | 1 |  |
| [`read_game_file`](https://docs.cashel.io/studio/plugins/studio-calls/read-game-file/) | `reaches.reads_game` | Cashel | 1 |  |
| [`read_game_ai`](https://docs.cashel.io/studio/plugins/studio-calls/read-game-ai/) | `reaches.reads_game` | Cashel | 1 |  |
| [`check_game_edits`](https://docs.cashel.io/studio/plugins/studio-calls/check-game-edits/) | `reaches.reads_game` | Cashel | 1 |  |
| [`read_game_changes`](https://docs.cashel.io/studio/plugins/studio-calls/read-game-changes/) | `reaches.reads_game` | Cashel | 1 |  |
| [`read_game_change_steps`](https://docs.cashel.io/studio/plugins/studio-calls/read-game-change-steps/) | `reaches.reads_game` | Cashel | 1 |  |
| [`read_game_sliders`](https://docs.cashel.io/studio/plugins/studio-calls/read-game-sliders/) | `reaches.reads_game` | Cashel | 1 |  |
| [`list_game_tests`](https://docs.cashel.io/studio/plugins/studio-calls/list-game-tests/) | `reaches.reads_game` | Cashel | 1 |  |
| [`read_game_test`](https://docs.cashel.io/studio/plugins/studio-calls/read-game-test/) | `reaches.reads_game` | Cashel | 1 |  |
| [`check_roads`](https://docs.cashel.io/studio/plugins/studio-calls/check-roads/) | `reaches.reads_game` | Cashel | 1 |  |
| [`check_terrain`](https://docs.cashel.io/studio/plugins/studio-calls/check-terrain/) | `reaches.reads_game` | Cashel | 1 |  |
| [`check_motion_library`](https://docs.cashel.io/studio/plugins/studio-calls/check-motion-library/) | `reaches.reads_game` | Cashel | 1 |  |
| [`inspect_motion_matching`](https://docs.cashel.io/studio/plugins/studio-calls/inspect-motion-matching/) | `reaches.reads_game` | Cashel | 1 |  |
| [`compare_real_place`](https://docs.cashel.io/studio/plugins/studio-calls/compare-real-place/) | `reaches.reads_game` | Cashel | 1 |  |
| [`apply_game_edits`](https://docs.cashel.io/studio/plugins/studio-calls/apply-game-edits/) | `reaches.changes_game` | Cashel | 1 |  |
| [`playtest_game`](https://docs.cashel.io/studio/plugins/studio-calls/playtest-game/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`run_game_tests`](https://docs.cashel.io/studio/plugins/studio-calls/run-game-tests/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`preview_game_break`](https://docs.cashel.io/studio/plugins/studio-calls/preview-game-break/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`find_spot`](https://docs.cashel.io/studio/plugins/studio-calls/find-spot/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`run_game_sync_test`](https://docs.cashel.io/studio/plugins/studio-calls/run-game-sync-test/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`replay_game_moment`](https://docs.cashel.io/studio/plugins/studio-calls/replay-game-moment/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`measure_game_replay`](https://docs.cashel.io/studio/plugins/studio-calls/measure-game-replay/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`take_game_screenshot`](https://docs.cashel.io/studio/plugins/studio-calls/take-game-screenshot/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`measure_game_frames`](https://docs.cashel.io/studio/plugins/studio-calls/measure-game-frames/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`check_game_picture`](https://docs.cashel.io/studio/plugins/studio-calls/check-game-picture/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`look_at_terrain`](https://docs.cashel.io/studio/plugins/studio-calls/look-at-terrain/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`open_focus_viewer`](https://docs.cashel.io/studio/plugins/studio-calls/open-focus-viewer/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`read_focus_viewer`](https://docs.cashel.io/studio/plugins/studio-calls/read-focus-viewer/) | `reaches.plays_tests` | Cashel | 1 |  |
| [`sculpt_terrain`](https://docs.cashel.io/studio/plugins/studio-calls/sculpt-terrain/) | `reaches.changes_game` | Cashel | 3 |  |
| [`read_panel`](https://docs.cashel.io/studio/plugins/studio-calls/read-panel/) | nothing | every engine | 1 |  |
| [`write_panel`](https://docs.cashel.io/studio/plugins/studio-calls/write-panel/) | nothing | every engine | 1 |  |
| [`read_store`](https://docs.cashel.io/studio/plugins/studio-calls/read-store/) | nothing | every engine | 1 |  |
| [`write_store`](https://docs.cashel.io/studio/plugins/studio-calls/write-store/) | nothing | every engine | 1 |  |
| [`show_progress`](https://docs.cashel.io/studio/plugins/studio-calls/show-progress/) | nothing | every engine | 1 |  |
| [`ask_person`](https://docs.cashel.io/studio/plugins/studio-calls/ask-person/) | nothing | every engine | 1 | yes |
| [`random`](https://docs.cashel.io/studio/plugins/studio-calls/random/) | nothing | every engine | 1 | yes |
| [`log`](https://docs.cashel.io/studio/plugins/studio-calls/log/) | nothing | every engine | 1 | yes |
| [`take_own_parts`](https://docs.cashel.io/studio/plugins/studio-calls/take-own-parts/) | `reaches.changes_game` | Cashel | 3 |  |
| [`cast_ray`](https://docs.cashel.io/studio/plugins/studio-calls/cast-ray/) | `reaches.reads_game` | Cashel | 3 | yes |
| [`query_objects`](https://docs.cashel.io/studio/plugins/studio-calls/query-objects/) | `reaches.reads_game` | Cashel | 4 |  |
| [`read_project`](https://docs.cashel.io/studio/plugins/studio-calls/read-project/) | `reaches.reads_game` | every engine | 6 |  |
| [`read_scene`](https://docs.cashel.io/studio/plugins/studio-calls/read-scene/) | `reaches.reads_game` | every engine | 6 |  |
| [`edit_scene`](https://docs.cashel.io/studio/plugins/studio-calls/edit-scene/) | `reaches.changes_game` | every engine | 6 |  |
| [`try_play`](https://docs.cashel.io/studio/plugins/studio-calls/try-play/) | `reaches.plays_tests` | every engine | 6 |  |
| [`run_saved_test`](https://docs.cashel.io/studio/plugins/studio-calls/run-saved-test/) | `reaches.plays_tests` | every engine | 6 |  |
| [`take_picture`](https://docs.cashel.io/studio/plugins/studio-calls/take-picture/) | `reaches.plays_tests` | every engine | 6 |  |
| [`add_asset`](https://docs.cashel.io/studio/plugins/studio-calls/add-asset/) | `reaches.makes_assets` | every engine | 6 |  |
| [`read_build_files`](https://docs.cashel.io/studio/plugins/studio-calls/read-build-files/) | `reaches.reads_game` | a publish step in another engine's game | 6 |  |
| [`edit_build_files`](https://docs.cashel.io/studio/plugins/studio-calls/edit-build-files/) | `reaches.changes_game` | a publish step in another engine's game | 6 |  |
| [`read_settings`](https://docs.cashel.io/studio/plugins/studio-calls/read-settings/) | nothing | every engine | 6 |  |
| [`read_data_assets`](https://docs.cashel.io/studio/plugins/studio-calls/read-data-assets/) | `reaches.reads_game` | every engine | 8 |  |
| [`edit_data_assets`](https://docs.cashel.io/studio/plugins/studio-calls/edit-data-assets/) | `reaches.changes_game` | every engine | 8 |  |
| [`use_plugin_tool`](https://docs.cashel.io/studio/plugins/studio-calls/use-plugin-tool/) | nothing | every engine | 9 |  |
| [`decode_json`](https://docs.cashel.io/studio/plugins/studio-calls/decode-json/) | nothing | every engine | 10 | yes |
| [`read_game_json`](https://docs.cashel.io/studio/plugins/studio-calls/read-game-json/) | `reaches.reads_game` | Cashel | 10 |  |
| [`make_game_model`](https://docs.cashel.io/studio/plugins/studio-calls/make-game-model/) | `reaches.makes_assets` | Cashel | 17 |  |
| [`draw_game_picture`](https://docs.cashel.io/studio/plugins/studio-calls/draw-game-picture/) | `reaches.makes_assets` | Cashel | 17 |  |
| [`make_game_material`](https://docs.cashel.io/studio/plugins/studio-calls/make-game-material/) | `reaches.makes_assets` | Cashel | 17 |  |
| [`add_game_font`](https://docs.cashel.io/studio/plugins/studio-calls/add-game-font/) | `reaches.makes_assets` | Cashel | 17 |  |
| [`paint_tiles`](https://docs.cashel.io/studio/plugins/studio-calls/paint-tiles/) | `reaches.changes_game` | Cashel | 20 |  |
| [`read_tiles`](https://docs.cashel.io/studio/plugins/studio-calls/read-tiles/) | `reaches.reads_game` | Cashel | 20 |  |
| [`offer_file`](https://docs.cashel.io/studio/plugins/studio-calls/offer-file/) | `reaches.offers_files` | every engine | 21 |  |

## A trainer's calls

A `trainer` part is a program of the plugin's own (`runs` is `free`) that
teaches one of the game's AI brains its own way, in place of Teach's. It needs `needs.studio_tools` 16 or more
and the desktop Studio. The person picks it in the AI brains tab, or the
assistant starts it with `teach_brain`, and the Studio calls the program's tool
named after the part with `{"brain", "effort", "seed", "seconds"}`.

- While that tool runs, the program calls the Studio back over MCP with the calls
  below, `show_progress` and `read_settings`. It has no other call, and no other
  part has these.
- It calls `read_teaching` first, then teaches either way: `score_brains`
  takes whole brains, for a trainer that tries many, and `begin_lessons` with
  `step_lessons` plays up to 32 lessons a step at a time, for one that
  learns from each choice.
- The lessons are Teach's own: the same courses, players and scores, played apart
  from the game. A played game never waits for a trainer.
- A brain comes back only through `score_brains`. The Studio checks it as it
  checks a brain of the game, so its layers must be ones the engine has and its
  size within the game's limit.
- When the tool answers, the best brain scored becomes the game's if it beats the
  one there was, as one step the person can undo, and it joins the brain's
  history. The same happens when the time runs out, so score a brain now and
  then. If the person stops the trainer, or it fails, the brain stays as it was.
- Call `show_progress` as it goes: its words and bar show beside the brain.
- Numbers are JSON numbers. One message holds at most 4 MB.

### read_teaching

Needs `reaches.teaches_brains`. Since version 16.

Reads what a trainer is asked to teach: the brain as the game has it, what it senses and moves, what its score counts, its lessons and how long there is. Call it first.

Answers:

- `brain`, text: The brain's id.
- `kind`, text: Its kind: `driver`, `walker`, `fighter`, `creature` or `script`.
- `network`, any JSON: The brain as the game has it, in the form networks/\<id>.json holds.
- `senses`, a list of a brain sense: What it takes in, in the order of a player's `senses`.
  - `name`, text: Its name.
  - `means`, text: What it going up means.
- `lists`, a list of a brain list: The nearby things it takes in, in the order of a player's `things`.
  - `name`, text: Its name.
  - `means`, text: What is in it.
  - `most`, a whole number: The most things the brain takes in.
  - `senses`, a list of text: What the brain takes in of each thing, in order.
- `remembers`, a whole number: How many numbers it remembers between decisions.
- `actions`, a list of a brain action: What it moves, in the order of a player's `actions` and `did`. The brain's output x for one is the share x / (1 + |x|) of its most.
  - `name`, text: Its name.
  - `most`, a number: The most the brain moves it, which a share of 1 is.
  - `up`, text: What moving it up does.
  - `down`, text: What moving it down does.
  - `mirror`, text, not always: For a mirrored brain, the output that moves it by what it gives on the mirrored senses.
  - `mirror_share`, a number, not always: What a share of that output counts for here, such as -1 for one that turns over in a mirror.
- `mirrored`, true or false: Whether it acts alike both ways round: an action's share is half its own output's, and half its `mirror` output's on the mirrored senses times `mirror_share`.
- `most_numbers`, a whole number: The most weights and biases it may hold.
- `goal`, text: What it is taught for, in words.
- `measures`, a list of a brain measure: What its score counts.
  - `name`, text: Its name.
  - `means`, text: What it counts.
  - `against`, true or false: Whether it is taken from the score rather than added.
  - `weight`, a number: What one of it is worth.
- `lessons`, a list of text: The lessons, by name. Other calls number them from 0.
- `lesson_seconds`, a number: The most seconds of the game one lesson plays.
- `hold_seconds`, a number: Seconds a step's choices hold unless begin_lessons says.
- `by_hand`, a number: The score with no brain, playing by the game's own rules.
- `start_score`, a number: The brain's score as it is.
- `effort`, text: What the person chose: `quick`, `normal` or `long`.
- `seed`, a whole number: The seed to take chance from.
- `seconds_left`, a number: Seconds before the teaching's time is up.
- `cores`, a whole number: How many lessons play at the same time.
- `most_running`, a whole number: The most lessons begun at once.
- `most_brains`, a whole number: The most brains scored at once.
- `most_rounds`, a whole number: The most times brains are scored.
- `recordings`, a list of a brain recording: The person's recordings of play for this brain. Empty unless the plugin's file reaches `reads_recordings`.
  - `recording`, a whole number: Its number.
  - `seconds`, a number: Seconds of play it kept.
  - `kept_at`, text: When it was kept, UTC.

### score_brains

Needs `reaches.teaches_brains`. Since version 16.

Scores whole brains, each on every lesson, as Teach scores its own: `{"brains": [network, ...]}`, up to 64 at once. A brain is `network` from read_teaching with new `layers`. Its senses, actions and kind stay as they are, and a brain the game couldn't use is refused with the reason. The best brain scored is the one the game gets when the trainer finishes, if it beats the brain as it was. Each call is one round the person sees, at most 1,000 in a teaching. One message holds at most 4 MB, so score big brains a few at a time.

Takes:

- `brains` (array, required): The brains, up to 64, each in the form `network` from read_teaching has.

Answers:

- `scores`, a list of a number: Each brain's score, in the order they were given: what it scores in every lesson, added up.
- `best_score`, a number: The best score so far, the brain as it was among them.
- `round`, a whole number: How many times brains were scored.
- `seconds_left`, a number: Seconds before the teaching's time is up.

### begin_lessons

Needs `reaches.teaches_brains`. Since version 16.

Begins lessons to play a step at a time, up to 32 at once, and gives what every player senses. Lessons whose players would give over 200,000 numbers a step between them are refused, saying how many fit. `lessons` are their numbers, and one may be named more than once; without it, every lesson begins. `brain` is what players go by when they aren't told what to do; without it, that is the brain as the game has it. `hold_seconds` is how long each step's choices hold, 0.1 unless given and at most 1.

Takes:

- `brain`: The brain a player goes by when it isn't told what to do.
- `hold_seconds` (number or null): Seconds of the game each step's choices hold, more than 0 and at most 1.
- `lessons` (array or null): The lessons to begin, by number from 0.

Answers:

- `runs`, a list of a lesson run: Each lesson begun or stepped, in the order given.
  - `run`, a whole number: Its number.
  - `lesson`, a whole number: The lesson it plays.
  - `seconds`, a number: Seconds of the game played.
  - `players`, a list of a lesson player: Its players.
    - `who`, a whole number: Its number, the same all lesson long.
    - `acting`, true or false: Whether it acted since the last step. One knocked out doesn't.
    - `earned`, a number: How much the score changed for it since the last step.
    - `senses`, a list of a number: What it takes in now.
    - `things`, a list of a list of a number: For each of the brain's lists, each nearby thing's senses, one thing after another, nearest first.
    - `mirrored_senses`, a list of a number, not always: Its senses seen in a mirror, for a mirrored brain.
    - `mirrored_things`, a list of a list of a number, not always: Its things seen in a mirror, for a mirrored brain.
    - `did`, a list of a number: What it did last, each action's share of its most, -1 to 1.
  - `score`, a number, not always: Its score, once it has ended. It can't be stepped after that.
- `seconds_left`, a number: Seconds before the teaching's time is up.

### step_lessons

Needs `reaches.teaches_brains`. Since version 16.

Moves lessons on by one step, all at the same time, and gives what each player then senses and earned: `{"runs": [{"run": 1, "players": [{"who": 4, "actions": [0.2, null]}]}]}`. An action is a share of its most, from -1 to 1, and null leaves it to the brain. A player left out goes by the brain. `end` lists runs to end early. A lesson that has played to its end gives its `score`.

Takes:

- `end` (array): Lessons to end now, by their run's number.
- `runs` (array): The lessons to move on.

Answers:

- `runs`, a list of a lesson run: Each lesson begun or stepped, in the order given.
  - `run`, a whole number: Its number.
  - `lesson`, a whole number: The lesson it plays.
  - `seconds`, a number: Seconds of the game played.
  - `players`, a list of a lesson player: Its players.
    - `who`, a whole number: Its number, the same all lesson long.
    - `acting`, true or false: Whether it acted since the last step. One knocked out doesn't.
    - `earned`, a number: How much the score changed for it since the last step.
    - `senses`, a list of a number: What it takes in now.
    - `things`, a list of a list of a number: For each of the brain's lists, each nearby thing's senses, one thing after another, nearest first.
    - `mirrored_senses`, a list of a number, not always: Its senses seen in a mirror, for a mirrored brain.
    - `mirrored_things`, a list of a list of a number, not always: Its things seen in a mirror, for a mirrored brain.
    - `did`, a list of a number: What it did last, each action's share of its most, -1 to 1.
  - `score`, a number, not always: Its score, once it has ended. It can't be stepped after that.
- `seconds_left`, a number: Seconds before the teaching's time is up.

### read_recordings

Needs `reaches.reads_recordings`. Since version 16.

Reads the recordings of play the person made for this brain, a page at a time: what the brain would have sensed at each moment and what the person did. Call it with nothing for the first page, then with each answer's `next`.

Takes:

- `from` (integer or null): The moment in it to start from, 0 if absent.
- `recording` (integer or null): The recording.

Answers:

- `recording`, a whole number, not always: The recording it is from.
- `moments`, a list of a recorded moment: The moments, in time order.
  - `who`, a whole number: Whom the person played.
  - `at`, a number: Seconds into the recording.
  - `senses`, a list of a number: What the brain would have taken in.
  - `things`, a list of a list of a number: What it would have taken in of its lists, as a player's `things`.
  - `mirrored_senses`, a list of a number, not always: The senses seen in a mirror, for a mirrored brain.
  - `mirrored_things`, a list of a list of a number, not always: The things seen in a mirror, for a mirrored brain.
  - `did`, a list of any JSON: What the person did beyond the game's own rules, each action's share of its most, or null where the brain couldn't have moved it.
- `next`, a recordings next, not always: What to call with for the next page, when there is one.
  - `recording`, a whole number: The recording.
  - `from`, a whole number: The moment in it.

## Testing a plugin

A plugin's tests are JSON files in its `tests` folder. `cashel-studio plugin test` runs each one against a small new game with no window, pressing the plugin's tools as the person does, in order, and says what each step did. Each file is one game:

```json plugin-test
{
  "about": "Carving a river",
  "space": "3d",
  "start": [ { "edit": "set_title", "title": "Glen" } ],
  "steps": [
    {
      "tool": "carve_river",
      "arguments": { "width": 4 },
      "handed": { "object": "river_1" },
      "socket": "tab.objects",
      "answers": { "depth": "Deep" },
      "expect": { "says": "Carved", "changes": true, "game_has": "river_1" }
    }
  ]
}
```

- `about`: what the file tests, shown in the report.
- `space`: `"2d"` (the default) or `"3d"`, the new game's space.
- `start`: the Game document's edits made, as the person, before the first step, so a tool has something to work on. The new game is empty, so give it a scene first when a step needs one.
- `steps`: each press, in order, on the same game. `tool` is the tool part's id; `arguments` its input (checked against its `input` schema); `handed` what a socket hands it, such as the `object` it was pressed on (the `game` is always handed), or `"trying": true` to try the tool out on a copy of the game, as a stage of the plugin's does; `socket` the button's socket, which must be one of the tool's faces; `answers` the person's answers to its `ask_person` questions, by key.
- `expect`, all optional: `says`, words the tool's answer has; `changes`, whether it changed the game (`true` or `false`); `game_has`, words the game's text has after the step, or the copy's for a try-out; `asks`, words of a question it should ask the person instead of finishing; `stops`, words of the reason it should stop with, changing nothing; `offers`, the names of every file it should offer the person to save with `offer_file` (a test saves none of them, and `[]` says it offers none). With no `expect`, a step passes when the tool finishes. A try-out never changes the game, and stops when its stage couldn't show it: its edits don't fit the game, its `drawings`, `look` or `stage` can't be read, or it changes, draws and looks at nothing.

A step can also wake a tool as the automatic job its `on` makes it, instead of pressing it:

```json plugin-test
{
  "about": "Naming each new door",
  "start": [ { "edit": "create_scene", "scene": "main", "name": "Main" } ],
  "steps": [
    {
      "tool": "name_doors",
      "edits": [ { "edit": "create_object", "object": "door_1", "name": "New", "parent": { "scene": "main" } } ],
      "expect": { "changes": true, "game_has": "Front door 1" }
    },
    {
      "tool": "name_doors",
      "edits": [ { "edit": "create_object", "object": "wall_1", "name": "Wall", "parent": { "scene": "main" } } ],
      "expect": { "wakes": false }
    }
  ]
}
```

- `edits`: the Game document's edits, made as one step of the person's with that one job on. For an event that edits nothing, give `happens` instead: `scene_opened`, `playtest_started`, `playtest_ended` or `game_opened`. The rest of the press is left out.
- `expect` means the same, and `wakes`, `false`, says that nothing the job waits for happened. With no `expect`, the step passes when the job was woken and finished.

A plugin with game parts is also put into a new game that has a script of its own, as most games do. A game has a field one of your behaviours keeps only once something in it carries that behaviour, and a call that writes out a field the game doesn't have stops the whole plugin from going in. When a script or module of yours reads such a field, put its name together first and pass that:

```luau
local AMMO = "gun" .. ".ammo"
local left = game.get(object, AMMO)
```

A tool that makes a model, a picture or a material (`reaches.makes_assets`) makes it for real here, on this computer, so its recipe is tested too. Tests never reach the internet, so `add_game_font` answers `made` false for a library family and draws a font of the plugin's own as it does for the person.

## Docs examples

A docs page shows a call of one of the plugin's tools in a fenced block marked `cashel-call`. The block is one step of a test, as JSON, with the test file's `space` and `start` when it needs them:

````markdown
```cashel-call
{
  "tool": "carve_river",
  "arguments": { "width": 4 },
  "expect": { "says": "Carved", "changes": true }
}
```
````

A tool's own `examples` in `cashel-plugin.json` are the short way to write one, and the assistant reads those beside the tool wherever it has it: `"examples": [{ "input": { "width": 4 }, "answers": "Carved a river." }]`, up to 8 for each tool. `answers` is words the tool's answer holds, exactly, and `space` and `start` may join them for a tool that needs something in the game first. Use a page's block to show a call where the words round it explain it, or to check more than what the tool says.

The reference the Studio writes lists what the plugin opens to other plugins and shows each example beside its tool, and `cashel-studio plugin test` and `test_plugin` run every one on a small new game of its own, beside the files in `tests`, so one that no longer says what the tool does fails the tests. An example of a tool that runs as the plugin's own program is shown but never run. Every tool needs at least one example before the plugin can be published.
