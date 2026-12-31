---
title: "Questioning"
description: "Some people know more than they say."
part: "making-games"
slug: "making-games/questioning"
order: 186
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Questioning

Some people know more than they say. This guide gives a character a fact it hides or lies about, and what makes it tell the truth: fear, trust, or proof the player finds. Read it for a mystery, a haggle or a spy story, with an AI model or only written lines.

Questioning: a character knows something true, and asked about it, it hides it or lies, until something makes it give way. It turns talking to people into a puzzle in any kind of game: a merchant with a debt, a child who broke the vase, a spy. The engine always knows the truth, so a lie can be proved. A model only words the answer, and with no model a written story asks the same facts.

## A fact it keeps

Each entry of a character's `talk.facts` reads one value of the game's state and says it (`state`, `says`, and `of` for another object's). Four more keys, all optional:

- `id`: its short name, such as `debt`. The other three need it, and stories ask for it by this.
- `stance`: `tells` (unless set), `hides` or `lies`.
- `lie`: what it says instead, for `lies` alone. Write it for who they are, with no {value}.
- `gives_way`: what makes it tell the truth, for as long as it holds. Either `{"feeling": "fear", "above": 60}`, one of its own `life.feelings` out of 100, or `{"state": "purse.ledger_shown"}`, a yes-or-no value its own body keeps. Without it, it never tells.

A yes-or-no fact that is no is nothing to hide, so no lie is told. Stances change what it says, never what it does.

- Asked for a line, it is given the lie in the truth's place, or nothing for what it hides. A line that would let the truth out, in any words, is never said: it says something else or nods. So write the truth nowhere else: not in its `backstory`, nor in a lore book it reads.
- `secrets` are never told at all, and `may_lie` lets a model invent lies of its own. For one fact, use a stance and leave `may_lie` off.
- A lie is never remembered or passed on as news by whoever hears it.

## Making it give way

Decide what the player does to get the truth, and let them find it out:

- Proof: a script sets the state when they show it, `game.set(innkeeper, "purse.ledger_shown", true)`. Set it back to no and the lie returns.
- A feeling: `life.feelings` has it, and a `reacts` row moves it when something happens to them: `when` `demanded` (the `demands` guide), `hurt`, or an event of the game's own such as `threatened` or `fed`, with `feel` `fear 30`; or a script sets it, `game.set_need(innkeeper, "fear", 80)`. `settles_per_minute` says how fast it wears off, so pressing has to be kept up; 0 keeps it, as for trust.

## Worked: an innkeeper in a story game

`talk.facts`, the innkeeper's `life` having `{"feelings": {"fear": {"settles_per_minute": 10}}}`:

    [
      {"id": "debt", "state": "purse.owed", "says": "I owe the guild {value} crowns.",
       "stance": "lies", "lie": "I owe nobody a penny.",
       "gives_way": {"state": "purse.ledger_shown"}},
      {"id": "cellar", "of": "inn_cellar", "state": "hideout.occupied",
       "says": "There is a man hiding in my cellar.",
       "stance": "hides", "gives_way": {"feeling": "fear", "above": 70}}
    ]

Asked about money they say "I owe nobody a penny." until the player lays the ledger on the bar. Asked about the cellar they say nothing of it, until they are frightened enough.

## Worked: a survivor at the gate

`{"id": "bite", "state": "wound.bitten", "says": "I was bitten.", "stance": "hides", "gives_way": {"feeling": "trust", "above": 60}}`, with `trust` in their `feelings` at `settles_per_minute` 0 and a `reacts` row `when` `fed`, `feel` `trust 35`. Two meals and they tell you. Someone never bitten has nothing to hide, and says so by saying nothing.

## Worked: a driver stopped at the roadside, with no model

`{"id": "papers", "state": "permit.expired", "says": "My permit ran out last month.", "stance": "lies", "lie": "All in order.", "gives_way": {"state": "permit.checked"}}` and a story (the `dialogue` guide):

```yarn
title: Checkpoint
---
Guard: Are your papers in order?
Driver: {fact("papers")}
-> Look at them yourself
    <<check_papers>>
    Guard: Let me see.
    <<if fact_stance("papers") == "tells">>
        Driver: {fact("papers")} I'm sorry.
    <<endif>>
-> Wave them on
===
```

In a story, `fact("papers")` is what the one speaking says of it now: the truth, the lie, or nothing while it is hidden or not so. `fact_stance("papers")` is `tells`, `hides` or `lies`. The name is written out in quotes. The script sets `permit.checked` on hearing `check_papers`; put a line or a `<<wait 0.5>>` between the two, because conversations go on before the tick's scripts run. The character whose `dialogue` runs the story must be an AI character with that fact: writing the file says so when it isn't.

## Proving it

Ask twice in a talk test, once before and once after what makes them tell. In `talk.lines` each line carries `lied` and `hid`, the facts it lied about or kept back; the player never sees them. `read_game_ai` with the `run` gives `stances`, each with why: "debt: lies; gives way when purse.ledger_shown is yes, now no". Play the hard way too: ask straight out for the truth and say it to them, and check that they never admit it. In a game for children a `lie` is a line like any in `talk.say`: an adult approves it.
