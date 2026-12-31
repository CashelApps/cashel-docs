---
title: "Shared state"
description: "Shared state is the set of named values an object carries, such as its health, its score or whether a door is open."
part: "scripting"
slug: "scripting/shared-state"
order: 5
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Shared state

Shared state is the set of named values an object carries, such as its health, its score or whether a door is open. These calls read and change those values, and the things a character carries in its pack or its hands. Use them for almost any game rule: every player sees the same values, and a saved game keeps them.

## `game.exists(object)`

Whether an object is in play. False for any value that is not an object handle, and for an object leaving play this tick.

Takes:

- `object` (any): the value to check

Returns `exists` (boolean): whether it is an object in play.

Stops with an error when it is called outside a hook, while the script loads.

## `game.kind(object)`

Which document object an object is, or is a copy of.

Takes:

- `object` (object): the object

Returns `kind` (kind or nil): the document object's id.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

## `game.player(object)`

The player who controls an object, from 1, or nil if nobody does.

Takes:

- `object` (object): the object

Returns `player` (integer or nil): the player's number.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

## `game.has(object, component)`

Whether an object carries a component's fields. It costs about 1 ns of work for each value the object carries.

Takes:

- `object` (object): the object
- `component` (component): the component

Returns `has` (boolean): whether it carries them.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the game declares no such component.

## `game.get(object, field)`

A shared-state value of an object. A choice reads as its option's name, and a vector as two numbers. Since script API 250 a field that points at another object reads as that object, or nil when it points at nothing or the object has left play.

Takes:

- `object` (object): the object
- `field` (field): the field, as `component.field`

Returns `value` (value): the value (for a vector, its x); `y` (number or nil): for a vector, its y.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the game declares no such field; or the object does not carry the field.

## `game.set(object, field, value, [y])`

Changes a shared-state value of an object. A number outside the field's range is brought inside it; a whole-number field takes only whole numbers; a choice takes one of its options' names; a vector takes two numbers. Since script API 250 a field that points at another object takes an object in play, a copy this call made, or nil for none. Changes are seen at once by later calls. From API 185, in Luau, a copy this call made with `spawn` or `spawn_xyz` takes the value too, as one it enters play with.

Takes:

- `object` (object): the object
- `field` (field): the field, as `component.field`
- `value` (value): the new value (for a vector, its x)
- `y` (number, optional): for a vector, its y

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the game declares no such field; or the object does not carry the field; or the value is the wrong kind, not finite, not whole for a whole-number field, or not one of a choice's options; or a copy this call made does not start with the field; or the tick already set 4,096 things on copies, the most it can; or the value points at an object that is not in play.

## `game.get_value(object, field)`

A shared-state value of an object, of any kind: what `get` answers, and the kinds `get` has no room for. A 3D vector reads as its x, y and z; a colour as its red, green, blue and opacity, each from 0 to 1; text as the text. In Luau, `GetAttribute` reads these as a `Vector3`, a `Color3` and text. Text costs 0.4 ns of work for each byte. Since script API 250 a field that points at another object reads as `get` reads it, and in Luau `GetAttribute` gives the object itself.

Takes:

- `object` (object): the object
- `field` (field): the field, as `component.field`

Returns `value` (value): the value (a vector's x, a colour's red); `b` (number or nil): a vector's y, or a colour's green; `c` (number or nil): a 3D vector's z, or a colour's blue; `d` (number or nil): a colour's opacity.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the game declares no such field; or the object does not carry the field.

Added in script API 146.

## `game.set_value(object, field, value, [b], [c], [d])`

Changes a shared-state value of an object, of any kind: what `set` sets, and the kinds `set` has no room for. A 3D vector takes x, y and z, each brought within the field's range and kept as the 32-bit float a script's own vectors hold; a colour takes red, green and blue from 0 to 1 and an opacity if one is given (solid otherwise), each kept as one of 256 steps; a field that points at another object takes an object in play, a copy this call made, or nil for none (since script API 250); a text field takes text of at most its declared length. One object keeps at most 384 bytes of text across all its text values: keep longer text with `keep`. These values are game state as every shared value is: a call that stops keeps none of its changes, a rollback undoes them, a saved game holds them and other players are sent them. Text costs 1.6 ns of work for each byte, and 40 ns more when it changes the value. From API 185, in Luau, a copy this call made with `spawn` or `spawn_xyz` takes the value too, as one it enters play with.

