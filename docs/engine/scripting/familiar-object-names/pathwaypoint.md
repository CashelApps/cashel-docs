---
title: "PathWaypoint"
description: "One point on a path: what Path:GetWaypoints lists."
part: "scripting"
slug: "scripting/familiar-object-names/pathwaypoint"
order: 82
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# PathWaypoint

One point on a path: what `Path:GetWaypoints` lists.

- `PathWaypoint.new(position: Vector3, action: any?, label: string?)`: A waypoint. The action is an `Enum.PathWaypointAction`, `Walk` when left out; the label is empty text when left out.
- `.Position` (Vector3): Where a walker's feet go.
- `.Action` (any): An `Enum.PathWaypointAction`.
- `.Label` (string): Its label, empty unless given.
