---
title: "The game file edit grammar"
description: "Every change to a Cashel game is an edit group: a list of edits that applies whole or not at all."
part: "game-files"
slug: "game-files/edit-grammar"
order: 1
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# The game file edit grammar

Every change to a Cashel game is an edit group: a list of edits that applies whole or not at all. A refused change leaves no trace and comes with a plain reason, so an AI can fix it and try again. These pages describe each part of an edit group, field by field.

Every change to a game is one **edit group**: a list of edits that applies whole, or is refused whole with a plain reason and leaves no trace. The machine-readable schema is [`edit-group.schema.json`](edit-group.schema.json).
