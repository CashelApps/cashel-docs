---
title: "A first game with the assistant"
description: "How a builder makes a first game with the Studio's own assistant: describe it, read the plan, let the assistant build and play it, then play it."
order: 3
---

The quickest way to start is to describe a game to the Studio's assistant. The assistant plans it, builds it, plays it to check it works, and then hands it over.

## Before starting

The assistant runs on an AI model the builder chooses:

1. Press **Account** at the bottom of the bar on the left, then **Settings…**.
2. Press **AI models** in the list.
3. Under **Connect a provider**, sign in to OpenRouter in the browser. It also has free models with daily limits. A key from a provider such as Anthropic, OpenAI or Google works too, and so does the address of a model running on this computer.

A builder who already uses Claude Code, Codex or Cursor can [use that instead](https://docs.cashel.io/studio/your-ai/).

## Start a new game

Press **Home**, the first button on the bar on the left. The box in the middle of the page says **What do you want to make?**

The name beside **Send** is the engine the game will use, and pressing it chooses another. This page uses Cashel Engine, which [comes separately](https://docs.cashel.io/studio/engines/engines-in-the-studio/). **Starter world and settings**, under the box, picks a scene to begin with. It can be left alone.

**New game** on the **Games** page is the other way in. It asks for the engine, the kind of game and a name one at a time.

## Describe the game

The first message says what the game is, in plain words: what the player does, how the game is won or lost, and how it should look. Reference pictures can go in with it. For example:

> A small 3D park at sunset. The player walks round collecting ten glowing coins before the timer runs out. Low-poly, warm colours.

A short description is fine. The assistant asks when something important is missing.

Press **Send** or Enter. The game opens with its chat in the middle and the game on the right, and the assistant starts work.

## Read the plan

The assistant shows its plan in the chat as short steps and starts building at once, however big the change is. The builder can read the steps, say what to change or take a change back while the work goes on.

A builder who would rather see the whole plan first can search the Studio's commands (Cmd+K on a Mac, Ctrl+K on Windows) for **Describe a new game**. Cashel drafts the name, the rules and the plan on a card, and the builder can change any of it before pressing **Create**. The rules and the plan become the game's design document, which also holds the game's art style, and the assistant follows it.

The assistant waits only when its plan asks the builder something, costs money or downloads something to the computer. A card above the message box asks for the answer, and then it builds.

## Let it build and check

The assistant builds the game in small steps. It makes it playable with plain shapes first, then adds models, materials, light and sound. After each change it plays the game by itself and reads what happened: faults in scripts, what the player was told, and whether the game ran smoothly. When a check fails, it fixes the game and plays again.

The game's view follows the work, and a line at the bottom of it says what is being made. **Stop**, where **Send** was in the message box, stops the assistant.

When it is done, it says what it built and anything it didn't finish.

## Play it

Press **Play** at the bottom of the game's view, then click the view once so the game takes the keys. While playing:

| Key | What it does |
|---|---|
| Alt+P | Shows the game and plays it, or starts it again |
| Esc | Leaves the full view, then stops the game |
| F8 | Leaves the game's camera to fly round the scene, and goes back to it |
| F11 | Full screen on or off |
| Shift+F1 | Frees the mouse pointer from the game |
| `` ` `` or § | Shows the frame rate and the engine's settings |

The game's own keys are under **Controls** in **Game settings**, which is in the **More** menu at the right of the title bar. The assistant says what they are too. [Play and look round](https://docs.cashel.io/studio/around/playing/) has the rest of the view's buttons.

## Ask for changes

Type changes in the message box under the chat: "make the coins spin", "add a second level", "the jump feels floaty". To point at one thing, press **Annotate** under the game's view, click the thing and write a note. It goes with the next message.

**Changes** in the title bar lists every change, with **Undo** beside each one.

## Next

- [Around the Studio](https://docs.cashel.io/studio/around/) says where every button is.
- [A small game as files](https://docs.cashel.io/engine/start/a-game-as-files/) shows what the assistant writes.
- [Use your own AI](https://docs.cashel.io/studio/your-ai/) connects Claude Code, Codex or Cursor instead.
