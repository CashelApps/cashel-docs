---
title: "News"
description: "What happens in a game is remembered by the people who saw or heard it."
part: "making-games"
slug: "making-games/news"
order: 44
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# News

What happens in a game is remembered by the people who saw or heard it. This guide covers saying what can happen, who then knows it, how they tell others and how it becomes a place's news. Read it when a player should be able to ask what happened.

Witnesses and news: a mill burns, a wolf takes someone, a shop is robbed, and the people of the game know it as people do. Whoever saw it remembers who did what. Whoever only heard it remembers the noise and not who made it. Nobody else knows until someone tells them, or the news reaches a lore book they know. Ask one of them "What happened here?" and they answer from what they know, and are never made to say more. (To have a thing react the moment something happens to it, a bark or a shout, read `guide` `happenings`.)

## Say what can happen

Add each kind with `set_happening` in a request covering parts [ai], or write `happenings/<id>.json`; `remove_happening` takes one away, and what people remember of it with it. A game has up to 64.

`{"edit": "set_happening", "happening": "mill_fire", "definition": {"seen": "set fire to the mill", "heard": "a bell ringing", "reach": 80, "importance": 200}}`

- `seen`: what was done, in the words that follow "I saw Tom", up to 48 bytes with no full stop.
- `heard` and `reach`: what someone who only heard it heard ("I heard a bell ringing"), and how many metres it carries. Leave both out for something quiet: then only those who see it know.
- `importance`: 0 to 255, 128 unless set. What matters more is remembered longer and comes to mind sooner.

## Make it happen

- From a script: `game.happen("mill_fire", who, mill)`. The last is what or whom it happened to, or where; leave it out when it is where `who` stands.
- With no script: `"on": {"event": "arrested", "doer": "source"}` makes it happen each time that event is raised. Any event a script can hear will do except `heard`: `eliminated`, `landed`, a behaviour's, a story's or one your script emits. `doer` says who did it: `it`, whoever the event is raised on (the default), or `source`, whoever it comes from.

Use `on` when every such event counts, and a script when only some do, never both for one deed, or people remember it twice. Up to 16 happen in a tick; a playtest's report says when more were left out.

## Who knows

- Whoever did it.
- Whoever has the one who did it in view, by their own `senses`. They remember where from their own eyes, and to whom when they saw them too.
- Whoever is within `reach` and their own hearing with nothing solid between. They know what they heard, not who.
- Whoever one of these tells. They say who told them, never that they saw it.

What they know is an ordinary memory: it fades, comes back when asked about and is kept in a save. A character needs `talk` and `model_enabled` to answer in its own words (`guide` `conversations`).

## News of a place

Give a lore book `"live": 20` and it keeps the latest 20 reports (up to 256) beside its facts. Then give a happening `"news": {"book": "village", "after_seconds": 600}`: ten minutes on, everyone who knows the book has heard "People say someone was seen to set fire to the mill near The Old Mill, today." The place is the nearest object with the `marker` setting on, within 200 metres. The news says "someone" unless `names_doer` is true: set it only for what everyone would know, a goal or a wedding, not a crime nobody was caught for. Someone who saw it still says what they saw. A stranger who doesn't know the book learns the news only when they are told.

## Worked: a village fire

A book `village` with `"known_by": {"groups": ["villagers"]}, "live": 20` and the `mill_fire` above with `news` after 600 seconds. The script calls `game.happen("mill_fire", culprit, mill)` as the flames start. The miller in the yard names the culprit. The smith behind the forge heard a bell. An hour later the innkeeper says that people say someone set fire to the mill.

## Worked: a wolf at a camp

`"wolf_attack": {"seen": "attack someone by the fire", "heard": "a wolf howling", "reach": 120, "importance": 230}`. Only wolves count, so a script picks them out:

```luau
function on_event(name, source, target)
  if name == "eliminated" and source and game.kind(source) == "wolf" then
    game.happen("wolf_attack", source, target)
  end
end
```

Survivors who come back the next morning are told by those who were there.

## Worked: a robbery in the city

With the `wanted`, `crime` and `police` behaviours no script is needed. `crime` is raised on what was harmed and comes from whoever did it; `arrested` is raised on the one arrested and comes from the officer.

- `"robbery": {"seen": "rob the shop", "heard": "glass breaking", "reach": 60, "on": {"event": "crime", "doer": "source"}, "news": {"book": "city", "after_seconds": 300}}`
- `"arrest": {"seen": "make an arrest", "on": {"event": "arrested", "doer": "source"}, "news": {"book": "city", "names_doer": true}}`

A game with several kinds of crime declares one for each and has its script say which.

## Proving it

Playtest until it has happened, with one character who can see it, one round a corner and one far away. `read_game_ai` with the `run` gives each one's memories, and `news` what each live book says now and how many reports are still on their way. Nobody remembers it? The one who did it was out of everyone's view, or a wall stood between them and the noise.
