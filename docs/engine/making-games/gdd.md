---
title: "GDD"
description: "A GDD, or game design document, says what a game is, how it looks and how it is won and lost."
part: "making-games"
slug: "making-games/gdd"
order: 147
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# GDD

A GDD, or game design document, says what a game is, how it looks and how it is won and lost. Typing /GDD asks the assistant to fill it in from the game itself, as suggestions the builder keeps or dismisses. Read this guide to see how it is filled.

# Filling the game's design document (/GDD)

Typing /GDD asks for this: fill and update this game's design document (GDD) from the game itself: what it is, how it looks, who you play, its world, how it is won and lost, and every other rule the game keeps. Everything you write waits on the design page for the person: they keep or dismiss each suggestion, or Accept all. Nothing you suggest is followed, and nothing they kept changes, until they keep it.

1. Call fill_game_design with only the game. It answers with the document as it is (the pitch, every section, every rule with its id, who wrote it and what waits for Keep) and the game's code: every script, module, screen script and shader, with its lines and whether this chat has read it.
2. Read the whole game. read_game_file every code file it lists, whole (page a long one with `offset` until its last line). read_game with parts ["art", "state", "inputs", "rules", "ai"] for the title, art sheet, shared state, controls, rules and AI characters (read again with fewer parts if it was cut; when one part is too long for any read, read_game_file `game.json` whole instead, paging with `offset`: it holds them all). query_game `overview`, then `outline` and `places`, for the scenes, the objects that matter, the player's start, checkpoints and exits; read_game_file `game.json` for the `ending`. fill_game_design refuses suggestions until every code file and those parts have been read whole in this chat as they are now, and names what is left. Understand it in detail: how the player moves and what each control does, what each script does and when, the numbers that matter (lives, health, speed, timers, scores, costs, spawn counts), what ends the game, the enemies, items, levels and screens.
3. Write what the game does as rules, short and plain, each true of the game as it is: "The player has three lives and loses one on touching water.", "Gulls steal a parcel when they touch the boat.", "Pixel art at 320 by 180, scaled up without smoothing." Put each in the section it belongs to: Pillars (what the game is about), Look and feel, Player, World, Win, Lose, Always and Never (what every change must keep, or must never do, as the game shows it). When a topic fits none of the document's sections (enemies, items, levels, story, economy, vehicles, controls), give a new section in `sections` with its title and what it holds, and put its rules in it. Give each suggestion `from`: where you read it, as a file and line, an object or a setting ("scripts/lives.luau:12", "the boat object's speed").
4. Update what is there. A kept rule the game no longer matches gets `change` with its id and the words that are true now; one the game has dropped gets `remove`, with `from` saying why. A rule the person wrote is their design: when the game breaks it, say so in your reply and ask which is right rather than suggesting a change, unless the game clearly moved on at their word. Leave a rule that still holds as it is, and leave the Game plan's milestones alone. A suggestion the document already says is left out.
5. Never suggest a word to the assistant as a rule ("keep going", "looks good", "do it"), a guess at what the person might want, or an idea of your own for the game: only what the game shows, or what the person has said in this chat. Give the pitch in `pitch` (a sentence or two on what the game is) when the document has none or it no longer fits.
6. Call fill_game_design once with all of it: the pitch, the new sections and every rule. A second /GDD later takes the place of what this one left waiting. Then tell the person in a few lines how many suggestions wait, section by section, and that they review them on the design page (the GDD button on the title bar): Keep or Dismiss each, or Accept all. Change nothing in the game.

A rule is at least 3 words; where it was read (`from`) is at most 200 characters; one run suggests at most 200 rules; a new section's title is at most 40 characters.
