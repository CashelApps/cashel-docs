---
title: "Field kinds"
description: "Settings and shared-state fields say what they accept with a kind, such as a whole number in a range, a piece of text or one word from a list."
part: "game-files"
slug: "game-files/field-kinds"
order: 119
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Field kinds

Settings and shared-state fields say what they accept with a kind, such as a whole number in a range, a piece of text or one word from a list. For shared state, the kind also sets how precisely an online game sends the value. This page lists every kind and its options.

Settings and shared-state fields declare what they accept with `kind`.

| Kind | Meaning |
|---|---|
| `bool` | Yes or no. |
| `int` | A whole number from `min` to `max`, inclusive. |
| `number` | A number from `min` to `max`, inclusive. `step` is the precision it is kept and shared at; shared state must give one. |
| `text` | Text of at most `max_chars` characters. Shared state keeps text of at most 384 characters, and one object at most 384 bytes of it across all its text values. |
| `choice` | One of a fixed list of words. |
| `vector` | A 2D vector whose x and y each lie from `min` to `max`. `step` is the precision each is kept and shared at; shared state must give one. |
| `vector3` | A 3D vector whose x, y and z each lie from `min` to `max`. `step` is the precision each is kept and shared at; shared state must give one. |
| `colour` | A colour. |
| `object` | Another object. In shared state it may point at none, written `none`, which is also its default, and it points at none by itself once the object leaves play. |
| `asset` | An asset. |
| `material` | One of the game's materials. |
| `particle_emitter` | One of a game's particle emitter recipes. |
| `trail` | One of a 3D game's trail recipes. |
| `beam` | One of a 3D game's beam recipes. |
| `data` | One of the game's data assets of one kind: a chest's `holds` takes a Weapon and nothing else. |

A shared-state field is a kind every player can agree on: `bool`, `int`, `choice`, `colour`, `object`, `text` of at most 384 characters, or a `number`, `vector` or `vector3` with a `step`, the precision it is kept and shared at. One object keeps at most 384 bytes of text across all its shared text values. A game moves to format 79 when it first declares a shared field of kind `text`, `vector3` or `colour`, in the same change; removing it keeps format 79. A field of kind `object` points at another object, or at none, written `none`, which is always its default; it points at none by itself once that object leaves play. A game moves to format 175 when it first declares one.
