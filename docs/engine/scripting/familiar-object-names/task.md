---
title: "task"
description: "Calling functions now or later, and pausing the running one."
part: "scripting"
slug: "scripting/familiar-object-names/task"
order: 36
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# task

Calling functions now or later, and pausing the running one. The waits work in a world whose scripts keep their memory, which the Studio turns on when it saves a script that waits.

- `task.spawn(fn: (...any) -> (), ...any)`: Calls the function straight away, before the caller's next line. In a world whose scripts keep their memory the function may itself wait, the caller carries on when it does, and the function's thread comes back, for `task.cancel`. In any other world nothing comes back.
- `task.defer(fn: (...any) -> (), ...any)`: Runs the function once the function the game called ends, before the game calls the next one, and gives its thread, for `task.cancel`. Deferred functions run in the order they were asked for, each a call of its own with its own share of the script's work; one deferred inside another runs after it, at most 10 deep. In a world whose scripts don't keep their memory it calls the function straight away, as `spawn` does.
- `task.wait(seconds: number?)`: Pauses the running function for `seconds` (one tick when left out or 0) and gives the seconds that passed. The wait is counted in ticks, so every copy of the game carries on together, and lasts at most a year. Works only inside a function the game calls, in a world whose scripts keep their memory (`scripts_keep_memory`), which the Studio turns on when it saves a script that waits; anywhere else it stops with an error.
- `task.delay(seconds: number?, fn: (...any) -> (), ...any)`: Runs `fn` with the values after it as a function of its own `seconds` from now, counted in ticks as `wait` is, and gives its thread, for `task.cancel`. Works only inside a function the game calls, in a world whose scripts keep their memory (`scripts_keep_memory`), which the Studio turns on when it saves a script that waits; anywhere else it stops with an error.
- `task.cancel(thread: thread)`: Calls off a function that waits: it never carries on, and its place in the object's 64 is free at once. It takes the thread `task.spawn`, `task.delay` or `task.defer` gave, or `coroutine.running()` kept before a wait. One that has ended is left alone; the function that is running can't call itself off, so `return` instead. Works only in a world whose scripts keep their memory (`scripts_keep_memory`), which the Studio turns on when it saves a script that calls it; anywhere else it stops with an error. `desynchronize` and `synchronize` always stop with one.
