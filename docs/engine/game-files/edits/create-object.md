---
title: "create_object"
description: "Create an empty object."
part: "game-files"
slug: "game-files/edits/create-object"
order: 11
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# create_object

Create an empty object.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | text | yes | Its name. |
| `object` | `ObjectId` | yes | A new id. |
| `parent` | `Parent` | yes | Where it goes. |
| `at` | whole number from 0 or null | no | Its position among its siblings; the end if absent. |
