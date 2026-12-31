---
title: "EndingPart"
description: "A named part of a game: from the game's real start to the moment every one of its ends checks has come true, such as \"the first round\" of a six-round match, a level of a run of levels or a lap of a race."
part: "game-files"
slug: "game-files/types/endingpart"
order: 228
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# EndingPart

A named part of a game: from the game's real start to the moment every one of its `ends` checks has come true, such as "the first round" of a six-round match, a level of a run of levels or a lap of a race. A part is played through as the whole game is, with the game's own losses, so a long game can show it can be played, a part at a time, when the whole of it takes longer than a run may.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `ends` | list of `Expectation` | yes | What ends it: every one comes true, as a win's checks, each a `reaches`, `touches`, `removed`, `near`, `became`, `passes` or `holds`, or a `before` of them. 1 to 16. |
| `name` | text | yes | Its name, as `playtest_game`'s `part` gives it: 1 to 40 letters, digits, hyphens or underscores, such as `first-round`. |
| `says` | text | yes | What reaching its end means, in plain words the person reads, such as "win the first round, by either team". |
