---
title: "How an agent works in the Studio"
description: "The loop every request follows, whichever AI makes it: plan, edit, play and check, with the tools for each step."
order: 2
---

The Studio's own assistant and a builder's own agent use the same tools in the same way. Each request is planned, built, played and checked, and then the agent says what it did.

## The loop

1. **Plan.** Call `start_game_request` with the builder's words, short plan steps and what the request will change. However big the change, no design document or style guide has to come first: they are there when the builder wants to use them. A plan that asks the builder a question, costs money or needs a download waits for their go-ahead.
2. **Edit.** Change the game's files with `edit_game_file` or `write_game_file`, or send a list of edits with `apply_game_edits`. Each change applies whole or not at all. In a new game, make it playable with plain shapes and play it before making models.
3. **Play.** After a change to how the game plays, call `playtest_game` with checks that prove the request works. It plays the game without a window and reports faults, what players were told and how the game ran.
4. **Check.** Fix what failed and play again. If the same thing still fails after a few tries, stop and tell the builder what is done and what is left.
5. **Show.** Call `finish_game_request` with a plain summary and anything not done.

[Studio tools](https://docs.cashel.io/studio/tools/) lists every tool, and [Playing and testing](https://docs.cashel.io/studio/tools/playing-and-testing/) covers the checking step.

## Good habits

- **Change only what was asked.** A change that reaches beyond the request is held, and a card above the message box asks the builder about it.
- **Read before writing.** `list_game_files` and `read_game_file` show the game as it is now, including changes the builder made by hand.
- **Prove with checks, judge looks with pictures.** A check in a playtest proves that something happens. A picture shows how it looks.
- **Use the game's time, not the clock.** Scripts read the game's own time, so the game plays the same on every machine and when it is played again.
- **Ask the guides.** `read_game` with `guide` reads a guide on a topic such as cameras, vehicles or AI characters. The same guides are in [Making games](https://docs.cashel.io/engine/making-games/).

## Keep the agent's notes in the game's folder

A file called `AGENTS.md` in the folder an agent works in tells it how to work there. The docs offer a starting one at [/machine/AGENTS.md](https://docs.cashel.io/machine/AGENTS.md): save it as `AGENTS.md` in the game's folder or the project folder the agent opens. It tells the agent to reach the game through the Studio's tools, follow the loop above, and read these docs.