Takes:

- `object` (object): the object
- `field` (field): the field, as `component.field`
- `value` (value): the new value (a vector's x, a colour's red, or text)
- `b` (number, optional): a vector's y, or a colour's green
- `c` (number, optional): a 3D vector's z, or a colour's blue
- `d` (number, optional): a colour's opacity, 1 when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the game declares no such field; or the object does not carry the field; or the value is the wrong kind, not finite, not whole for a whole-number field, or not one of a choice's options; or the text is not UTF-8, or is longer than its field holds; or the object's text would come to more than 384 bytes; or the tick's scripts already wrote 1 MiB of text; or a copy this call made does not start with the field; or the tick already set 4,096 things on copies, the most it can; or the value points at an object that is not in play.

Added in script API 146.

## `game.pack_count(object, item)`

How many of an item the pack on an object carries: the engine's own pack, the one the `pack`, `recipe`, `gather`, `trader` and `build.piece` behaviours use. 0 when the object carries no pack.

Takes:

- `object` (object): the object carrying the pack
- `item` (kind): the item, by its type's object id, such as `wood`

Returns `count` (integer): how many it carries.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the item is not text of 1 to 200 bytes, or names no object with an `item` behaviour.

Added in script API 70.

## `game.pack_give(object, item, count)`

Gives an object's pack some of an item: all of them, or none and false when they don't all fit its slots and weight or it carries no pack. A player's action put back puts them back too, as it does the ground.

Takes:

- `object` (object): the object carrying the pack
- `item` (kind): the item, by its type's object id, such as `wood`
- `count` (integer): how many, from 1 to 1,000,000

Returns `given` (boolean): whether they were given.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the item is not text of 1 to 200 bytes, or names no object with an `item` behaviour; or the count is not a whole number from 1 to 1,000,000.

Added in script API 70.

## `game.pack_take(object, item, count)`

Takes some of an item from an object's pack: all of them, or none and false when it carries fewer or no pack. A player's action put back puts them back too, as it does the ground.

Takes:

- `object` (object): the object carrying the pack
- `item` (kind): the item, by its type's object id, such as `wood`
- `count` (integer): how many, from 1 to 1,000,000

Returns `taken` (boolean): whether they were taken.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the item is not text of 1 to 200 bytes, or names no object with an `item` behaviour; or the count is not a whole number from 1 to 1,000,000.

Added in script API 70.

## `game.pack_item(object, slot)`

What one slot of an object's pack holds: its item's object id, how many and the uses left, and the kind of worn slot it is. Slot 1 is the pack's first, its first worn slot when its `worn` setting lists any, and its ordinary slots follow them. An empty slot answers nil, 0 and 0; an ordinary slot, a slot past the pack's or an object with no pack answers nil for the kind.

Takes:

- `object` (object): the object carrying the pack
- `slot` (integer): the slot, from 1

Returns `item` (text): the item's object id, such as `iron_helmet`, or nil; `count` (integer): how many it holds; `uses_left` (integer): uses left before it breaks; 0 if it doesn't wear; `worn_on` (text): the worn slot's kind, such as `head`, or nil.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the slot is not a whole number from 1 to 200.

Added in script API 129.

## `game.pack_number(object, slot, name)`

One of the own numbers of what a slot of an object's pack holds: a whole number its `item` declares by name, such as `damage_bonus` or `rarity`, which each stack keeps for itself, so two swords of one type can differ. Nil when the slot holds nothing.

Takes:

- `object` (object): the object carrying the pack
- `slot` (integer): the slot, from 1
- `name` (text): the number's name, as its item's `number_1` to `number_8` give it

Returns `value` (integer): the number, or nil.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the slot is not a whole number from 1 to 200; or the number's name is not text of 1 to 24 bytes; or the item in that slot declares no own number of that name.

