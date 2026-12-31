---
title: "read_game_test"
description: "Reads one saved scenario's inputs, expected outcomes and last result, a page of checks at a time, saying whether that result is from the game as it is now and whether its run can still be replayed."
part: "plugins"
slug: "plugins/studio-calls/read-game-test"
order: 13
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_game_test

Reads one saved scenario's inputs, expected outcomes and last result, a page of checks at a time, saying whether that result is from the game as it is now and whether its run can still be replayed. Failing checks appear first. If more_checks is positive, advance checks_from by the number of checks returned. Expected outcomes remain unchanged when running it again.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `checks_from` (integer): Start at this check in the failed-first result list; zero by default.
- `test` (string, required): The saved test.

Answers `ReadGameTestAnswer` in each compiled helper:

- `text`: its words.
- `test`, any JSON: The test as it is saved.
- `last_result`, any JSON, not always: Its last result.
- `current`, true or false: Whether its last result is for the game as it is.
- `parked`, any JSON, not always: Why it is parked, when it is.
