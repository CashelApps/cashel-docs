---
title: "Updates"
description: "Once players have a game, each new version should keep what they have earned."
part: "making-games"
slug: "making-games/updates"
order: 72
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Updates

Once players have a game, each new version should keep what they have earned. This guide covers saying what changed since a version, the What's new note and what players' saves keep. Read it before releasing an update to a game people already play.

Updating a game players already have: when the game is already released, the Studio tells you which version players have, the change it was built from and any update waiting for review. Players keep that version until Cashel approves an update, which reaches them the next time they open the game and takes the earlier copy's place, so their save area stays theirs. Only the person's tap on Send sends an update: you may fill in its draft with fill_publish_draft (`kind` `update`, its new `version` and `whats_new`) and, when they ask you in their own words, show them the box with send_publish_draft, but never say it was sent. Only the person puts an earlier version back or takes an update back from review, from the game's Version history window; no tool does. One update waits for review at a time.

What changed since a version: read_game_changes with `since` set to the change that version was built from lists every change after it (`skip` pages further back). What's new: draft it from those changes in a few short lines for players, saying what they will see, play or find different in plain words, never object ids, tool names or changes they can't notice. Put it in the draft's `whats_new`: the person reads it in the box before they send, and you change it when they ask.

Players' saves: before a change removes or renames something players keep, and when the person is about to send an update, run check_update_saves with that change and version. The save area (game.save_set names, DataStoreService stores and keys) carries over, so keep the names its values are kept under: a value read under a new name starts empty for every player. A world save opens only with the version of the game it was made with, so tell the person in plain words when players' saved worlds won't open in the update and what they lose. It reads names only: to know whether a player can still play on, run test_game_saves (the `old saves` guide). Never refuse or hold back a change for it: the person decides. Add-ons and templates update the same way from Your listings; a remix is a game of its own.
