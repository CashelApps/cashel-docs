---
title: "Sounds, voices and fonts"
description: "These tools make sound effects, loops and music from a description or a recipe, listen to a sound the game holds, and bring in sound projects."
part: "tools"
slug: "tools/sounds-voices-and-fonts"
order: 9
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Sounds, voices and fonts

These tools make sound effects, loops and music from a description or a recipe, listen to a sound the game holds, and bring in sound projects. They also give AI characters voices and add fonts for the game's screens. Use them whenever a game needs to be heard or read.

## `make_game_sound`

*Make a sound from code or words.*

Makes a sound effect, a background loop or music, 0.1 to 120 seconds long. With `recipe` it is written as code: a Python recipe that builds the samples with numpy and cashel.sound (square, sawtooth, chirp, noise, adsr, butter, lfilter, delay, reverb, bitcrush, mix, note) and ends with cashel.sound.keep(samples, rate=44100, looped=False) (guide `python sound` gives each block's exact arguments, such as butter(N, Wn, btype, fs), which takes no `order`), run sealed off in a moment, the same file on every computer, needing no download; the recipe decides the length and the loop, so leave out `seconds` and `looped`, and `seed` seeds numpy's random numbers. Without `recipe` it asks this computer's sound maker in plain words, for a loop with `looped`. It runs on this device, and the file it makes passes the same checks as every sound a game plays. You hear it in its answer: its facts (length, how loud, quiet at either end, how big the jump where a loop joins), its loudness, pitch and brightness over time with its spectrogram as a picture, anything worth a look (clipping, clicks, a pitch going the other way, a harsh top: most energy over 6 kHz, so low-pass it), and the `set_asset` edit that adds it to the game, kept beside the game with what was asked for, the maker, its version and its licence. Made sounds never go into training data. Ask again with other words or another `seed` until it fits; listen_to_game_sound hears any sound the game already holds, the person's own too. With `live` and `inputs` (a recipe ending cashel.sound.live(patch)) it plays live, following inputs the game sets, such as a car's rpm and load or the wind; guide `python sound`. Use it for sounds a game needs that its settings can't make, such as rain, crowds, creaks or music. Each run has three minutes and a share of this computer's memory; `run_seconds` gives a longer run, past 13 minutes only with `background`.

What it changes: runs a sound recipe in a locked sandbox on this device, or asks its sound maker for a sound, and keeps the file beside the game; the game changes only when an edit adds it.

Input:

- `asset` (text, required): The id the sound gets in the game, such as `rain`. The `set_asset` edit this returns adds it under this id, so making it again under the same id replaces it. For a sound the game has no file for yet, give that sound's id: it is silent until it is made, then whatever plays it is heard.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Keep building while it runs, leaving alone its own asset and any model it is made from. At most three jobs run at once in a chat.
- `description` (text, required): What it should sound like, in plain words, as you would describe it to a sound designer: "steady rain on a tin roof, no thunder" or "a heavy wooden door creaking open slowly". At most 400 characters. With `recipe`, what the recipe's sound is, for the game's record.
- `game` (text, required): The game it is for.
- `inputs` (list of text): With `live`, the inputs its patch must name, such as ["rpm", "load"], checked against the patch the recipe made.
- `language` (text): What `recipe` is written in: `python`, the only language sounds are written in. Python if absent.
- `live` (true or false): Whether it plays live in the game, following inputs the game sets: then the recipe ends with `cashel.sound.live(patch)` instead of keep, and an engine rises with its car's `rpm` and `load`, wind with the `wind` and `gust` where the player hears it. Needs `recipe`.
- `looped` (true or false): Whether it repeats without a seam, for a background loop such as rain, wind or a crowd. Left out with `recipe`: say it in cashel.sound.keep(samples, looped=True).
- `music` (true or false): Whether it is music rather than a sound effect.
- `name` (text): The name people see, such as "Rain on the roof"; the id if absent.
- `recipe` (text): The sound written as code: a Python recipe that builds the samples with numpy and cashel.sound and ends with `cashel.sound.keep(samples, rate=44100)`. At most 1 MiB. Needs no sound maker; the sounds guide says which sounds to write this way.
- `run_seconds` (whole number): With `recipe`, this run's time limit in seconds; 180 when left out. Give more only after a run was stopped at its time limit and its recipe has no loop that never ends. The most depends on this computer; a refusal names it. Past 780 seconds only with `background`, as a call waited on ends at 15 minutes.
- `seconds` (number): How long it plays, in seconds, from 0.1 to 120. Needed for the sound maker; left out with `recipe`, whose samples decide it.
- `seed` (whole number): The seed; 0 if absent. The same description and seed ask for the same take, and another seed for another. With `recipe`, the seed numpy's and Python's random numbers start from.

## `listen_to_game_sound`

*Listen to a sound.*

Hears a sound the game holds, the person's own too, as make_game_sound's answer hears what it made: how loud it is over time (dB of full scale), how its pitch moves (in hertz and notes; none for noise), where its energy sits (deep, warm, bright or hissy), and the same in parts, with its spectrogram as a picture (time across, pitch up on a log scale, brighter where louder). `worth_a_look` names what sounds wrong: clipping, a click where a loop joins or where it stops, a pitch moving the way it may not have been asked to, a harsh top, an offset, a long silent tail. `looped` hears it as a loop. It reads the file beside the game on this device and changes nothing.

What it changes: reads the game.

Input:

- `asset` (text, required): The sound's asset id in that game, such as `rain`.
- `game` (text, required): The game or sound project that holds it.
- `looped` (true or false): Whether to hear it as a loop, so the answer says how far it jumps where its end meets its start. A made sound's own record decides if absent; a sound the person brought is heard once through.

## `import_sound_project`

*Bring a sound project over.*

Brings a sound project the person made in FMOD Studio or Wwise, or a folder of their sound files, into the game as its own sound events, and says plainly what came over, what changed and what was left. Give FMOD's exported GUIDs.txt (File, Export GUIDs) or Wwise's SoundbanksInfo.json with its text, and the sound files by name; only those public files are read, never a tool's project or its source, and set `own` only when the person says they made it or may change it. Each event becomes a sound event that picks at random among the game's sounds of its name (the files it plays, or its own name numbered: footstep_1, footstep_2), never one twice running; a switch its sounds are named by (grass, stone) becomes a dial read from shared state; a bus plays it in the sound group of its name. Add the sounds first (with those ids), then apply the `set_sound_event` edits in `add` inside a request. `report` lists every piece as moved, changed or left, each with what to do; tell the person what was left. It changes nothing itself. Read and change events after with the sound_events/\<id>.json files; guide `sound events`.

What it changes: reads the game.

Input:

- `files` (list of object, required): The project's files: FMOD Studio's exported `GUIDs.txt` or Wwise's `SoundbanksInfo.json`, each with its text, and its sound files by name alone (their text left out).
- `from` (whole number): The first event to hand back, from 0: a big project's answer holds as many events as fit and says where the next page starts.
- `game` (text, required): The open game, which holds the project's sounds.
- `own` (true or false, required): That the person said they made the project or may change it. A project bought from a store usually may not be brought over by its buyer.

## `voice_ai_characters`

*Give AI characters voices.*

Gives up to 16 of the game's AI characters a voice each and voices the lines their builder approved, in one call. For each `character` (an AI character's id) say how it sounds in plain words in `described`, as you would to a casting director: "an old Irish farmer, a gruff man, slow", "a warm woman who keeps the shop", "a cheeky young lad, quick to talk". Say man or woman, an accent (British stands in for Irish, Scottish and Welsh; American) and what the voice is like (old, young, deep, gruff, soft, warm, bright, lively, calm, clear, jolly; slow or quick sets its pace). It picks a mix of the voice maker's own voices that fits, unlike every other character's in the game, so a village's people never share a voice; or give `mix` yourself from `voices` in its answer ({"\<a voice>": 70, "\<another>": 30}) and `speed` (50 to 200 percent). Then every line in each character's talk.say is said in its voice on this computer and kept beside the game as a sound marked as made by AI, so the game plays it on every machine with no model, and the voice's `lines` maps each line to its sound; a line that fills in {name}, or is over 400 characters, is said live in play instead where the game allows (talk.voice `live`, the world's `ai_detail_voice`), never in a game for children. A character keeps its voice and the sounds already made for it unless you give a new `described`, `mix` or `speed`; call it again after changing talk.say to voice the new lines. It writes the voices and sounds into the game as one undoable change, through your request, which names the `ai` part in `affects.parts` and the characters' objects in `affects.objects`; without them the change is held for the person and `written` is false. Listen to a line with listen_to_game_sound on its asset. It sends nothing anywhere and costs nothing. Without a voice maker on this computer it still gives the voices, and their lines are said live or by the browser where the game allows.

