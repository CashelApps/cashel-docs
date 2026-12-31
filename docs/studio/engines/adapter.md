---
title: "Write an adapter"
description: "The tools an engine adapter answers, a small working example, and the optional features that let the assistant play, test and see a game."
order: 2
kind: reference
---

An adapter is one JavaScript file, `adapter.mjs`, that sits between Cashel Studio and an engine's program. The Studio asks it to create, run and stop a game, and the adapter does that in the engine's own way. An engine with its own MCP server can answer the same tools itself, in any language, and needs no adapter. The Studio starts that kind of engine with no arguments.

Most builders have an AI agent write it, through **Set up with my agent**. This page is what the agent and a builder checking its work need to know.

## How the Studio talks to it

- The Studio runs the adapter with one argument, the path of the program the builder chose. The working folder is the game's folder, except for `create` and `import_asset`, which run in an empty temporary folder, and `build`, which can run in a copy of the game.
- Each start gets a new, empty home folder, so the engine won't find settings or a licence kept in the builder's own.
- Messages follow the June 2025 version of MCP over standard input and output, one JSON message a line. The adapter answers `initialize`, `tools/list` and `tools/call`. The Studio's `initialize` message names the exact version, and the adapter answers with the same one.
- Each tool's answer is JSON, sent as the text of the first content item.
- Every answer has 15 seconds and may be up to 8 MB.
- The Studio can open a new connection for each action, so the adapter keeps nothing it needs later in memory.
- When the connection closes, the adapter stops any program it started.

## The four tools every adapter has

| Tool | It is given | It answers |
|---|---|---|
| `create` | `{"name":"My game"}` | `{"files":[{"path":"game.json","text":"{}"}]}`, with the project file among them |
| `run` | `{"headless":false,"seed":1}` | `{"started":true}` once the game has started |
| `events` | `{}` | `[]`, or a list of what happened |
| `stop` | `{}` | `{"stopped":true}` once the game has stopped |

`create` answers with text files and the Studio writes them. It can give up to 128 files, each up to 1 MB and 4 MB together, with paths inside the game's folder and no hidden folders.

An event has a `kind` of `info`, `log`, `warning` or `error`. An error can add the engine's own words, the file and the line, so the assistant knows what to mend:

```json
{"kind":"error","text":"speed is not a number","file":"game.json","line":4}
```

Leave passwords and other private details out of events.

## A working example

This adapter connects a made-up engine called Lighthouse, whose program plays a game when it is started with `--play game.json`. It needs no packages.

```js
// adapter.mjs: connects a program that plays a game with "--play game.json".
import { spawn } from "node:child_process";
import { createInterface } from "node:readline";
import { setTimeout as wait } from "node:timers/promises";

const program = process.argv[2]; // The engine's program, chosen by the builder.
let game;
let problem = "";

const tools = {
  // Answer with a new game's files. The Studio writes them.
  create: ({ name }) => ({
    files: [{ path: "game.json", text: JSON.stringify({ name, colour: "skyblue" }, null, 2) }],
  }),
  // Start the game. The working folder is the project's folder.
  run: async () => {
    tools.stop();
    problem = "";
    const started = spawn(program, ["--play", "game.json"], { stdio: ["ignore", "ignore", "pipe"] });
    game = started;
    // Everything on the error output counts as a problem here. Leave out an
    // engine's ordinary log lines, if it writes them there.
    started.stderr.on("data", (text) => { problem = (problem + text).slice(-2000); });
    started.on("error", () => { problem = "The engine did not start."; });
    started.on("exit", (code) => {
      if (game === started && code !== 0) problem ||= "The engine closed with an error.";
    });
    await wait(300); // Long enough to hear about a game that fails at once.
    return { started: true };
  },
  events: () => (problem ? [{ kind: "error", text: problem.trim(), file: "game.json" }] : []),
  stop: () => {
    const last = game;
    game = undefined;
    last?.kill("SIGKILL");
    return { stopped: true };
  },
};

const answer = async (method, params) => {
  if (method === "initialize") {
    return {
      protocolVersion: params.protocolVersion,
      capabilities: { tools: {} },
      serverInfo: { name: "lighthouse", version: "1.0.0" },
    };
  }
  if (method === "tools/list") {
    return { tools: Object.keys(tools).map((name) => ({ name, inputSchema: { type: "object" } })) };
  }
  if (method === "tools/call" && Object.hasOwn(tools, params.name)) {
    const value = await tools[params.name](params.arguments ?? {});
    return { content: [{ type: "text", text: JSON.stringify(value) }] };
  }
  throw new Error("Unknown request");
};

// One JSON message a line. The loop ends when the Studio disconnects.
try {
  for await (const line of createInterface({ input: process.stdin })) {
    const { id, method, params } = JSON.parse(line);
    if (id === undefined) continue;
    let reply;
    try {
      reply = { result: await answer(method, params) };
    } catch (error) {
      reply = { error: { code: -32603, message: error.message } };
    }
    process.stdout.write(JSON.stringify({ jsonrpc: "2.0", id, ...reply }) + "\n");
  }
} finally {
  tools.stop(); // Never leave a game running, whatever ended the loop.
}
```

