---
title: "Scripting"
description: "Game scripts in Luau or AssemblyScript: the hooks a script answers, every call in the game script API and the rules that keep games the same on every machine."
---

Cashel games are scripted in Luau, the language Roblox games use, or in [AssemblyScript](https://docs.cashel.io/engine/making-games/assemblyscript/), a language much like TypeScript. A script connects to events, such as a touch or a key press, or answers a hook, such as the start of the game or each tick. It calls the game script API to read and change the game.

The [Luau guide](https://docs.cashel.io/engine/making-games/luau/) has patterns and worked examples, and says when a script can keep variables and wait. [Full examples](https://docs.cashel.io/engine/scripting/examples/) has complete code for a timer, a saved best score, a health bar, a shader and controls.

A script can also read and change live data in another app, such as a sheet or a task list, through a [connector](https://docs.cashel.io/engine/making-games/connectors/).

Every call says which script API it was added in. The machine file [game.d.luau](https://docs.cashel.io/machine/game.d.luau) declares the whole API as Luau types, for an editor or an AI agent to check scripts against.
