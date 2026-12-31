---
title: "The game script API"
description: "Game scripts are small Luau programs that set the rules of a Cashel game."
part: "scripting"
slug: "scripting/overview"
order: 1
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# The game script API

Game scripts are small Luau programs that set the rules of a Cashel game. They run in a sandbox, the same way on every player's machine, and reach only the calls these pages list. Start here to see how a script keeps its values, then read the group of calls you need.

Script API version 258. Each call says the version that added it.

**Audience:** builders

A game script is a set of rules over the game's shared state. It is written in Luau and runs inside the engine's sandbox, identically on every player's machine. It can reach only what this page lists: no files, network, clock or Cashel data.

Nothing needs declaring first. The game keeps every value a script sets with its name in quotes, `obj:SetAttribute("coins", 3)` or `game.set(obj, "stats.speed", 2)`, as shared state that is saved and the same for every player, and the first value sets its kind: true or false, a number, a vector, a colour, or text (since script API 146, text, a 3D vector and a colour; a text value also holds a table), or another object (since script API 250). A `state` declaration is optional: it adds what the engine can't guess, such as a tighter range, which costs less to send online.

The list is the allow-list itself. A script that names a `game` function not listed here is refused when it is saved, with the line and the nearest name.
