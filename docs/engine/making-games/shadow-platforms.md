---
title: "Shadow platforms"
description: "A lamp can move a bridge or change who is in shade."
part: "making-games"
slug: "making-games/shadow-platforms"
order: 20
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Shadow platforms

A lamp can move a bridge or change who is in shade. This guide gives a Luau rule for projecting separate shapes onto a wall and testing where a player can stand.

## Make a light move a bridge

Use one rule for the whole scene. The example uses a 12 m wide, 8 m high wall centred at (0, 0, 10). All coordinates are in metres. The lamp shines towards increasing z. Keep these names unique.

* Put **Lamp** at (0, 0, 0). Move it left or right to slide the bridge the other way. Its position alone controls the bridge, even with display shadows off.
* Put an upright **Slat** of size (1, 0.26, 0.02) at (0, 0.37, 5). Give the receiving box **Pad** the id `pad` and a static body. Leave room for it at z = 10. Its top should line up with ledges at height 1 on either side of a two-metre opening. The rule places it directly each tick. A rider can walk across it and falls when the strip leaves their feet. Use a separate pad for each blocker to preserve gaps.
* Put **Awning** at (0, 1.4, 5), size (0.9, 0.45, 0.15). It can turn. Put **Sensor** at (0, 2.8, 10), id `sensor`, with a boolean field `shade.inside` starting false. A character can carry this field instead. Enter and leave once per change, including when two awnings overlap. Put their outlines in one list for the same probe.

## Hold a rider, shade a sensor or draw an outline

Use the rectangular version for physical support. Use the tilted outline for a shade trigger. To draw one outline, call `paint(nil, points)` once with a visible polygon as the game loads. Call `paint(workspace.Silhouette, points)` when the shape changes. Its box stays out of the way. Test a point on the edge, a gap between strips and a lamp crossing the wall. Keep the list short. The example accepts at most 32 regions per probe.

## Thin strips, hidden parts and other walls

The strip uses the flat middle face of the slat. A projected piece narrower than 1 mm disappears. A hidden pad keeps its collider and a non-solid mesh can still trigger touches. Keep z = 110 and 120 clear for parking hidden parts or change those coordinates to unused locations in your game. A wall at another angle needs the lamp, blockers and probe expressed in that wall's frame, then the result transformed back.

## The whole script

