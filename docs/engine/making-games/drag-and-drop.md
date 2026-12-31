---
title: "Drag and drop"
description: "This guide makes things players move by dragging: backpacks, hotbars, equipment slots, crafting grids, card hands and map pins, with gamepad support too."
part: "making-games"
slug: "making-games/drag-and-drop"
order: 161
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Drag and drop

This guide makes things players move by dragging: backpacks, hotbars, equipment slots, crafting grids, card hands and map pins, with gamepad support too. Read it before making an inventory or card game.

Drag and drop: c-drop="group" makes an element a place things land, in a group such as bag, hotbar, head or hand; c-drag="name" on an element inside one makes it a thing the player moves, named for the game (write :c-drag="item.id" in a v-for, a name each, at most 40 plain letters; put it straight inside its place, with no wrapper). A place holds one thing, as a slot does: a full slot swaps with where the thing came from. c-many makes it hold a row or column in order (a hand of cards, a basket, a list of pins), and the thing goes in where it is let go. c-accept="helmet hat" lets in only things whose c-kind is one of those. A place is named by c-name, else its id, else its place in its group from "0". The pointer (mouse or touch) lifts a thing once a press moves 6 px, so a short press is still a click; the pad and keyboard lift the focused thing with confirm, move focus as usual and put it down with confirm on a place or the thing in it, and back puts it back. You design every look: a carried thing has [dragging] and --c-drag-x and --c-drag-y, so move it with transform: translate(var(--c-drag-x), var(--c-drag-y)) and lift it with a shadow or a tilt in the game's own style; it is drawn over everything while carried. The place it would land on has [over], a place holding something [filled]. The screen keeps the player's order with no script, read as local.drop.\<group>.\<place> (a list of names) and the lift as local.drag (name, group, from, over, over_group); the order lasts while its places show. Put @drop="move_item" on the places or one element round them: it presses the game's action with your arguments and then one table of what moved: item, from, from_group, to, to_group, index and swapped (the thing that went the other way). @drop adds that table as one argument. A screen action takes at most 8 arguments, nested at most 8 levels, and one player's screen actions share 512 JSON bytes a tick (the `screen scripts` guide); for many values pass one list, rather than one argument each. read_game screens `check` names a drop play would refuse. In on_tick read it as the last of game.pressed_with(self, "move_item") (the first when @drop has no arguments of its own) and move the item in the game's own state, so saves, online play and replays keep it; once the game's values put things where the player did, the game owns the order again. Add c-order="game" to a place when the game decides, such as a full chest or a slot for the wrong level: a move the game doesn't take goes back. @dragstart and @dragcancel can play sounds. Confirm lifts a thing, so put its use or equip action on @drop or a button beside it, not @click. Paused moves wait in order (at most 64) for resumed ticks; repeated actions get a release tick between them. New screen actions join that queue; overflow is reported. read_game screens `check` carries the first thing over a place and says when it doesn't follow the pointer, sits outside every place, has nowhere to go or shares a name.

Packs on screens: a screen reads what a `pack` holds, so a bag, chest, shop, hotbar or equipment page needs no script to copy it. me.pack is the viewing player's own, chest.pack or objects['chest'].pack any object's, and self.pack the wearer's on a world screen (an item lying in the world is its own pile, so a label over it reads self.pack.slots[0].name). pack.slots lists its ordinary slots in order, empty ones too, and pack.worn its worn slots. Each place has slot (its number, as game.pack_move takes it), key (a number the thing keeps as it moves, 0 in an empty slot), id (the item's object id, empty in an empty slot), name, picture (its picture asset, empty for a 3D item: draw that with \<c-model :object="place.id">), use, count, stack (the most a slot holds), left (uses left) and uses, weight, worn (the kind of worn slot it is), worn_on, armour, held (true for the slot in hand) and numbers, its own numbers by name, such as place.numbers.rarity. pack.count.wood is how many it holds of the item with id wood, 0 with none. pack.held is the slot in hand (0 with none), pack.size and pack.used its ordinary slots and how many are full, and pack.weight and pack.carry kilograms, with 0 for no limit.

```html
<div class="bag" @drop="move_item">
  <div v-for="place in me.pack.slots" :key="place.slot" class="slot" c-drop="bag" :c-name="place.slot" c-order="game">
    <div v-if="place.id" class="thing" :c-drag="place.key" :aria-label="place.name"><img :src="place.picture" alt=""><b v-if="place.count > 1">{{ place.count }}</b></div>
  </div>
</div>
```

```luau
local sent = game.pressed_with(self, "move_item")
if sent then
    local move = sent[#sent]
    game.pack_move(self, tonumber(move.from), self, tonumber(move.to))
end
```

Buttons on a thing need no script: a press of the pack's own controls that names a place is about that place, so with its `eat` setting on the action eat, @click="press('eat', place.slot)" eats or drinks it, and its `wear` and `drop` controls take a place the same way. A press that names an empty slot does nothing. The pack still checks the press, as it does a key's.

For a chest beside the bag give its places c-drop="chest" and choose each pack by move.from_group and move.to_group, once the script has checked that the player stands by the chest. An item's words, price or colour that no setting holds come from the game's own state or a class named for it, such as :class="place.id".

Things made in play: a copy a script or a spawner made has no id a screen can name, only the number scripts know it by, so keep that number in the player's state (the chest it opened, the foe it fights). :c-reads="'#' + foe" on any element asks for the object in play a script knows by that number, a copy made in play too (a list asks for several); objects['#' + foe] then holds its values from the next frame, as `objects['chest']` does: its state, its `pack`, its `name` and the `id` it was made from; nothing while it isn't in play. At most 32 a screen.
