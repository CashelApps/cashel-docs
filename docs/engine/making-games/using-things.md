---
title: "Using things"
description: "This guide lets any character open doors, pull drawers, lift lids and press switches with its own hand."
part: "making-games"
slug: "making-games/using-things"
order: 14
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Using things

This guide lets any character open doors, pull drawers, lift lids and press switches with its own hand. Read it when a game has something a person would open or press.

Doors, drawers, lids, switches and handles: any character uses any of them with its own hand, a person, a creature or a cartoon, in any style, in first or third person, with no clip made for it and no script. An animal with no arms uses them too, but shows no paw on the handle. Give the object `use_as`: `door` swings about an upright edge, `drawer` slides out along its front, `lid` lifts about its back edge, and `touch` is a switch, a button or a bell, which moves nothing by itself. Give a door, drawer or lid a `box` `collider` and a `kinematic` body of its own, placed shut, so it stops people while it is shut and lets them by once it is open: one that is a part of another object, such as a car's own door, can't open yet. A script may move it, open or shut. A drawer, a lid and a switch face their +z, and a door its thin side.

What happens: a player within `use_reach` of its handle (2 m) presses `use_control` (`use`, which the game must bind, to `key:e` and `pad:west` say); the character walks the last step to where it stands clear of what moves, turns to it, reaches the nearer hand to the handle, opens it over `use_time` (0.8 s), or shuts it when it is open, lets go and has its controls back. Only one character uses a thing at a time, and a door never shuts on someone standing in its way: it waits for them.

Shaping it: a door is hinged on its left edge seen from its front and opens 90 degrees away from whoever opens it. `use_hinge` puts the hinge somewhere else, `use_opens` sets how far, `use_away` off makes it open towards its front only, and `use_slides` slides it aside instead (a barn, a shop, a lift). A drawer slides 80% of its depth, a sliding door 80% of its width and a lid lifts 75 degrees. `use_shuts_after` shuts it by itself. Put `control_grip` where the model draws the handle, in metres in the object's own space, so the hand meets it: unless set it is at hand height by the edge across from the hinge. A character stoops for a low handle, and a playtest names each handle nobody can put a hand on. `use_clip` plays a clip of the character's own while it uses it. Where a game is too quick for the walk, turn `use_walk` off: it is used from where the character stands when its arm reaches. A pair of doors is two objects, the second with its `use_hinge` on its other edge.

Locked: a state component's true or false field called `locked` on the object keeps it shut; a script clears it when the player has the key. Every use says how it went in a signal on the thing used: `used` with `open`, `shut` or `touch`, when the hand has done it, and `use_refused` with why, such as `It's locked.` or `Something is in the way.`, to show on the screen or play a rattle for. Light a lamp from `used` on its switch.

From a script, `game.use_object(character, door)` has any character use it, true when it was asked, and the signals say the rest; send it there first with `game.walk_toward`. An AI's routine uses one by standing near it and pressing its control. Then take_game_screenshot a playtest as the hand is on the handle, and from the other side.

The behaviours called `door` in the library are for a barrier that needs no hand, such as a gate that opens as someone comes near or takes a key from their pack; use one or the other on an object, never both. Seats and ladders have their own settings (the `vehicles` and `climbing` guides).
