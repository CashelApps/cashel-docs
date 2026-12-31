---
title: "Studio settings and labels"
description: "Cashel Studio has settings of its own, apart from any game, and keeps the builder's games, library, add-ons, films and kept copies, which the builder can tag and sort."
part: "tools"
slug: "tools/studio-settings-and-labels"
order: 14
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Studio settings and labels

Cashel Studio has settings of its own, apart from any game, and keeps the builder's games, library, add-ons, films and kept copies, which the builder can tag and sort. These tools read and change the Studio's settings (a few only the builder may change, and the tools say which), offer the builder a line for the page that says how they like things done, choose which tools and buttons each of its viewers and plugins shows, add buttons of the builder's own to those viewers, the game window and their menus, find any of the builder's own items by its words, kind, size, age or which games use it, add tags, favourites and collections to them, and, only with the builder's yes, move items they no longer need into Recently removed, from which they come back for 30 days. One is for an AI app the builder connected: it shows them a button in the open Studio that goes to a tab, a Settings page or another place there.

## `read_studio_settings`

*Read the Studio's settings.*

Reads the person's Cashel Studio settings, which are the Studio's own and not the game's. For each setting: its value, where it came from (the default, their settings file, or their settings for one game), its default, what it takes, who may change it (`ask`: you may ask; `person`: only the person) and when a change applies; and anything wrong in their settings files. Give `game` for that game's own values; a Studio chat reads its own game's. Give `setting` for one alone: studio.shortcuts then also lists every keyboard shortcut of the Studio with its id and the keys it has now. A game's own settings and controls live in the game and change through the game's tools.

What it changes: reads the person's Studio settings; nothing changes.

Input:

- `game` (text): A game id, for that game's own values; a Studio chat reads its own game's.
- `setting` (text): One setting to read alone; leave it out for all of them.

## `change_studio_settings`

*Ask to change the Studio's settings.*

Asks the person to change their Cashel Studio settings. It changes nothing itself: the Studio shows the person each change, from its value now to the new one, with your `why`, and only their yes changes it. Ask only when a setting would clearly help what the person is doing, such as Draw ahead for a game that stutters, after read_studio_settings; ask for a few at most, and never for a setting whose `guard` is `person` (tell the person where to change it instead). `layer` is `this_game` for the game alone or `every_game`. In a Studio chat, stop after asking: the person's answer comes back as their next message.

What it changes: asks the person to change their Studio settings on a card; nothing changes until they say yes, and no game changes.

Input:

- `changes` (list of object, required)
- `game` (text): The game a this_game change is for, outside a Studio chat; a Studio chat's is its own game.
- `why` (text, required): One short sentence for the person: what the change does for them now.

## `read_viewer_tools`

*Read which tools the Studio's viewers show.*

Lists the tools and buttons in Cashel Studio's viewers and tabs: the game view, the 3D model, effect, picture and film viewers, the tabs that test and measure a game, and every plugin's own viewers and places. Leave out `viewer` for all of them, with how many tools each has and what the person has taken off; give one for each of its tools by id, name and what it does, and the plugins' tools that can be added there. Read it before change_viewer_tools.

What it changes: reads which tools the Studio's viewers show the person; nothing changes.

Input:

- `viewer` (text): The viewer, as this tool lists them: one of the Studio's (`model`, `game`, `effect`), a plugin's own (`maker.plugin/bench`), or one place plugins use (`game.play`, `palette`). Left out, every viewer is listed, with how many tools it has and what is off.

## `change_viewer_tools`

*Choose which tools the Studio's viewers show.*

Chooses which tools the person sees in one of Cashel Studio's viewers, tabs or plugins' own viewers, or `everywhere` at once, by the ids read_viewer_tools gives: `take_off`, `put_back`, `add` a plugin's tool where its maker didn't put it, `show_only` a few and take the rest off, or `as_made` to undo every choice there. Use it when the person asks to hide, remove, bring back, add or tidy buttons or panels. It takes effect at once, in every game, and a tool taken off is only hidden: the person puts it back with Choose tools (the wrench) in the viewer or in Settings, and you can still use it. What ends something, such as Stop or Close, always shows. It changes no game and no plugin. The person's own buttons, and one that doesn't exist yet, are make_studio_tool's.

What it changes: takes tools off the Studio's viewers on this computer, puts them back or adds a plugin's, for every game; the person changes each back with a press, and no game or plugin changes.

Input:

- `add` (list of text): Tools of a plugin's to put here though its maker didn't, such as `maker.plugin/tool:swing`.
- `as_made` (true or false): Puts everything here back as it was made, before the other changes.
- `put_back` (list of text): Tools to put back.
- `show_only` (list): The only tools the viewer is to show: every other one is taken off. A menu keeps what is in it unless you name some of that too.
- `take_off` (list of text): Tools to take off, by the ids `read_viewer_tools` gives.
- `viewer` (text, required): The viewer, as `read_viewer_tools` lists them, or `everywhere` to take a tool off, or put it back, in every viewer that has it: one of the Studio's by its id, a plugin's as `maker.plugin/tool:swing`.

