---
title: "Highlight"
description: "Lays a colour over an object and draws a line round it, as Roblox's: Instance.new(\"Highlight\", part), made in a call or while the script loads, or part:FindFirstChildOfClass(\"Highlight\")."
part: "scripting"
slug: "scripting/familiar-object-names/highlight"
order: 72
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Highlight

Lays a colour over an object and draws a line round it, as Roblox's: `Instance.new("Highlight", part)`, made in a call or while the script loads, or `part:FindFirstChildOfClass("Highlight")`. It shows on its `Adornee`, or on its `Parent` when it has no `Adornee`. What it shows is kept with its object, over `game.highlight` and `game.set_highlight`, so it reads back what the object has, and two Highlights on one object act as one. Each change shows at once; turning it off, destroying it, or moving it to another object turns the old object's off. One made while the script loads shows on the first tick its object is in play, unless the object already has a highlight, and stays on that object for the whole game, as scripts keep nothing between calls. A game keeps at most 1,024 highlights, and the engine draws 255 at once.

- `.Enabled` (boolean, settable): Whether it shows: true until set.
- `.FillColor` (Color3, settable): The colour laid over the object: red until set.
- `.FillTransparency` (number, settable): How see-through the fill is, from 0 (solid) to 1 (unseen): 0.5 until set.
- `.OutlineColor` (Color3, settable): The colour of the line round the object: white until set.
- `.OutlineTransparency` (number, settable): How see-through the line is, from 0 (solid) to 1 (unseen): 0 until set.
- `.DepthMode` (any, settable): `Enum.HighlightDepthMode.AlwaysOnTop`, its start, shows it through whatever is in front of the object; `Occluded` hides it behind that.
- `.Adornee` (any, settable): The object it shows on in place of its `Parent`: an object in play, `script.Parent` or a scene object such as `workspace.Chest`; nil until set.
- `.Parent` (any, settable): The object it shows on when it has no `Adornee`, as `Adornee` takes, or `workspace`. Setting it to nil with no `Adornee` turns it off. One made while the script loads keeps its `Parent` and `Adornee` once the game runs.
- `.Name` (string, settable): A name for the script's own use.
- `.ClassName` (string): `Highlight`.
- `:Destroy()`: Turns it off; its `Parent` and `Adornee` then read nil.
- `:IsA(class: string)`: True for `"Highlight"` and `"Instance"`.
