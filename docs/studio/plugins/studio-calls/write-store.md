---
title: "write_store"
description: "Keeps a value for the open game: {key = \"last_width\", value = 4}; a nil value takes the key away."
part: "plugins"
slug: "plugins/studio-calls/write-store"
order: 37
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# write_store

Keeps a value for the open game: `{key = "last_width", value = 4}`; a nil value takes the key away. Keys are up to 64 characters, a value at most 16 KB of JSON, and a plugin keeps at most 64 KB in its store for each game. A run's writes are kept only once it finishes and its change is made.

Needs nothing. Since version 1.