## `find_studio_items`

*Find Studio items.*

Finds the person's own things in the Studio on this device: games, each game's assets and films, library assets and their versions, add-ons and plugins, asset projects, kept copies, chats and local AI models. Every input is optional, and a match meets them all. `words` ranks as the Studio's search does; `games` narrows by where an item is (`in`, `not_in`) or which games use it (`used_in`, `not_used_in`); `used: nowhere` finds what no game uses; `size`, `kept`, `changed`, `last_used`, `versions`, `update_ready`, `made_by`, `favourite`, `collection` and `tags` narrow further, and `sort` orders the list. 20 matches a page, with the count and bytes of every match; pass the answer's `next_after` for the next page. Give `id` by itself for one item's uses, versions, notes and labels. Give `for_game` with `words` for what one game could use, best first: its own assets, the person's library and the parts of the plugins on for it, at most 12, each with why it matched, its size and triangles where they're known and a made model's `controls` (the Studio's own chat is also told whether each model fits the look on the game's art sheet, and what it misses), and the plugins with a match that aren't on for that game or whose files it doesn't have yet; `look` adds one numbered sheet of their pictures. It only reads: it never returns file contents, recipes, chat text, keys or setting values. An unknown game, kind or tag is refused with the names that exist.

What it changes: reads the game.

Input:

- `changed` (one of several shapes): When any of its files last changed: everything with files has it.
- `collection` (text): Only what is in this collection, by its name.
- `favourite` (true or false): True for the person's favourites, false for the rest.
- `for_game` (text): Find what one game could use: its own assets, the person's library and the parts of the plugins on for it, best first, at most 12. The game's id. Goes with `words`, `kinds` and `look` only, and needs `words`.
- `games` (one of several shapes): Which games it is in or used in, by game id or title.
- `id` (text): One item's full detail, by its id from a list: every version, every use, its files' sizes, its notes and its labels. Give it alone.
- `kept` (one of several shapes): When it was kept: only library assets, kept copies and films have a kept time, so nothing else matches.
- `kinds` (list of text): Only these kinds, any of them: `game` (project_folder is managed or portable when connected), `game_asset` (local to this project), `library_asset` (My Library), `asset_project`, `add_on`, `connector`, `skill`, `film`, `kept_copy`, `local_model`, `plugin_project`, `chats`, `settings`, `other`. Or a kind within one, which matches each kind that has it: `model` is a library model, a game's model asset or a model project. Those are a library kind (`model`, `picture`, `sound`, `music`, `effect`, `animation`, `material`, `character`, `landscape`, `screen`, `video`), a game asset's (also `image`, `sprite_sheet`, `tileset`, `font`, `ground`, `keyframe_clip`, `move_graph`, `particle_emitter`, `trail`, `beam`) and an add-on category (`plugin`, `assets`, `textures`, `materials`, `audio`, `animations`, `shaders`, `effects`, `template`). `kind:within` asks for one kind's alone, such as `game_asset:model` or `kept_copy:deleted`. Up to 32.
- `last_used` (one of several shapes): When it was last used: a film's newest take, or a game's or asset project's chat last written; nothing else matches.
- `look` (true or false): Also show one numbered sheet of the rows' pictures. Needs `for_game`.
- `made_by` (list of one of several shapes): What made it, any of these.
- `next_after` (text): The last id of the page before, for the next 20.
- `reverse` (true or false): The other way round.
- `size` (one of several shapes): Its bytes on disk.
- `sort` (one of several shapes): The order: `relevance` (the default with words), `name` (the default without), `size` (largest first), `kept` or `changed` (newest first) or `most_used` (in the most games first).
- `tags` (list of text): Only what has every one of these tags, matched without case. Up to 32.
- `update_ready` (true or false): True for library assets a game holds an older version of, so the game can take the newest; false for the rest.
- `used` (one of several shapes): `anywhere` for what a game uses (something points at it, or the add-on is on); `nowhere` for what no game uses or may use. Looks at game assets, library assets, add-ons and asset projects.
- `versions` (whole number): Only library assets with at least this many versions.
- `words` (text): Words to look for in names, tags, notes, a made library model's controls, what made it, where it came from and its licence, up to 256 characters. Best matches first, in the order the Studio's search palette gives.

## `label_studio_items`

*Label Studio items.*

Add or remove tags, favourites and collection memberships for up to 100 of the person's own items using their Studio ids, such as library:the-asset-id or film:game/film. Tags take up to 40 letters, numbers, spaces or hyphens and match without case. Give create_collection to name a new collection. Changes are local to the Studio. Give the last answer's undo number by itself to take that change back.

What it changes: keeps the person's tags, favourites and collections in the local Studio, with one-step undo.

Input:

- `add_tags` (list of text): Tags to add, matched without case.
- `add_to` (list of text): Add these items to the named collections.
- `create_collection` (text): Create this collection, including when starting it empty.
- `favourite` (true or false): Mark or unmark these items as favourites.
- `ids` (list of text): Up to 100 ids from the Studio's item list.
- `remove_from` (list of text): Take these items out of the named collections.
- `remove_tags` (list of text): Tags to take off, matched without case.
- `undo` (whole number): Take back the change identified by the last answer's undo number.

