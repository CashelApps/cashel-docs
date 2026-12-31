---
title: "Animation"
description: "These tools make and fit the clips characters move with."
part: "tools"
slug: "tools/animation"
order: 10
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Animation

These tools make and fit the clips characters move with. They keep what an object did in a playtest as a clip, fit a clip made for one model onto another, make a clip from a video of a person, or make a whole set of moves from one ask. Two of them explain why a character chose the move it played.

## `bake_game_animation`

*Keep a motion as a clip.*

Step 2: keeps what a 3D object did in a playtest run (its place and turn, tick by tick; also its appearance with `keep_looks`, and named model parts with `parts`) as a new keyframe clip, `animations/<name>.json`, so the motion plays with no script or physics behind it. Use it to turn a script's, a tween's or a falling body's motion into data. `from_second` and `to_second` pick the stretch, up to 7,200 ticks (two minutes at 60 ticks a second, one at 120); the clip keeps as few keys as it needs and reports how closely it plays back (within a millimetre and a tenth of a degree unless asked otherwise; `within_values` controls appearance components in their own units, 0.001 by default). `parts` names parts of the object's model, such as ["LeftArm", "Head"], on a starter model, a model made as code or the person's own imported model whose file is kept beside the game, and keeps what its clips and a bone script (`Bone.Transform`) did to them, so a script's bone moves become a clip that any model with those part names can play. A stretch begins at the first tick after `from_second`; start its clip on that tick to keep it in step. Play it with the object's `animation` setting or a script's LoadAnimation; while it plays it sets the object's place and turn, so take away what moved the object before (its script's moves and bone moves, its body) and playtest again. A clip of the same name is replaced. Otherwise it works like write_game_file.

What it changes: changes the person's own game, live and undoable.

Input:

- `check_only` (true or false): Only say what it would keep and write; change nothing.
- `from_second` (number): Where the motion starts, in seconds from the start of the run; 0 if absent.
- `game` (text, required): The game.
- `keep_looks` (true or false): Also keep its size, colour, opacity and light settings; false if absent.
- `name` (text, required): The new clip's name, which is also its file name (`animations/<name>.json`). A clip of the same name is replaced.
- `object` (text, required): The 3D object, by id, whose place and turn are kept.
- `parts` (list of text): Named parts of its model to keep, such as ["LeftArm", "Head"], with what its clips and a bone script (`Bone.Transform`) did to them. Empty if absent. The model can be a starter model, one made as code or the person's own imported model whose file is kept beside the game.
- `reason` (text, required): Why, in plain words, for the change feed.
- `run` (text): The playtest run to keep the motion of; the latest if absent.
- `to_second` (number): Where it ends, in seconds; the end of the run if absent. A clip keeps at most 7,200 ticks: two minutes at 60 ticks a second, one at 120.
- `within_degrees` (number): The most a turn may be out, in degrees; 0.1 if absent.
- `within_metres` (number): The most the clip may be out from what happened, in metres; 0.001 (a millimetre) if absent.
- `within_values` (number): The most any scale, colour, opacity or light intensity may differ, in its own units; 0.001 if absent. Colour and opacity run from 0 to 1.

## `fit_game_animation`

*Fit a clip to another model.*

