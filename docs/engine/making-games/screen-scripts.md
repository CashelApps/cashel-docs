---
title: "Screen scripts"
description: "A screen can have its own code, written in JavaScript."
part: "making-games"
slug: "making-games/screen-scripts"
order: 163
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Screen scripts

A screen can have its own code, written in JavaScript. This guide makes phones, shops, puzzles and timers on screens. Read it when a screen should do more than show values.

Screen scripts: when a screen needs more than pressing the game's actions (a phone's apps, a shop's basket, a puzzle, a radio), give it its own script, screens/\<id>.js beside screens/\<id>.html, in JavaScript. Each function it exports is a handler: an action naming one, @click="next_track(1)", calls next_track(local, 1). `local` is what the screen keeps for its script, read in the screen as {{ local.track }}; what a handler leaves in it lasts, and nothing else does, as each call starts afresh. A handler changes only its own screen and sends the game's actions: show(id), hide(id), pick(wheel, slice), order(id, keys), animate(id, name), play(id), pause(id), seek(id, seconds), action(name, ...args) and log(...). For @click="useTin()", use `export function useTin(local) { action("use_item", "tin"); }`. In on_tick, read its read-only list with `game.pressed_with(self, "use_item")`, or nil; ContextActionService:GetActionArguments reads the same. Caps: 8 actions, 8 args each, 512 JSON bytes/player/tick, depth 8; last call per action wins. Check choices in game code. It reads `now`, the screen's clock in seconds, and `focused`. Math.random gives every player and every replay the same numbers; there is no Date, timer, network or page. For a timer, put c-every="5" @every="tick()" on an element. Each call has a small work budget and pays for the local values it reads, so keep lists short and heavy work in game scripts. A script is at most 64 KB.

```js screens/radio.js
export function next_track(local, step) {
  local.track = ((local.track ?? 0) + step + 4) % 4;
  pick("tracks", local.track);
}
```

A script that can't load is refused as it is saved, with its mistake; read_game screens `check` calls each handler once and reports what goes wrong. For heavy sums write screens/\<id>.ts in AssemblyScript instead: handlers take no parameters and import from "../screen": now, focused, argCount, arg, argNumber, argText, local, localNumber, localText, localBool, keep, keepNumber, keepText, keepBool, forget, show, hide, pick, order, animate, play, pause, seek, action, log and quote. Scripts run on every screen, the `hud` too, in browsers as on a computer.
