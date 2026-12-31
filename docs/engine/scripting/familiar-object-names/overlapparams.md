---
title: "OverlapParams"
description: "Filters and a limit for workspace overlap queries."
part: "scripting"
slug: "scripting/familiar-object-names/overlapparams"
order: 59
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# OverlapParams

Filters and a limit for workspace overlap queries.

- `OverlapParams.new()`: Settings that include all objects and have no result limit.
- `.FilterDescendantsInstances` ({Instance}, settable): Up to 32 parts, Models or workspace. Workspace selects all parts; a Model's unplaced parts are not in physics, and placing the Model makes them one object, which enters play as the tick ends.
- `.FilterType` (any, settable): Exclude the listed objects by default, or Include only the listed objects.
- `.MaxParts` (number, settable): Maximum returned objects, from 0 to 4096; 0 means no limit.
- `.CollisionGroup` (string, settable): The collision group the question looks as, as Roblox's: it finds only what that group bumps into. `"Default"` at first.