Step 2: makes a keyframe clip made for one model (`from_model`, baked or written) work on another model (`to_model`) whose parts are named, posed or sized differently, as animation tools call retargeting, and writes it as a new clip, `animations/<name>.json`; the clip and both models' files stay as they are. `clip` may also be one of `from_model`'s own clips, such as a walk Meshy, Tripo or Mixamo made with a model: it is first kept as a keyframe clip, each moving part sampled at the clip's own keys in the model's own units, and `baked` in the answer says how far its topmost part travels (a walk's travel: make_motion_set's `brought` makes it walk in place at a speed), whether its ends meet (a loop), and what a clip can't carry (more than 64 moving parts; its shape keys). `loops` makes the new clip play round and round or once; a model's own clip plays once unless it says. Each part of the clip's model is matched to the other model's part of the same name, or of the same name's shape (case, `-`, `_`, `.`, spaces and a rig maker's prefix (`mixamorig:`, `CC_Base_`, `J_Bip_`) left out, `Left`/`L` and `Right`/`R` the same side), or of the same standard bone (`thigh_L` and `leftUpperLeg`; a video clip's `LeftLeg` is a thigh, Mixamo's a shin; Meshy's `Spine01` is Mixamo's `Spine1`; Tripo's and Character Creator's `Hip` is the hips and their `Pelvis` holds only the legs), and `parts` maps the rest by name, such as {"Arm": "arm-right"}, winning over both. A part two parts' names fit equally is never guessed. Every part the clip moves that has no match is listed with why, and left out. When the two models rest in clearly different poses, as a T-pose and an A-pose or arms hanging down do, `rest_pose` `match` (the usual) plays the clip as it played on its own model: an arm resting down is raised to a T-pose clip's T-pose, and small differences are the models' own shapes, which they keep; `own` keeps each model's own resting pose. A part the other model lacks turns its children with it. Moves from place to place are scaled by how long the parts are on each model (`positions`: `scaled`, or `root_only` to keep only the hips' moves). The clip keeps its timing, keyframes, easing, markers and the object's own moves; turns in degrees, or through a missing part, get more keyframes where they would be out by more than `within_degrees` (0.1 if absent). It reports how far out the worst part is, a few of its matches and the parts it turned to the clip's pose. Then, unless `contacts` is `plain`, each foot the clip plants on its own model stays planted on the other and each hand that held a rail or the other hand keeps holding it (`contacts` `keep`, the usual): the legs and arms are bent back onto those contacts, and the hips lowered if the legs can't reach; `contacts` in the answer says how many feet and hands were kept, how fast the planted feet slid before and after (m/s), how far the hips were lowered and how many keyframes couldn't reach. A clip already called `name` is replaced. Works on a starter model, a model made as code or the person's own imported model whose file is kept beside the game. open_focus_viewer `animation` on a model lists its parts and a clip's, and says when a clip names a part the model lacks. Otherwise it works like write_game_file.

What it changes: changes the person's own game, live and undoable.

Input:

- `check_only` (true or false): Only say how it would fit and what it would write; change nothing.
- `clip` (text, required): The keyframe clip to fit, by its name (`animations/<clip>.json`), or one of `from_model`'s own clips by its name, such as a walk a model maker made with the model: that is first kept as a keyframe clip, each moving part sampled at the clip's own keys. It stays as it is.
- `contacts` (one of several shapes): Whether planted feet and holding hands are pulled back onto their contacts after fitting: `keep` or `plain` (the fit alone). `keep` if absent.
- `from_model` (text, required): The model asset the clip was made for, by its id: the model whose part names and resting pose the clip's numbers are written for.
- `game` (text, required): The game.
- `loops` (true or false): Whether the new clip plays round and round (`true`, for a walk, a run or an idle) or once (`false`); as the clip it fits if absent, and a model's own clip plays once, as Unity and Godot import one; Unreal sets it where the clip is played.
- `name` (text, required): The new clip's name, which is also its file name (`animations/<name>.json`). It must differ from `clip`, in any case; a clip already called this is replaced.
- `parts` (object): Parts of `from_model` mapped to parts of `to_model` by name, such as {"Arm": "arm-right"}, for parts whose names don't match on their own. These win over matching by name.
- `positions` (one of several shapes): Which parts keep their moves from place to place: `scaled` (every part's, made bigger or smaller by the parts' lengths on the two models) or `root_only` (only the topmost part that moves, usually the hips). `scaled` if absent.
- `reason` (text, required): Why, in plain words, for the change feed.
- `rest_pose` (one of several shapes): Which resting pose the turns start from on `to_model`: `match` (where the two models rest in clearly different poses, the clip plays as it did on `from_model`, so a model resting arms down plays a T-pose model's clip as that model does) or `own` (each part turns from its own resting pose by the same turn). `match` if absent.
- `to_model` (text, required): The model asset to fit it to, by its id. Its file is never changed.
- `within_degrees` (number): The most a fitted part's turn may be out from the original's, in degrees; 0.1 if absent.

## `make_game_clip`

*Make a clip from a video.*

Makes a keyframe clip from a video the person brings of someone moving (a run, a vault, a dance, a fight move), and fits it to one of the game's characters: read the `clips from videos` guide first. On a rented computer, away from this device, the person's whole-body motion is read from the video, and the video is then deleted; the Studio turns the motion into a clip (`start` and `end` cut it, `looping` repeats it, `in_place` takes out the travel and says its speed, and it is turned to face the way the person travelled unless `keep_facing`) and fits it to `character` as fit_game_animation does, writing `animations/<name>.json`. It costs money (up to about a dollar), so it needs an open request: once the video is brought, a call whose plan doesn't yet name the clip, its video and its price has the Studio write that line into the plan itself, and the plan waits for the person's go-ahead; tell them the price, and call again once they say go ahead. A /goal or auto mode never says it for them. Without `from_motion` it always runs as a background job, so pressing Stop also stops the make. With no video brought in this chat, the answer says `needs_video` and a card asks the person for one: stop and tell them what to film. The motion is kept, so `from_motion` fits it again to another character, or cut another way, with nothing spent. Look at it with open_focus_viewer `animation` before saying it works.

What it changes: sends the person's video away from this device for a price put in the plan, where the motion in it is read and the video deleted, and writes the clip into the person's own game, live and undoable.

Input:

- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Keep building while it runs, leaving alone its own asset and any model it is made from. At most three jobs run at once in a chat.
- `character` (text, required): The character to fit it to: a model asset of the game with a skeleton or named parts, such as a person made as code or the person's own imported character.
- `end` (number): Seconds into the video to end it; its end if absent.
- `from_motion` (text): A motion made before (`motion-...`, from an earlier answer), to fit again to another character or with other `start`, `end`, `looping` or `in_place`, with nothing spent. Leave it out to make one from the video the person brought in this chat; with none, the answer says `needs_video` and the person is asked for one.
- `game` (text, required): The game.
- `in_place` (true or false): True to take out the hips' travel across the ground, as a game's walk or run needs (the game moves the character); the answer gives the speed it travelled at.
- `keep_facing` (true or false): True to keep the way the person faced the camera, rather than turning the clip to face the way they travelled (or faced).
- `looping` (true or false): True for a clip that repeats (a run, a walk, an idle): then cut it with `start` and `end` to whole strides, so it joins up.
- `name` (text, required): The new clip's name, which is also its file name (`animations/<name>.json`); a clip already called this is replaced. Name it for what a character does with it (`run`, `idle`, `vault`, `aim`) when it is that move.
- `parts` (object): The video motion's bone names mapped to the character's, such as {"LeftHand": "hand_l"}, for parts whose names don't match on their own, as in fit_game_animation.
- `reason` (text, required): Why, in plain words, for the change feed.
- `start` (number): Seconds into the video to start the clip; 0 if absent.

## `make_motion_set`

*Make a character's whole set of moves.*

Makes every clip a game's character moves with, as one set, from one ask, and writes them in one change: use it in place of making a character's clips one at a time. From `needs` (how fast it walks and runs, how fast it turns, whether it strafes, jumps, crouches, swims or climbs) it plans the takes the game needs: an idle, each gait's loop, starts, stops, turns on the spot, pivots, arcs, changes of gait, a jump, a fall and landings, plus crouching, swimming and climbing when asked. Every loop closes with no pop, and the takes blend in step with each other. It writes each take as the clip `<name>_<take>`, and the move graph `<name>` with its motion library, then checks the set across its speeds and turns as check_motion_library does and makes a few more takes where nothing fits. One style is laid on every take: words in `style`, the move maker's `numbers`, or one `example` clip. To change one take later, ask again with the same `name` and that take in `changed` (made another way) or `brought` (the person's clip in its place): the other takes come out as they were when the rest of the ask is the same, so repeat its style, numbers, example and earlier `changed` and `brought`, and never edit the set's clips one by one. `check_only` says which takes the game no longer has and how the set covers, writing nothing. `object` also points an object wearing the character at the move graph and the clips' roles. It needs an open request. It takes minutes, so run it with `background` and keep building: check_job says how far it has got. Works on any character the engine finds legs on, jointed or rigid, two legs or more. Look at a take with open_focus_viewer `animation` before saying it works.

What it changes: changes the person's own game, live and undoable.

Input:

- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Keep building while it runs, leaving alone its character and clips. At most three jobs run at once in a chat.
- `brought` (object): Clips the person brings, each in place of the take named, such as {"walk": "my_walk"}: cleaned like the rest.
- `changed` (object): Takes the move maker makes another way, by take name, such as {"run": {"kind": "run", "speed": 5.0}}: how one take is changed while every other comes out as it was.
- `character` (text, required): The character: a model asset of the game with legs to move, as a skeleton or as named parts.
- `check_only` (true or false): True to only check the set the game holds now, by `name`: which takes are missing and how it covers. Makes and writes nothing.
- `example` (one of several shapes): One clip of the character moving as the whole set should: every take is made in its style.
- `fill` (whole number): The most takes added to fill holes the check finds: 4 if absent, at most 12.
- `game` (text, required): The game.
- `name` (text, required): The set's name: 1 to 24 letters, digits, `-` or `_`. Each take's clip is `<name>_<take>` (`hero_walk`, `hero_walk_start`) and the move graph is `<name>`. Asking again with the same name makes the same set again.
- `needs` (object): How the game moves the character; each number not given is the usual one.
- `numbers` (object): The style in the move maker's own numbers, which win over words.
- `object` (text): An object of the game that wears `character`: when given, the same change sets its `animation` to the set's move graph and its `clip_roles` to the set's clips.
- `reason` (text, required): Why, in plain words, for the change feed.
- `style` (text): The style in words for every take, such as "tired" or "proud and bouncy"; the answer says which words set nothing.

## `check_motion_library`

*Check a motion library.*

Checks a move graph state's motion library (its `motion_matching`, in Unreal Pose Search's words) on a model, changing nothing: reads its clips from the model and the game's keyframe clips, works out from each clip's feet how fast it carries the character (metres a second) and turns it (degrees a second, left above 0), names in `problems` a moving clip whose feet never stand still long enough to say (blocky and cartoon legs that swing through the ground), to be given its `speed`, says which moments it lacks by its clips' tags (`idle`, `loop`, `start`, `stop`, `turn`), and drives the model round a trial course of starts, stops, turns on the spot both ways, a walking turn and a run at its looping clips' speeds, drawn by motion matching as the game shows it, saying how far a standing foot slid at worst and in all, beside the same drawn by its idle and looping clips blended by speed. It also gives the movement feel numbers (`acceleration`, `braking` and their smoothings) that match its start and stop clips, so the capsule moves as the feet do (guide: `movement feel`). A good library slides a third of a stride or less at worst and well under its clips. When the object playing the graph shows locomotion `warps` (the state's own `warps` winning), it drives the course again through them, measures a course of strafes and speed changes with them and without, and lists in `covers` what they cover so the library needs no clips for it. `library` checks one before it is saved; `model` picks the model, else the first object playing the graph's. A clip the model and game lack, or a bone the schema follows that the model lacks, is named. A library may hold tags of its own, tagged ranges, notifies, mirroring, more channels, a chooser of databases and tag queries (format 41): it also reports each clip's mirroring and database, each tag's moments, what each rule lets be searched, what can never be searched or played, what mirroring added and what a search costs a character a tick. Works on a starter model, a model made as code or the person's own imported model whose file is kept beside the game.

What it changes: reads the game.

Input:

- `game` (text, required): The game.
- `graph` (text, required): The move graph, by its id (`animations/<graph>.graph.json`).
- `library` (object): A library to check in place of the state's own, written as its `motion_matching` is ({"animations": [...], "schema"?: ..., "search"?: ...}, and since format 41 its own tags, tagged `ranges`, `notifies`, `mirror`, `curves`, more channels, a `chooser` of databases and `tag_queries`), to try one before saving it.
- `model` (text): The model to check it on, by its asset id; if absent, the model of the first object whose `animation` names the graph.
- `state` (text): The state drawn by motion matching, by name; the first one holding a library if absent.

## `inspect_motion_matching`

*See why motion matching picked a moment.*

Says why a motion-matched character played what it played (in Unreal's words, the Pose Search debugger), changing nothing: give `object` (its id or name) and a kept playtest `run` (the newest if absent), with `from_tick` and `to_tick` (a minute at most), and the run is played again from its start with that character posed as the game shows it, each search recorded: it picks what the game picks. The answer is a short table: searches and jumps a second; each clip's share of the time; the clips never picked; the pick's mean and worst cost by channel (`trajectory`, `facing`, and each bone's `position` and `velocity`) with the tick of the worst; the worst foot slide with its foot, ticks, the clip playing and the channel its pick cost most in; and the three searches that came closest to picking another moment, with the channel that decided each. Give `tick` for that tick's search in full: why it searched, the cost of playing on with its bias, the best few candidates' costs by channel, the rules in force and the path asked for beside the picked moment's. With no run, give `graph` (and `state`, `model` or a `library` to try) to read the same table round check_motion_library's trial course, `from_tick` and `to_tick` narrowing it. To see it, open the animation viewer on the object: its reading and overlay show the search at the playhead, drawn over the character as its motion matching posed it, and `mark` carries it into the chat; take_game_screenshot and film_game_shot take `motion_matching` to draw it over a picture or a film. Read the `motion matching` guide for how to read it and fix what it finds.

What it changes: reads the game.

Input:

- `from_tick` (whole number): The first tick to look at, of the run or the trial course; 0 if absent.
- `game` (text, required): The game.
- `graph` (text): With no run: the move graph whose state's library is driven round the trial course, as check_motion_library drives it.
- `library` (object): A library to drive in place of the state's own, written as its `motion_matching` is.
- `model` (text): The model to drive it on; the first object playing the graph's if absent.
- `object` (text): The character in the run, by its object id or name.
- `run` (text): A kept playtest run, by its id; the newest when `object` is given and this is absent.
- `state` (text): That graph's state; the first holding a library if absent.
- `tick` (whole number): One search in full: the newest at or before this tick, with every candidate's cost by channel.
- `to_tick` (whole number): The last tick to look at, of the run or the trial course; in a run at most a minute after `from_tick`, and the run's end or that minute if absent; round the trial course, its end if absent.
