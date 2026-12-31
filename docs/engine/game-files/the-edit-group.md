---
title: "The edit group"
description: "An edit group is the JSON object that carries one change to a game."
part: "game-files"
slug: "game-files/the-edit-group"
order: 2
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# The edit group

An edit group is the JSON object that carries one change to a game. It says which game it is for, who made it, why, and the list of edits to apply in order. This page lists each of its fields and which ones are required.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `actor` | `ActorId` | yes | Who made it. |
| `edits` | list of `Edit` | yes | The edits, applied in order. |
| `game` | `GameId` | yes | The game it is for. |
| `grammar` | whole number from 0 | yes | The edit grammar version: 1. |
| `group` | `GroupId` | yes | A new id for this group, unique within the game. |
| `origin` | `Origin` | yes | What kind of actor. |
| `reason` | text | yes | Why, in plain words, for the change feed. |
| `go_ahead` | list of `ObjectId` | no | Objects outside the scope the person agreed this group may change. |
| `scope` | `Scope` or null | no | What it means to touch. Anything else it changes is refused until the person gives the go-ahead. |
