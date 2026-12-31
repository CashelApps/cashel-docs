---
title: "Connection"
description: "What Connect returns."
part: "scripting"
slug: "scripting/familiar-object-names/connection"
order: 57
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Connection

What `Connect` returns.

- `.Connected` (boolean): True until `Disconnect`, which only a world whose scripts keep their memory has, so elsewhere always true.
- `:Disconnect()`: Stops the function hearing the event, in a world whose scripts keep their memory; anywhere else it stops with an error, so check an attribute inside the function instead.
