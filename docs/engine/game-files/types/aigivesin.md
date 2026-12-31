---
title: "AiGivesIn"
description: "How a character gives in when someone tells it what to do: a script's game.demand, a player's demand_hands_up and its like, or another character's fight tree."
part: "game-files"
slug: "game-files/types/aigivesin"
order: 139
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiGivesIn

How a character gives in when someone tells it what to do: a script's `game.demand`, a player's `demand_hands_up` and its like, or another character's fight tree. Without it a character takes no notice.  Being told weighs on it: 20 a step of force, 10 for each of the other side it senses (at most 4) and how afraid it is. It holds out with its `nerve`, its `stake` and half its anger. Pressed as hard as it holds out it complies; short of that the four weights below say how likely it is to play for time, run, hide or fight, on the game's own dice.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `anger` | text or null | no | The feeling of its `life` that makes it resist and fight. Unless set, `anger`, or nothing when it has no such feeling. |
| `fear` | text or null | no | The feeling of its `life` that cows it. Unless set, `fear`, or nothing when it has no such feeling. |
| `fights` | whole number from 0 | no | How readily it goes for whoever told it, 0 through 100, half that while it is more afraid than angry and never without a move that aims at or walks to someone. Default 10. |
| `hides` | whole number from 0 | no | How readily it runs until nobody of the other side sees it, and stays there, 0 through 100. Default 10. |
| `nerve` | whole number from 0 | no | How hard it is to cow, 0 through 100. Default 50. |
| `runs` | whole number from 0 | no | How readily it runs, 0 through 100. Default 40. |
| `stake` | whole number from 0 | no | What it has to lose by giving in, 0 through 100. Default 0. |
| `stake_adds` | `AiStakeAdds` or null | no | A number its own body keeps that adds to its stake: the gold in its pack, how wanted it is. The two together count to 200. |
| `stalls` | whole number from 0 | no | How readily it plays for time, 0 through 100: it stands there a few seconds, then answers again a little nearer to giving in. The further it is from giving in, the less it does. Default 40. |
