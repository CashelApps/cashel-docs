---
title: "Player actions are all or nothing"
description: "When a player's input runs a function, that function happens fully or not at all."
part: "scripting"
slug: "scripting/player-actions-are-all-or-nothing"
order: 3
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Player actions are all or nothing

When a player's input runs a function, that function happens fully or not at all. If it stops with an error, everything it changed in the world is put back, so a script needs no undo code. This page shows how to use that to refuse an action with a plain message.

Each time a player's input runs a function, that function is one **action**: a `ContextActionService:BindAction` function, a `ClickDetector` click, the mouse's `Button1Down` and the rest, or a `UserInputService` input event. An action happens fully or not at all. When it stops with an error, everything it changed in the world is put back, values, places, looks, the copies it made, its events and sounds, its writes to the save area and the terrain it filled, dug, cleared or coloured alike, so the world is as if the player had never pressed, and the rest of the tick runs on. Only what the world doesn't keep isn't given back: the work it spent, the lines it logged and the random numbers it drew, and a save it read still counts as read. So an action needs no undo code: change what it changes, and stop with `error("Sold out")` or `assert(wood >= 3, "You need 3 wood")` wherever it finds it can't go ahead.

The player is told why on their own screen for three seconds: the words the script raised (up to 160 bytes), or else "Something went wrong, so nothing changed." when the error was a mistake in the script, which its developer still sees with its line. The game's own words are no mistake, so they are no fault: the Studio's playtest lists them as what players were told. When a whole call stops (a mistake outside any action, or a call out of work, time or memory), every player whose action it ran is told that nothing changed; a call that ran no player's action, such as a Heartbeat's own work, tells no player. A body no player controls has its actions put back the same way, and tells no one. The engine shows the note on a plain panel at the bottom of the screen. A game shows it its own way with a screen object whose text has `{note}` in it: that object appears only while there is a note, with the note in place of `{note}`, and the engine's panel stays away.

Players' actions run one after another, never at once, so when two players buy the last plank in the same tick one gets it and the other is told it sold out. An action may make a copy only while the world has room for it: past its most objects, physics bodies or shared values, the copy stops the action with an error rather than vanishing when the tick ends.
