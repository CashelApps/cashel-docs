---
title: "EditableMesh"
description: "A mesh being built: what AssetService:CreateEditableMesh returns."
part: "scripting"
slug: "scripting/familiar-object-names/editablemesh"
order: 94
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# EditableMesh

A mesh being built: what `AssetService:CreateEditableMesh` returns. It holds corner positions (vertices), normals, texture coordinates (UVs) and colours, each named by the id its `Add` method returns, and triangles (faces) over the vertices, at most 300,000 of each and 100,000 faces. A face's corners take the default normal, UV and colour until set with `SetFaceNormals`, `SetFaceUVs` and `SetFaceColors`: a normal worked out from the faces round the vertex that meet the face at a gentle edge, so a ball looks smooth and a box keeps crisp edges, (0, 0) and white. A face is seen from the side where its corners go anticlockwise. Positions are metres from the mesh's middle and must be within 1,000,000. `typeof` gives `"Object"`. Each method is one quick call; the list methods (`AddVertices`, `AddTriangles` and the rest, added in script API 49) add a whole list a script already holds in one call.

- `:AddVertex(position: Vector3)`: Adds a vertex and returns its id.
- `:AddNormal(normal: Vector3?)`: Adds a normal and returns its id; with none, or (0, 0, 0), it is worked out from the faces, as the default is.
- `:AddUV(uv: Vector2)`: Adds a texture coordinate and returns its id.
- `:AddColor(color: Color3, alpha: number?)`: Adds a colour, with its opacity from 0 to 1 (1 when left out), and returns its id. A face with a corner less than opaque draws see-through, its corners' opacity blended across it, as glass or a leaf's edge, and casts no shadow; the part's `Transparency` makes all of it see-through.
- `:AddTriangle(vertex1: number, vertex2: number, vertex3: number)`: Adds a face over three vertices, anticlockwise seen from the front, and returns its id.
- `:SetFaceVertices(face: number, vertices: {number})`: Moves the face to three other vertices.
- `:SetFaceNormals(face: number, normals: {number})`: Gives the face's three corners these normals.
- `:SetFaceUVs(face: number, uvs: {number})`: Gives the face's three corners these UVs.
- `:SetFaceColors(face: number, colors: {number})`: Gives the face's three corners these colours.
- `:GetFaceVertices(face: number)`: The face's three vertex ids.
- `:GetFaceNormals(face: number)`: The face's three normal ids, 0 for the default.
- `:GetFaceUVs(face: number)`: The face's three UV ids, 0 for the default.
- `:GetFaceColors(face: number)`: The face's three colour ids, 0 for the default.
- `:RemoveFace(face: number)`: Removes the face.
- `:GetPosition(vertex: number)`: A vertex's position.
- `:SetPosition(vertex: number, position: Vector3)`: Moves a vertex.
- `:GetNormal(normal: number)`: A normal, (0, 0, 0) for one worked out from the faces.
- `:SetNormal(normal: number, value: Vector3?)`: Changes a normal; with none it is worked out from the faces.
- `:ResetNormal(normal: number)`: Makes a normal one worked out from the faces again.
- `:GetUV(uv: number)`: A texture coordinate.
- `:SetUV(uv: number, value: Vector2)`: Changes a texture coordinate.
- `:GetColor(color: number)`: A colour.
- `:SetColor(color: number, value: Color3)`: Changes a colour, keeping its opacity.
- `:GetColorAlpha(color: number)`: A colour's opacity, 0 to 1.
- `:SetColorAlpha(color: number, alpha: number)`: Changes a colour's opacity, 0 to 1.
- `:GetVertices()`: Every vertex id.
- `:GetNormals()`: Every normal id.
- `:GetUVs()`: Every UV id.
- `:GetColors()`: Every colour id.
- `:GetFaces()`: Every face id still in the mesh.
- `:Destroy()`: Empties the mesh; using it afterwards stops with an error. Parts made of it keep their mesh.
- `.SmoothingAngle` (number, settable): The sharpest edge, in degrees from 0 to 180, across which a corner's worked-out normal still blends its faces, as Roblox's `UnionOperation.SmoothingAngle`: 60 to start, so a box or a cut stone keeps crisp edges while a ball or a hill stays smooth; 0 makes every face flat and 180 smooths every corner. Kept in whole degrees, and taken as `AssetService:CreateMeshPartAsync` builds the part.
- `.AmbientOcclusion` (number, settable): How much the engine darkens the part's creases, hollows and the places its faces nearly touch, from 0 (none) to 1, its start, the same on every computer. It changes only how the part looks, so it costs the script nothing. In a merged `Model`, where its parts meet darkens too. Kept in hundredths, and taken as `AssetService:CreateMeshPartAsync` builds the part.
- `:AddVertices(positions: {Vector3})`: Adds a vertex for each position, in order, and returns the first one's id; the others follow it one by one. A mistake in any position adds none of them, and an empty list adds none and returns the id the next will have.
- `:AddNormals(normals: {Vector3})`: Adds a normal for each, in order, and returns the first one's id; (0, 0, 0) is worked out from the faces. A mistake in any adds none of them.
- `:AddUVs(uvs: {Vector2})`: Adds a texture coordinate for each, in order, and returns the first one's id. A mistake in any adds none of them.
- `:AddColors(colors: {Color3}, alpha: (number | {number})?)`: Adds a colour for each, in order, and returns the first one's id: with one opacity for all (1 when left out) or a list of one for each colour. A mistake in any adds none of them.
- `:AddTriangles(vertices: {number}, normals: {number}?, uvs: {number}?, colors: {number}?)`: Adds a face for each three vertex ids, anticlockwise seen from the front, and returns the first face's id; the others follow it one by one. Each list after it, when given, has an id for each of the same corners, 0 for the default. A mistake in any id adds no faces.
