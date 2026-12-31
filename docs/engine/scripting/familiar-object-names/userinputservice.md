---
title: "UserInputService"
description: "Scripts read keys and pads through the game's own actions, so their members stop with an error that points to ContextActionService:BindAction."
part: "scripting"
slug: "scripting/familiar-object-names/userinputservice"
order: 43
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# UserInputService

Scripts read keys and pads through the game's own actions, so their members stop with an error that points to `ContextActionService:BindAction`. Since script API 20 it reads the mouse of the player controlling the object whose script is running.

- `:GetMouseLocation()`: Where the pointer is, in screen points from the top left of a view 720 points high, as `X` and `Y` (`Z` is 0). Zero while the pointer is not over the view, or nobody controls the object.
- `:IsMouseButtonPressed(button: any)`: Whether a button is held: `Enum.UserInputType.MouseButton1`, `MouseButton2` or `MouseButton3`.
- `.MouseEnabled` (boolean): True: every game can be played with a mouse.
- `.InputBegan` (event): Hears a mouse button go down, with an `InputObject` and false. Connect while the script loads, in the script of the object a player controls.
- `.InputEnded` (event): Hears a mouse button come up, the same way.
- `.InputChanged` (event): Hears the pointer move, with an `InputObject` whose `UserInputType` is `MouseMovement`.
