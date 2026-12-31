---
title: "ClickDetector"
description: "Hears players click a part: Instance.new(\"ClickDetector\", script.Parent) or workspace.Card, made and connected while the script loads."
part: "scripting"
slug: "scripting/familiar-object-names/clickdetector"
order: 46
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ClickDetector

Hears players click a part: `Instance.new("ClickDetector", script.Parent)` or `workspace.Card`, made and connected while the script loads. In an object's script it hears clicks on that object; in a rule, clicks on any object made from the scene object it names. A click is the button going down while the pointer points at the part. A detector reads the pointer every tick; a part whose `clickable` setting is on instead hears the engine's `clicked` event in `on_event`, with its `click_reach` as the reach.

- `.MouseClick` (event): Hears the left button click the part, with the player who clicked and the part they clicked.
- `.RightMouseClick` (event): Hears the right button click it, the same way.
- `.MaxActivationDistance` (number, settable): How near the clicking player's character (the first object they control) must be to where they click: 32 until set, in the game's own units. A player controlling nothing can click from anywhere.
- `.Parent` (any, settable): The part it hears: set while the script loads, to `script.Parent` or a scene object such as `workspace.Card`.
- `.Name` (string, settable): A name for the script's own use.
- `.ClassName` (string): `ClickDetector`.
- `.MouseHoverEnter`, refuses: Stops with an error: read `mouse.Target` in `RunService.Heartbeat` to see what the pointer is over. `MouseHoverLeave` stops the same way.
