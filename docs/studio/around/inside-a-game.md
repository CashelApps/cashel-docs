---
title: "Inside a game"
description: "What each part of the Studio's window does with a game open: the title bar's buttons, the More menu, the chat, Details and the list of changes."
order: 3
---

Opening a game shows its chats on the left, the open chat in the middle and the game on the right.

## The title bar

From left to right:

| Button | What it does |
|---|---|
| **All chats** (the back arrow) | Leads to the list of the game's chats |
| **New chat** | Starts another chat in the same game |
| The game's name and the chat's name | Say what is open, with what the assistant is doing beside them |
| **Game design document** | Opens the game's rules, plan, art style and reference pictures |
| **Plugins** | Lists the plugins and turns each on or off for this game |
| **Living** | Shows everything in the game that acts by itself, such as AI characters |
| **Changes** | Lists every change, with undo |
| **Details** | Shows what the game is and what the chat has used |
| **More** | Opens the menu below |
| The panel button | Shows or hides the game beside the chat. Cmd+J or Ctrl+J does the same |

In a narrow window some of these buttons move into **More**.

## The More menu

**More** also has:

- **Art style**, which sets how the game should look, such as realistic, low-poly, toon or pixel art.
- **Game settings**, which opens the game's tools in one window beside a picture of the level: **Game Tweaks**, **Controls**, **Performance**, **Accessibility** and the rest. [Tools that open in a tab](https://docs.cashel.io/studio/around/tools/) says what each one is for.
- **Files**, which shows the game's files.
- **Export**, with **Export to play…** (a playable copy in a zip), **Save as a game file** (the whole game in one file that another Studio opens) and **Export as text**.
- **Side panels**, which moves the game and the tools to the left or the right.
- **Send this chat to Cashel…**, which reports a problem and shows exactly what would be sent first.
- **Close the game**.

## The chat

Each message from the builder starts a piece of work. The assistant writes what it is doing under the message, and a press on a step shows the detail.

When the pointer is over a message, three buttons show beside it:

| Button | What it does |
|---|---|
| **Go back to here** | Takes the chat, the game or both back to before that message |
| **Edit and send again** | Goes back, then puts the message in the box to change |
| **Try another way from here** | Starts a new chat with everything said before that message |

Under an answer are **Copy**, **Good answer** and **Bad answer**. **Jump to latest** shows after scrolling up.

When the assistant needs a yes or an answer, a card above the message box asks for it. Nothing on that card happens until the builder presses a button.

## The list of changes

**Changes** opens a tab with the list of every change to the game, newest first. Each one says what it did in plain words.

- **Undo** beside a change takes back that change.
- **Put back** brings back a change that was undone.
- **Go back here** returns the whole game to how it was then.
- **Add to chat** puts the change in the message box, to ask about it.

Cmd+Z on a Mac and Ctrl+Z on Windows undo the newest change. Cmd+Shift+Z and Ctrl+Shift+Z bring it back.

## Details

**Details** opens a small card. It says which engine the game uses, which AI model answers, how much of the model's memory the chat has filled and what players have. The newest changes are at the bottom.

Its **Auto mode** switch lets the assistant keep working without waiting for small go-aheads. Anything outside the request, and anything that costs money, still waits for the builder.
