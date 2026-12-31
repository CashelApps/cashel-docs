---
title: "Connect an AI agent"
description: "How a builder connects Claude, Claude Code, Codex, Cursor, LM Studio or another MCP app to Cashel Studio with one press, and what to try when it doesn't connect."
order: 1
---

Cashel Studio connects to the AI apps a builder already uses. The app then works on the builder's games with the Studio's own tools, through the account the builder already has with it.

The app reaches the Studio through the Model Context Protocol (MCP), the common way AI apps call other programs. The Studio's MCP server is the `cashel-studio mcp` program, which the Studio sets up by itself.

## Connect with one press

In the Studio, press **Account** at the bottom of the bar on the left, then **Settings…**, then **External apps**. **Use the Studio from other apps**, at the bottom of the list in **Customize**, opens the same page. Each app has its own **Connect** button, and each uses that app's own way of adding an MCP server, so nobody types a path:

| App | What Connect does |
|---|---|
| Claude (the desktop app) | Writes a small Cashel Studio extension and opens it in Claude, which shows its Install box. |
| Cursor | Opens Cursor's install link, and Cursor asks before adding it. |
| Claude Code | Runs Claude Code's own `claude mcp add` command. |
| Codex | Runs Codex's own `codex mcp add` command, or adds the setup to Codex's settings file for the Codex app. |
| LM Studio | Opens LM Studio's add link, and LM Studio asks before adding it. Then start a new chat with a model that can use tools. |
| Another app | Shows the `mcpServers` setup to copy into the app's MCP settings. |

The first press shows what it will run or write. The second press is the yes.

When an app's command isn't there or fails, the page shows the one line to paste into a terminal instead.

The Studio only changes a setup it made itself. A `cashel-studio` entry the builder wrote by hand is shown as the builder's own and left as it is.

## Use it from a terminal

The same page can add the `cashel-studio` command to the computer's terminal. **Set up** adds it, and **Remove** takes it away again.

## Check it is connected

The app's row says **Waiting for** the app until it starts the Studio's tools, then **Connected** once it uses them. Start a new chat in the app and send a first message such as:

```text
Using Cashel Studio, list my games and open the newest one.
```

## What the app can do

- **The builder's own games.** The app works on the games on this computer, the same ones the Studio shows.
- **Every change is in the history.** Its changes show in the game's history as an outside agent's, and can be undone like any other.
- **The builder still says yes.** Plans and held changes still wait for the builder. The app asks in its own chat, or names the step to take. See [Staying in charge](https://docs.cashel.io/studio/your-ai/staying-in-charge/).
- **The plugins a game has on.** The app can use the tools of a plugin the builder switched on for that game, such as a bridge to Blender. See [Use a plugin or an app bridge](#use-a-plugin-or-an-app-bridge).
- **Not the websites or phone apps yet.** The claude.ai website and the Claude, ChatGPT and Codex phone apps can't reach the Studio on a builder's computer yet.

The connected app sends what it reads from the game to its own AI, as it does with anything else it works on.

## Use a plugin or an app bridge

An app bridge is a plugin that works in another program on the computer, such as Blender, and brings the result back into the game. A connected app uses it with the same choices the builder made for the Studio's own assistant:

1. Press **Customize** on the bar on the left, then **Plugins**, then **Add**. Add the plugin, and say yes to the programs it opens or runs.
2. Open the game and press **Plugins** in its title bar, then switch the plugin on for that game.
3. Ask the app for what the plugin does, for example:

```text
Using Cashel Studio, make the barrel in my harbour game lighter with the Blender bridge.
```

The app reads what the game's plugins offer with `read_plugin_tools` and runs one with `run_plugin_tool`. Before a tool opens another program, or runs one of its own, the Studio asks the builder in the app's own prompt. The question names the tool and the game and shows what the app is about to send. **Run it once** is a yes to that run alone, so the next run asks again. After a no, the Studio doesn't ask about the same run again.

A tool that stays inside the Studio runs without a question. Either way, what it changes in the game is one change in the history, with the plugin's name on it.

To stop a plugin's program for the Studio's assistant and every connected app, set its tool to **Off** in **Customize**. To stop the whole plugin, switch it off for the game.

## When it doesn't work

| What happens | What to try |
|---|---|
| Cursor's link does nothing | Open Cursor once so the computer learns its links, then press Connect again. |
| LM Studio's link does nothing | LM Studio needs version 0.3.17 or newer. Update it, open it once, then press Connect again. |
| Claude's Install box doesn't appear | Press **Show the file**, then drag the file into Claude's window. |
| The app says it can't start the server | Press **Reconnect**, or Disconnect and Connect again. This happens after the Studio moves to another folder. |
| A bridge doesn't run and the app says it can't ask | That app can't show the Studio's questions. Press the tool's own button in the Studio instead, or ask the Studio's assistant. |
| A bridge doesn't run while auto mode is on | Auto mode asks the builder nothing, so what needs a yes is skipped. Switch auto mode off for the game and ask again. |
| The app says the builder was asked 3 times in a row | The Studio stops asking about plugin tools after three questions without a yes. Start a new session in the app, and it can ask again. |
| The app says a plugin's files changed | The plugin was updated since the builder said yes to its programs. Look at it again in **Customize** and say yes there. |
| On a Mac, Connect is turned down | Move Cashel Studio into Applications first. A Studio opened straight from a download or a disk image can't be connected, since that place goes away. |

To remove it from Claude, open Claude's Settings, then Extensions, and remove Cashel Studio. For the other apps, press **Disconnect**.
