---
title: "Values kept between calls"
description: "A script forgets its own variables after each call."
part: "scripting"
slug: "scripting/values-kept-between-calls"
order: 8
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Values kept between calls

A script forgets its own variables after each call. These calls keep a value under a key until a later call changes it, such as a target a bot picked or the object that runs the match. Use them when a script needs to remember something from one call to the next.

## `game.keep(key, [value])`

Keeps a value under a key until a later call changes it: what a script found or decided, such as the match's object, each bot's target or the splats it placed, so the next call reads it with `kept` instead of looking it all up again. A script's own globals and tables go back to how they loaded after every call; these do not. The keys are the game's, shared by all its scripts, so give a script's keys a beginning of their own, such as "orders.". The value is text, kept as it is; in Luau it may also be a number, true or false, or a table of them (a list, or text keys only), kept as JSON text behind one NUL byte (as is text that starts with one) and read back as it was given. Nil forgets the key. Kept values are part of the game's state: a call that stops with an error keeps none of its changes, a rollback undoes them, and a saved game and a player who joins late get them; they work in online games, and are never written to the player's device (that is `save_set`). In a big world, where each player's computer runs only their own character, the server runs the scripts and keeps the values, and a player's computer has them only as they were when it joined. It costs 0.1 µs of work, and 0.1 ns for each byte of the key and the value, and of the value it replaces.

Takes:

- `key` (text): the key, 1 to 50 bytes
- `value` (kept, optional): the value, or nil to forget the key

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the key is not 1 to 50 bytes of text with no control characters; or the key or the value isn't text (UTF-8); or the value, as text, is longer than 16,384 bytes (16 KiB); or the kept values would hold more than 65,536 bytes (64 KiB) of keys and values, or more than 1,024 keys; or in Luau, the value holds something JSON can't (a function, an object, a number that isn't finite, a table with other keys, or a table more than 32 deep).

Added in script API 91.

## `game.kept(key)`

The value `keep` kept under a key, or nil when none is: in Luau as it was given (a table comes back as a new table each call); in every other language as text, a Luau value as its NUL byte and JSON text. It costs 0.1 µs of work, and 0.1 ns for each byte of the key and the value.

Takes:

- `key` (text): the key, 1 to 50 bytes

Returns `value` (kept or nil): the value, or nil.

Stops with an error when it is called outside a hook, while the script loads; or the key is not 1 to 50 bytes of text with no control characters; or the key isn't text (UTF-8); or in Luau, the value kept under the key starts with a NUL byte but isn't the JSON text after it that Luau keeps (another language's script kept it so).

Added in script API 91.
