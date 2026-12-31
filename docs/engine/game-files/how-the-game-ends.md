---
title: "How the game ends"
description: "An ending says how a game is won and, if it can be, lost, written as checks in plain words."
part: "game-files"
slug: "game-files/how-the-game-ends"
order: 404
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# How the game ends

An ending says how a game is won and, if it can be, lost, written as checks in plain words. The Studio plays the game through from its real start to prove the ending can be reached. This page lists the checks an ending can use.

`set_ending` says how the game is finished (from format 21), and the Studio can play it through from the game's real start with its built-in players to check it can be finished. A `win` ending has `says`, the win in plain words the person reads (1 to 300 characters), and `win`, the checks that must all come true: each a `reaches`, `touches`, `removed`, `near` or `became`, or a `before` of them when the order matters, in the playtest's own words. Its optional `lose` lists what loses the game first, each a `reaches`, `touches`, `removed`, `near` or `became`, such as the player's lives becoming 0. A game with no ending, as a survival or sandbox game, is a `session`: its `says`, its `seconds` (more than 0 and up to 3600), and `goals` and `lose` as a win has, at least one of them: every goal comes true within the session and nothing in `lose` does. Each list holds at most 16 checks. Every check is judged from the game's own state as it plays. `game.json` holds it as `ending`, and the text form as an `ending` block of JSON behind `| ` after the art-direction sheet. A game moves to format 21 when it first says how it ends, in the same change; `set_ending` with no `ending` takes it away and keeps the format.
From format 38, an ending also accepts `passes` (get ahead after being level or behind, along a lane/laid road or a direction) and `holds` (a carried item's amount across all slots). Both work in `win`, session `goals`, `lose` and the simple checks inside an ordered `before`. Use `passes` for first place rather than merely reaching the finish, and `holds` for gathering or crafting, rather than a shared-state stand-in. Playtests judge and replay these checks the same way. Only endings using these checks move to this format; removing them or undoing keeps it, and older readers refuse it.
From format 73, an ending may name up to 8 `parts`, shortest first: each a `name` (1 to 40 letters, digits, hyphens or underscores, such as `first-round`), its `says` and `ends`, 1 to 16 checks of the kinds a win holds that all come true where the part ends, such as a match's first round. A playthrough can play from the game's real start to the end of one part, with the ending's own losses, when the whole game takes longer than a run may. Only endings naming parts move to this format.
