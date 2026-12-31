---
title: "Staying in charge"
description: "What an AI agent can't do on its own in Cashel Studio, what waits for the builder's yes, and how every change is undone."
order: 3
---

An AI agent builds the game, but the builder stays in charge of it. A plan that costs money and a change that goes beyond the request wait for a yes, and a few actions are the builder's alone.

## What waits for a yes

- **Plans with a question or a cost.** A plan that asks the builder something, makes something that costs money or downloads something to the computer waits until the builder says go ahead. Any other plan is built at once, however big it is.
- **Held changes.** A change that reaches beyond what was asked is held. It shows as a card above the message box in the game's chat, with the agent's reason, until the builder allows it or not.
- **A plugin's own programs.** A plugin tool that opens another program on the computer, such as Blender, or runs a program of its own, asks first. An agent connected from another app asks before every run and shows what it is about to send. See [Use a plugin or an app bridge](https://docs.cashel.io/studio/your-ai/connect/#use-a-plugin-or-an-app-bridge).

An agent connected from another app asks in its own chat, or names the step the builder takes in the Studio.

## What only the builder does

No tool reaches these. They are the builder's own actions in the Studio:

- sharing the game
- sending a test build
- changing who can see it
- connecting a code repository
- adding a plugin and switching it on for a game
- paying for generation above the spending limit
- sending the game off the computer
- saying go ahead to a plan that waits
- letting a change reach beyond what was asked

An agent can fill in a draft for the Cashel Marketplace, check it and ask the builder to send it. It goes to Cashel only when the builder presses **Send** in the Studio. The Marketplace isn't open yet.

## Every change can be undone

Every change to a game goes into its history, with who made it and why. **Changes** in the game's title bar lists them all. **Undo** beside a change takes that one back, **Put back** returns it, and **Go back here** returns the whole game to how it was then. Those buttons are the builder's own.

An agent can also undo part of a change when the builder asks: `read_game_changes` lists the changes, `read_game_change_steps` numbers the steps inside one, and `take_back_game_steps` puts just those steps back as they were. That is a new change too, so it can be undone in turn. When the steps picked need other steps, the agent says which and asks before taking back more.

## Who sees what

A game stays on the builder's computer until the builder shares it. An agent connected from another app sends what it reads to its own AI, as it does with any other project.
