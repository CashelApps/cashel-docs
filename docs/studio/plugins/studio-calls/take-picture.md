---
title: "take_picture"
description: "Takes a picture of the game as it starts and gives its size and fingerprint, so a tool can tell whether something still looks the same."
part: "plugins"
slug: "plugins/studio-calls/take-picture"
order: 50
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# take_picture

Takes a picture of the game as it starts and gives its size and fingerprint, so a tool can tell whether something still looks the same. The picture itself never goes to the plugin. Works in every engine whose connection takes pictures.

Needs `reaches.plays_tests`. Since version 6.

Answers `TakePictureAnswer` in each compiled helper:

- `text`: its words.
- `width`, a whole number, not always: The picture's width, in pixels.
- `height`, a whole number, not always: The picture's height, in pixels.
- `mime`, text: The picture's type.
- `sha256`, text: Its fingerprint: two pictures with the same one are the same picture.
