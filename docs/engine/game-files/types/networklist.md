---
title: "NetworkList"
description: "The list of nearby things a list layer reads, such as the cars round an AI driver."
part: "game-files"
slug: "game-files/types/networklist"
order: 304
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# NetworkList

The list of nearby things a list layer reads, such as the cars round an AI driver.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `inputs` | list of text | yes | What it notices of each thing, in order, each one of the list's senses by name: 1 to 16. |
| `most` | whole number from 0 | yes | The most things it takes in, the nearest first: 1 to 16. |
| `name` | text | yes | Which of its kind's lists, by name. |
