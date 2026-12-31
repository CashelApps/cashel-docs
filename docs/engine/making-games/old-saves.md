---
title: "Old saves"
description: "An update can open a player's save and still lose their tools or leave them stuck."
part: "making-games"
slug: "making-games/old-saves"
order: 67
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Old saves

An update can open a player's save and still lose their tools or leave them stuck. This guide writes a test that plays an old save in the changed game, says what each answer means and lists the repairs that work. Read it before changing what a game saves.

Old saves: after an update a player opens the game with the save the last version left them. It may open and still be wrong: no tools, half the coins, a start behind a locked door. test_game_saves plays that. The version players have plays from a new game and saves by itself, the changed game opens a copy, and nothing a player saved is ever read or written, so never ask for anybody's save.

Write a test for each milestone worth keeping, short and early: one goal, a save, the next goal.
- `reach` is a playtest from a new game to just past the goal, where the game saves. Give it `inputs`, or an `agent` that finds the way.
- `before` is the second of `reach` just before that goal. The save the game held then is the checkpoint a player could go back to.
- `next` is a playtest that begins with the save there. Press Continue in it if the game has one, then go on to the next goal, and say that goal in `expect`.
- `open` is the second of `next` by which the save is open, 2 if absent. The facts are read then, so nothing in `next` should change one of them earlier.
- `facts` are what has to come back: `<object>.pack.<item>` for what someone carries, `<object>.<component>.<field>` for coins, quests, gates and where they start again, `<object>.x` for where they stand, `<object>.here` or `<object>.count` for what they built or cleared. `save.<store>.<key>` says only what is stored, so use it beside what the game shows, never alone. Let a number move with `within`.

```json save test
{
  "name": "Camp by the shore, then build the raft",
  "reach": {"seconds": 20, "inputs": [{"from": 0.5, "to": 12, "actions": ["right"]}, {"from": 14, "to": 14.2, "actions": ["use"]}]},
  "before": 13,
  "next": {"seconds": 12, "inputs": [{"from": 2.5, "to": 9, "actions": ["right"]}, {"from": 10, "to": 10.2, "actions": ["use"]}], "expect": [{"check": "became", "object": "hero", "component": "camp", "field": "raft", "equals": 1}]},
  "facts": [{"fact": "hero.pack.axe", "kind": "inventory"}, {"fact": "hero.camp.coins", "kind": "currency"}, {"fact": "hero.camp.wakes_at", "kind": "respawn"}]
}
```

What an answer means: `playable` keeps everything and reaches the next goal. `lost` opens with facts missing or changed, even when the goal can still be reached. `replaced` started a new game over the save, `refused` left the save alone and said it can't open it, `stuck` kept the facts and can't reach the goal, and `crashed` names the script and line. `unsure` proves nothing: read why, and mend the test before the game.

The rows after it are the same journey with the save hurt: the version's own save again, one cut short as it was written, a damaged one, one from a newer version, the older version opening it, and no room to save. `recovered` came back to the save before. Cashel keeps the save before beside each new one and leaves a newer format alone, so a game that keeps to game.save_set or DataStoreService has this for nothing.

Repairs, best first: keep the name a value is saved under; read the old name when the new one is empty; keep a format number and change an old save step by step; when a place is gone, wake the player somewhere they can leave; when a save can't be read, say so and keep it, never write a new game over it. A whole-world save opens only under the version that made it, so keep what must outlast an update with game.save_set as well. When a repair waits for the person, run the test with its `change`: it plays on a copy and keeps nothing.

Progress lost on purpose is still lost until the person agrees. Give the fact `becomes` or `gone` and say `why` in words a player would accept. Only the person agrees, keeps the version players have as the one to start from, or protects a test, in the game's Saves panel. A protected one is a rule of the design document and a saved test, so every later request answers for it.
