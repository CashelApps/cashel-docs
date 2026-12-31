---
title: "Connectors"
description: "A connector links Cashel Studio to the builder's own apps, such as a task list, a CRM or a sheet."
part: "making-games"
slug: "making-games/connectors"
order: 103
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Connectors

A connector links Cashel Studio to the builder's own apps, such as a task list, a CRM or a sheet. This guide shows how a game reads and changes that live data while it plays. Read it when a game should use the builder's real data.

Connectors: a game can read and change the person's own live data while it plays, such as their CRM's deals, a task list, a sheet or a calendar, through the connectors they added to the Studio in Customize (each an MCP server with its own tools). The world object's `connectors` setting lists what the game may call, connector by connector: `crm: search_deals, update_deal; tasks: list_tasks`, each connector's name as Customize shows it (lowercase letters, digits and `-`, up to 24 characters) and each tool's exact name as the connector names it, at most 8 connectors and 32 tools each. List only the tools the game calls: nothing unlisted can be called, and the person allows each listed tool the first time the game calls it. Never write a key, token, address or account into a game: the connector holds them, and the game names only the connector and its tool. A script calls with `game.call_tool(connector, tool, arguments, tag, wait)` when something happens (a second in, a player asks, once a minute), never every tick: it never waits, at most 16 calls wait at once, and the start-up step can't call.

Its answers: ask only for the rows and fields the game shows: a game played alone at 60 ticks a second is given at most about 272 rows of four short fields (fewer at higher tick rates), never over 16,000 bytes, and anything more is heard as `too_long`; answers that come together are heard in their calls' order; when many arrive at once some are heard on the ticks after, in the same order, so read each answer once, in one script, as each reading costs as much again. The answer comes a few ticks later as the event `tool_result`, heard by every rule's `on_event` and the calling object's, with the call's tag as its note: there `game.tool_result()` is the tool's answer (a table in Luau, JSON text in AssemblyScript) or nil, and then `game.tool_error()` says why: `offline`, `refused`, `late`, `too_long`, or `failed`, alone or with which failure after it as in `failed: sign_in` (`no_connector`, `no_tool`, `sign_in`, `unreachable`, `bad_arguments`, `tool_error`, `too_many`, `not_json`, `stopped`). It is always one of these words: the connector's own message is shown to the person, never given to the game. Connectors shape their answers their own way, so read only the fields the game needs and check each is there. A script forgets everything between calls, so keep what came back with `game.keep` and read it with `game.kept`.

Sample data and playtests: every game plays on its own sample data when no answer comes, as most places a game runs carry no calls out: a shared copy, a browser, an online match and a playtest answer each call `offline`. check_game_edits names a call to a tool the list leaves out, a listed tool no script calls, and calls whose answer no script reads; query_game's overview lists each tool under `connectors` with the scripts that call it. playtest_game never calls a connector: its `tool_answers` stand in for a tool, each naming its `connector` and `tool`, with the tool's `answer` shaped like the connector's own (JSON `null` is an answer too), or the `error` the game hears instead (one of the words above), and the `ticks` after the call it is heard (1 to 65,535, 1 if left out), and no other field; a tool's stand-ins answer its calls in turn, the last one every call after. The report's `tool_calls` lists each call: when (`at`), its `arguments`, what the game heard (`got`) and when (`heard_at`). Prove both: a playtest with answers, checking the game shows them, and one without, where it plays on its sample data.

Game services: stats, crash reports, live settings, lobbies and achievements are called the same way, but only from the game's own server: they come from a plugin's service parts, which take_plugin_parts writes into the world's `services` setting with whom each sends to and what each tool sends, the lines the game's page shows and query_game's overview lists. A call naming a tool or field its service doesn't list, or sending more bytes than it allows, is refused before it leaves the game, and wherever the game plays with no server (alone, a playtest, a shared copy) every call answers `offline`, so the game plays on without them. What a player types can be one of a call's fields and so reach the service: send only what the game's page says is sent. The players share a service's calls a minute: with two or more here, a player whose own character's scripts call past their share (the calls a minute divided by the players here, at least 1) hears `failed: too_many`. Calls by a rule or by an object nobody plays (an NPC, a door) count only against the whole, so have a player's own character's script make the calls they cause. A service also takes at most 360 times its calls a minute in a day, from midnight UTC, and a server started again starts the day again. Never write a service's address or key into a game: the builder sets those up on their server, and take_plugin_parts answers with `server_setup`, the file the server reads, with a blank where each key goes for the builder to fill in there. Read the `api` guide for the exact calls.

A worked example: scripts/board.luau, a rule's script for a job board that shows the person's open tasks: the calls in use, not a board to copy.

```luau
local SAMPLE = {
	{ title = "Paint the harbour sign", done = false },
	{ title = "Count the crates", done = true },
}

function on_tick(dt)
	-- A second in, and once a minute after: never every tick.
	if game.tick() % game.ticks(60) == game.ticks(1) then
		game.call_tool("tasks", "list_tasks", { limit = 8, fields = { "title", "done" } }, "board")
	end
end

function on_event(name, source, target, note)
	if name ~= "tool_result" or note ~= "board" then
		return
	end
	local answer = game.tool_result()
	local tasks = {}
	if type(answer) == "table" and type(answer.tasks) == "table" then
		for _, task in ipairs(answer.tasks) do
			if type(task) == "table" and type(task.title) == "string" then
				table.insert(tasks, { title = task.title, done = task.done == true })
			end
		end
	else
		game.log("tasks: list_tasks gave nothing", game.tool_error())
	end
	-- The board draws game.kept("board.tasks"), and SAMPLE before it is kept.
	game.keep("board.tasks", if #tasks > 0 then tasks else SAMPLE)
end
```

The same board in AssemblyScript, scripts/board.ts, whose arguments and answers are JSON text:

```ts scripts/board.ts
import { game } from "../game";

const SAMPLE = '{"tasks":[{"title":"Paint the harbour sign","done":false}]}';

export function on_tick(dt: f64): void {
  if (<i32>game.tick() % game.ticks(60) == game.ticks(1)) {
    game.call_tool("tasks", "list_tasks", '{"limit":8,"fields":["title","done"]}', "board");
  }
}

export function on_event(source: u32, target: u32): void {
  if (game.event_name() != "tool_result" || game.event_note() != "board") return;
  const answer = game.tool_result();
  if (answer != null && answer.includes('"tasks"')) {
    game.keep("board.tasks", answer);
    return;
  }
  const why = game.tool_error();
  if (why != null) game.log("tasks: list_tasks gave nothing: " + why);
  game.keep("board.tasks", SAMPLE);
}
```
