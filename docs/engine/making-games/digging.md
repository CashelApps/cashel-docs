---
title: "Digging"
description: "This guide shows how to build and edit a world of blocks, dig into the ground and throw out pieces."
part: "making-games"
slug: "making-games/digging"
order: 31
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Digging

This guide shows how to build and edit a world of blocks, dig into the ground and throw out pieces. Read it when players can build, mine or blast holes in the land.

Editable blocks: for a game where players build a wall, mine cubes or blast a hole, use editable blocks. In the 3D scene file give the World object `"world": true, "block_world": true, "call_share": 50, "block_size": 0.5, "block_origin": [-4, 0, -4], "block_palette": "538545 be8453 99ccff"`. Each block is half a metre wide here. The origin is the low corner of cell (0, 0, 0). To find a cell from a point in metres, subtract the origin, divide by the block width and round down on each axis. X and Z run from 0 to 65535, Y from -32768 to 32767. Zero material is air. Materials 1 to 255 are solid, with up to 16 colours that repeat.

A courtyard to dig: for a grassy courtyard with a clay wall and a blue cap, put this in a rule script.

```luau scripts/courtyard.luau
function on_start()
    game.fill_blocks(0, -1, 0, 15, -1, 15, 1)
    game.fill_blocks(4, 0, 8, 11, 3, 8, 2)
    game.set_block(8, 4, 8, 3)
end
```

Both corners count. A fill can cover up to 32,768 cells and 64 along any axis. Name three inputs `mine`, `build` and `blast` in the game file. Give player 1 this script to try them on the wall.

```luau scripts/digger.luau
function on_tick(self, dt)
    if game.pressed(self, "mine") and game.block_at(8, 1, 8) ~= 0 then
        game.dig_voxel(8, 1, 8)
    elseif game.pressed(self, "build") then
        game.set_block(8, 1, 8, 2)
    elseif game.pressed(self, "blast") then
        game.blast_blocks(8, 1, 8, 2)
    end
end
```

Dig what a player looks at: a ray, a sweep or `game.pick(player)` that meets a block answers with the World object, the point and, but for `pick`, the way the face it met points. A little way into that face is the block itself, and a little way out of it is the empty cell where a new block goes. Give player 1 this script to mine and build with where they face, up to 5 metres away.

```luau scripts/aimed_digger.luau
local SIZE, LOW = 0.5, Vector3.new(-4, 0, -4)

function on_tick(self, dt)
    local mine, build = game.pressed(self, "mine"), game.pressed(self, "build")
    if not (mine or build) then return end
    local from, way = script.Parent.Position, script.Parent.CFrame.LookVector * 5
    local hit, x, y, z, nx, ny, nz = game.cast_ray(from.X, from.Y, from.Z, way.X, way.Y, way.Z, { self })
    if hit == nil or hit ~= game.find("world") then return end
    local step = if mine then -0.01 else 0.01
    local across = math.floor((x + nx * step - LOW.X) / SIZE)
    local up = math.floor((y + ny * step - LOW.Y) / SIZE)
    local depth = math.floor((z + nz * step - LOW.Z) / SIZE)
    if mine then
        game.dig_voxel(across, up, depth)
    else
        game.set_block(across, up, depth, 2)
    end
end
```

Check an edit and its limits: reads see the start of the script batch. Check an edit on the next tick. A blast takes a radius of 1 to 15 cells and can shake loose connected pieces that lose support. Rows at Y zero and below anchor a structure. Large sections stay put if checking them would exceed 32,768 cells. Even a small blast reserves time to check support. At 60 ticks a second, giving one call up to half the script budget with `call_share` lets this example run online in Action and Duel. For larger blasts, check `online_call_work_budget` in the playtest diagnostics. Play each action with `playtest_game` and compare the `block_world` counts. Watch the chunk and triangle limits as the level grows. To stay under them, build closer together and give blocks side by side the same colour. Check the holes and rebuilt faces with `take_game_screenshot`.