## `remove_studio_items`

*Remove Studio items.*

Removes some of the person's own things from the Studio on this device, only with their yes: library assets, a game's films, local AI models and plugin workshop projects, by `ids` from find_studio_items or every match of `matching` (find_studio_items' filters), up to 100. First call it without `ask`: nothing moves, and the answer lists what would go, each with its size, what still uses it and the space it frees, what can't go and why, and a `list`. Tell the person, then call it again with the same input and `ask` set to that `list`: the person is asked in the Studio or your client's prompt, and only their yes moves the things into Recently removed, where they wait 30 days and put_back_studio_items brings them back. Something still used is refused, naming its users, unless the person agreed and its id is in `even_if_used`; a game holding a copy of a library asset keeps its own copy. Games, a game's own assets, add-ons, connectors, skills, kept copies, chats and settings are never removed here: the answer says where the person removes them. Space is freed when Recently removed is cleared, after 30 days or when the person empties it; when it is too full to take more without deleting what it holds, the removal is refused until the person empties it.

What it changes: shows what would go, and only after the person's yes moves their own things into Recently removed, where they wait 30 days to be put back; no game changes and nothing is deleted for good.

Input:

- `ask` (text): The preview's `list`: asks the person to remove exactly what the preview showed. When the list has changed since, nothing is asked and the new preview comes back with its own `list`.
- `even_if_used` (list of text): Ids of things still used that go anyway, only when the person said to remove them although they are used. A game that holds a copy of a library asset keeps its own copy.
- `ids` (list of text): Up to 100 ids from find_studio_items, such as `library:old-rock`.
- `matching` (one of several shapes): Or find_studio_items' filters: every match goes, up to 100. Not with `ids`; `id`, `next_after`, `for_game` and `look` aren't taken.

## `put_back_studio_items`

*Put back Studio items.*

Lists Recently removed: what was removed from the Studio in the last 30 days, newest first, 20 a page, with find_studio_items' filters in `matching` (its `kept` is when a thing was removed); pass `next_after` for the next page. Give `ids` (`removed:...`) to put things back where they were, with their versions, notes, tags, favourites and collections; it needs no yes. When something else is in its place now, it comes back beside it under a new id, and the answer says so.

What it changes: lists Recently removed, or puts things in it back where they were, with their labels; no game changes.

Input:

- `ids` (list of text): Up to 100 ids from Recently removed, such as `removed:r1733480000-0`, each put back where it was.
- `matching` (one of several shapes): find_studio_items' filters over what is in Recently removed, for the list; `kept` is when it was removed. Not with `ids`; `id`, `next_after`, `for_game` and `look` aren't taken.
- `next_after` (text): The last id of the page before, for the next 20.

## `make_studio_tool`

*Make a Studio tool.*

Adds a button of the person's own to the 3D viewer, the game window or their right-click menus, or changes, tries, lists, removes or puts back the ones there. Use it when they want a button, a tool, or a way to see or do something themselves whenever they like, such as "let me see inside this car", "add a take apart button" or "give me a brush that scatters rocks"; no plugin is needed. Look first for a word in `does`, which needs no code: `{"label": "Take apart", "does": "take_apart", "icon": "blocks"}` adds a button to the 3D viewer that glides any model's named parts out with their names, and back at the next press, without changing the model. For anything else write a short `code` in Luau and check it with `try_it`; the `your tools` guide shows how. The button is there at once: tell the person where it is and what it does. They find it in the Your tools tab, where they rename, move, switch off or remove it.

What it changes: adds, changes or removes a button of the person's own in the Studio's viewers, game window and menus, which they see and change in the Your tools tab too; the game itself doesn't change until they press one.

Input:

- `game` (text, required): The open game.
- `put_back` (list of text): Tools to put back as they were before their last change or removal, by id. Done before the rest of the call.
- `read` (text): One tool to read whole, with its `code`, by its id.
- `remove` (list of text): Tools to remove, by id. Removed before any are added.
- `tools` (list of object): Tools to add or change, in order, all or none. A call with only `game` lists the tools there are.
- `try_it` (one of several shapes): Runs one tool's `code` once on a copy of the game, after any change above, and says what it answered and what it would change. Nothing is kept.

## `show_in_studio`

*Show a place in the Studio.*

Shows the person a button in their open Cashel Studio that takes them to one place in it: a tab of a game, a custom editor, a plugin, an asset, an object, a script, a Settings page or a Marketplace page. Use it once after you make or change something they will want to see there, or when they ask where something is. An answer with `opens` in it names the place that shows what it made: pass that as `place`. A place in a game needs `game` too. Nothing opens until the person presses the button, and nothing else changes. If the Studio isn't open, the answer says where the place is, for you to tell them.

What it changes: shows the person a button to a place in their open Studio; nothing opens until they press it, and nothing else changes.

Input:

- `game` (text): The id of the game the place is in (list_games).
- `place` (object, required): The place, by one of these, such as {"tab": "tests"} or {"settings": "appearance"}.
