---
title: "Path"
description: "What PathfindingService:CreatePath returns."
part: "scripting"
slug: "scripting/familiar-object-names/path"
order: 81
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Path

What `PathfindingService:CreatePath` returns. Scripts keep nothing between calls, so what a path found lasts for the call that computed it: compute it again in each call that needs it, such as each Heartbeat.

- `:ComputeAsync(start: Vector3, finish: Vector3)`: Finds the way from `start` to `finish` on the walking map, straight away (nothing waits). With no map, the way goes straight to `finish`.
- `:GetWaypoints()`: The way as waypoints where a walker's feet go, from the start to the goal (or as near as it gets): a new list each time, empty when there is no way or it wasn't computed in this call. It lists at most 1,024; a way that would need more at its spacing lists only its corners. With `AgentCanJump`, a waypoint the walker jumps to has the `Jump` action: set `humanoid.Jump = true` and `MoveTo` it. With `AgentCanClimb`, one it climbs to is `Custom` with the label `Climb`: `MoveTo` it, and `character.move` takes the ladder it is walked into.
- `.Status` (any): An `Enum.PathStatus`: `Success`; `ClosestNoPath` when the goal can't be reached; `ClosestOutOfRange` when the search stopped before it could tell, because the goal is further than one search looks, the way has more than 256 corners or the call's work ran short; or `NoPath`. The two closest ones come only with `SupportPartialPath`, and are `NoPath` without it. It is `NoPath` until the path is computed in this call.
- `.Blocked`, refuses: Stops with an error: a path lasts for one call, and the walking map follows walls built or taken away while the game plays, so compute the path again each tick and it goes round them, instead of waiting for it to be blocked.
- `.Unblocked`, refuses: The same as `Blocked`.
- `:Destroy()`: Does nothing: a path holds nothing to let go of.
