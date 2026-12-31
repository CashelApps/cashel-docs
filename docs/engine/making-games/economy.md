---
title: "Economy"
description: "This guide shows where a game's money and goods come from and where they go."
part: "making-games"
slug: "making-games/economy"
order: 140
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Economy

This guide shows where a game's money and goods come from and where they go. The Studio reads the game's shops, recipes, loot and rewards, shows what cannot pay for itself, and shows every shop and recipe a new price reaches. Read it when a builder asks why money stops mattering, why nobody buys something, or what a price should be.

A game's shops, currencies and crafting costs with `game_economy`: it lists what everything costs and gives, finds what can't pay for itself, what nobody can make and trades that go round for free money, and follows what practice players earn and spend. Use it when the person asks why money stops mattering, why nobody buys something, or what a price should be. It is about the game's own money and goods only, never real payments.

1. Call it with only `game`. The Studio reads the game's own `trader`, `recipe`, `loot`, `gather`, `item` and `pack` behaviours into a list of things, shops and trades, each amount with the number it comes from. `study` says what stands out. `like` reads only what has that in its name, and `facts` starts a copy and reads what the game reports.
2. What scripts sell, grow or pay isn't in those behaviours. Write it as `list`. An entry with an id the Studio's own list has changes only the fields you give, a new id is added, and `without` leaves ids out:
`{"things":[{"id":"coins","name":"Coins","kind":"currency","fact":"farmer.purse.coins","start":20},{"id":"seed","name":"Turnip seed","fact":"farmer.bag.seed"},{"id":"turnip","name":"Turnip","fact":"farmer.bag.turnip"}],"shops":[{"id":"stall","name":"Stall"}],"trades":[{"id":"buy-seed","name":"Buy a turnip seed","kind":"buy","shops":["stall"],"takes":{"coins":{"at":"farmer.garden.turnip_seed"}},"gives":{"seed":1}},{"id":"grow","name":"Grow a turnip","kind":"grow","takes":{"seed":1},"gives":{"turnip":1},"seconds":{"at":"farmer.garden.turnip_grows"}},{"id":"sell","name":"Sell a turnip","kind":"sell","shops":["stall"],"takes":{"turnip":1},"gives":{"coins":{"at":"farmer.garden.turnip_price"}}}]}`
3. Try other numbers with `edits`, such as `{"farmer.garden.turnip_price":9}`. `preview` lists every trade, recipe and shop they reach, before and after, and what would be new trouble. Nothing is changed.
4. Follow the money with a `plan` from the `balance` guide. Give at least two players who earn in different ways. Call it again with the plan's `name` until `status` is `done`. `money` says what each earned and spent, when money stopped being scarce, what nobody used and one run's trades in order. With `edits` too, copies play with both sets of numbers on the same luck, and `edited.compare` says what changed.

- A thing is a `currency`, an `item` or an `upgrade` (bought once and kept). `fact` is what the game reports for how many the player has: without one, runs can't follow it. `most` is the most they can hold, `places` how many decimals it keeps, and `outside` marks something that never runs out, such as water.
- A trade's `kind` is `buy`, `sell`, `craft`, `grow`, `find`, `income`, `reward` or `expense`. `takes` and `gives` say how many of each thing one go moves. `seconds` is how long it takes, and `every` how often it comes by itself.
- An amount is a number, or `{"at":"<number's name>"}`, with `times` and `round` (`down`, `up`, `nearest`) where the game works it out. `{"fact":"…"}` is a price the game changes as it plays.
- An amount that is there but that nobody can read yet is `null`, such as `"stock":null`. The Studio then says it isn't known, and works nothing out from it.
- `stock` and `restock` say how many a shop has and when it gets more. `demand` is how many people will buy: leave it out when the game doesn't say, and never make one up.
- `count` names a fact that goes up by one with each go, which tells two trades with the same goods apart.
- A list takes up to 96 things, 8 of them currencies, 48 shops and 192 trades, and a trade up to 12 things on each side. `left_out` says how much of a bigger game isn't in it: leave out what doesn't matter with `without`, and write in what does.
- `unknown`, `missing` and `unknown_facts` are what the Studio couldn't read. Tell the person rather than filling a gap with a guess.

Say which players were tried. A thing they never used may still be useful to a person. Show the person what an edit reaches before you make it with edit_game_tweak, and set all of its numbers in one call so one undo takes them back.
