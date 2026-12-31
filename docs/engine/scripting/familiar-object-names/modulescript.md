---
title: "ModuleScript"
description: "One of the game's modules: Luau code in the game's modules folder that scripts share."
part: "scripting"
slug: "scripting/familiar-object-names/modulescript"
order: 85
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ModuleScript

One of the game's modules: Luau code in the game's `modules` folder that scripts share. Find it by its name in `ServerStorage` or `ReplicatedStorage`, such as `game.ReplicatedStorage.Deal` or `game.ReplicatedStorage:WaitForChild("Deal")`, and pass it to `require`. A module ends with one `return`, usually a table of functions. It cannot connect to events or change the world while it loads: return a function, and call or connect it from the script that requires the module.

- `.Name` (string): The module's name, such as `Deal`.
- `.ClassName` (string): `ModuleScript`.
- `:IsA(class: string)`: Whether it is a `ModuleScript` or an `Instance`.