```luau
-- Work in the wall's coordinates. The lamp, blocker and probe must all
-- use that frame. +z runs from the lamp towards the wall. Distances are m.
local EPS = 0.0001
local function wall(width, height, z)
    assert(width > EPS and height > EPS and width <= 10000 and height <= 10000
        and math.abs(z) <= 10000, "invalid receiver")
    return {x = width / 2, y = height / 2, z = z}
end

-- Only an upright, flat strip has an exactly rectangular projection.
-- A thick blocker can leave empty corners. Use outline for those.
local function span(eye, centre, radius, t, limit)
    local c = eye + (centre-eye)*t
    return math.max(-limit, c-radius*t), math.min(limit, c+radius*t)
end

local function rectangle(w, light, centre, half)
    local dz = centre.Z-light.Z
    if not (dz > EPS and centre.Z <= w.z and half.Z == 0) then return end
    local t = (w.z-light.Z)/dz
    local x0, x1 = span(light.X, centre.X, half.X, t, w.x)
    local y0, y1 = span(light.Y, centre.Y, half.Y, t, w.y)
    if x1-x0 >= 0.001 and y1-y0 >= 0.001 then return x0, y0, x1, y1 end
end

-- One static box per strip. A script moves it before the physics step.
-- Kinematic motion would push the rider along the whole move and keep
-- the previous contact for one tick when the projection disappears.
local function bridge(part, z, depth, x0, y0, x1, y1)
    local active = x0 ~= nil and depth >= 0.001 and depth <= 10000
    local r, g, b, transparency = game.colour(part)
    local fade = if active then 0 else 1
    if transparency ~= fade then game.set_colour(part, r, g, b, fade) end
    local px, py, pz = game.position_xyz(part)
    if not active then
        -- Hidden parts keep their collider. Reserve a clear
        -- parking plane outside the play lane for inactive parts.
        if pz ~= 110 then game.set_position_xyz(part, px, py, 110) end
        return
    end
    local x, y = (x0+x1)/2, (y0+y1)/2
    if math.abs(px-x) > EPS or math.abs(py-y) > EPS or math.abs(pz-z) > EPS then
        game.set_position_xyz(part, x, y, z)
    end
    local sx, sy, sz = game.size(part)
    if math.abs(sx-(x1-x0)) > EPS or math.abs(sy-(y1-y0)) > EPS or math.abs(sz-depth) > EPS then
        game.set_size(part, x1-x0, y1-y0, depth)
    end
end

local function cross(a, b, c)
    return (b.X-a.X)*(c.Y-a.Y) - (b.Y-a.Y)*(c.X-a.X)
end

local function ordered(points)
    table.sort(points, function(a,b)
        return a.X < b.X or (a.X == b.X and a.Y < b.Y)
    end)
    local out = {}
    local function add(p, base)
        while #out > base and cross(out[#out-1], out[#out], p) <= 0 do
            out[#out] = nil
        end
        table.insert(out, p)
    end
    for i=1,#points do add(points[i], 1) end
    local base = #out
    for i=#points-1,1,-1 do add(points[i], base) end
    if #out > 0 then out[#out] = nil end
    return out
end

-- Intersect one convex outline with a receiver edge.
local function trim(poly, x, y, limit)
    if #poly == 0 then return poly end
    local out, a = {}, poly[#poly]
    local da = a.X*x + a.Y*y - limit
    for _, b in ipairs(poly) do
        local db = b.X*x + b.Y*y - limit
        if (da < 0 and db > 0) or (db < 0 and da > 0) then
            table.insert(out, a + (b-a)*(da/(da-db)))
        end
        if db <= 0 then table.insert(out, b) end
        a, da = b, db
    end
    return out
end

-- For a tilted box, clip its twelve edges to the lamp-to-wall slab
-- before dividing. No projection extends behind the lamp or past the wall.
local function outline(w, light, frame, half)
    if not (w.z-light.Z > EPS and half.X > 0 and half.Y > 0 and half.Z >= 0) then return {} end
    local d = frame:Inverse():PointToWorldSpace(light)
    if math.abs(d.X) <= half.X and math.abs(d.Y) <= half.Y and math.abs(d.Z) <= half.Z then return {} end
    local points, corners = {}, {}
    local function cast(p)
        local t = (w.z-light.Z) / math.max(EPS, p.Z-light.Z)
        table.insert(points, Vector3.new(light.X+(p.X-light.X)*t, light.Y+(p.Y-light.Y)*t, w.z))
    end
    local function split(a, b, z)
        if (a.Z < z and z < b.Z) or (b.Z < z and z < a.Z) then
            cast(a + (b-a)*((z-a.Z)/(b.Z-a.Z)))
        end
    end
    for i=0,7 do
        local p = frame:PointToWorldSpace(Vector3.new(
            if i%2 == 0 then -half.X else half.X,
            if i%4 < 2 then -half.Y else half.Y,
            if i < 4 then -half.Z else half.Z))
        corners[i+1] = p
        if p.Z >= light.Z+EPS and p.Z <= w.z then cast(p) end
        for _, step in ipairs({1,2,4}) do
            if i % (2*step) >= step then
                local q = corners[i+1-step]
                split(q, p, light.Z+EPS)
                split(q, p, w.z)
            end
        end
    end
    local poly = ordered(points)
    poly = trim(trim(poly, 1, 0, w.x), -1, 0, w.x)
    poly = trim(trim(poly, 0, 1, w.y), 0, -1, w.y)
    if #poly < 3 then return {} end
    return ordered(poly)
end

-- Query a union once per subject, including the boundary. Keep the
-- previous boolean on the subject and only emit an event on a change.
local function shaded(regions, point)
    assert(#regions <= 32, "at most 32 projected regions")
    for _, poly in ipairs(regions) do
        if #poly >= 3 then
            local inside, a = true, poly[#poly]
            for _, b in ipairs(poly) do
                if cross(a, b, point) < -0.000001 then inside = false break end
                a = b
            end
            if inside then return true end
        end
    end
    return false
end

-- For a drawing-only MeshPart. Use its exact polygon for shade queries.
-- The mesh is centred on its bounds. Keep its box out of physics.
local function paint(part, poly)
    if #poly < 3 then
        if part then
            part.Transparency = 1
            part.Position = Vector3.new(0,0,120)
        end
        return
    end
    local service = game:GetService("AssetService")
    local mesh = service:CreateEditableMesh()
    local x, y, u, v = poly[1].X, poly[1].Y, poly[1].X, poly[1].Y
    local ids = {}
    for i, p in ipairs(poly) do
        x, y = math.min(x,p.X), math.min(y,p.Y)
        u, v = math.max(u,p.X), math.max(v,p.Y)
        ids[i] = mesh:AddVertex(p)
        if i >= 3 then mesh:AddTriangle(ids[1],ids[i-1],ids[i]) end
    end
    local nextPart = service:CreateMeshPartAsync(Content.fromObject(mesh))
    local centre = Vector3.new((x+u)/2, (y+v)/2, poly[1].Z)
    if part then
        part:ApplyMesh(nextPart)
        part.Position = centre
        part.Transparency = 0
    else
        nextPart.Name = "Silhouette"
        nextPart.Position = centre
        nextPart.Anchored = true
        nextPart.CanCollide = false
        nextPart.Parent = workspace
    end
end

-- A level bridge and an independent rotating shade zone. Give pad a
-- static box, give sensor a boolean shade.inside, and keep both the
-- lamp and blocks separate from the parts they draw on the wall.
local screen = wall(12, 8, 10)
local function project(light, blocker, radius, awning, size, point)
    local pad = game.find("pad")
    bridge(pad, screen.z, 1, rectangle(screen, light, blocker, radius))

    local regions = {outline(screen, light, awning, size)}
    local sensor = game.find("sensor")
    local inside = shaded(regions, point)
    if inside ~= game.get(sensor, "shade.inside") then
        game.set(sensor, "shade.inside", inside)
        -- Signal enter or leave here, once for the whole union.
        game.set_colour(sensor, 0.1, if inside then 0.9 else 0.3, 0.85, 0)
    end
end

function on_tick(dt)
    local lamp, slat = workspace.Lamp, workspace.Slat
    local cover, probe = workspace.Awning, workspace.Sensor
    local half = slat.Size*0.5
    project(lamp.Position, slat.Position, Vector3.new(half.X, half.Y, 0),
        cover.CFrame, cover.Size*0.5, probe.Position)
end
```
