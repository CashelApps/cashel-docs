---
title: "Script meshes"
description: "A mesh is the shape of a 3D object, made of many small triangles."
part: "making-games"
slug: "making-games/script-meshes"
order: 19
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Script meshes

A mesh is the shape of a 3D object, made of many small triangles. This guide shows how a script builds meshes while the game plays, such as rocks, walls and crowds. Read it when a shape depends on what happens in the game.

Script meshes: a Luau script builds meshes while the game plays, the way Roblox's `AssetService` does, and makes them of the game's materials. This is skill, not a mesh: choose every shape and number for the thing asked for and its game, and never carry one thing's numbers to another. Ground with no edge, made as players go, is a plane's `land`, never script meshes: read the `endless land` guide.

1. A script or a model. make_game_model makes a fixed, detailed model ahead of play: a hero prop, a vehicle, a character or creature, anything with bones or clips, anything the person changes with controls. Rocks, trees, houses and fences placed many times and each different are one model made as a scenery recipe (guide `scenery recipes`), which costs a script nothing. A script mesh is what the game makes for itself: different in each game (a seeded world's cliffs, a crowd where no two people match), or added to as it plays (a wall or a level players build piece by piece, a path a player draws, a plant that grows), its look swapped for another style at will. Both draw simpler far away on computers, except a script mesh made again every tick. A thing that shatters when hit is a `breakable` object instead, which the engine breaks into real pieces, and ground is the terrain's: `workspace.Terrain:FillBall` or `FillBlock` with `Enum.Material.Air` digs a hole, a tunnel or a cave, and throws the dug ground out as pieces, rubble and dust when asked (the `digging` guide). A game often has both. What a plain part already is needs no mesh at all.

2. Building and finding a part. Set its `Name`, `CFrame` or `Position`, `Size` and look before setting `Parent = workspace`. Placing a part queues it for the end of the tick. Workspace lookups and `GetChildren()` see it from the following tick. Use `workspace:FindFirstChild(name)` or `workspace[name]` to find it then. Equal names find the first live object in creation order. The worked example after this guide shows one way to build faces and colours, place a part and combine copies. The first `api Part` page shows the look properties and the `api` guide gives exact types and errors. For tyre marks, ski grooves and footprints, call `AssetService:CreateMeshPartAsync(Content.fromObject(mesh), options)` with `options.RenderOnly` true and parent the part directly to `workspace`. It draws without a physics body, so players and rays pass through it and it fires no touch events. Remove any `CanCollide` or `Anchored` changes when converting an existing mark. Give a trigger its own sensor.

3. Few meshes, shown many times. A mesh shown by many parts counts once, so make a handful of shapes and `Clone` each part many times, every copy turned, sized and tinted its own way: a field of hundreds of rocks needs a few dozen meshes. Merge the many small parts of one thing (a wall's bricks, a person's body, a fence's posts and rails) into a Model, so it draws and is saved as one. Set its `Name` before placing it. The live MeshPart keeps the name, clones like any other, and applies its shader parameters to every look declaring them. A look without a matching shader uniform ignores the parameter. Merge parts that always move together.

4. Shapes, colours and materials: Start from a simple closed shape (rings of corners, a box, a tube) and push its corners with seeded noise: `math.noise` summed over a few octaves, each at twice the frequency and half the strength of the last, gives lumps and cracks that line up across the surface. Close every solid, with no hole and no face lying on another, as shadows and outlines find the gaps. A road, a rail or a rope is a strip or a tube laid along its points. Flatten what rests on the ground, bevel hard edges a little so they catch the light, and spend triangles on the outline the player sees. Corner colours multiply the part's `Color` and its material's picture, so grey corners on a grey stone picture draw near black: on a material with a picture, keep corners near white, use them for moss or dirt where water runs, and vary each copy's `Color` a little. The engine darkens creases, hollows and the places faces nearly touch by itself, from the mesh's `AmbientOcclusion` (1 to start, 0 for none, at no cost to the script), and a Model's `AmbientOcclusion`, set before its `Parent` is `workspace`, darkens where its parts meet too, so leave that shading out of the corners. Turn `CastShadow` off on small or far parts whose shadows nobody sees, such as pebbles and grass. `part.Material = Enum.Material.Granite` draws the game's own material named after it (`Granite`, `granite material` or `granite_mat`), or else a built-in look with granite's roughness and metal; `part.MaterialVariant` names one of the game's own materials outright, by its name. The built-in looks have no pictures, so when the game wants stone, brick or cloth with grain and bumps, make that material with make_game_material first. Its pictures lie at real size along the metres the mesh was built at, so build at true size and let copies vary their `Size` only a little.

5. When to build and limits: Build what the game starts with in a rule's script (a rule in game.json's `rules` names it), in `game.Loaded`: it runs once for the whole game before play, an object's own script can't use it, and its work holds over thirty thousand triangles built face by face, some fourteen hundred meshes the size of the example's crystals. A call while the game plays (a touch, an action, a `Heartbeat`) has work for one mesh of about a dozen triangles sharing corners, fewer with corners and colours of their own: in play, build only small pieces, such as a path's next stone or a stalk's next stem, and otherwise move, turn, size, tint, `Clone` and `Destroy` the parts a call holds, which costs far less. Play also caps a call at 200 meshes and 250,000 triangles and a tick at 400 meshes and 500,000 triangles, though work runs out first: a script past its work stops in words naming it, and playtest_game's profile gives each script's largest call. To change a mesh a part already shows (a dent where something hit, a footprint, a wave), read it back with `AssetService:CreateEditableMeshAsync(part.MeshContent)`, move a few corners, make a part of it with `CreateMeshPartAsync` and `part:ApplyMesh(newPart)`: the part keeps its place and scale, so unmoved corners stay put. An object of the scene that draws a box, sphere, capsule, plane, cylinder or cone takes a mesh the same way, in that shape's place and with its scripts, joints and children kept: at Size 1, 1, 1 it comes on as big as it was made; to dress a body, give the mesh to a child of it with no body. A read-back pays for every triangle, so change small meshes, a few a tick; a merged Model's mesh can't be read back. A mesh no part shows any more leaves play's count. Unless the world's `scripts_keep_memory` is on, a script keeps nothing between calls, so keep what built a thing (its seed, its stage) as numbers in attributes of an object with a script, or of a player, and build on from them only in the call where something changes, never every tick. Draw shapes from the game's own random numbers, never a clock: `math.random` is the same on every machine, and a small generator of your own seeded from an attribute gives the same shape again whenever that seed is used.

6. Play's limits. A mesh has at most 100,000 triangles. A Model merges at most 4,096 parts and 100,000 triangles in at most 32 looks, a look being each `Material` and `Transparency` its parts have together. Play holds at most 2,048 different meshes, 1,000,000 of their triangles and 4 MB of their recipes, which are saved with the game: a mesh's recipe is its corners and faces, and a merged Model's lists every part, about sixty bytes each, and again each mesh its MeshParts show. Past a limit the call stops with an error naming it. playtest_game's `made_meshes` gives what is in play at the end beside each limit: leave room for what play adds, and read the playtest's profile for each script's work.

7. Art styles: Every style is first-class, from the same script. Realistic meshes keep true sizes, detailed outlines, worn corner colours and the game's real materials with pictures. Cartoon and toon meshes are rounder and simpler, in a few bright colours, made of the game's `toon` materials, with the world's `outline` ringing their closed shapes. Low-poly meshes are a few flat facets, each face with corners of its own and a colour of its own. Pixel-art meshes are chunky blocks wearing small pictures drawn with nearest filtering, under the game's pixel size. Hand-drawn meshes wear painted pictures with their lines in them. Changing style changes the materials and how much detail the script builds, not the script's plan.

Then playtest_game: a fault names the script, its line and the limit it met, and run_game_sync_test shows every machine builds the same. Look at what was built in a screenshot of the playtest before calling it done.

### Build at start and find by name

```luau
function on_start()
  for i = 1, 100 do
    local part = Instance.new("Part")
    part.Name = "Tile" .. i
    part.CFrame = CFrame.new(i * 3, 0, 0)
    part.Size = Vector3.new(2, 0.2, 2)
    part.Anchored = true
    part.Color = Color3.fromRGB(90, 150, 170)
    part.Parent = workspace
  end
end

function on_tick()
  if game.tick() ~= 1 then return end
  local tile = workspace:FindFirstChild("Tile50")
  if tile then
    tile.Color = Color3.fromRGB(180, 240, 210)
  end
end
```

Crystals worked example: A worked example, scripts/crystals.luau, a rule's script growing a cave's crystals: the calls in use, not crystals to copy.

```luau
-- scripts/crystals.luau, a rule: grows a cave's crystals round its floor from the game's seed as the game starts.
-- A worked example of the calls, not crystals to copy: choose your own shapes and numbers for what is asked.
local AssetService = game:GetService("AssetService")

game.Loaded:Connect(function()
  local floor = workspace:FindFirstChild("Cave floor")
  -- A generator of its own, seeded once from the game's random numbers: keep that seed (on an object
  -- with a script) and the same crystals grow again from it.
  local seed = math.random(1, 2147483646)
  local function rand(low, high)
    seed = (seed * 16807) % 2147483647
    return low + (high - low) * seed / 2147483647
  end

  -- One crystal: six sides tapering to a tip. Each face has corners of its own, so it shades as a flat
  -- facet, coloured from a dark foot to a pale tip, and turns anticlockwise seen from outside.
  local function crystal(height, width)
    local mesh = AssetService:CreateEditableMesh()
    local dark = mesh:AddColor(Color3.new(0.4, 0.35, 0.55), 1)
    local pale = mesh:AddColor(Color3.new(1, 0.95, 1), 1)
    local function face(a, b, c, ca, cb, cc)
      local f = mesh:AddTriangle(mesh:AddVertex(a), mesh:AddVertex(b), mesh:AddVertex(c))
      mesh:SetFaceColors(f, { ca, cb, cc })
    end
    local shoulder = height * rand(0.6, 0.8)
    local tip = Vector3.new(width * rand(-0.1, 0.1), height, width * rand(-0.1, 0.1))
    local foot, top = {}, {}
    for i = 1, 6 do
      local a = math.pi * (i + rand(-0.15, 0.15)) / 3
      foot[i] = Vector3.new(width * math.cos(a), 0, width * math.sin(a))
      top[i] = foot[i] * 0.85 + Vector3.new(0, shoulder, 0)
    end
    for i = 1, 6 do
      local j = i % 6 + 1
      face(foot[i], top[i], top[j], dark, pale, pale)
      face(foot[i], top[j], foot[j], dark, pale, dark)
      face(top[i], tip, top[j], pale, pale, pale)
      face(Vector3.zero, foot[i], foot[j], dark, dark, dark)
    end
    return mesh
  end

  -- A few shapes, each built once and made into one part not yet in play, which clones cheaply.
  local shapes = {}
  for n = 1, 4 do
    shapes[n] = AssetService:CreateMeshPartAsync(Content.fromObject(crystal(rand(0.8, 1.6), rand(0.12, 0.2))))
    shapes[n].Material = Enum.Material.Glass
  end

  -- Stands a part with its foot at `at`, leaning `lean` radians out towards `turn`.
  local function stand(part, at, turn, lean)
    part.CFrame = CFrame.new(at) * CFrame.Angles(0, turn, 0) * CFrame.Angles(lean, 0, 0)
      * CFrame.new(0, part.Size.Y / 2, 0)
  end

  -- Clusters: a Model of crystals leaning out from one root, merged into one object as it enters play.
  -- Each part keeps its own colour and material, and the cluster draws and is saved as one.
  local middle = floor.Position
  for c = 1, 10 do
    local root = middle + Vector3.new(rand(-12, 12), 0, rand(-12, 12))
    local tint = Color3.fromHSV(rand(0.72, 0.85), rand(0.3, 0.6), 1)
    local cluster = Instance.new("Model")
    for k = 1, math.floor(rand(5, 9)) do
      local part = shapes[math.floor(rand(1, 5))]:Clone()
      part.Size = part.Size * rand(0.7, 1.4)
      stand(part, root, rand(0, 2 * math.pi), rand(0.1, 0.6))
      part.Color = tint
      part.Parent = cluster
    end
    cluster.Parent = workspace
  end

  -- Loose crystals: each shape's part and its copies. A mesh shown by many parts counts once.
  for n = 1, 4 do
    local size = shapes[n].Size
    for k = 1, 8 do
      local part = if k == 1 then shapes[n] else shapes[n]:Clone()
      part.Size = size * rand(0.4, 0.8)
      stand(part, middle + Vector3.new(rand(-14, 14), 0, rand(-14, 14)), rand(0, 2 * math.pi), rand(0, 0.4))
      part.Color = Color3.fromHSV(rand(0.72, 0.85), rand(0.2, 0.5), 1)
      part.Parent = workspace
    end
  end
end)
```
