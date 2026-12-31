---
title: "Storage"
description: "ServerStorage and ReplicatedStorage: the scene's objects as templates."
part: "scripting"
slug: "scripting/familiar-object-names/storage"
order: 39
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Storage

`ServerStorage` and `ReplicatedStorage`: the scene's objects as templates. `ServerStorage.Coin:Clone()` makes a copy; setting the copy's `Parent` to `workspace` puts it in play.

- `:FindFirstChild(name: string)`: The template with that name, the name people see in the scene, or nil; of several with the name, the first in the scene. A name no object has finds by the scene object's id instead, as before script API 15. `WaitForChild` stops with an error instead of returning nil.
- `:GetChildren()`: Every template.
