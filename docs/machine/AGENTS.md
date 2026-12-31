<!-- Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence. -->

# Working on a Cashel game

This folder holds a game made with Cashel Studio, or the project an agent opens to work on one. Build the game through the Studio's own tools, which keep every change in the game's history, rather than by editing its files on disk.

## Connect to the Studio

- The Studio's tools come from its MCP server, the `cashel-studio mcp` program.
- Cashel Studio adds it to Claude, Claude Code, Codex, Cursor and LM Studio with one press: **Settings**, then **External apps**, then **Connect**. For another app, that page shows the `mcpServers` setup to copy.
- Check the connection with `list_games`, which lists the builder's games.

## The build loop

Every request goes round the same loop:

1. **Plan.** Call `start_game_request` with the builder's words, short plan steps and what the request will change. However big the change, no design document or style guide has to come first: they are there when the builder wants to use them.
2. **Edit.** Read the game as it is now with `list_game_files` and `read_game_file`, including changes the builder made by hand. Change files with `edit_game_file` or `write_game_file`, or send a list of edits with `apply_game_edits`. Each change applies whole or not at all. In a new game, make it playable with plain shapes before making models.
3. **Play.** Call `playtest_game` with checks that prove the request works. It plays the game without a window and reports faults, what players were told and how the game ran.
4. **Check.** Fix what failed and play again. Prove behaviour with checks and judge looks with pictures. If the Studio says to stop, tell the builder what is done and what is left, and wait for their answer.
5. **Finish.** Call `finish_game_request` with a plain summary and anything not done.

## The builder stays in charge

- Change only what was asked. A change that reaches beyond the request is held until the builder allows it.
- Work starts at once, however big the change. A plan that asks the builder a question, costs money or needs a download waits for their go-ahead. Ask in this chat, or name the step the builder takes in the Studio.
- Sharing the game, sending a test build, submitting it to the Marketplace, paying above the spending limit and sending anything off the computer are the builder's own actions. No tool does them.
- Every change goes into the game's history and can be undone. To take back part of a change when the builder asks, use `read_game_changes`, `read_game_change_steps` and `take_back_game_steps`.

## Good habits

- Scripts read the game's own time, never the clock, so the game plays the same on every computer and when it is played again.
- Ask the guides: `read_game` with `guide` reads one on a topic such as cameras, vehicles or AI characters.
- Let the engine's behaviours, tweens and animation clips do what a script would otherwise do every tick, and keep scripts for the game's own rules and events.

## Read the docs

- The docs: https://docs.cashel.io
- A guide to them for AI tools: https://docs.cashel.io/llms.txt
- The docs tool, to search and read the docs while working: a read-only MCP server at https://docs.cashel.io/mcp, which needs no account.
- Exact shapes, at addresses that never move:
  - https://docs.cashel.io/machine/tools.json: every Studio tool, with its JSON Schema
  - https://docs.cashel.io/machine/game.d.luau: the game script API as Luau types
  - https://docs.cashel.io/machine/edit-group.schema.json: the JSON Schema of a list of game edits
