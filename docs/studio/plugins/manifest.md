---
title: "cashel-plugin.json"
description: "Every Cashel plugin is a folder with a cashel-plugin.json file that says what the plugin adds and what it may reach."
part: "plugins"
slug: "plugins/manifest"
order: 1
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# cashel-plugin.json

Every Cashel plugin is a folder with a cashel-plugin.json file that says what the plugin adds and what it may reach. The Studio reads this file before any of the plugin's code runs, and refuses a file with a problem, naming the key to fix. This page lists every key in the file.

Every Cashel plugin is one folder with a `cashel-plugin.json` in it, and so is every other add-on: a pack of assets, textures, materials, sounds, animations, shaders or effects, or a template, which says so in `category` (below). The Studio reads this file before any of the plugin's code runs, shows everything the plugin adds and reaches from it, and refuses a file with a problem, naming the key and what to change. `cashel-studio plugin new` makes one, `cashel-studio plugin check` checks the folder and `cashel-studio plugin pack` packs it into a `.cashelplugin` file. Editors complete and check the file with `cashel-plugin.schema.json` when the file names it as its `$schema`.

This is layout 1 of the file. Keys are only ever added: a plugin made for an older Studio keeps working, and one that needs a newer Studio says so in `needs`. A key this Studio doesn't know is refused rather than skipped, so a slip never drops a part quietly. Paths are from the plugin's folder, with `/` between folders, and every file they name must be in the folder.

A plugin also keeps the shared layout other assistant apps read when it has know-how or connectors: `.claude-plugin/plugin.json`, a `skills/` folder and `.mcp.json` beside this file, and the Studio reads those too.

A pack also holds Cashel's notice and `cashel-plugin-files.json`, the list of every other file in it with its size and hash, which `cashel-studio plugin pack` writes. A plugin from the Marketplace carries Cashel's seal over that list too, `seal.json`, which only Cashel puts in a plugin its review desk approved: the Studio refuses it whole when any file differs from the list, and `cashel-studio plugin check --for-review` shows what the review desk reads. So name none of your own files `cashel-plugin-files.json` or `seal.json`.

## The keys

