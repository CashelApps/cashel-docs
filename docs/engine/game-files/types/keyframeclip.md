---
title: "KeyframeClip"
description: "A keyframe clip in the W3C Web Animations shape, with three.js and glTF property names."
part: "game-files"
slug: "game-files/types/keyframeclip"
order: 253
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# KeyframeClip

A keyframe clip in the W3C Web Animations shape, with three.js and glTF property names. Times are in seconds.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `duration` | number | yes | Seconds one play lasts. |
| `keyframes` | list of map of number or list of number or text or true or false | yes | Its keyframes in order, each an offset from 0 to 1, an optional easing to the next and the values it keys. |
| `delay` | number | no | Seconds before it starts. |
| `direction` | any | no | Which way each play runs: normal forwards every time (the default), reverse backwards, alternate forwards then backwards, alternate-reverse backwards then forwards. |
| `easing` | text | no | A CSS easing ("ease-out", "cubic-bezier(...)", "steps(4)"), a Penner name ("easeOutBack") or a Roblox style ("Bounce"). |
| `fill` | any | no | Whether it shows outside its plays: none only while it plays (the default), forwards keeps its last value after it ends, backwards shows its first value during its delay, both does both. |
| `iterations` | number or any | no | How many times it plays, or "Infinity". |
| `markers` | list of object | no | Named moments in each iteration before easing; direction reverses their times too. |
| `name` | text | no | The clip's id, if written. |