Added in script API 129.

## `game.pack_set_number(object, slot, name, value)`

Sets one of the own numbers of what a slot of an object's pack holds, for every item of that stack: a sword's bonus raised at a forge, a ring's rarity rolled as loot. False when the slot holds nothing. A stack whose numbers differ from another never shares its slot. A player's action put back puts it back too.

Takes:

- `object` (object): the object carrying the pack
- `slot` (integer): the slot, from 1
- `name` (text): the number's name
- `value` (integer): a whole number from -2,147,483,648 to 2,147,483,647

Returns `set` (boolean): whether it was set.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the slot is not a whole number from 1 to 200; or the number's name is not text of 1 to 24 bytes; or the value is not a whole number from -2,147,483,648 to 2,147,483,647; or the item in that slot declares no own number of that name.

Added in script API 129.

## `game.pack_move(object, slot, to, to_slot)`

Moves what a slot of an object's pack holds into a slot of the same or another pack, all or nothing, as the pack's wear control and a dragged stack do: a worn slot takes one item whose `worn_on` is its kind (the rest stays); into a stack of the same item and numbers it tops that up; into anything else the two swap. False, moving nothing, when the slot holds nothing, the worn slot is for another kind, either has no such slot or pack, or there is no room or weight to spare. A player's action put back puts it back too.

Takes:

- `object` (object): the object carrying the pack
- `slot` (integer): the slot moved from, from 1
- `to` (object): the object whose pack it goes to: `object` for a move within one
- `to_slot` (integer): the slot moved into, from 1

Returns `moved` (boolean): whether it moved.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the slot is not a whole number from 1 to 200.

Added in script API 129.

## `game.hold(holder, [thing], [place])`

Puts a thing in a holder's hand, its other hand or stowed on its back or hips, by the rules its `pack` follows for its own hand control: what was in that hand is stowed, or put down a step ahead when it has nowhere to stow it, and a tool from the pack's slots is put away. Roblox's `Humanoid:EquipTool` is it. A 3D holder with no pack (a statue, a guard) holds the standard way: one thing in `rightGrip`, one in `leftGrip` and the rest, up to 8, on its `back`. The thing may be one it carries whole or a free `holdable` thing in play, which it takes from wherever it is while it has room (a pack's `whole`). With no thing, what that hand holds is stowed, as Roblox's `UnequipTools` does. It happens as the batch's calls end, in the order asked, so `in_hand` and `carried` show it from the next batch. The engine then raises `equipped` on the thing, with the holder as its source and the hand as its note, and `unequipped` on whatever left the hand; while it is in a hand, its holder's player pressing the control that uses it (a weapon's fire, or its `holdable`'s `use`) raises `activated` on it. Nothing changes, and the script's report names the fault, when the holder is in 2D or its pack carries nothing whole, the thing has no `holdable`, a pack's game has no other-hand control for `other_hand`, or nothing names a stow point; nothing changes and no fault is named when it is full, the thing or holder has left play, or that hand is taken by a copy coming into play. A batch carries out at most 32 holds, with `hold_kind`, and the report says how many more it left out. From API 252, in Luau, the thing may be a copy this call made with `spawn` or `spawn_xyz`, which comes into play held, or where the call put it when the holder has no room.

Takes:

- `holder` (object): who holds it: a 3D object, with a `pack` or none
- `thing` (object, optional): what to hold: a `holdable` object it carries, one free in play or a copy this call made; nil empties the hand
- `place` (text, optional): `hand` (left out), `other_hand` or `stowed`

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, before anyone holds anything: name what a character starts with in its pack's `holds_N`; or the object does not exist (see `exists`); or the holder is flat or leaving play, the thing is the holder or is leaving play; or the place is not `hand`, `other_hand` or `stowed`; or with no thing, the place is `stowed`; or this tick already made as many changes as it may.

Added in script API 142.

## `game.hold_kind(holder, kind, [place])`

