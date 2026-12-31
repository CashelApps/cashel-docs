---
title: "AiGivesWay"
description: "What makes a character stop hiding a fact or lying about it, for as long as it holds: one of its feelings above a mark, {\"feeling\": \"fear\", \"above\": 60}, or a yes-or-no value its own body keeps, {\"state\": \"talk.owned_up\"}, which a script, a story or a questioning game sets."
part: "game-files"
slug: "game-files/types/aigivesway"
order: 140
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiGivesWay

What makes a character stop hiding a fact or lying about it, for as long as it holds: one of its feelings above a mark, `{"feeling": "fear", "above": 60}`, or a yes-or-no value its own body keeps, `{"state": "talk.owned_up"}`, which a script, a story or a questioning game sets.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `above` | whole number from 0 or null | no | How strong that feeling must be, out of 100, before it tells: it does while the feeling is above this, 0 through 99. |
| `feeling` | text or null | no | The feeling of its `life` that makes it tell, with `above`. |
| `state` | text or null | no | A yes-or-no value its own body keeps, as `component.field`: it tells while this is yes. In place of `feeling` and `above`. |
