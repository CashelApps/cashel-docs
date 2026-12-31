---
title: "Limits"
description: "Every script runs within limits, so a game stays fair and quick on every machine."
part: "scripting"
slug: "scripting/limits"
order: 107
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Limits

Every script runs within limits, so a game stays fair and quick on every machine. Unless the game's world keeps its scripts' memory, a script keeps nothing in its own variables between calls, and each call has a work budget it can't go over. This page lists each limit and what happens when a script reaches it.

- **State.** A script keeps no state of its own between calls: a variable declared outside a function cannot be changed inside one, and tables made while the script loads are frozen. A world whose `scripts_keep_memory` is on keeps them, and its scripts can wait; each object that carries a script has its own copy of such a variable there, unless the script has `on_before_step`, `on_after_step` or `on_show`, which run once for all of them, and what a module keeps is one for every script. Keep anything that must last, or that another script reads, in an attribute, `obj:SetAttribute("name", value)`, or in shared state with `game.set`. An attribute keeps a number, true or false, a vector, a colour, another object or text; a text attribute also holds a table, up to 384 bytes of text for one object.
- **Attributes.** A game's scripts can set up to 256 attributes by name, and one object keeps at most 128 shared values, its declared ones included. A game that sets more than 32 keeps on each object only the names its own script uses on itself, and every name a script uses on another object or a module or a rule uses (since script API 250). A name an object doesn't keep reads as nil there, and setting it stops the call with an error that says how to keep it: write the name whole and in quotes in a script on the object, or declare the value in the object's state.
- **Work.** Each call has a work budget, counted the same way on every machine. A call over it stops, its changes are undone, and only that script's call is affected. When the tick's whole budget is spent, the tick's remaining calls are skipped, the same way on every machine, and a playtest's diagnostics count them.
- **Looking scripts.** A world that sets `multi_core_scripts` can run scripts that only look at the world faster, with the very same result on every machine. Each call still pays its own work from the tick's budget.
- **Memory.** Scripts share a memory limit; going over it stops the call with an error.
- **Errors.** A call that stops with an error changes nothing: its `game.set`, `spawn`, `emit` and other changes are undone.
- **Start-up step.** A rule's `on_start`, or a function connected to `game.Loaded`, runs once before the first tick with a budget of 4,000,000,000 work units, the same on every machine. It may make up to 65,535 copies, until the game holds 100,000 objects, and set up to 100,000 values, colours and sizes on them. If it goes over, stops with an error or would make more copies than fit, nothing it built is kept and the game reports the problem.
- **Modules.** A game can have up to 500 modules, each up to 64 KiB of source; modules and scripts share the 4 MiB limit. Each module runs once while the game loads, with a script's load budget, and a chain of modules requiring each other can be at most 32 deep. Modules can't require each other in a loop.
- **Per tick.** A tick may make at most 1,024 copies, raise 64 events and play 64 sounds across all scripts, and set 4,096 values, colours and sizes on copies before they enter play.
- **Batches.** A tick runs its scripts in batches, in this order: the `on_tick` calls, the `on_before_step` calls, the `on_after_step` calls, then the touch and event calls. A limit of one batch of scripts, such as its 1,024 rays, 256 paths or 64 digs that throw out ground, starts again in the next.
- **Save area.** Since script API 16, each game keeps at most 65,536 bytes (64 KiB) for each player: store names, keys and values added up, in at most 1,024 keys. A store's name or a key is 1 to 50 bytes; a value is at most 16,384 bytes (16 KiB). A tick's scripts change it at most 256 times, and the start-up step as many. A save or removal over a limit stops the call with a message naming it. It works in single-player games, playtests and replays; an online game's save requests stop with a plain reason until saving online is decided.
