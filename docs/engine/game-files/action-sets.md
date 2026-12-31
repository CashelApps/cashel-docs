---
title: "Action sets"
description: "What AI characters may be asked to do in speech, written once and shared (from format 150): action_sets/<id>.json, which set_action_set adds or replaces by id and remove_action_set takes away."
part: "game-files"
slug: "game-files/action-sets"
order: 398
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Action sets

What AI characters may be asked to do in speech, written once and shared (from format 150): `action_sets/<id>.json`, which `set_action_set` adds or replaces by id and `remove_action_set` takes away. A character takes the sets its `talk.acts` names, at most 8; one that names none is offered every act it could choose, and `talk.obeys` still says whom it takes an order from.

```json action_sets/companion_basics.json
{"description": "What any companion does when asked",
 "acts": {"follow": {}, "wait": {}, "use": {},
  "use:gate": {"when": [{"of": "gate", "state": "gate.powered"}]},
  "attack": {"never": true}},
 "errands": {"fetch_axe": {"says": ["bring me the axe"],
  "steps": [{"walk": "woodshed"}, {"carry": "axe"}, "give"]}}}
```

- `acts`: at most 64 entries, each a kind of act (`follow`, `wait`, `carry_on`, `go`, `use`, `attack`, `move`, `sign`, `point`, `errand`, `any`) or one with what it is about after a colon: an object's id (`use:gate`), a kind of thing (`use:bench` for `bench_2`), a word of the things' `ai_groups` (`go:seat`), a character's id or `player` (`attack:wolf`), a move's control (`move:jump`), a sign (`sign:nod`) or an errand (`errand:fetch_axe`). The most particular entry decides: a thing's own id, its kind, its groups, the kind of act, then `any`. An act no entry covers is not offered.
- An entry is `{}` (always), `{"never": true}`, or `{"when": [...]}` with at most 8 tests that must all hold. A test reads one declared state, `{"of": "gate", "state": "gate.powered"}`, of the character's own body without `of`: yes, above 0 or some text passes, or give `equals`, or `at_least` and `at_most`. A script or a rule turns an act on and off by setting the state. An act that is off is left out of what a line is asked with, never offered and then refused, and is checked again as it is taken.
- `errands`: at most 16, written as a character's own `talk.errands`, for everyone who takes the set; a character's own errand of the same name is used instead. They need no entry in `acts`; `errand:<name>`, or `errand` for all of them, says when.
- With several sets an act is offered when any of them allows it. A game keeps at most 64 sets.
