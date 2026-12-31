---
title: "edit_plan"
description: "Create or change a plan section."
part: "game-files"
slug: "game-files/edits/edit-plan"
order: 113
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# edit_plan

Create or change a plan section.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `body` | text | yes | Its text. |
| `section` | `SectionId` | yes | The section. |
| `title` | text | yes | Its heading. |
| `at` | whole number from 0 or null | no | Its position; unchanged (or the end, when new) if absent. |
