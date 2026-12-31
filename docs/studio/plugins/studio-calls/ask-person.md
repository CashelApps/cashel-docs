---
title: "ask_person"
description: "Asks the person a question and gives their answer: {key = \"width\", question = \"How wide?\", choices = {\"Narrow\", \"Wide\"}}, with a key of up to 64 characters, a question of up to 500 and up to 20 choices of up to 100 each."
part: "plugins"
slug: "plugins/studio-calls/ask-person"
order: 39
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ask_person

Asks the person a question and gives their answer: `{key = "width", question = "How wide?", choices = {"Narrow", "Wide"}}`, with a key of up to 64 characters, a question of up to 500 and up to 20 choices of up to 100 each. Until they answer, the run stops with nothing changed and the Studio shows the question; once they answer, the tool runs again from the start with the same input and seed, and this call gives the answer.

Needs nothing. Since version 1. Only a boxed part has it: a free part's program has its own.
