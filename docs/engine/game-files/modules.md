---
title: "Modules"
description: "A module is a Luau file that returns one value, usually a table of functions, which scripts load with require."
part: "game-files"
slug: "game-files/modules"
order: 382
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Modules

A module is a Luau file that returns one value, usually a table of functions, which scripts load with require. Modules let a game share code between its scripts instead of copying it. This page covers adding, loading and removing modules.

- A module (`replace_module`, from format 4) is a Luau ModuleScript, as in Roblox: it returns one value, usually a table of functions, and scripts load it with `require`. Scripts name it the ways Roblox scripts already do, so `require(game.ReplicatedStorage.Deal)`, `require(game:GetService("ReplicatedStorage").Deal)`, `require(script.Parent:WaitForChild("Deal"))` and `require(game.ReplicatedStorage["Deal"])` all load the module `Deal`. A module may require other modules.
- `remove_module` deletes a module once no script or other module requires it. A game may hold at most 500 scripts and modules together.
- An edit to a module touches every object whose script uses it, directly or through other modules, and the rules when a rule's script does, so a scoped group that changes a shared module needs the go-ahead.
- Each module is the file `modules/<module>.luau`. In the text form, `module <id>` blocks follow the scripts and hold the source behind `| `.
