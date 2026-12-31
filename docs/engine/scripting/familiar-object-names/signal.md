---
title: "Signal"
description: "An event such as Touched or Heartbeat."
part: "scripting"
slug: "scripting/familiar-object-names/signal"
order: 56
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Signal

An event such as `Touched` or `Heartbeat`.

- `:Connect(fn: (...any) -> ())`: Runs the function each time, for the whole game. Connect while the script loads, at its top level. In a world whose scripts keep their memory you may also connect inside a call: the function then hears only that call's object, from its next call.
- `:Once(fn: (...any) -> ())`: Runs the function the first time only. The engine remembers that it ran, in the object's own values or, in a rule, in the kept values, so it stays run across a save, a rollback and for players who join late. At most 30 in one script; connect only while the script loads. In a world whose scripts keep their memory it is instead a connection that disconnects itself when it first runs: made while the script loads it runs once for the script, at the first of its objects' events, and made inside a call it hears only that call's object. That it ran is then the script's kept memory, which an engine update forgets.
- `:Wait()`: Pauses the running function until the event next fires for the object it runs for (or for the rule), and gives the event's values. Works only inside a function the game calls, in a world whose scripts keep their memory (`scripts_keep_memory`), which the Studio turns on when it saves a script that waits; anywhere else it stops with an error.
