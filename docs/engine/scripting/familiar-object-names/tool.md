---
title: "Tool"
description: "A thing made to be held, as Roblox's: a scene object or a copy with the holdable behaviour, which is a Part with these too, and for which obj:IsA(\"Tool\") is true once the game runs."
part: "scripting"
slug: "scripting/familiar-object-names/tool"
order: 51
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Tool

A thing made to be held, as Roblox's: a scene object or a copy with the `holdable` behaviour, which is a `Part` with these too, and for which `obj:IsA("Tool")` is true once the game runs. A sword, a torch, a rifle, a fishing rod: a weapon is one kind. A character's hands pick it up, swap it, put it away and throw it with the player's controls, and a script does the same with `humanoid:EquipTool(tool)` and `humanoid:UnequipTools()`. While held it hangs on a point of its holder's model (`rightGrip` unless its settings say otherwise) and follows the hand through every animation. `character:FindFirstChildOfClass("Tool")` is the Tool a character holds in a hand, its hand's before its other's, and `player.Backpack` lists the ones put away. Its own named points, such as `tool:FindFirstChild("muzzle")`, are Attachments whose `WorldCFrame` is where the hand holds them. `game.holder(tool)` says who holds it, on which point and in which hand.

- `.Grip` (CFrame, settable): How it sits on the point it hangs on: a move along the point's axes and a turn there, `CFrame.identity` for a Tool that hangs on nothing. Setting it nudges a held Tool as the call's batch ends, until it is held again: `tool.Grip = CFrame.new(0, -0.1, 0) * CFrame.Angles(0, math.rad(90), 0)`. Its usual hold, which every holder gets, is its `holdable` behaviour's `hand_position` and `hand_turn`; setting `Grip` on a Tool nothing holds stops with an error that says so.
- `.Equipped` (event): When it comes into a hand, from a player's controls or a script, after it happens: with its holder (where Roblox hands the mouse) and the hand, `"hand"` or `"other_hand"`. Connect while the script loads, on `script.Parent` or a scene object such as `workspace.Sword`.
- `.Unequipped` (event): When it leaves a hand: put away, swapped, dropped or thrown. With its holder and the hand it left. Connect while the script loads.
- `.Activated` (event): When its holder's player presses the control that uses it in the hand it is in: a weapon's fire control, or else its `holdable` behaviour's `use` control (`other_use` in the other hand). With its holder and the hand. Connect while the script loads.
