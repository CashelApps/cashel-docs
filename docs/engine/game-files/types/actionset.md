---
title: "ActionSet"
description: "What characters may be asked to do, shared by every character whose talk.acts names it."
part: "game-files"
slug: "game-files/types/actionset"
order: 123
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ActionSet

What characters may be asked to do, shared by every character whose `talk.acts` names it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `acts` | map of `ActionRule` | no | The acts it allows, at most 64, each with when: `{"follow": {}, "use:gate": {"when": [{"of": "gate", "state": "gate.powered"}]}}`. An act no entry covers is never offered.  A name is a kind of act alone: `follow` (whoever asks, or someone it sees), `wait`, `carry_on`, `go` (to a thing or place), `use`, `attack`, `move` (one of its `moves`), `sign`, `point`, `errand`, or `any` for every act with no entry of its own. All but `wait`, `carry_on` and `any` also take what they are about after a colon: an object's id (`use:gate`), a kind of thing, which is its id without a number on the end (`use:bench` for `bench_2`), a word of its `ai_groups` (`go:seat`), a character's id or `player` (`attack:wolf`), a move's control (`move:jump`), a sign (`sign:nod`) or an errand (`errand:fetch_axe`). The most particular entry decides. |
| `description` | text | no | What the set is for, in a few plain words, at most 240 bytes: "What any companion does when asked". |
| `errands` | map of `AiErrand` | no | Errands it shares, by name, at most 16, written as a character's own `talk.errands` are. One is offered only where everything its steps name is in play, and a character's own errand of the same name is used instead. Errands need no entry in `acts`: an entry `errand:<name>`, or `errand` for all of them, says when. |
