---
title: "HappeningNews"
description: "How a happening is passed on as news."
part: "game-files"
slug: "game-files/types/happeningnews"
order: 244
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# HappeningNews

How a happening is passed on as news.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `book` | `LoreId` | yes | The lore book that reports it, which sets how many reports it keeps with its `live`. Whoever knows the book knows its news. |
| `after_seconds` | whole number from 0 | no | How long after it happens the book holds it, seconds, 0 through 86,400. 0 unless set: at once. |
| `names_doer` | true or false | no | Whether the news says who did it. Unless set it says "someone": news must not pin it on somebody nobody identified. |
