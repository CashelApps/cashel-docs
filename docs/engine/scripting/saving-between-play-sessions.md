---
title: "Saving between play sessions"
description: "These calls keep text under a key on the player's device, so it is still there next time they play."
part: "scripting"
slug: "scripting/saving-between-play-sessions"
order: 13
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Saving between play sessions

These calls keep text under a key on the player's device, so it is still there next time they play. Use them for best scores, unlocked levels and settings. To save and load the whole world, see the world save calls in Events, sounds and controls.

## `game.save_get(store, key)`

The text saved under a key in one of the game's stores, or nil. The save area is the game's own, for the person playing, kept on their device between play sessions; in a persistent world it is the world's, kept with it on its server and shared by everyone who plays there (one area of the same size for the whole world), so a player's own values go under their `UserId`. The engine reads it once before play starts, so every machine, replay and rollback reads the same values. A game that reads it is never Verified or ranked: a saved value is the player's own claim. `DataStoreService` saves tables, numbers and true or false over these three functions.

Takes:

- `store` (text): the store's name, 1 to 50 bytes
- `key` (text): the key, 1 to 50 bytes

Returns `value` (text or nil): the saved text, or nil.

Stops with an error when it is called outside a hook, while the script loads; or the store's name or the key is not 1 to 50 bytes of text with no control characters; or the game is a match played online: a saved value stays on its player's device, so only a persistent world, which keeps its own, can use the save area online.

Added in script API 16.

## `game.save_set(store, key, value)`

Saves text under a key in one of the game's stores, at once (nothing waits). The change is part of the game's state: a rollback undoes it, a call that stops with an error keeps none of its saves, and the engine writes only what was really played to the player's device, while the game plays and when it ends. A persistent world's server saves it with the world.

Takes:

- `store` (text): the store's name, 1 to 50 bytes
- `key` (text): the key, 1 to 50 bytes
- `value` (text): the text, at most 16,384 bytes

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the store's name or the key is not 1 to 50 bytes of text with no control characters; or the value is not text, or is longer than 16,384 bytes (16 KiB); or the save area would hold more than 65,536 bytes (64 KiB) of names and values, or more than 1,024 keys; or the scripts already changed the save area 256 times this tick; or the game is a match played online: a saved value stays on its player's device, so only a persistent world, which keeps its own, can use the save area online.

Added in script API 16.

## `game.save_remove(store, key)`

Takes a key out of one of the game's stores and returns the text it held, or nil when it held none.

Takes:

- `store` (text): the store's name, 1 to 50 bytes
- `key` (text): the key, 1 to 50 bytes

Returns `value` (text or nil): the text it held, or nil.

Stops with an error when it is called outside a hook, while the script loads; or the store's name or the key is not 1 to 50 bytes of text with no control characters; or the scripts already changed the save area 256 times this tick; or the game is a match played online: a saved value stays on its player's device, so only a persistent world, which keeps its own, can use the save area online.

Added in script API 16.
