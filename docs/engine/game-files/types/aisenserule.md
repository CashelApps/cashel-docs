---
title: "AiSenseRule"
description: "An authored condition about a concrete object in the character's scene."
part: "game-files"
slug: "game-files/types/aisenserule"
order: 160
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiSenseRule

An authored condition about a concrete object in the character's scene.

One of: `visible_object` (The target is presently visible through the character's sight range, field of view and line of sight.); `heard_object` (The character heard this target hit something this tick: within its hearing range and the knock's 20 m reach, through a clear sound path, from any side, seen or not. A body a person or an AI moves counts only while the character also sees it, so a sound never tells which player made it. Being near is not a sound.); `seen_gesture` (The character sees this target make a sign this tick: a wave, a hail, a rude sign, a thumbs up, a fist or a point, within its sight range and field of view, through a clear sight line, and no more than 60 m (60 tiles in 2D) away. Any sign, or only `sign`; with `at_me`, only one aimed at the character or the car it rides in.); `visible_among` (The character sees at least one of these now, through its sight range, field of view and line of sight, as an aim's `among` picks them: an enemy team, anything carrying a component, or one of a list. In 2D as in 3D.).