What it changes: changes the person's own game, live and undoable.

Input:

- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Keep building while it runs, leaving alone the characters it voices: one changed meanwhile keeps what it says now, and no voice is written. At most three jobs run at once in a chat.
- `characters` (list of object, required): The characters to voice, 1 to 16.
- `game` (text, required): The game.
- `lines` (true or false): Whether to voice each character's approved lines (its talk.say). True if absent; false only gives the voices.
- `reason` (text): Why, for the change it writes; "Give the characters voices" if absent.

## `find_game_fonts`

*Find fonts for the game.*

Searches the open-licence font library, over 1,800 families under the SIL Open Font Licence, by `words` for their names and feel, narrowed by `category` and `italic`, and lists the fonts the game already holds with the screens that use each, and `wanted`: the families its screens name in `font-family` that no font of the game holds, which draw in a fallback font until one is added. Choose families that suit the game's style, a display face for titles and a plain one for small text, and add each with add_game_font, or draw one there. It reads only the library's own list and changes nothing.

What it changes: reads the game.

Input:

- `category` (text): Only this kind: `sans`, `serif`, `display`, `handwriting`, `monospace` or `pixel`.
- `game` (text, required): The open game.
- `italic` (true or false): Only families that have an italic.
- `limit` (whole number): The most families, from 1 to 40; 20 if absent.
- `words` (text): Words to look for in the families' names and feel, such as `pixel playful` or `condensed sport`; every family if absent.

