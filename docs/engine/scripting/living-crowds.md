---
title: "Living crowds"
description: "A living crowd is the hundreds or thousands of people who fill a street, a square or a stadium stand, each drawn rather than being an object of the game."
part: "scripting"
slug: "scripting/living-crowds"
order: 23
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Living crowds

A living crowd is the hundreds or thousands of people who fill a street, a square or a stadium stand, each drawn rather than being an object of the game. These calls tell a crowd something, such as cheer or run from here, fill or empty it, count who is near a place and swap one of its people for a real character. Use them for matches, markets, concerts, parades and streets that react to the player.

## `game.crowd_tell(does, [crowd], [x], [y], [z], [reach], [seconds], [spreads])`

Tells a living crowd that something happened. A crowd is an object with a `crowd` in the game document: the people of a street, a square or a stand, who are drawn and never objects. `does` is what they do about it: `flee` runs from the place, `gather` comes and stands round it, `calm` ends whatever they were told before, and any other word is one of the crowd's own `crowd_clips`, such as `cheer`, `wave`, `clap` or `duck`, which they play where they are. With a place, only those within `reach` of it answer, and whoever isn't in a seat turns to it. Without one the whole crowd does, facing as it was; it then flees or gathers from its own middle. `spreads` makes it travel: a cheer at 12 metres a second goes round a stadium as a wave, and 0 is everyone at once. Each person answers a moment sooner or later than the next, so a crowd never moves as one. They go back to their day when the time is up, walking from where they got to. Where two things reach the same person the newer one wins, and a crowd answers at most 16 at once: one more is a fault until one is over. In a 2D game `x` and `y` are the place in tiles and `z` is ignored. It takes effect as the tick ends, is saved with the game, comes back with a rollback and reaches every player.

Takes:

- `does` (text): `flee`, `gather`, `calm` or one of the crowd's own words, such as `cheer`
- `crowd` (object, optional): the crowd's object; every crowd that has the word when left out
- `x` (number, optional): where it happened; the whole crowd when left out
- `y` (number, optional): how high; up the picture in 2D
- `z` (number, optional): how far along; ignored in 2D
- `reach` (number, optional): how far off people notice it, metres: above 0 and at most 20,000; 30 when left out
- `seconds` (number, optional): how long they go on: above 0 and at most 3,600; 8 when left out
- `spreads` (number, optional): how fast it goes from person to person, metres a second: 0 to 10,000; 0, all at once, when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play begins; or the object does not exist (see `exists`); or the object is no crowd: it has no `crowd` in the game document; or the game has no crowds, or none that can be told that word; or a place, the reach, the seconds or the spread is not a number in its range; or this tick already made as many changes as it may.

Added in script API 246.

## `game.crowd_fill([share], [crowd])`

Sets how full a living crowd is, whatever its hours say: 0 is empty, 0.5 half its people and 1 all of them, so a stadium fills as the match nears and a street empties at a curfew. The same people are always the first to come and the last to go. A share raised a little each tick brings them in one by one, and one set at once shows at once. None gives it back to its own hours. It takes effect as the tick ends, is saved with the game, comes back with a rollback and reaches every player.

Takes:

- `share` (number, optional): how much of the crowd is about, 0 to 1; nil gives it back to its hours
- `crowd` (object, optional): the crowd's object; every crowd when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play begins; or the object does not exist (see `exists`); or the object is no crowd: it has no `crowd` in the game document; or the game has no crowds; or the share is not a number from 0 to 1; or this tick already made as many changes as it may.

Added in script API 246.

## `game.crowd_hide(crowd, person, [back])`

Takes one person out of a living crowd, or puts them back. It is how a passer-by becomes a real character: find them with `crowd_near`, read them with `crowd_person`, hide them and make a copy of their kind where they stood, in the same call, and nobody sees the swap. At most 1,024 people of one crowd are hidden at once; more is a fault. It takes effect as the tick ends, is saved with the game, comes back with a rollback and reaches every player.

Takes:

- `crowd` (object): the crowd's object
- `person` (integer): their number in it, from 1, as `crowd_near` gives it
- `back` (boolean, optional): true puts somebody hidden back; false when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play begins; or the object does not exist (see `exists`); or the object is no crowd: it has no `crowd` in the game document; or the person is not a whole number from 1 to how many the crowd has; or `back` is not true or false; or this tick already made as many changes as it may.

Added in script API 246.

## `game.crowd_count([crowd], [x], [y], [z], [reach])`

How many of a living crowd's people are out, and how many it has when it is full, as the last tick ended. With a place it counts those within `reach` of it, which costs about 100 ns for each person looked at: ask about the places a rule needs, not the whole map every tick. Without one it is about how many are out at this hour, for nothing. In a 2D game `x` and `y` are the place in tiles and `z` is ignored.

Takes:

- `crowd` (object, optional): the crowd's object; every crowd when left out
- `x` (number, optional): the middle of the place; everywhere when left out
- `y` (number, optional): how high; up the picture in 2D
- `z` (number, optional): how far along; ignored in 2D
- `reach` (number, optional): how far round it to count, metres: above 0 and at most 20,000; 10 when left out

Returns `count` (integer): how many are there; `most` (integer): how many the crowd has when it is full.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is no crowd: it has no `crowd` in the game document; or a place or the reach is not a number in its range.

Added in script API 246.

## `game.crowd_near(x, y, z, [reach], [crowd])`

The person of a living crowd nearest a place, as the last tick ended: the crowd they are of, their number in it, which stays theirs all game, and where their feet are. Nil when nobody is within `reach`, or the game has no crowds. It costs about 100 ns for each person looked at. In a 2D game `x` and `y` are places in tiles, and `z` is ignored and answered as 0.

Takes:

- `x` (number): the place
- `y` (number): how high; up the picture in 2D
- `z` (number): how far along; ignored in 2D
- `reach` (number, optional): how far to look, metres: above 0 and at most 20,000; 20 when left out
- `crowd` (object, optional): the crowd's object; every crowd when left out

Returns `crowd` (object or nil): the crowd they are of; `person` (integer or nil): their number in it, from 1; `x` (number or nil): where they are; `y` (number or nil): how high their feet are; `z` (number or nil): how far along; 0 in 2D.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is no crowd: it has no `crowd` in the game document; or a place or the reach is not a number in its range.

Added in script API 246.

## `game.crowd_person(crowd, person)`

One person of a living crowd, as the last tick ended: where their feet are, which way they face, in degrees turned left from facing -z, what they do (`idle`, `walk`, `run` or one of the crowd's own words), the kind they look like, how big they are beside it, and their clothes' colour, 0 to 1, when the crowd gives them one. A copy of that kind made there, turned and scaled the same, looks like them. In a 2D game `x` and `y` are their feet in tiles, and the turn is anticlockwise from facing right: 0 right, 90 up the picture and 180 left, or only right or left where the game is seen from the side. Nil when they are not about: at home at this hour, or hidden.

Takes:

- `crowd` (object): the crowd's object
- `person` (integer): their number in it, from 1, as `crowd_near` gives it

Returns `x` (number or nil): where they are; `y` (number or nil): how high their feet are; `z` (number or nil): how far along; 0 in 2D; `turn` (number or nil): which way they face, in degrees; `doing` (text or nil): what they do, such as `walk`; `kind` (kind or nil): the kind of object they look like; `size` (number or nil): how big they are beside that kind; `red` (number or nil): their clothes' red; `green` (number or nil): their clothes' green; `blue` (number or nil): their clothes' blue.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is no crowd: it has no `crowd` in the game document; or the person is not a whole number from 1 to how many the crowd has.

Added in script API 246.
