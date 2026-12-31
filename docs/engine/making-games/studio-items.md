---
title: "Studio items"
description: "Cashel Studio keeps the builder's games, library, add-ons, films, kept copies and more."
part: "making-games"
slug: "making-games/studio-items"
order: 151
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Studio items

Cashel Studio keeps the builder's games, library, add-ons, films, kept copies and more. This guide shows how to find any of them by its words, kind, size, age, labels or which games use it, with three worked examples. Read it when a builder asks what they have, what no game uses or what takes up space.

Studio items: find_studio_items finds anything the person keeps in the Studio on this computer, by what it is, where it is, how big and how old it is and which games use it: games, each game's assets and films, the assets library and its versions, add-ons and plugins, asset projects, kept copies, chats and local AI models. Every input is optional and a match meets them all, so start wide and add one filter at a time. With `words` its order is the Studio search palette's, so you and the person see the same things first. Its totals count every match, not only the page, so "how much space would that free?" has an exact answer in `totals.matching`.

Three examples. 1. Sounds over 5 MB that no game uses, largest first: `{"kinds":["sound"],"size":{"at_least":"5 MB"},"used":"nowhere","sort":"size"}`. `used: nowhere` leaves out anything a game uses or a script may use; say what the matches are and let the person decide what to do with them. 2. The red car model the person made last week: `{"words":"red car","kinds":["model"],"made_by":["assistant"],"changed":{"after":"7 days ago"}}`, then `{"id":"<its id>"}` for its versions, uses and notes, and import_game_library_model to bring a library model into the open game. 3. Plugins no game has switched on: `{"kinds":["plugin"],"used":"nowhere"}`; and everything in one game that came from the Marketplace: `{"games":{"in":["Harbour City"]},"made_by":["marketplace"]}`.

Each match gives its id, kind, name, where it is, its size and dates, its uses in short ("in 3 games, used in 2") and `next_tool`, the tool to use with it next. Pass an answer's `next_after` for the next 20. `changed` works for everything; only library assets, kept copies and films have a `kept` time, and only films, games and asset projects a `last_used` one. Days are UTC. A game, kind, tag or collection that isn't there is refused with the names that are: pick from those rather than guessing again. In a game's chat it sees only that game and the games the person has named. It never gives a file's contents, a recipe, a chat's text, a key or a setting's value.

Before you make a thing a game needs, look for one the person already has: `{"for_game":"<the game's id>","words":"barrel","kinds":["model"],"look":true}`. The answer's `items` are the best 12 at most: what the game already holds (`from: game`), the person's library (`from: library`, with its `version`) and the parts of the plugins on for the game (`from: plugin`), each with why it matched and, for a model, its size in metres, its triangles and, when it was made with some, its `controls`: what the person can change on it, such as a coat's colour. A library model is found by those words too, so "jacket" finds a figure whose coat colour is also called that. `look` adds one numbered sheet of their pictures to judge by. Use what the game holds as it is; a library item marked `already_in_game` is there too. Copy a library model in with import_game_library_model; the person adds any other kind from their Library themselves. Take a plugin's part with take_plugin_parts, and one whose `when` is "asked" only when the person asks for it. `not_on` names plugins with a match that aren't on for the game, and `not_brought` ones that are on but whose files the game doesn't have yet: only the person switches a plugin on or brings its files in, from the game's Plugins list, so ask once. Only `words`, `kinds` and `look` go with `for_game`.

To mark what you found, label_studio_items tags the `ids`, makes them favourites or puts them in a collection, and its answer's `undo` number, given back by itself, undoes that.

Removing needs the person's yes. When they ask to clear things out, find them first (`used: nowhere` is usually right), then call remove_studio_items with their `ids` and no `ask`: nothing moves, and you get what would go, its size, what still uses it, what stays and why, and a `list`. Tell the person in a sentence or two, then call it again with `ask` set to that `list`; they answer on a card in the Studio or in your client's own question, and only their yes moves anything, into Recently removed for 30 days. Never put an id in `even_if_used` unless the person said to remove that thing although a game uses it. When the answer says the list changed, show the new one and ask again. put_back_studio_items lists Recently removed and puts things back with no yes needed. Space comes back only when Recently removed is emptied, which only the person does, in Settings > Storage.
