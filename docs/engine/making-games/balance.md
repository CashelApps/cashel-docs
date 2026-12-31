---
title: "Balance"
description: "This guide finds where a game gets too easy, too hard or stuck."
part: "making-games"
slug: "making-games/balance"
order: 139
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Balance

This guide finds where a game gets too easy, too hard or stuck. The Studio plays it hundreds of times with simple practice players and compares other values of one number. Read it when a builder asks why players stop, or what a reward or a price should be.

Balancing a game with `balance_game`: it plays the game hundreds of times with simple practice players and says how many reached each step, how long it took, where they retried, what they ran short of and where it jumps from slow to fast. Use it when the person asks why a game gets too easy, why players stop or what a reward should be. Runs are copies: they never touch the game or a player's saves.

1. Call it with only `game` to read the facts a plan can use as the game starts, the numbers it can change and the plans run before. `like` reads only the names that contain it.
2. Write a `plan`:
`{"name":"first-tools","seconds":60,"runs":100,"players":[{"id":"careful","name":"Saves up","skill":"used","rules":[{"when":[{"fact":"field.crop.ripe","equals":true}],"press":"harvest"},{"when":[{"fact":"farmer.purse.coins","at_least":30}],"press":"buy"}]},{"id":"idle","name":"Does nothing","rules":[]}],"milestones":[{"id":"hoe","name":"First hoe","when":{"fact":"farmer.tools.level","at_least":1}},{"id":"plough","name":"Plough","when":{"fact":"farmer.tools.level","at_least":2}}],"resources":[{"fact":"farmer.purse.coins","name":"Coins","low":5}],"change":{"value":"field.crop.reward","try":[4,8]}}`
3. Call it with the plan and `preview` to see how many runs it is and about how long it takes. Then call it with the plan, and again with its `name` until `status` is `done`. What was played is kept, so a stopped batch carries on without counting a run twice.

- A fact is `<object id>.<component>.<field>`, `<object id>.x`, `.y` or `.z`, `<object id>.pack.<item id>`, or one of the game's own two, `"fact":"game.restarts"` and `"fact":"game.ending"`. A number to try is one of the `values` it read.
- A player has a `skill` (`new`, `used` or `expert`, or its own `reaction`, `spread` and `misses`) and rules. A rule's `when` lists checks that must all hold: `equals`, `at_least`, `at_most`, or `above` or `below` another fact, `by` some amount. It gives `press` (one of the game's actions, or `{"action":"click","on":"Start"}`) with `every` and `for` in seconds, or `hold` for as long as the checks hold. Give at least two ways of playing, and one player with no rules to see what happens to someone who does nothing.
- `milestones` are the steps in order, and the last ends a run unless `finish` names another. `retries` `{"fact":"game.restarts"}` counts tries.
- `change` tries other values of one number. Each gets the same players and luck as the game now, so only that number differs. `start` sets numbers every run begins with.
- Runs that ran out of time, broke or gave no answer stay in every count.
- When `status` is `needs_choice`, the first seconds of a run came out differently at full speed and at normal speed. Offer the person `normal` (slower), or `approximate` only once they accept it.
- `replay` `{"run":12}` plays one counted run again and keeps it as a playtest, so you can take its picture with replay_game_moment or save it as a test.

Say what the runs showed as simulated results. They are not people, so never say players will enjoy it. A likely cause is a guess: try it with `change` first, then show the person both results before you set the number with edit_game_tweak.
