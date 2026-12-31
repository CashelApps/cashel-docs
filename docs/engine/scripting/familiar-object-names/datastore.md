---
title: "DataStore"
description: "One store of the game's save area, from DataStoreService:GetDataStore."
part: "scripting"
slug: "scripting/familiar-object-names/datastore"
order: 84
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# DataStore

One store of the game's save area, from `DataStoreService:GetDataStore`. A value is saved as JSON text: text, a finite number, true or false, or a table of them that is a list (keys 1 to n) or has only text keys, up to 32 deep. nil can't be saved. Every call answers at once (nothing waits) and is part of the game's state, so a rollback undoes a save and a call that stops with an error keeps none. The limits are in Limits, below.

- `.Name` (string): The store's name.
- `:GetAsync(key: string)`: The value saved under the key, or nil.
- `:SetAsync(key: string, value: any)`: Saves the value under the key.
- `:UpdateAsync(key: string, transform: (old: any) -> any)`: Calls `transform` with the saved value (nil for none) and saves what it returns, which it also returns; when it returns nil, nothing is saved. Keep a best score with `store:UpdateAsync("best", function(old) return math.max(old or 0, score) end)`.
- `:IncrementAsync(key: string, delta: number?)`: Adds a whole number (1 when left out) to the whole number saved under the key (0 for none), saves it and returns it.
- `:RemoveAsync(key: string)`: Takes the key out and returns the value it held, or nil.
