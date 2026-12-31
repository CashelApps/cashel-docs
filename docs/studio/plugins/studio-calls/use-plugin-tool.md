---
title: "use_plugin_tool"
description: "Runs a tool another plugin opened, and gives what it says: {contract = \"dialogue\", tool = \"add-line\", input = {text = \"Hello\"}}."
part: "plugins"
slug: "plugins/studio-calls/use-plugin-tool"
order: 57
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# use_plugin_tool

Runs a tool another plugin opened, and gives what it says: `{contract = "dialogue", tool = "add-line", input = {text = "Hello"}}`. Name the contract, its version and the tool under `uses` in the plugin file first. The tool has only the powers both plugins list, and only those its maker opened it with. What it changes joins this run's one change, so one Undo takes back both, and what it keeps in its panels stays its own. It runs in the time this run has left, and every tool run this way in one press shares the Studio calls one run may make. When it stops, or the other plugin is off, missing or older, the call fails with why in words and nothing the tool did is kept: catch that and carry on when your plugin works without it. A tool that asks the person a question can't be run this way, nor one of a plugin already in the run, and at most 3 plugins take part in one run. Only a tool the person pressed or the assistant called may use it, never a check, a search or a try-out.

Needs nothing. Since version 9.
