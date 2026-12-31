---
title: "ContextActionService"
description: "The game's controls, by the actions it declares."
part: "scripting"
slug: "scripting/familiar-object-names/contextactionservice"
order: 42
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ContextActionService

The game's controls, by the actions it declares.

- `:GetActionArguments(character: Instance, action: string)`: This tick's screen action arguments for the character, or nil. The same bounded, recorded inputs as game.pressed_with; validate choices in the game script.
- `:BindAction(name: string, fn: (name: string, state: any, input: any) -> (), ...any)`: Runs the function when a player presses the action, in the script of the object they control, with `Enum.UserInputState.Begin`. Bind at the top level; keys after the function are not used, because the game declares its own.
- `.UnbindAction`, refuses: Stops with an error: a binding lasts the game. Check an attribute inside its function instead.