Digging: a fill with `Enum.Material.Air` (`workspace.Terrain:FillBall(centre, radius, Enum.Material.Air)`, `FillBlock`, `FillCylinder` or `FillWedge`) digs a hole, a trench, a tunnel or a cave, and the ground it takes just vanishes unless the game asks for it to be thrown out. Two ways ask: a terrain's `dig_pieces` setting (true) throws out the ground of every dig into it, scripts' plain fills included; or a dig's own options, a table after the material: `local dug = workspace.Terrain:FillBall(hit, 1.5, Enum.Material.Air, { Pieces = true, Force = 800, PieceSize = 0.3, Collectable = false })`. Any options table (even `{}`) makes the fill answer a TerrainDug, what it took: `dug.Volume` (cubic metres, 0 when it took nothing), `dug.Position` (the middle of what it took), `dug.Normal` (the way out of the dug face, towards the open air the shape held; straight up for a cave dug inside solid ground), `dug.Material` (the Enum.Material most of it was, Air when none), `dug.Columns` and `dug.Pieces` (whether its ground is thrown out). Use the answer for the game's own rules: fill a bucket by `dug.Volume`, give the player `dug.Material`, aim a dust sound at `dug.Position`. Options only ask for more than the terrain gives, never less: `Pieces = true` throws out ground from a terrain whose `dig_pieces` is off, and false or nil leaves it to the terrain.

### How the pieces fly and land

`Force` (newton-seconds, 0 to 100,000) is how hard the dig pushes its ground out of the face, an explosion's thousands against a spade's toss when left out; harder digs throw more, smaller, faster pieces. `PieceSize` (metres across, 0 to 2) and the terrain's `dig_piece_size` set about how big each piece is. `Collectable = true` and the terrain's `dig_pieces_collectable` keep every piece a real object a player can pick up, carry and build with; otherwise the pieces fly and then break up into rubble heaps that players stand on and that merge as rubble does: soil, sand and snow clods burst where they hit, and stones and ice tumble until they lie still. The pieces are the ground's own: grass digs out as soil clods (Earth), rock, basalt, slate and the other stones as stones, sand as crumbly lumps that pour, snow as soft lumps, ice as ice, with the terrain's colour and look for that material. Everything thrown out holds exactly the volume dug, split between pieces, rubble and dust. They come two ticks after the dig and act as a broken object's pieces do (the `breaking` guide): at most 24 pieces a dig and 96 a second across the game, at most 64 digs in one batch of scripts throw out ground, and past those limits, or for a dig under a litre, the ground lands as rubble with a puff of dust instead. Pieces keep their size however big the dig: one holding more ground than its pieces do at `PieceSize` (at most 2 m, what a big dig naming none gets), or than the second's pace leaves it pieces for, throws them up out of its own hole and lands the rest as rubble, at most 16 m³ a dig, and dust, so smaller pieces throw less of a big dig. Pieces cost the game's tick most on the ticks they land, so a game where crowds dig measures it and can throw fewer, bigger pieces (`PieceSize`). Pieces are seeded, saved, rolled back and replayed the same on every machine. A dig costs a fill's work and about 1 µs more; the pieces are the engine's cost, not the script's.

### Choose the dig for the game

