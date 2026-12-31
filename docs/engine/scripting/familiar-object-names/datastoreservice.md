---
title: "DataStoreService"
description: "Values kept between play sessions, shaped like Roblox's: game:GetService(\"DataStoreService\")."
part: "scripting"
slug: "scripting/familiar-object-names/datastoreservice"
order: 83
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# DataStoreService

Values kept between play sessions, shaped like Roblox's: `game:GetService("DataStoreService")`. They go in the game's save area, which is the game's own, never another game's: for the person playing, on their own device, or in a persistent world, the world's, kept with it on its server and shared by everyone who plays there (one area of the same size for the whole world), so a player's own values go under their `UserId`. The engine reads it once before play starts, so every replay and rollback reads the same values, and a game that reads it is never Verified or ranked. It works in single-player games, playtests, replays and persistent worlds; in a match played online, where a saved value would stay on one player's device, requests stop with a plain reason. `game.save_get`, `game.save_set` and `game.save_remove` are the same area as text.

- `:GetDataStore(name: string)`: The store with this name (1 to 50 bytes), such as `DataStoreService:GetDataStore("Best")`. A store is only its name, so it can be got while the script loads. A scope is refused: put it in the name instead.
- `:GetGlobalDataStore()`: The store called `Global`.
- `.GetOrderedDataStore`, refuses: Stops with an error: a saved value is the player's own, kept on their device, and is never ranked. Keep a best score with `GetDataStore`.
- `:GetRequestBudgetForRequestType(requestType: any)`: 256, the changes a tick's scripts may make to the save area.
