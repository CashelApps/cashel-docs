---
title: "AiObeysWho"
description: "Some people a character obeys, by what they are: whoever is any one of players, the named characters, the walking groups and the team; and, with liked_above, only those it likes more than that."
part: "game-files"
slug: "game-files/types/aiobeyswho"
order: 149
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiObeysWho

Some people a character obeys, by what they are: whoever is any one of `players`, the named `characters`, the walking `groups` and the `team`; and, with `liked_above`, only those it likes more than that. One that names none of them must set `liked_above`, and then obeys anyone it likes more than that.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `characters` | list of `AiPlayerId` | no | These AI characters, by id, at most 16. |
| `groups` | list of text | no | The characters that walk in these groups (`movement.group`), at most 16. |
| `liked_above` | whole number or null | no | Only people its memories like more than this, from -1000 through 999: what it learned of them in play (its opinion of them, which starts at 0 for someone new), so trust is earned. |
| `players` | true or false | no | The people playing. |
| `team` | `AiTeam` or null | no | Those on this team, by `team.number`: `same` for its own body's team, or `{"number": 2}`. |