| Key | Value | Needed | What it is |
|---|---|---|---|
| `format` | a whole number | no | The layout of this file. Leave it out, or write 1. |
| `id` | an id, `maker.plugin`, at most 64 characters | yes | The plugin's id, never changed once shared: the maker's name, a dot and the plugin's name, in lowercase letters, digits and dashes, such as `riverworks.river-tools`. A Unity package's name, such as `com.maker.tool`, is one too. |
| `name` | text, at most 64 characters | yes | Its name, as people see it, with no tick in it. |
| `version` | a version, `1.2.0`, at most 64 characters | yes | Its version, `MAJOR.MINOR.PATCH`, such as `1.2.0`. |
| `maker` | text, at most 80 characters | yes | Who made it, with no tick in it and not the word verified. For a plugin from the Marketplace whose maker Cashel has checked, the Studio shows their checked name and a tick in its place. |
| `licence` | text, at most 80 characters | yes | The licence the maker gives for their own work in the plugin, such as `MIT` or `Proprietary`. It covers the maker's own work only, never Cashel's engine or Studio, which a plugin may not contain or copy (the licence's section 4A.2). |
| `ported_from` | an object (below) | no | The open-source work this plugin is a port of. A game that takes its parts shows the original's makers, its copyright lines and its licence's words on its credits screen, and nobody building the game can take them out. The folder also keeps the original's licence files in `licences/`, and a `PORTED.md` that says what changed. |
| `description` | text, at most 500 characters | no | What it is for, in a sentence or two. |
| `brand` | an object (below) | no | Its own logo, drawn beside its name wherever the Studio names it: the head of its popup, the Plugins list, its tool buttons and Customize. With none, the Studio draws a tile with the first letter of its name. The Studio draws the rest of the head, and the maker's verified picture comes from the Marketplace, never from here. |
| `asset_sources` | an object of names, each `ai`, `seller_ai`, `seller_hand`, `partly`, at most 512 | no | AI use by file, keyed by its lowercase SHA-256. The maker's own statement never earns a verified badge. |
| `category` | `plugin`, `assets`, `textures`, `materials`, `audio`, `animations`, `shaders`, `effects`, `template` | no | What sort of add-on it is, which sets what it may hold: leave it out for a plugin. "Add-ons of every category" says what each may hold. |
| `needs` | an object (below) | no | The lowest versions it needs. The Studio refuses one it can't run and says which version it wants. |
| `skill` | a folder's path in the folder | no | The plugin's own skill: a folder with a SKILL.md that teaches the assistant how and when to use it. |
| `docs` | a folder's path in the folder | no | The plugin's docs, for people and the assistant: a folder of Markdown pages with an `index.md`, a `changes.md` with an entry for each version, and a page for each popup page. Fenced `cashel-call` blocks in them are examples that `test_plugin` runs. The Studio writes the folder's reference page there (`<docs>/REFERENCE.md`) from the plugin's files, so never edit it. Plugins on this computer only get warnings; publishing to the Marketplace needs them. |
| `reaches` | an object (below) | no | What it reaches, each with one line saying why. It is shown before the plugin is added, and a boxed part can do nothing that isn't listed. |
| `game_parts` | a list of objects (below), at most 256 | no | What it puts in a game that uses it. |
| `studio_parts` | a list of objects (below), at most 256 | no | What it adds to the Studio. |
| `services` | an object of names, each an object (below), at most 8 | no | Its service parts: outside services, such as stats, crash reports, live settings, lobbies or achievements, that a game using the plugin calls from its own server only, never from a player's computer, with the builder's keys kept in the server's settings. Each is named as the game calls it: a lowercase letter, then lowercase letters, digits and `-`, at most 24 characters. The game's page says what each tool sends and to whom, and nothing else can be sent. Never ads, shops, or a talking character's voice or chat. |
| `program` | an object (below) | no | The plugin's own program, when a Studio part is `free`: how to start it. It serves each free part as a tool over MCP, by the part's id, and runs only after a warning and the person's yes. |
| `tune` | a list of objects (below), at most 64 | no | Its settings that change speed or looks, which the assistant measures on and off. |
| `provides` | an object of names, each an object (below), at most 16 | no | The contracts it provides to other plugins, by name: lowercase letters and digits, starting with a letter, such as `weather` or `inventory`. Each lists the events its game parts raise and the functions its module answers, so other plugins' parts can use them without knowing this plugin. |
| `uses` | an object of names, each an object (below), at most 16 | no | The contracts of other plugins it uses, by name, each with the version it was written for and whether it can do without it. |
| `library` | a list of a file's or a folder's path in the folder, at most 64 | no | The files and folders it brings to a game: models, pictures, skies, sounds, videos and fonts, with licence and read-me files beside them. Each comes into a game through the Studio's importer when the person brings the add-on into that game (`cashel-studio addon add <game> <add-on>`), keeping the add-on's `maker` and `licence`, and is kept with that game. A folder brings every file in it. |
| `template` | an object (below) | no | A template's game: using the add-on starts a new game from it. Only a `template` names one, and it must. |

### `ported_from`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `repo` | text, at most 512 characters | yes | The original's public address, such as `https://github.com/maker/tool`. |
| `commit` | text, at most 40 characters | yes | The exact commit ported: 40 lower-case hex digits. |
| `licence` | text, at most 20 characters | yes | The original's licence: `MIT`, `BSD-2-Clause`, `BSD-3-Clause`, `CC0-1.0` or `Unlicense`. |
| `authors` | text, at most 200 characters | yes | Who made the original, as they name themselves. |
| `copyright` | a list of text, at most 200 characters, at most 8 | no | The original's copyright lines, word for word from its licence file. `MIT` and the `BSD` licences need them. |

### `brand`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `logo` | a path to a .png or .webp file | yes | Its logo: a square PNG or WebP picture of 64 to 1,024 pixels a side and at most 512 KiB, that doesn't move. The Studio draws it at about 20 to 40 pixels. |
| `logo_dark` | a path to a .png or .webp file | no | The logo a dark look draws instead, held to the same limits. Leave it out when one logo reads on both. |

### `needs`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `engines` | an object of names, each a version, `1.2.0`, at most 64 characters, at most 32 | no | The engines whose games it works in, each with the lowest version you tested: `cashel`, `three`, `babylonjs`, `godot` and the others the Studio connects. A game made with an older one is refused when the Studio knows its version. A plugin of Studio parts that keep to what every engine has, and of its own kinds of data, can say `any` at 0.0.0 on its own; the check names a part that needs more. Without this key it works in Cashel games. |
| `studio_tools` | a whole number | no | The lowest version of the Studio's tools the plugin calls. Leave it out when it calls none. |
| `sockets` | a whole number | no | The lowest version of the list of sockets it plugs into. Leave it out when it plugs into none. |
| `script_api` | a whole number | no | The lowest version of the game script API its code is written against. Leave it out when it has no game or boxed code. |

### `reaches`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `reads_game` | one line saying why, or `null` | no | Why it reads the open game. |
| `changes_game` | one line saying why, or `null` | no | Why it changes the open game. |
| `makes_assets` | one line saying why, or `null` | no | Why it makes models, pictures, sounds or other assets. |
| `plays_tests` | one line saying why, or `null` | no | Why it plays the game or runs its tests. |
| `reads_play` | one line saying why, or `null` | no | Why its panels, tools and drawings read what its behaviours report while the person plays the game: the events of the contracts it `provides` or `uses`, and nothing else of the game being played. |
| `tells_play` | one line saying why, or `null` | no | Why its tools raise its own events in the game the person is playing: those of the contracts it `provides` marked `from_studio`. What one does is up to the behaviours that hear it. The saved game never changes, and playing again from the start takes it back. |
| `picks_files` | one line saying why, or `null` | no | Why it asks the person to pick files on their computer. |
| `offers_files` | one line saying why, or `null` | no | Why it offers the person files to save on their computer. The Studio shows each one with a Save button, and it goes on their computer only when the person presses that and picks where. One nobody saves waits in the Studio for a day at most. |
| `teaches_brains` | one line saying why, or `null` | no | Why it teaches the game's brains (a `trainer` Studio part). Its trainer is given the brain being taught, its senses, scores and lessons, plays those lessons on the Studio's own course, and hands back a brain the Studio checks before the game takes it. |
| `reads_recordings` | one line saying why, or `null` | no | Why its trainer reads the recordings of play the person made for the brain it teaches. Without it the trainer is never given one. |
| `program` | one line saying why, or `null` | no | Why it runs a program of its own beside the Studio (a `free` Studio part). Such a program can reach the person's files and the internet, and runs only after a warning and their yes. |
| `connectors` | an object of names, each one line saying why, or `null`, at most 32 | no | Each connector it calls, by its name, with why. |
| `sites` | an object of names, each one line saying why, or `null`, at most 16 | no | Each web site its links may open, by its exact host such as `docs.example.com`, with why. A link opens in the person's own browser, only after the Studio shows them the whole address and they say yes. The plugin itself never reads anything from it. |
| `offline_only` | one line saying why, or `null` | no | Why it needs the game to play alone only, never online (the world's `offline_only`). Adding it to a game that can still be played online asks the person on the same card whether to turn that on; if they say no, the plugin stays off. A plugin never turns it on itself. |
| `microphone` | one line saying why, or `null` | no | Why its game parts hear the player's microphone (`game.live_input`): how loud they are, the note they make and how deep or bright the sound is, never the sound itself. Needs `offline_only` too. Switching the plugin on for a game that doesn't listen yet asks the person first, and each player is asked before the microphone opens. |
| `webcam` | one line saying why, or `null` | no | Why its game parts see the player's webcam: how much moves in front of it, where, and how bright it is, never the picture. Needs `offline_only` too, and asks as `microphone` does. |
| `motion` | one line saying why, or `null` | no | Why its game parts feel how the player tilts and shakes their device (the live input `tilt`). Needs `offline_only` too, and asks as `microphone` does. |
| `clock` | one line saying why, or `null` | no | Why its game parts read the player's own date and time. Needs `offline_only` too. Switching the plugin on asks the person; players aren't asked. |
| `apps` | one line saying why, or `null` | no | Why it opens other programs on the person's computer (a `bridge` Studio part), such as Blender, and runs its own scripts in them, or opens an app with no scripts, such as MagicaVoxel, on the file it sends there. Those programs can do anything the person can, so they open only after a warning and the person's yes. |

### `game_parts[]`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `engine` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | no | The engine id for this reference version, as listed in needs.engines. A `data_kind` names none, since its one file is the kind in every engine. |
| `variants` | an object of names, each a path to a .js or .mjs or .ts or .gd or .gdshader or .glsl or .wgsl or .tscn file, at most 32 | no | Other engines' source files for this part, keyed by engine id. |
| `recipe` | an object (below) | no | Instructions and a saved test for an engine with no version yet. |
| `kind` | `behaviour`, `module`, `shader`, `compute`, `particles`, `trail`, `beam`, `screen`, `clip`, `move_graph`, `network`, `dialogue`, `reactions`, `lore`, `world_maker`, `data_kind` | yes | What sort of game file it is. |
| `id` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | yes | Its id, unique among the plugin's game parts: what a game names it by. |
| `about` | text, at most 300 characters | no | What it does, in a sentence. |
| `declaration` | a path to a .json file | no | A `behaviour`'s declaration: its settings with their names, ranges and defaults. |
| `code` | a path to a .luau or .ts or .wasm or .js or .mjs or .gd file | no | A behaviour or module's code. Cashel accepts Luau, AssemblyScript or WebAssembly. Outside engines take source only. |
| `file` | a file's path in the folder | no | Every other kind's file: a `world_maker`'s is its script, in Luau, AssemblyScript or WebAssembly, and a `data_kind`'s is the JSON file that says what each asset of the kind holds. |

### `game_parts[].recipe`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `about` | text, at most 2048 characters | yes | What the reference part does, in plain words. |
| `test` | a path to a .json file | yes | The saved test a port must pass before use. |

### `studio_parts[]`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `kind` | `tool`, `panel`, `tab`, `drawing`, `viewer`, `check`, `maker`, `importer`, `import_rule`, `settings`, `details`, `publish_step`, `cards`, `trainer`, `chat`, `data_step`, `bridge` | yes | What sort of Studio part it is. |
| `id` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | yes | Its id, unique among the plugin's Studio parts. A tool's id is the name the assistant calls it by. |
| `runs` | `boxed`, `free`, `bridge` | no | `boxed` (the default) runs its code in the safety box; `free` is the plugin's own program, which needs `reaches.program`; `bridge` is a tool whose `script` runs in the program a `bridge` part opens, or that only opens an app with no scripts on the object's file, which needs `reaches.apps`. |
| `code` | a path to a .luau or .ts or .wasm file | no | A boxed part's code, in Luau, AssemblyScript or WebAssembly. |
| `description` | text, at most 1000 characters | no | What a tool does, for the person and the assistant alike. |
| `input` | a path to a .json file | no | A tool's input, as a JSON Schema file. |
| `socket` | a socket's name, such as `tab.objects`, at most 64 characters | no | Where it plugs in, such as `tab.objects` or `tab.own`, or a place another plugin opened, as `contract.<contract>.<place>`. |
| `label` | text, at most 40 characters | no | The words the person sees on it: a tab's name, a panel's heading. |
| `icon` | text, at most 40 characters | no | For a panel over the running game (`game.play`): one of the Studio's icons for the button that opens it, such as `swords`. A plug when you leave it out. |
| `key` | text, at most 20 characters | no | For a panel over the running game (`game.play`): a shortcut that opens and closes it, written as a face's is. While the game has the keyboard only one with `Mod` reaches it, such as `Mod+Shift+E`. |
| `faces` | a list of objects (below), at most 16 | no | Where a tool shows as a button, menu entry, key or brush. |
| `controls` | a path to a .json file | no | A panel drawn as a list of controls. |
| `screen` | a path to a .html file | no | A panel drawn as a game screen. |
| `page` | a path to a .html file | no | A popup panel drawn as the plugin's own web page, in a folder of its own such as `ui/flow/index.html`: the desktop Studio shows the page sealed off, with only that folder's files, and it reaches the Studio only through the page bridge. |
| `stage` | a path to a .json file | no | A panel drawn as a stage: one of the Studio's own Focus viewers on the game, which the person orbits and plays, showing a boxed tool's try-out on a copy of the game beside the game as it is when it names one. A `viewer` part in `viewers` names one too: the viewer of its own shows it. |
| `ui` | a path to a .json file | no | A panel drawn with Astryx parts, in any of the Studio's themes, laid out as a JSON tree. |
| `timeline` | a path to a .json file | no | A panel drawn as a timeline: tracks of clips, keys and curves under a play head, which the person and the assistant change a step at a time. On a `cards` part, the kinds of track it adds to another plugin's timeline. |
| `curve` | a path to a .json file | no | A panel drawn as a curve of points with handles, which the person drags and the assistant changes a step at a time. |
| `canvas` | a path to a .json file | no | A panel drawn as a tile canvas, a grid or a free surface in layers, painted with the plugin's tiles or the game's pictures. |
| `table` | a path to a .json file | no | A panel drawn as a table of rows the person sorts, filters and edits in place. |
| `tree` | a path to a .json file | no | A panel drawn as a tree of items the person opens, moves and edits in place. |
| `log` | a path to a .json file | no | A panel drawn as a growing log of lines with levels, which the person filters. |
| `graph` | a path to a .json file | no | A panel drawn as a node graph: the kinds of node the plugin offers (their ports, the types that may join and the settings shown on each node), which the person and the assistant build into graphs the plugin's own tool turns into what the game runs. On a `cards` part, the kinds of node it adds to another plugin's graph. |
| `adapter` | a path to a .json file | no | A `bridge`'s adapter: which program it opens, where that is usually installed, how to start it for a job or for the person, and the files it takes and gives back. An app with no scripts names no `script` and is only opened on the object's file. |
| `bridge` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | no | A bridge tool's `bridge` part, by its id. Leave it out when the plugin has one bridge. |
| `script` | a file's path in the folder | no | A bridge tool's job script, in the language its program runs, such as Python for Blender or Lua for Aseprite: its ending is the adapter's `script`. Leave it out for a tool of an app with no scripts, which only opens the app on the object's file. |
| `app` | `job`, `open`, `running` | no | How a bridge tool uses its program: `job` (the default) runs it hidden, does the job and stops it; `open` opens it for the person, and every save there brings the work back into the game; `running` reads from the copy the person has open and changes nothing in it but what is selected, for an app with a scripting pipe such as Audacity. |
| `accepts` | a list of text, at most 16 characters, at most 16 | no | The kinds of file an `importer` takes, by their endings, such as `[".csv", ".ldtk"]`. A panel's `FileInput` part names the importer, and the Studio's own file picker then offers those kinds. A file with one of them also comes to the importer when the person drops it on the game or picks it with Import, and when the assistant brings it in. An ending the Studio reads itself is refused: write an `import_rule` for those files instead. |
| `covers` | an object (below) | no | Which files an `import_rule` covers. |
| `sets` | an object (below) | no | The Studio's own import settings an `import_rule` changes for the files it covers. A control with the same key in its `controls` lets the person change one. |
| `for` | `game`, `me` | no | Whose a `settings` part's choices are: `game` for the open game's own, or `me` for the person's, the same in every game on their computer. Never a key or password: a tool reaches a service with the person's sign-in through `reaches.sites`. |
| `behaviour` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | no | Which of the plugin's own behaviours a `details` part draws the settings of: the id of a `behaviour` game part. |
| `teaches` | a list of `driver`, `walker`, `fighter`, `script`, `creature`, at most 5 | no | The kinds of brain a `trainer` teaches: `driver`, `walker`, `fighter`, `creature` and `script`, for a brain of the game's own making. The Studio offers it for a brain of one of these kinds. |
| `starts` | a path to a .md file | no | A `chat` part's welcome: a short Markdown file the person reads in the chat before they type, such as what to ask for first. The Studio shows it as your words and never sends it as the person's. |
| `tools` | a list of text, at most 64 characters, at most 64 | no | What a `chat` part's assistant may call: the plugin's own tools, by their parts' ids, and the Studio's, by name, such as `["carve_river", "apply_game_edits"]`. Leave it out for every tool of the plugin. The Studio's tools that only read the game are always there, and the person can let the chat use everything with a switch at its head. |
| `prompts` | a list of text, at most 80 characters, at most 5 | no | A `chat` part's starter prompts: three to five short requests, such as `Add a river from the hills to the lake`, shown as buttons while the chat is empty. A press puts the words in the message box for the person to change or send. They are never sent by themselves. |
| `examples` | a list of objects (below), at most 8 | no | Calls of a `tool` or a `maker`, each an input and what it answers. The assistant reads them beside the tool's description, the plugin's docs show them, and `cashel-studio plugin test` runs each one. |
| `data` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | no | Which of the plugin's own kinds of data a part is for: the id of a `data_kind` game part. A `details` part draws the fields of each asset of it, a panel on the socket `data.editor` opens with one, and a `data_step` moves those made with an older version on. |
| `on` | a list of objects (below), at most 16 | no | What makes a boxed `tool` run by itself, such as `[{ "event": "object_added", "names": ["*door*"] }]`. It stays off until the person switches it on for a game. Everything one step did arrives as one call, and what the tool changes joins that step, so one Undo takes back both. |
| `only_reads` | `true` or `false` | no | For a tool with `on`: it never changes the game, whatever the plugin's other tools do. It then also hears an undo and a redo, may wait for a playtest, and its answers can fill a panel. |

### `studio_parts[].faces[]`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `socket` | a socket's name, such as `tab.objects`, at most 64 characters | yes | Where the person meets the tool: a socket that takes tools' faces, such as `tab.objects.item` or `palette`. |
| `label` | text, at most 40 characters | no | The words on its button or menu entry. |
| `pointer` | `click`, `drag`, `path`, `paint` | no | For a tool on the game window's tool strip (`game.tools`): how it takes the pointer, which makes it a pointer tool. |
| `on` | `ground`, `objects` | no | For a pointer tool: what it works on, the ground under the pointer (the default) or the objects drawn. |
| `preview` | `true` or `false` | no | For a pointer tool: run the tool as a try-out while the person drags, showing the drawings it answers before they let go. |
| `key` | text, at most 20 characters | no | A shortcut that runs it while its button is on show, such as `R`, `Shift+R` or `Mod+Shift+U`, where `Mod` is ⌘ on a Mac and Ctrl elsewhere. One letter, digit or function key. The Studio's own keys and the computer's are refused, it never runs while the person types, and they can change it. |
| `icon` | text, at most 40 characters | no | One of the Studio's icons for its button, such as `swords` or `palette`, by the names in ASTRYX-KIT.md. A plug when you leave it out. |
| `behaviour` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | no | For an entry on an object's right click: which of the plugin's own behaviours the object needs for the entry to show, by the id of a `behaviour` game part. The label may then name one of its settings in braces, as `Open {weapon}`, which shows what the object has there. |

### `studio_parts[].covers`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `files` | a list of `picture`, `model`, `sound`, at most 3 | yes | The kinds of file it covers, of those the Studio reads: `picture`, `model` and `sound`. |
| `folders` | a list of text, at most 60 characters, at most 16 | no | Only files that came from a folder of one of these names, at any depth, such as `["sprites"]`. `*` stands for any letters. |
| `names` | a list of text, at most 60 characters, at most 16 | no | Only files whose name, without its ending, is one of these, such as `["*_sheet", "tile_*"]`. `*` stands for any letters. |
| `over_kb` | a whole number | no | Only files larger than this many kilobytes. |
| `under_kb` | a whole number | no | Only files smaller than this many kilobytes. |

### `studio_parts[].sets`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `most` | a whole number from 1 to 2048 | no | The most a picture, or each of a model's pictures, is kept on its longer side, in pixels. |
| `exact` | `true` or `false` | no | Whether a published build keeps the pictures exactly as the game has them, as pixel art and writing need. |
| `as_is` | `true` or `false` | no | Whether the file is kept exactly as it came in. Not with `most`. |
| `music` | `true` or `false` | no | Whether a sound comes in as music: in stereo, and using less memory when it is long. |

### `studio_parts[].examples[]`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `input` | an object | yes | What the tool is given, as its input schema says, such as `{ "width": 4 }`. `{}` for a tool that takes nothing. |
| `answers` | text, at most 200 characters | yes | What it answers then, in a sentence: words its answer holds, exactly as it says them. |
| `space` | `2d`, `3d` | no | The kind of small game the tests run it in: `2d` unless it says `3d`. |
| `start` | a list of an object, at most 32 | no | What that game holds first, as the list of edits that makes it, for a tool that works on something already there. |

### `studio_parts[].on[]`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `event` | `object_added`, `object_changed`, `object_removed`, `asset_added`, `scene_opened`, `playtest_started`, `playtest_ended`, `game_opened` | yes | What it waits for. A change made outside the Studio counts when the Studio next reads the project. |
| `kinds` | a list of text, at most 60 characters, at most 16 | no | Only objects or assets of one of these kinds: an object's `kind` as `read_scene` gives it, such as `["model"]`, or an asset's, such as `["image"]`. `*` stands for any letters. |
| `tags` | a list of text, at most 60 characters, at most 16 | no | Only objects with one of these tags: a shared-state component or behaviour they carry in a Cashel game, or a tag or group in another engine. `*` stands for any letters. |
| `folders` | a list of text, at most 60 characters, at most 16 | no | Only objects held by one of this name, or assets that came from a folder of this name, at any depth, such as `["house"]`. `*` stands for any letters. |
| `names` | a list of text, at most 60 characters, at most 16 | no | Only objects, assets or scenes whose name or id is one of these, such as `["*door*"]`. `*` stands for any letters. |

### `services.<name>`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `to` | text, at most 80 characters | yes | Whom it sends to, as a player reads it, such as `Acme Stats`. |
| `about` | text, at most 300 characters | no | What it is for, in a sentence, for the game's builder. |
| `connector` | an object (below) | yes | How the game's server reaches it: an MCP server at a web address or a program it starts, with no key in it. |
| `calls_a_minute` | a whole number from 1 to 600 | no | The most calls a minute one game's server makes to it, 1 to 600. 60 when left out. |
| `call_bytes` | a whole number from 2 to 16384 | no | The most bytes of arguments one call sends, 2 to 16384. 4096 when left out. |
| `tools` | an object of names, each an object (below), at most 32 | yes | Each tool a game may call, by the service's own name for it, with what a call sends. |

### `services.<name>.connector`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `url` | text, at most 2000 characters | no | The service's MCP address on the web, such as `https://stats.example.com/mcp`: `https://` on a named host, never `http`, `localhost` or an IP address (a builder testing their own service writes its address into their server's file). Name it or `command`, not both. |
| `command` | text, at most 200 characters | no | Or the program the game's server starts for it, found where programs are, such as `npx` or `uvx`. |
| `args` | a list of text, at most 1000 characters, at most 64 | no | What the program is started with, in order. |
| `keys` | a list of text, at most 64 characters, at most 16 | no | The names of the headers (for a `url`) or environment values (for a `command`) that carry the builder's own keys, such as `Authorization`. The builder fills each in on their game's server; none is ever written into a game. |

### `services.<name>.tools.<name>`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `sends` | text, at most 200 characters | yes | What a call to it sends, in plain words a player reads, such as `your score and the level you reached`. The game's page says `This game sends <sends> to <to>.` |
| `fields` | a list of text, at most 64 characters, at most 32 | no | The only argument fields a call to it may name, such as `["score", "level"]`: a call naming any other is refused before it leaves the game. Leave it out for a tool that is sent nothing. |

### `program`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `command` | text, at most 200 characters | yes | The program: a file in the plugin's folder, such as `bin/river-tool`, or a program found where programs are, such as `python3`, `node`, `uv` or `dotnet`. |
| `args` | a list of text, at most 1000 characters, at most 64 | no | What it is started with, in order, such as `["studio/river.py"]`. `${plugin}` stands for the plugin's folder. |
| `files` | a folder's path in the folder | no | The folder that holds the program, such as `bin`: a command in the plugin's folder must be inside it. The person's yes covers every file of the plugin's, whatever this says, so a change to any of them asks again before the program runs. |
| `windows` | an object (below) | no | How to start it on Windows instead, when that differs. |
| `macos` | an object (below) | no | How to start it on a Mac instead, when that differs. |
| `linux` | an object (below) | no | How to start it on Linux instead, when that differs. |

### `program.windows`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `command` | text, at most 200 characters | yes | The program on Windows: a file in the plugin's folder, such as `bin/river-tool.exe`, or a program found where programs are, such as `python3`. |
| `args` | a list of text, at most 1000 characters, at most 64 | no | What it is started with, in order. `${plugin}` stands for the plugin's folder. |

### `program.macos`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `command` | text, at most 200 characters | yes | The program on a Mac: a file in the plugin's folder, such as `bin/mac/river-tool`, or a program found where programs are, such as `python3`. |
| `args` | a list of text, at most 1000 characters, at most 64 | no | What it is started with, in order. `${plugin}` stands for the plugin's folder. |

### `program.linux`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `command` | text, at most 200 characters | yes | The program on Linux: a file in the plugin's folder, such as `bin/linux/river-tool`, or a program found where programs are, such as `python3`. |
| `args` | a list of text, at most 1000 characters, at most 64 | no | What it is started with, in order. `${plugin}` stands for the plugin's folder. |

### `tune[]`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `key` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | yes | The knob's name, unique in the plugin: a setting of one of its behaviours, or with `shader` a `uniform float` of that shader. |
| `shader` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | no | The id of one of the plugin's own `shader` game parts, when the knob is a number that shader reads: then `key` is the name of one of its `uniform float`s, with no `-`, and every value in `try` is a number. A game gives a shader numbers where a material, water, the sky, the weather or a screen effect draws with it, so the knob waits until one does. |
| `trades` | text, at most 200 characters | yes | What it trades, in a sentence: what is gained and what it costs. |
| `try` | a list of text, a number, or true or false, at most 8 | yes | The values worth measuring, most costly first. |

### `provides.<name>`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `version` | a whole number | yes | The contract's version, from 1. Raise it only when an event, function, place or tool changes or goes, which breaks the plugins that use it: one that only adds keeps its version. |
| `about` | text, at most 300 characters | no | What the contract is for, in a sentence. |
| `module` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | no | The id of this plugin's `module` game part that holds the contract's functions. A game reaches it as `require(game.ReplicatedStorage["contract-<name>-<version>"])`, whichever plugin provides it. Needed when the contract has functions. |
| `events` | an object of names, each an object (below), at most 32 | no | The events it raises, by name: lowercase letters, digits and `_`. The engine raises each as `<contract>_<event>`, such as `weather_rain`, which every rule hears in its `on_event`, as do an object's scripts when it is aimed at that object and a behaviour whose declaration's `hears` names it. |
| `functions` | an object of names, each an object (below), at most 32 | no | The functions its module answers, by name. |
| `places` | an object of names, each an object (below), at most 32 | no | The places in its own window others may add to, by name: lowercase letters, digits and `_`. Another plugin's part goes in one as the socket `contract.<contract>.<place>`. Nothing else of the plugin's window is open. |
| `tools` | an object of names, each an object (below), at most 32 | no | The plugin's own boxed tools others may run, each named by its part's id. Another plugin's code runs one with the Studio call `use_plugin_tool`. No other tool of the plugin can be run by another plugin. |

### `provides.<name>.events.<name>`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `about` | text, at most 300 characters | no | What it says has happened, and when it is raised. |
| `data` | a list of objects (below), at most 16 | no | The fields its data holds, which `game.event_data` gives whoever hears it. Leave it out for an event with no data, raised with `game.emit`. |
| `from_studio` | `true` or `false` | no | Whether the plugin's own tools may raise it in the game the person is playing, by naming it in their answer's `tells`. Needs `reaches.tells_play`. |

### `provides.<name>.events.<name>.data[]`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `name` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | yes | Its name: a key of the event's data, or the argument's name. |
| `kind` | `bool`, `int`, `number`, `text`, `vector3`, `colour`, `object`, `list`, `table` | yes | What it holds: `bool`, `int`, `number`, `text`, `vector3`, `colour`, `object` (an object in play), `list` or `table` (of those). |
| `about` | text, at most 200 characters | no | What it is, in a few words. |

### `provides.<name>.functions.<name>`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `about` | text, at most 300 characters | no | What it does or answers. |
| `takes` | a list of objects (below), at most 16 | no | Its arguments, in order. |
| `gives` | `bool`, `int`, `number`, `text`, `vector3`, `colour`, `object`, `list`, `table` | no | What it answers. Leave it out for a function that answers nothing. |

### `provides.<name>.functions.<name>.takes[]`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `name` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | yes | Its name: a key of the event's data, or the argument's name. |
| `kind` | `bool`, `int`, `number`, `text`, `vector3`, `colour`, `object`, `list`, `table` | yes | What it holds: `bool`, `int`, `number`, `text`, `vector3`, `colour`, `object` (an object in play), `list` or `table` (of those). |
| `about` | text, at most 200 characters | no | What it is, in a few words. |

### `provides.<name>.places.<name>`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `shows` | `section`, `menu`, `toolbar`, `cards` | yes | What others may put there: `section` takes panels and buttons under a heading, `menu` takes buttons under one button, `toolbar` takes buttons in the row under the window's head, and `cards` takes kinds of card for a graph, or kinds of track for a timeline. |
| `socket` | a socket's name, such as `tab.objects`, at most 64 characters | no | For a section, a menu or a toolbar: which of this plugin's own places it is in, `popup` or `tab.own.<tab id>`. The plugin has a part of its own there. |
| `panel` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | no | For `cards`: the id of this plugin's `panel` drawn as a `graph` or a `timeline` that takes them. |
| `page` | a name: lowercase letters, digits, `_` and `-`, at most 48 characters | no | For a section in a popup with pages: the id of the page it is on. Without it, the first page. |
| `label` | text, at most 40 characters | no | The words on it: a section's heading or a menu's button. |
| `about` | text, at most 300 characters | no | What belongs there, for the makers who add to it. |

### `provides.<name>.tools.<name>`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `about` | text, at most 300 characters | no | What it does for the plugin that runs it. Without it, the tool's own `description`. What it takes is the tool's own `input`. |
| `gives` | text, at most 300 characters | yes | What it answers, such as `the new line's id, as { "line": "..." }`. |
| `reaches` | a list of `reads_game`, `changes_game`, `makes_assets`, `plays_tests`, `picks_files`, `offers_files`, at most 6 | no | Which of this plugin's `reaches` the tool uses, such as `["changes_game"]`. Another plugin's run of it has only these, and only those the other plugin lists too. Without it, every one this plugin lists. |

### `uses.<name>`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `version` | a whole number | yes | The contract's version it was written for. Only a plugin that provides that version links to it. |
| `optional` | `true` or `false` | no | `true` when the plugin still works without it, doing less. Otherwise, a game whose plugins don't provide it is told so as its parts are taken. |
| `why` | text, at most 200 characters | no | What the plugin does with it, in a line, for the person and the assistant. |
| `events` | a list of a name: lowercase letters, digits, `_` and `-`, at most 48 characters, at most 32 | no | The contract's events it hears, by name, which the provider must raise. |
| `functions` | a list of a name: lowercase letters, digits, `_` and `-`, at most 48 characters, at most 32 | no | The contract's functions it calls, by name, which the provider's module must answer. |
| `places` | a list of a name: lowercase letters, digits, `_` and `-`, at most 48 characters, at most 32 | no | The contract's places its Studio parts go in, by name, which the provider must open. A place for `cards` takes one `cards` part from each plugin. |
| `tools` | a list of a name: lowercase letters, digits, `_` and `-`, at most 48 characters, at most 32 | no | The contract's tools its code runs, by name, which the provider must open. This plugin must list each power such a tool uses in its own `reaches`. |
| `from` | an id, `maker.plugin`, at most 64 characters | no | The id of the plugin you wrote it for, such as `riverworks.dialogue`, so the Studio can offer it to a person who doesn't have it. Any plugin that provides the contract does; when several on in a game could, the one named here is used, and with none named nothing is picked. |

### `template`

| Key | Value | Needed | What it is |
|---|---|---|---|
| `game` | a file's or a folder's path in the folder | yes | The game it starts: a folder holding a game packaged with `cashel-studio package`, or a game's `.cashel-game` file as `cashel-studio export` writes it. |
| `kind` | `pack`, `system`, `tutorial` | yes | What sort of template it is: `pack`, a game to build on; `system`, a set of rules to build a game around; or `tutorial`, a game that teaches as the person builds. |

## What each kind of part needs

Game parts (`behaviour`, `module`, `shader`, `compute`, `particles`, `trail`, `beam`, `screen`, `clip`, `move_graph`, `network`, `dialogue`, `reactions`, `lore`, `world_maker`, `data_kind`) are ordinary game files, copied into a game that uses them and run in the safety box on every player's machine. A `behaviour` names its `declaration` and its `code`, a `module` its `code`, and every other kind its one `file`. A behaviour's code may be WebAssembly, built in any language that compiles to it: it is checked as game code is, when a game takes it and again when it loads, and runs in the same safety box and work budget as Luau; a module is Luau or AssemblyScript, as the scripts that load it are. A `reactions` part is a reaction table, rows a `reacts` behaviour plays by its `table` setting. A `world_maker` is a script, in Luau, AssemblyScript or WebAssembly, that the game runs as it starts, before its own rules, to make its world anew from the game every time. A `compute` (heavy maths on the graphics card, for drawing) is its `compute.json` file, whose steps run the plugin's own `shader` parts by their ids; one whose file has `read_back` gives a few numbers back to the plugin's own scripts, never the game's or another plugin's, which only a game played alone may hear, so the manifest then needs `reaches.offline_only`. The game keeps it under the plugin's id and the part's, each `.` and `-` written `_` (`acme.rivers`'s `sea-floor` is `acme_rivers_sea_floor`), so a screen effect, the plugin's own too, reads its picture `height` as `uniform sampler2D acme_rivers_sea_floor_height;`. A `data_kind` is a kind of data people make many of, such as a Weapon, as a Unity ScriptableObject class, an Unreal data asset class or a Godot Resource script is: its JSON file gives the kind's `label`, `version`, `icon`, `group` and `fields`, each declared as a behaviour's settings are, and the game's scripts read each one made of it by name with `game.data`. A game part that hears the player's own device, a script by `game.live_input` or a screen by `live_ask`, needs the input's line under `reaches` (`microphone`, `webcam`, `motion` for tilt, `clock`), saying why, and `reaches.offline_only`. The person who switches the plugin on is asked once to let the game listen, and the Studio then lists those inputs in the game's worlds; the plugin never does. Each player still answers for their own microphone, webcam or tilt, so a part works without it too: a key or a button does the same thing.

Studio parts (`tool`, `panel`, `tab`, `drawing`, `viewer`, `check`, `maker`, `importer`, `import_rule`, `settings`, `details`, `publish_step`, `cards`, `trainer`, `chat`, `data_step`, `bridge`) work in the Studio only, never in a played game. A boxed `tool`, `drawing`, `viewer`, `check`, `maker`, `importer`, `publish_step` or `data_step` names its `code`. A `tool` has a `description` and lists where it shows in `faces`; the person meets it as a button or brush and the assistant as a tool call, and both do the same thing. A boxed tool with `on` also runs by itself when something its `on` lists happens in the Studio, such as objects coming into the game, once the person switches it on for that game; it has a `label` for their list of automatic jobs, and `only_reads` says it never changes the game. A `panel` names its `socket` and the one way it is drawn: its `controls` (a list of controls), its `screen` (a game screen), its `stage` (one of the Studio's own 3D and 2D viewers on the game, which the person orbits and plays, with a boxed tool's try-out beside the game as it is) or its `ui` (Astryx parts, in any of the Studio's themes); the Studio's `SOCKETS.md` lists what each file holds. A `tab` has a `label`. A `check` names the check it joins as its `socket`. An `importer` lists the endings of the files it takes in `accepts`, none of them one the Studio reads itself; the Studio hands its code one file at a time, never where the file is, whether it was dropped on the game, imported, or picked in a `ui` panel's `FileInput`. An `import_rule` says how files the Studio does read come in: which it `covers`, what it `sets`, and `code` to run on each after, if it has any. A `maker` makes something from its options and shows beside Import. An importer, a rule and a maker each give their options in `controls`. A `settings` part holds the plugin's own choices, which the person makes in Customize and its tools read; `for` says whose they are. A `details` part draws the settings of one of the plugin's own behaviours in the Details panel, with `controls` whose keys are that behaviour's settings; `behaviour` names it. With `data` in its place it draws the fields of one of the plugin's own kinds of data, wherever one of its assets is edited; without such a part the Studio draws a plain form. A `panel` on the socket `data.editor` with `data` opens beside that form, given the asset, for a graph, a timeline or a preview of it. A `data_step` names `data` and its boxed `code`: when a game takes a newer version of the plugin whose kind has a higher `version`, the code is handed each older asset's values and answers the new ones, as one change the person can undo. A kind's own `moved` list renames fields with no code. A `publish_step` changes the copy of a game its build is made from, never the game: it names `publish.steps` as its `socket`, has a `label` and a `description` for the list the person reads before they send the build, and gives its options in `controls`. A `trainer` teaches the game's brains in a way of its own: it `runs` `free`, names `brains.trainers` as its `socket`, has a `label` and a `description` for the person and the assistant to pick it by, and lists the kinds of brain it `teaches`. It needs `reaches.teaches_brains`, and `reaches.reads_recordings` to be given the person's recordings of play. `chat` puts the Studio's own chat in the plugin's popup, its `socket`, under its `label`: `starts` is the welcome, `tools` what its assistant may call and `prompts` the requests to start from. A tool or a maker gives `examples`, calls the assistant reads beside it, the docs show and the plugin's tests run. A part that `runs` `free` is the plugin's own program: it needs `reaches.program`, and the Studio warns the person and waits for their yes before it first runs.

## Service parts

A service part is an outside service, such as stats, crash reports, live settings, lobbies or achievements, that a game using the plugin calls from the game's own server, never from a player's computer. It is a connector in the shared form, at a web address (`url`) or a program the server starts (`command`), with two things added: whom it sends to (`to`), and for each tool what a call sends (`sends`), with the only argument fields a call may name (`fields`). When a game takes the plugin's parts, the Studio writes each service's `to`, caps and tools into the game's world, which is all a game ever holds of it: the game's page says `This game sends <sends> to <to>.` for each tool, and a call to any other tool, or naming any other field, is refused before it leaves the game. The address and the names of its `keys` go into the services file the game's server reads, where the builder writes their own keys. The server reaches a plugin's service only at a public address: one whose name leads to the server's own computer or a private network is refused as it connects. No key is ever in the plugin or the game. A game played with no server, alone, as a shared copy or as a replay, hears every call answer `offline` and plays on. A service part is never an ad, a shop, or a talking character's voice or chat.

```json cashel-plugin.json
{
  "id": "acme.stats",
  "name": "Acme Stats",
  "version": "1.0.0",
  "maker": "Acme",
  "licence": "MIT",
  "description": "Charts of how far players get, for the game's builder.",
  "services": {
    "stats": {
      "to": "Acme Stats",
      "about": "Counts how far players get, for the builder's charts.",
      "connector": { "url": "https://stats.example.com/mcp", "keys": ["Authorization"] },
      "calls_a_minute": 30,
      "call_bytes": 512,
      "tools": {
        "post_score": { "sends": "your score and the level you reached", "fields": ["score", "level"] }
      }
    }
  }
}
```

## Add-ons of every category

Every add-on is a folder with a `cashel-plugin.json` and packs into a `.cashelplugin` file the same way: a plugin, and a pack of assets, textures, materials, sounds, animations, shaders or effects, or a template. `category` says which, and sets what the add-on may hold; leave it out for a plugin. `cashel-studio addon new --category <category>` makes one, and `cashel-studio addon check` and `cashel-studio addon pack` check and pack it, as the `plugin` commands do. Only a plugin holds code that runs in the Studio: every other category holds files and game parts that run in the game's safety box, and none of `studio_parts`, `program`, `reaches`, `provides` or `uses`.

`library` names the files and folders the add-on brings, as many as it likes in one pack, up to the pack's limits: a folder brings every file in it. When the person brings the add-on into a game (`cashel-studio addon add <game> <add-on>`), each comes in through the Studio's importer as one change of the person's, credited to the add-on's `maker` under its `licence`, and is kept with that game. A file the game holds already isn't brought again, and a model stays out of a flat game. A material is its pictures, named for their surface and map, such as `brick_color.png`, `brick_normal.png` and `brick_roughness.png`; the importer puts them together. A licence or read-me file may sit beside any of them. Any other file is refused, by name, before the add-on is packed.

A `template` names its game in `template.game`, a game packaged with `cashel-studio package` or a game's `.cashel-game` file. Using it starts a new game from it, which the person and the assistant build on; the assistant never picks one by itself.

| `category` | Shown as | What it is | Library files | Game parts | Skill |
|---|---|---|---|---|---|
| `plugin` | Plugins | Adds to the Studio or to games: tools, panels, checks, game parts and its own program. The one category that may hold code that runs in the Studio. | a model, a picture, a sky, a sound, a video, a font | any, and Studio parts | yes |
| `assets` | Assets | A pack of files for games: models, pictures, skies, sounds, videos and fonts, any mix. | a model, a picture, a sky, a sound, a video, a font | none | no |
| `textures` | Textures | Pictures and skies for games: a material's maps are pictures named for their surface, such as `brick_color.png` and `brick_normal.png`. | a picture, a sky | none | no |
| `materials` | Materials | Surfaces for games: each material's maps as pictures named for their surface, with any `shader` parts that draw them. | a picture, a sky | `shader` | no |
| `audio` | Audio | Sounds and music for games. | a sound | none | no |
| `animations` | Animations | Moves for characters: models holding animation clips, and `clip` and `move_graph` game parts. | a model, a picture | `clip`, `move_graph` | no |
| `shaders` | Shaders | Looks drawn on the graphics card: `shader`, `compute` and `screen` game parts, with the pictures they read. | a picture | `shader`, `compute`, `screen` | no |
| `effects` | Effects | Particles, trails and beams: `particles`, `trail`, `beam` and `shader` game parts, with the pictures and sounds they use. | a picture, a sound | `particles`, `trail`, `beam`, `shader` | no |
| `template` | Templates | A game to start from: `template` names the game, and using it starts a new game the person and the assistant build on. It may carry a skill and a library too. | a model, a picture, a sky, a sound, a video, a font | none | yes |

The library's files, by kind: models are GLB, glTF with its `.bin` and pictures, or OBJ with its `.mtl`; pictures are PNG, JPEG, GIF or WebP; skies are Radiance `.hdr` or OpenEXR `.exr`; sounds are WAV, MP3, Ogg or FLAC; videos are WebM; fonts are TrueType or OpenType.

## Knobs to tune

`tune` names what in the plugin costs time, for tune_game_settings to try on the person's own computer. A knob is a setting of one of the plugin's behaviours, tried on every object that carries it and timed on the processor over a playtest; or, with `shader`, a `uniform float` of one of the plugin's shaders, tried wherever the game draws with that shader (a material, a water, a sky, a weather or a screen effect) and timed as the game is drawn, its picture compared with the game's own. Either way `trades` is what the person reads before they choose, and nothing changes until the edits that keep a value are made.

## Switched on for each game

A plugin is added to the Studio once, in Customize, and is off in every game until the person switches it on for that game. A new game starts with none. Only a plugin that is on for a game shows anything in it, and only the person switches one on.

## A plugin's own program

A Studio part that `runs` `free` is served by the plugin's own program, in any language, which the desktop Studio starts beside itself. The `program` key says how to start it on every system, or on `windows`, `macos` and `linux` apart; the command is a program found where programs are, such as `python3`, or a file in the plugin's folder by its path; `${plugin}` in an argument is the plugin's folder, and an argument never reaches a file outside it, going up with `..` or starting from the top of a disk or a home folder; `files` is the folder holding the program: a command in the plugin's folder must then be inside it. The program is an MCP server on its standard input and output: it lists and answers the free parts' tools by their ids. While one of its tools runs it may call the Studio back on the same link, with `tools/list` and `tools/call`: the calls are the plugin's own list, the same a boxed part makes less those only the box has, held to the open game and to what `reaches` lists, and `apply_game_edits` holds its edits for that run's one change, which one Undo takes back. It is started with `CASHEL_PLUGIN_ID`, `CASHEL_PLUGIN_FOLDER` and `CASHEL_GAME`, a few of the system's own settings and never a key.

The person reads the command line, the folder, the `reaches.program` line and a plain warning, and says yes or no, before it first runs and again whenever any file of the plugin's changes. It runs only while a game it is on in is open, one call at a time, and a call that takes more than a minute stops it, naming it; it starts again with the next call. A plugin added from a file starts switched off. Only the desktop Studio can start programs, so a free part runs nowhere else.

## App bridges

A `bridge` Studio part connects the Studio to another program on the person's computer, such as Blender or Aseprite, and `reaches.apps` says why. It names its `adapter`, a JSON file that is the only code a new bridge writes besides its scripts: `app`, the program's name; `find`, where it is usually installed on `macos`, `windows` and `linux` (a plain name found where programs are, or a full path that may start with `~/` and may have `*` in a name, the highest version found winning); `version`, the arguments that print its version, and `least`, the oldest it works with; `job`, the arguments that run a script hidden and stop, and `open`, those that open it for the person with a script, each with ${script} for the script and ${job} and ${plugin} where needed (a stand-in is a whole argument, or follows a plain `key=` or `--flag=` with nothing after it but a plain path such as `/lib/x.py` with no `.` or `..` folder in it, so the path stays a path inside its folder whatever its folders are called; code the program is given reads `CASHEL_BRIDGE_SCRIPT`, `CASHEL_BRIDGE_JOB` or `CASHEL_BRIDGE_PLUGIN` instead, and reaches the script that way rather than with ${script}); `script`, its scripts' ending (py, lua, js); `sends` and `brings`, the files it takes (glb, vox, png, wav, tmx, tmj, ldtk) and gives back (glb, vox, png, jpg, wav, tmx, tmj, ldtk, rig, cue); `get`, the https page where the person gets it; and `seconds`, how long a hidden job may run (120 unless it says, at most 600); and `frame_data`, true when its scripts take and give back a picture's animation frames beside it (below). An app that can't be handed a script, and runs only those it finds in a folder one of its own settings names, such as Substance 3D Painter, gives `loads_from`: its `setting`, one of `SUBSTANCE_PAINTER_PLUGINS_PATH`, each a setting that tells that one app where its plugins are and nothing more, and its `folder`, a folder inside the plugin written with `/`, such as `painter/loader`. The Studio starts it with that setting naming the folder and `PYTHONDONTWRITEBYTECODE` set to 1, so Python writes no cache into the plugin's folder, as well as the settings below, so its `job` and `open` may give no arguments and need not name the script: a script in that folder runs the one `CASHEL_BRIDGE_SCRIPT` names. The person's card says the app loads that folder as its own plugins. The person may choose another copy of the program in Customize; the Studio keeps that choice.

An app with no scripts the Studio can hand a job to, such as MagicaVoxel, has an adapter with no `script`, `job` or `seconds`. Its `open` is `["${file}"]`, the file alone and nothing beside it, since an option word there can make an app run the file as code, so it can do no more than open the app on the file; its `version` is plain option words such as `--version`. The program found or chosen for it is never one that runs a file it is given as code, such as a shell or an interpreter (`sh`, `python3`, `node`, `osascript` and the like, by its file's name), nor one inside the Studio's own folders or a plugin's: a plugin that brings its own program runs it as a bridge with scripts, which the person is told runs code. The Studio can't know every such program, so the person reads the program's full path and the arguments it is opened with before saying yes. The app is started with none of the settings below. It `brings` every ending it `sends`, since the app saves the file it opened. An app that hands a file to a copy already open and closes by itself, as Krita and Audacity do, says `hands_over`: the Studio then goes on watching the file until that copy closes, or the Studio does. An app whose Save keeps a project of its own, as Audacity's does, names in `saves_with` what writes over the file instead, as its menu says it, such as `File > Export Audio`: the person is told it with the file's full path when the app opens. Each of its tools has `app` `open` and no `script`: the Studio writes the asset's file into `back/`, opens the app on it, and brings back each save there as below.

Each tool that `runs` `bridge` names its `script` when its app runs scripts, and its `bridge` when the plugin has more than one. Its `app` is `job` (the default: the program runs hidden, does the job and is stopped), `open` (the program opens for the person, and every save there brings the work back to the same asset, as the person's own change) or `running` (it reads from the copy the person has open, for an app with a `pipe`, below). The person's button, a key and the assistant's call all run the one tool. The asset to work on is the one the tool is handed (`tab.assets.item`, or a `tab.objects.item`'s model), or the `asset` or `assets` its arguments name, or the model of the `object` they name. It goes out as the person's own file it came in as, kept beside the game, when the adapter `sends` that file's kind and the game's copy is what the Studio made of that file, so the app edits what the person made rather than the Studio's copy of it; otherwise as the file the game keeps (`glb`, `png` or `wav`), so a material's maps made from a photo go out as the maps. One the app takes only as the person's own file, such as a `vox` model, is refused, saying so, when it didn't come in as one or that file isn't on this computer.

Each run is a job folder, named to the script in ${job} and in `CASHEL_BRIDGE_JOB` (a program that runs scripts, hidden or open, also gets the script in `CASHEL_BRIDGE_SCRIPT` and the plugin's folder in `CASHEL_BRIDGE_PLUGIN`): `job.json` (`layout`, `job`, `plugin`, `tool`, `game`, `app`, `way`, the tool's `arguments`, `objects`, each with its `link`, `asset`, `name`, `kind`, its `content` (the name of the file the game keeps, which changes when the asset does), its `file` in `out/` and where it comes `back` in `back/`, and `work`, a `work` folder kept for that plugin and game, where the program keeps its own files for the next job), and `said.json`, where the script writes `says`, a line for the person, or `problem`, why it couldn't. A script keeps each object's `link` on what it makes, so a save names what it updates. What comes back is read through the Studio's own import and changes the same asset as one change, which one Undo takes back; a file that isn't there, or an asset changed meanwhile, changes nothing, and one the same as the game already has changes nothing and says so. When the person works in the app, a save the Studio can't use is said on the game's page, and once the app closes the Studio keeps what `back` holds of it on their computer. An asset is open in one window of the app at a time, unless the adapter says `hands_over`. A hidden job is stopped, with everything it started, when it finishes, runs out of time or the Studio closes.

A level (tmx, tmj, ldtk) goes out as its folder: the level file in `out/<asset>/`, at the place in its folder it came in from, beside every tileset, picture and level file it names, and the program writes the folder it made in `back/<asset>/`, the level at the same place. Only the level's own files and pictures come back, at most 128 of them and 64 MB, never a link or a hidden file. It comes in again through the Studio's level import onto the same objects, as one change: a tile, object or layer changed in the editor changes in the game, one taken out goes, and a setting the person changed in the game since, or an object they deleted, stays as they left it.

Before a bridge first runs, the person reads the full path of each program it opens, its scripts, the `reaches.apps` line and a plain warning, and says yes or no, again whenever any file of the plugin's changes or another copy of a program is found or chosen; a plugin added from a file starts switched off. The Studio never installs a program: when it isn't found it says so, with the `get` page. On a Mac, a bridge that drives its program with Apple events, such as one whose program is `osascript`, makes macOS ask the person once for each app whether Cashel Studio may control it, and they can take that back in System Settings, Privacy & Security, Automation; `osascript` can drive any app on the Mac, not only the one `app` names, so the warning's program path is what the person is saying yes to. A bridge runs in the desktop Studio only, never in a played game.

### Programs that run only the scripts in a folder of their own

A program that takes a script's name rather than its path, and finds it in one folder of its own, names that folder in `loader`, one of `kritarunner` (~/Library/Application Support/kritarunner/pykrita on a Mac, %APPDATA%\kritarunner\pykrita on Windows, ~/.local/share/kritarunner/pykrita on Linux). For each hidden job the Studio puts a short Python file of its own there, under a name nothing else uses, and takes it away when the job ends. `job` names it with ${loader}, a whole argument, such as `["-s", "${loader}", "-f", "run"]`: the file's `run` runs the script `CASHEL_BRIDGE_SCRIPT` names, and a script that fails ends the program with a failure. The adapter's `script` is `py`, and it has no `open` or `loads_from`. The person's card names the folder.

### Apps with a scripting pipe

An app that takes commands over a named pipe names it in `pipe`, and its `script` is `luau`: the job's script runs in the Studio's safety box, not in the app. The adapter has no `job`, `open`, `loader` or `loads_from`. A tool that is a `job` starts a copy of the app, sends it the script's commands and closes it, so it runs only while the person has no copy open; one that is `running` asks the copy the person has open, and may ask only for the commands that change nothing in it but what is selected. The app opens the pipe only once the person turns its scripting on, and the Studio says how when nothing answers. A file the person opens while a job runs is opened in the job's copy. When the Studio finds tracks there that the job didn't make, the job stops, nothing changes in the game, and the copy stays open for the person.

The script defines `function run(input)`. `input` is the job as other scripts read it, and each of its `objects` also has the `seconds`, `rate` and `channels` of the sound that went out, when it is a WAV. The sound goes out as its samples alone, without any notes its file holds. The script has three calls:

- `studio.send{ command = "Import2", with = {}, file = "out/coin.wav" }` sends one command and gives what the app answered, read as JSON when it is, in `answer`. `file` is one of the job's own, as `file` or `back` in its `objects` names it: a command reads either and writes only what goes in `back/`. A command the app says failed stops the script, unless it catches it with `pcall`.
- `studio.measure{ file = "back/coin.wav", below = -50 }` reads a WAV of the job's and gives its `seconds`, `rate`, `channels`, `peak` in dB, and `starts` and `ends`, the seconds where it is first and last louder than `below` dB, left out when it never is.
- `studio.lengthen{ file = "back/coin.wav", seconds = 2 }` adds silence to the end of a WAV in `back/` until it lasts that long, and gives what it then is, as `measure` does. One that already lasts that long stays as it is. An app ends what it writes where the sound in it does, and parts that play together in a loop have to be as long as each other.

`run` returns `{ says = "..." }`, a line for the person, or `{ problem = "..." }`, why it couldn't, as other scripts write in `said.json`. The commands and their values, all of them needed, for `audacity`, for files ending in wav:

- `GetInfo` (also in the copy the person has open): `Type`, Tracks or Clips; `Format`, JSON.
- `SelectAll` (also in the copy the person has open): no values.
- `SelectNone` (also in the copy the person has open): no values.
- `SelectTracks` (also in the copy the person has open): `Track`, a whole number from 0 to 999; `TrackCount`, a whole number from 1 to 1000; `Mode`, Set or Add or Remove.
- `SelectTime` (also in the copy the person has open): `Start`, a number from 0 to 86400; `End`, a number from 0 to 86400; `RelativeTo`, ProjectStart.
- `Export2` (also in the copy the person has open): `file`, one of the job's own files, which the app writes; `NumChannels`, a whole number from 1 to 2.
- `SetProject`: `Rate`, a whole number from 8000 to 384000.
- `NewMonoTrack`: no values.
- `NewStereoTrack`: no values.
- `Import2`: `file`, one of the job's own files, which the app reads.
- `RemoveTracks`: no values.
- `Cut`: no values.
- `Copy`: no values.
- `Paste`: no values.
- `Delete`: no values.
- `Silence`: no values.
- `Repeat`: `Count`, a whole number from 1 to 100.
- `Reverse`: no values.
- `FadeIn`: no values.
- `FadeOut`: no values.
- `CrossfadeTracks`: `type`, ConstantGain or ConstantPower1 or ConstantPower2; `direction`, Automatic or OutIn or InOut.
- `Amplify`: `Ratio`, a number from 0.0001 to 1000; `AllowClipping`, true or false.
- `Normalize`: `PeakLevel`, a number from -145 to 0; `ApplyVolume`, true or false; `RemoveDcOffset`, true or false; `StereoIndependent`, true or false.
- `LoudnessNormalization`: `LUFSLevel`, a number from -145 to 0; `NormalizeTo`, 0; `StereoIndependent`, true or false; `DualMono`, true or false.
- `ChangePitch`: `Percentage`, a number from -75 to 300; `SBSMS`, true or false.
- `ChangeTempo`: `Percentage`, a number from -75 to 300; `SBSMS`, true or false.
- `ChangeSpeedAndPitch`: `Percentage`, a number from -75 to 300.
- `High-passFilter`: `FREQUENCY`, a number from 1 to 100000; `ROLLOFF`, dB6 or dB12 or dB24 or dB36 or dB48.
- `Low-passFilter`: `FREQUENCY`, a number from 1 to 100000; `ROLLOFF`, dB6 or dB12 or dB24 or dB36 or dB48.

### Pictures with animation frames

A bridge whose adapter says `frame_data` takes a picture's animation frames: a picture cut into frames goes out with its frame data beside it, named by `sheet` in its entry in the job's `objects`: `out/<asset>.json`, sheet data as sprite tools export it. Its `frames` list each frame's `frame` rectangle in pixels, its `duration` in milliseconds and, for a trimmed frame, its `spriteSourceSize` and `sourceSize`; its `meta` gives the picture's `size`, its `frameTags`, each with a `name`, its `from` and `to` frames, a `direction` (`forward`, `reverse`, `pingpong` or `pingpong_reverse`) and a `repeat` count (none or 0 for ever), and its `slices`. Its entry's `most_side` says the most pixels on a side the picture may come back with frame data: the most the game keeps of it, or the most size the person set for it. A larger picture would be kept smaller and its frames wouldn't line up, so a script lays its frames out within it, or says why it can't. The frame data goes out only when it holds everything the objects showing the picture keep of their frames; frame data with Phaser's `anims`, hit areas written on an animation's frames or frame times that aren't whole milliseconds stays in the game, and the picture goes out alone, as one picture.

A script that keeps the frames writes the data of what it saves as `back/<asset>.json`, before the picture beside it, in the same form (a list or a map of frames, as sprite tools write either), naming the picture it saved in its `meta.picture`: the picture file's `bytes`, and its last 32 bytes as lowercase hex, `ends`. While the frames stay as many and the same size, it keeps them where they were in the sheet that went out, so frame data other objects keep for the picture still finds them. The Studio reads the two together as one change: each object that shows the picture and keeps the frame data that went out with it, or none, gets its frames, and its tags as named animations, each frame showing for 1 to 65,535 milliseconds; an object that keeps other frame data keeps it, and the change names it: as left as it was, or as needing new frame data when the frames came back in new places. Data larger than 1 MB, that isn't readable whole, lists more than 1,024 frames, turns frames sideways or puts them outside the picture, was made for another size of picture, names no picture or another picture than the one beside it, or would give the objects more than 4 MB of frame data in all, changes nothing and says why, as does a picture larger than its `most_side`. A picture brought back with no data beside it keeps the animations it had, as does every picture from a bridge that doesn't say `frame_data`.

## The licence key

`licence` is the licence the maker gives for their own work in the plugin. It covers that work only. Cashel's engine and Studio stay under Cashel's licence: a plugin works only through the plugin kit's own ways in and may not contain or copy any part of them (the licence's section 4A.2). A packed plugin carries Cashel's notice as its `NOTICE` file; name your own notice file something else, such as `NOTICE-<id>.txt`.

## An example

The river and shore tool. Its `uphill` check names `checks.edits`, so it runs by itself after each change the assistant makes and tells the assistant of a bed that climbs. Its `foam_amount` knob is a `uniform float` of its own `foam` shader, so tune_game_settings draws the game with each amount in turn, and says what each costs and how the picture changes. That sort of knob came with version 21 of the list in `SOCKETS.md`, which is why `needs.sockets` is 21:

```json cashel-plugin.json
{
  "id": "riverworks.river-tools",
  "name": "River Tools",
  "version": "1.2.0",
  "maker": "Riverworks",
  "licence": "MIT",
  "description": "Carve rivers and shores, with foam and things that float.",
  "needs": { "studio_tools": 1, "sockets": 21, "script_api": 142 },
  "skill": "skills/river-tools",
  "reaches": {
    "reads_game": "Reads the ground to find where water would run",
    "changes_game": "Carves river beds and places water",
    "program": null
  },
  "game_parts": [
    { "kind": "behaviour", "id": "floats", "declaration": "game/behaviours/floats.json",
      "code": "game/modules/floats.luau" },
    { "kind": "shader", "id": "foam", "file": "game/shaders/foam.glsl" }
  ],
  "studio_parts": [
    { "kind": "tool", "id": "carve_river", "code": "studio/river.luau",
      "description": "Carves a river bed along a path and fills it with water.",
      "input": "studio/carve_river.schema.json",
      "faces": [ { "socket": "tab.objects", "label": "River" } ] },
    { "kind": "panel", "id": "river", "socket": "tab.objects.item", "controls": "studio/river-panel.json" },
    { "kind": "check", "id": "uphill", "socket": "checks.edits", "code": "studio/uphill.luau" }
  ],
  "tune": [ { "key": "foam_amount", "shader": "foam", "trades": "Foam on moving water for a little GPU time", "try": [1.0, 0.5, 0.0] } ]
}
```

A pack of many assets: every model in `models/`, every map of the stone materials, one sound and the licence, all credited to Stonecraft under CC-BY-4.0 in the games that use them:

```json cashel-plugin.json
{
  "id": "stonecraft.castle-kit",
  "name": "Castle Kit",
  "version": "1.0.0",
  "maker": "Stonecraft",
  "licence": "CC-BY-4.0",
  "description": "Walls, towers, gates and banners for building castles, with stone materials and gate sounds.",
  "category": "assets",
  "library": ["models", "materials/stone", "sounds/gate-open.ogg", "LICENSE.txt"]
}
```