To use it with another engine, change the arguments given to `spawn`, the project file's name and the text a new game begins with.

## The engine's details

The Studio keeps a connection's details beside its files. An agent fills them in as part of its proposal, and every field is needed:

```json
{
  "protocol": 1,
  "id": "lighthouse",
  "publisher": "local",
  "name": "Lighthouse",
  "version": "1.0.0",
  "runtimeVersion": "1.2.3",
  "platforms": ["linux-x64"],
  "marker": "game.json",
  "create": "adapter",
  "launch": "mcp",
  "runtime": "external",
  "permissions": ["files", "network"],
  "capabilities": ["project", "run", "events"],
  "references": [],
  "requirements": "Install Lighthouse 1.2.3.",
  "instructions": "Choose an empty folder for a new game.",
  "check": "Play the game, change the colour, then play it again."
}
```

| Field | What it says |
|---|---|
| `version`, `runtimeVersion` | The connection's version, and the engine's own. Each has three parts. |
| `platforms` | Where it was tried: `linux-x64`, `linux-arm64`, `darwin-arm64`, `darwin-x64` or `win32-x64`. `darwin` is Mac. |
| `marker` | The project file's name. |
| `create` | `adapter` when the adapter makes new games, `file` for one fixed starting file, or `none` to open existing games only. |
| `launch` | `mcp` for an adapter or an engine's own MCP server. `file` or `folder` for a program the Studio starts directly. |
| `runtime` | `external` when each builder installs the engine, or `bundled` when its program is in the package. |
| `permissions` | Always both `files` and `network`, because the Studio can't limit what a connected program does. |
| `capabilities` | What the connection can do. `project`, `run` and `events` are always there. |
| `references` | Up to 8 `https` links to the engine's official manual. The assistant can find the links, but not search the text behind them. |

## Let the assistant play the game

These features are optional. List one in `capabilities` only when it works, since the check tries each of them.

Most need one more tool, `step`, which moves the game on by a number of frames with controls held:

```json
{"frames":120,"hz":60,"input":[{"from":0,"to":60,"action":"right"}],"picture":true,"scene":true}
```

A control is held from its `from` frame up to, but not including, its `to` frame. The answer always gives `frames`, the number completed, and adds a part for each feature:

| Feature | What `step` answers with | What it opens up |
|---|---|---|
| `input` | `accepted`, the number of controls used, and a readable `state` at the end | The assistant can play the game |
| `facts` | `facts`, from 1 to 256 named numbers, words or yes/no values | With `input`, saved tests, such as "the score is 3 after ten seconds" |
| `scene` | `nodes`, from 1 to 256 objects with `id`, `name`, `kind`, `x`, `y` and `visible`, and `z` in 3D | The list of objects in the game |
| `pictures` | `picture`, with `width` 320, `height` 180, `origin` as `top-left` or `bottom-left`, and the RGBA pixels in base64 as `rgba` | The assistant can see the game |
| `replay` | With `input`, `exactState` set to true, when the same controls always end in the same `state` | Tests that repeat exactly |

Three more work differently:

| Feature | What it needs | What it opens up |
|---|---|---|
| `stream` | `input` and `pictures`, with the game kept running between short steps | Playing in the Studio's own Game window |
| `assets` | An `import_asset` tool given `name` and `base64`, answering with the bytes' `sha256` | Adding files from the Library |
| `build` | A `build` tool answering with a file `name` and up to 4 MB of `base64` | The assistant can make and check a build |

For `stream`, `run` is also given `"live":true`, and each `step` covers 1 to 8 frames. It carries the held `keys`, and sometimes a `pointer` with `x` and `y` from 0 to 1 and whether it is `down`. After the first picture, when nothing has changed on screen, the answer can say `"unchanged":true` in place of a picture.

## Start small

Get the four tools working first, and save the engine. Then add `input` and `facts`, which let the assistant test its own work, and `pictures` after that. Each change to the adapter needs a new check.