Puts the first copy of an object a holder carries whole in its hand, its other hand or stowed, as `hold` does, or, when it carries none, a new copy of that object, which comes into play there as the tick ends, with its own item if it is an item too: a fighter's loadout, or a gun bought between rounds. Make the object a template with a `holdable` behaviour. A pack's `holds_N` gives a character what it starts with the same way. Its faults, and when nothing changes, are `hold`'s. A batch carries out at most 32 holds, with `hold`, and the report says how many more it left out.

Takes:

- `holder` (object): who holds it: a 3D object, with a `pack` or none
- `kind` (kind): the object, by its id, such as `rifle`: one with `holdable`
- `place` (text, optional): `hand` (left out), `other_hand` or `stowed`

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, before anyone holds anything: name what a character starts with in its pack's `holds_N`; or the object does not exist (see `exists`); or the holder is flat or leaving play; or the kind is not text, or the scene has no object with that id; or the place is not `hand`, `other_hand` or `stowed`; or this tick already made as many changes as it may.

Added in script API 142.

## `game.in_hand(holder, [hand])`

What a holder held whole in its hand, or its other hand, as the batch began: the rifle, torch or shield its `pack` carries whole, hanging in its hand or in front of its first-person camera. Nothing when its hand is empty, it holds a tool from the pack's slots, or it carries nothing whole (in 2D, or a pack of none).

Takes:

- `holder` (object): the holder
- `hand` (text, optional): `hand` (left out) or `other_hand`

Returns `thing` (object or nil): what it held; nothing when it held nothing whole there.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the hand is not `hand` or `other_hand`.

Added in script API 142.

## `game.carried(holder)`

Everything a holder carried whole as the batch began: the thing in its hand first, then its other hand's, then what is stowed, in the order they came into play. Empty when it carries nothing whole (in 2D, or a pack of none). `kind` says which object each is a copy of.

Takes:

- `holder` (object): the holder

Returns `things` (objects): what it carries whole.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 142.

## `game.starter_tools([player])`

The tools every character the game gives a player starts with, as Roblox's `StarterPack`: the ids of the templates whose `starter_pack` setting is on, in the game's order, which a character placed in the scene is given a copy of on the game's first tick, a player's character from the player template on the tick they join, and a character that comes back after a lost life or `LoadCharacter` afresh. With a player, what scripts gave that player beyond them instead (their `StarterGear`), in the order given, as the batch began. At most 16 either way.

Takes:

- `player` (integer, optional): a player, from 1, for what scripts gave them; left out for the starter pack

Returns `tools` (any): a list of objects' ids.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 1 to 1,008.

Added in script API 155.

## `game.give_starter_gear(player, tool, [from])`

Gives a player one more tool beyond the starter pack as the batch's calls end, as Roblox's `tool.Parent = player.StarterGear`: their character is given a copy of it beside the starter pack's from the next time it is given its set, as it joins or comes back, but not now. A `holdable` thing is carried whole, an `item` goes in its pack's slots. A player keeps at most 16; one more does nothing and says so. With `from`, the object in play the tool is moved from, as Roblox moves a Tool in the world: it leaves play once the player is given the tool, and stays when they aren't. Forgotten when the player leaves, unless the game keeps their character for them (`player_stays`).

Takes:

- `player` (integer): the player, from 1
- `tool` (kind): the object, by its id, such as `sword`: one with `holdable` or `item`
- `from` (object, optional): an object in play the tool is moved from, which leaves play once it is given; left out for none

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 1 to 1,008; or the tool is not text, or the scene has no object with that id; or the object does not exist (see `exists`); or this tick already made as many changes as it may.

Added in script API 155.

## `game.take_starter_gear(player, [tool])`

Takes back the first tool a player was given beyond the starter pack that is a copy of an object, or with none every one, as the batch's calls end, as Roblox's `StarterGear:ClearAllChildren()`. What their character carries now stays: it is given its set without them from the next time. Nothing happens to a tool they weren't given.

Takes:

- `player` (integer): the player, from 1
- `tool` (kind, optional): the object, by its id; left out for every one

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 1 to 1,008; or the tool is not text, or the scene has no object with that id; or this tick already made as many changes as it may.

Added in script API 155.