## `add_game_font`

*Add a font to the game.*

Inside a started request, adds a font to the game for its screens, as one change in the change feed the person can undo. Give `family` to add a family from the open-licence library by its name: its regular and bold, upright and italic where it has them, are fetched only from the address the library pins, each checked for its size, fingerprint and as a font, and kept beside the game with the family's licence text. Or give `description` to draw a pixel or display font yourself, compiled through the made-font check. Then name the family in screens/theme.css with `font-family` and run read_game screens `check`. A font's record is the Studio's to write: never set a font's `set_asset` yourself. Fetching sends nothing of the game's. The person can also add a font in the Studio's Screens tab, or import their own.

What it changes: fetches a library font from the font library's one pinned address, sending nothing of the game's, or compiles one drawn, checks it and keeps it beside the game; changes the person's own game, live and undoable.

Input:

- `description` (text): A font you draw, as a made-font description: `font "Name"` first (the name screens give `font-family`), then `grid <w> <h>`, then each character as `glyph <c>` followed by its pixel rows of `#` and `.` from the top down, each exactly the grid's width, or by `path` outlines on the grid (M, L, Q and Z, y down). At most 256 KiB.
- `family` (text): A family from the open-licence library by its name, as find_game_fonts lists it, such as `Press Start 2P`.
- `game` (text, required): The open game.
- `reason` (text): Why the request needs it, for the change feed: one plain line of at most 2000 characters; "Add the font \<name>" if absent.
