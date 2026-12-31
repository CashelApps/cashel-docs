---
title: "Engines"
description: "The game engines Cashel Studio works with, and how a builder connects another one, shares the connection and publishes the games made with it."
---

Cashel Studio works with more than one engine. Some come with a connection already, and [Engines in the Studio](https://docs.cashel.io/studio/engines/engines-in-the-studio/) lists them. A builder who uses another game engine, or has written one, can connect it to the Studio. The builder and their AI agent then make games for that engine in the Studio, with the project files, chat and play button in one place.

A connection is private until the builder decides to share it. Connecting needs no Cashel account and sends nothing to Cashel. The builder's own AI agent and the engine's program can still use the internet.

## From an engine to a published game

1. **Connect it.** Point the Studio at the engine's program, or let an AI agent write the connection. See [Connect an engine step by step](https://docs.cashel.io/studio/engines/connect/).
2. **Add more, if the engine allows it.** A small file called an adapter lets the assistant play a game, read its state and take pictures. See [Write an adapter](https://docs.cashel.io/studio/engines/adapter/).
3. **Share it.** Send the connection to Cashel for review, so other builders can install it. This isn't open yet. See [Share an engine](https://docs.cashel.io/studio/engines/share/).
4. **Publish the games.** See [Publish a game from another engine](https://docs.cashel.io/studio/engines/publish-games/) for what works now and what is planned.

## Which engines can be connected

Any engine with a program that runs on the builder's computer and opens a project from a file or a folder. An engine with an MCP server of its own can be used directly.

The builder needs the right to use the engine this way, so its licence comes first. The Studio turns down a custom connection with Unity, Godot, Cashel or another engine it handles separately anywhere in its name. Each of those either has a connection of its own or needs separate permission.
