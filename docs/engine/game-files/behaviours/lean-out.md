---
title: "Lean out (lean_out)"
description: "Leans out of the side of the vehicle it rides in while its control is held, as a passenger leans out of a car window to shoot: only in a seat whose seat_fire is lean_out, out of the nearer side, or the side it looks towards from a seat in the middle."
part: "game-files"
slug: "game-files/behaviours/lean-out"
order: 458
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Lean out (lean_out)

Leans out of the side of the vehicle it rides in while its control is held, as a passenger leans out of a car window to shoot: only in a seat whose seat_fire is lean_out, out of the nearer side, or the side it looks towards from a seat in the middle. Leaning, it is out in the open: it aims and fires all round, its own vehicle in the way like any wall, and it can be hit. It comes back in when the control is let go, or when it gets out. Put it on the character, players and AI characters alike.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `control` | Lean control | an input action's id | `"lean"` |  | The control held to lean out, or pressed to lean out and pressed again to come back in when hold is off. (Needed control.) |
| `hold` | Hold to lean | yes or no | `true` |  | Whether it leans only while the control is held. Off, one press leans out and the next comes back in. |
| `time` | Time to lean | number, 0 to 5 | `0.35` |  | How long leaning right out, or coming back in, takes, in seconds. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `lean.out` | keeps it; the object must carry it | its own object | Keeps how far out it leans, in thousandths: negative to its left, positive to its right, 0 sat in its seat. |
| `lean.wanted` | keeps it; the object must carry it | its own object | Keeps whether it was asked to lean out, when one press leans and the next comes back in. |
