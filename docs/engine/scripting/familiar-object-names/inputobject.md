---
title: "InputObject"
description: "One input, as UserInputService's events hand it over."
part: "scripting"
slug: "scripting/familiar-object-names/inputobject"
order: 44
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# InputObject

One input, as `UserInputService`'s events hand it over.

- `.UserInputType` (any): What it came from: an `Enum.UserInputType`.
- `.UserInputState` (any): `Begin`, `End` or `Change`, an `Enum.UserInputState`.
- `.Position` (Vector3): Where the pointer was, as `GetMouseLocation` gives it.
- `.Delta` (Vector3): Always zero: the engine keeps no earlier pointer place for a script. Keep the last `Position` in an attribute to measure a move.
- `.KeyCode` (any): `Enum.KeyCode.Unknown`: a mouse has no key.
