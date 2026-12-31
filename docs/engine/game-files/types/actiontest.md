---
title: "ActionTest"
description: "One test of a value the game keeps on an object."
part: "game-files"
slug: "game-files/types/actiontest"
order: 125
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ActionTest

One test of a value the game keeps on an object. With none of `equals`, `at_least` and `at_most` it holds while a yes-or-no value is yes, a number is above 0, a text has something in it or a value points at an object. It fails while its object isn't in play or doesn't carry the state.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `state` | text | yes | The state read, as `component.field`: `gate.powered`. |
| `at_least` | number or null | no | It is this number or more. |
| `at_most` | number or null | no | It is this number or less. |
| `equals` | `ActionEquals` or null | no | It is this: `true` or `false`, a number, the words of a text or a choice, or the id of the object it points at (`none` for no object). |
| `of` | `ObjectId` or null | no | The object whose state is read; the character's own body when left out. |
