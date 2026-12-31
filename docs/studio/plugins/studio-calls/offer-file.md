---
title: "offer_file"
description: "Offers the person a file to save on their computer: {name = \"parts.csv\", text = \"part,count\\nLED,1\\n\"}, or bytes in place of text, as base64, for a file that isn't text."
part: "plugins"
slug: "plugins/studio-calls/offer-file"
order: 66
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# offer_file

Offers the person a file to save on their computer: `{name = "parts.csv", text = "part,count\nLED,1\n"}`, or `bytes` in place of `text`, as base64, for a file that isn't text. `{name = "board.zip", files = {{name = "top.gtl", text = "..."}, {name = "holes.drl", text = "..."}}}` packs up to 50 files into one zip. Once the tool finishes, the Studio shows the file with a Save button, and the person picks where it goes or passes it over; the tool isn't told which. A run that stops or is cancelled offers nothing. The Studio takes text, tables, data, pictures, drawings, sounds, films, PDFs, 3D models and circuit board files, by the name's ending, and what a file holds has to be what its ending says. It never takes a program, a script, a web page or a zip the plugin made itself. None may name a file on another computer. A table's cell can't start as a formula does. An SVG is a plain one, with no scripts, nothing from outside it and none of a drawing program's own notes. A PDF can't have actions, forms or attachments, nor its objects packed together (`useObjectStreams: false` in pdf-lib). A run offers at most 4 files, one of the same name taking the place of the one before, and one call's arguments are at most 4 MB, so about 3 MB of `bytes`. Only a tool the person pressed, their own page in the Studio or the assistant can offer one, never a check, a try-out, an automatic job or a step of a build.

Needs `reaches.offers_files`. Since version 21.