Build digging this way rather than spawning rock parts from a script: script-spawned rocks cost a script's work each, don't match the ground and don't hold its volume. Pick the force for the game's look: a hand trowel near 50, a shovel near 300, a pickaxe near 1,000 and a blast 10,000 to 100,000. A survival game digs with `Collectable = true` so dug earth and stone can be carried and built with; a destruction sandbox sets `dig_pieces` on its terrain and blasts with `Force` in the thousands. A dug ground keeps its type unless the terrain's `dug_ground` says what it shows once dug into, such as `Grass Ground 0.03`: a hole dug in turf deeper than 3 cm then shows its soil and grows no grass, while a shallower scuff stays grass; set it on any grassy or snowy ground a game digs. A dig smaller than the gap between the terrain's height samples (its size over one less than its height map's samples a side) still takes its volume, as a shallow dent in the samples round it; one that holds a sample lowers it to the dig's bottom, which on coarse ground takes far more than the spadeful. A hole is only as sharp as the samples are close: a game where players dig spadefuls gives its terrain samples about 25 cm apart.

### Mines: layers, ore and tunnels that stay up

Say what lies under a terrain in its settings, and every dig, tunnel and cave shows it in its walls and floor, throws out pieces of it and says how much of each it took. `dig_layers` stacks the ground from the top down for each ground type: `Grass LeafyGrass 0.3, Ground 2, Sandstone 6, Rock; Sand 3, Sandstone 6; all 0.5, Rock`. `dig_veins` runs ore and odd ground through it: `Basalt: in Rock Sandstone, share 0.04, size 2, from 4, to 40; CrackedLava: shape threads, share 0.004/0.02, size 1.5, from 15, to 80`, with pockets for lumps, seams for flat sheets and threads for lines to follow, and a share that grows with depth so going deeper pays. An ore wears one of the terrain materials: Basalt for coal, Brick for iron or copper, Salt for silver, CrackedLava for gold, Glacier for crystal and Slate for a green gem read well against Rock, and a game material named after the type gives it the game's own look. `dig_sheer` true cuts each dig's own shape, so a shaft keeps its straight walls and a tunnel starts in the side of a hill, where a dig that reaches open ground otherwise leaves a crater. `dig_leaves` names ground no dig takes, such as bedrock round the bottom of a mine. Caves and tunnels sculpt_terrain carves in Rock show the layers and ore they run through; give one another material, such as Concrete or Brick, for a lining. Depth is counted from the ground as the scene starts, so many shallow digs find what one deep one does. Ground filled back into an open hole holds its layers and ore again, so a game that pays for ore and lets players fill holes remembers which places it has paid for. Use layers or `dug_ground`, not both: layers win. Look at the result before play with look_at_terrain's `caves` view, which cuts the ground open along `path`, or ask its `section` for the shares of each kind.

Give a mine samples half a metre apart or closer, and digs a radius of at least one gap between samples. Tunnels stop short of the terrain's edge and its lowest height, so leave room below: a mine 40 metres deep needs `min_height` 45 metres under its ground. Endless `land` has no underground, so put a mine on a sculpted terrain.

The mining loop in Luau:

```luau scripts/miner.luau
local terrain = workspace.Terrain
local hard = { Enum.Material.Basalt, Enum.Material.CrackedLava }
function on_tick(self, dt)
    if not game.pressed(self, "dig") then return end
    local x, y, z = game.position_xyz(self)
    local at = Vector3.new(x, y - 1.5, z)
    -- What the tool is about to bite, and how deep it is.
    local ground, depth = terrain:GetMaterialAt(at)
    -- A plain pick leaves the hard ore standing in the wall.
    local leaves = if game.get(self, "miner.pick") < 2 then hard else {}
    local dug = terrain:FillBall(at, 1, Enum.Material.Air, { Leaves = leaves })
    for material, volume in dug.Materials do
        if material == Enum.Material.CrackedLava then
            game.set(self, "miner.gold", game.get(self, "miner.gold") + math.ceil(volume * 10))
        end
    end
end
```

`dug.Materials` holds the cubic metres of each material the dig took, `Leaves` keeps ground the tool is too soft for, `Terrain:GetMaterialAt(position)` answers the material at a place in the ground and how many metres down it is (nil in open air and dug hollows), and `Terrain:FindMaterial(position, reach, materials)` finds the nearest ground of a kind within 64 metres and answers its place, material and distance, for an ore detector or a miner who walks to the seam. Other languages have `game.dig`, `game.ground_at` and `game.find_ground` for the same. Make hard ground slow by adding up the time the player holds the tool on it before each dig, not by digging thinner and thinner slices. Ask FindMaterial a few times a second, not every tick. Ore in the ground makes a dig cost its script more: with four kinds of ore about 0.1 ms for a radius of 1.5 metres and 0.2 ms for 3 metres. Give a mining game's World `call_share` 75, dig a big blast as smaller balls over a few ticks, and check `online_call_work_budget` in a playtest's diagnostics before the game goes online. Save a mine with the game's own saves: they keep every dig.
