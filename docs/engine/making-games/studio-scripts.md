---
title: "Studio scripts"
description: "A Studio script is one short piece of JavaScript in which the AI calls Cashel Studio's tools many times."
part: "making-games"
slug: "making-games/studio-scripts"
order: 155
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Studio scripts

A Studio script is one short piece of JavaScript in which the AI calls Cashel Studio's tools many times. This guide says when one saves steps, shows a whole example and says what happens when a call inside it fails. Read it when a job needs many reads for one small answer, or the same change in many places.

Studio scripts: run_studio_script runs one short script that calls the Studio's tools. Use it when steps need no thought between them: many reads for one small answer, or one change in many places. For a step or two, call the tools yourself.

```js studio
export default function () {
  const read = (path) => {
    let text = "", offset;
    do {
      const { result } = studio.read_game_file({ path, offset });
      text += result.content;
      offset = result.next_offset;
    } while (offset);
    return JSON.parse(text);
  };
  const { title, scenes } = read("game.json");
  const low = read(`scenes/${scenes[0]}.json`).children.filter((it) => it.position?.[1] < 0);
  if (low.length) {
    studio.apply_game_edits({
      reason: "Lift what sank",
      edits: low.map(({ id, position: [x, , z] }) => ({
        edit: "set_setting",
        target: { on: "object", object: id, key: "position" },
        value: [x, 0, z],
      })),
    });
  }
  return { title, lifted: low.map((it) => it.id) };
}
```

Start the request before it and finish it after. A refused call throws, which ends the script unless you `try` it; what earlier calls changed stays, each change undoable on its own. A failed playtest, a change held for the person and a make waiting for their yes are answers, not errors: read `result`. Return only what you need next.

The person's own agent has this tool once they add `--studio-scripts` to its server's command: their yes to a script is a yes to every call in it.
