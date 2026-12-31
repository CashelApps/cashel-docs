---
title: "Standard libraries"
description: "Scripts can use a fixed set of Luau's standard libraries, such as math, string and table."
part: "scripting"
slug: "scripting/standard-libraries"
order: 106
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Standard libraries

Scripts can use a fixed set of Luau's standard libraries, such as math, string and table. A few functions are left out because they would act differently on different machines or reach other scripts. This page lists what is there and what to use in place of each missing piece.

These Luau libraries are available and frozen. Anything else, including `os`, `io` and `debug`, does not exist. `require` (since script API 14) finds only the game's own modules.

- **Base functions**. `tostring` never shows a memory address, and `setmetatable` refuses weak tables. `getfenv` is left out: reaches other scripts' globals. `setfenv` is left out: reaches other scripts' globals. `loadstring` is left out: runs text as code. `collectgarbage` is left out: shows memory use, which differs between machines. `gcinfo` is left out: shows memory use, which differs between machines. `print` is left out: use `game.log`. `newproxy` is left out: not needed by game scripts.
- **`math`**. Every function gives the same bits on every machine. `math.random` is left out: use `game.random`, which every player shares. `math.randomseed` is left out: use `game.random`, which every player shares.
- **`string`**. `string.format` shows a table or function as its type, never an address.
- **`table`**.
- **`coroutine`**. A coroutine lives only inside the call that made it, unless the world's `scripts_keep_memory` is on.
- **`utf8`**.
- **`bit32`**.
- **`buffer`**. A buffer lives only inside the call that made it, unless the world's `scripts_keep_memory` is on.
- **`vector`**.
- Since script API 2, `print` writes to the game's log, like `game.log`.
- Since script API 2, `math.random` is `game.random`: the same numbers on every machine.
- Since script API 10, `math.lerp(a: number, b: number, t: number)`: Luau's own, in every version and listed here because animation scripts use it: `a` when `t` is 0 and exactly `b` when `t` is 1, on a straight line between and past either end. Use `a:Lerp(b, t)` for vectors.
- Since script API 10, `math.smoothdamp<T>(current: T, target: T, velocity: T?, smoothTime: number, maxSpeed: number?, deltaTime: number?)`: Moves a number or a `Vector3` (`T`) towards `target` as a critically damped spring, which never overshoots and arrives in about `smoothTime` seconds, however the target moves (Unity's `SmoothDamp`). A script keeps nothing between calls, so the second result, the velocity, is kept in an attribute and passed back in (nil for none). `maxSpeed` limits how fast it moves; `deltaTime` is the tick's own when left out. It gives the same answer on every machine.
