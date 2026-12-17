# Troubleshooting

When GizMap can't start a drag, it shows a warning in the status bar explaining why. This page lists each of them, and how to fix it.

## Nothing Happens

GizMap only works in the 3D Viewport, in *Object Mode*, when the selected (active) object is a mesh with a material. If none of the shortcuts do anything, check these first. If they still don't work, another addon may be using the same shortcuts: you can change GizMap's in the [preferences](./preferences.md).

## Warnings

- **No face found under the cursor.** Click on the surface of the selected object. To work on another object, select it first.
- **No valid face found under the cursor. Check face orientation.** You clicked the back of a face. Either click on the front, or, if the faces are pointing the wrong way, recalculate the normals in Edit Mode (*Mesh -> Normals -> Recalculate Outside*).
- **Active material has no nodes enabled.** Turn on *Use Nodes* for the material.
- **No Mapping node found or selected in the material's node tree.** The material needs a Mapping node (see [Mapping Setup](./mapping_setup.md)). If it's inside a node group, select the group node, or go into the group.
- **Multiple Mapping nodes found in material's node tree. Please select one.** Select the Mapping node you want GizMap to use in the Shader Editor.
- **Mapping node vector type is '...', but GizMap only supports 'Point'.** Set the Mapping node's *Type* to *Point*.
- **Location (or Rotation, or Scale) input of Mapping node is linked. Please remove links.** GizMap can't change an input that has something connected to it. Disconnect it, or use a different Mapping node.
- **Mapping node has no Vector input.** Connect the *UV* or *Object* output of a Texture Coordinate node (or a UV Map node) to the Mapping node's *Vector* input.
- **GizMap currently only supports UV and Object mapping.** The Mapping node is connected to another output (like *Generated*). Use *UV* or *Object* instead.
- **Object has no active UV map.** or **No UV map available in the object for UV mapping.** The object needs a UV map for UV mapping. Add one, or use Object mapping.

### PBR Painter

- **No active and enabled channel found or active channel is not set to Image Texture type.** GizMap controls a layer's mapping through its image textures, so select a channel that uses an image texture, or select a mask that has mapping (see [Using GizMap in PBR Painter](./pbr_painter.md)).
- **GizMap is not compatible with Box (Blender) mapping type.** Use *Box (PBR Painter)* or *UV* mapping instead.
- **GizMap is not compatible with Multipaint layers.**

## Decals

- **The decal also appears on the other side of the model.** Add a depth mask (see [Decals](./decals.md#depth-mask), or [Using GizMap in PBR Painter](./pbr_painter.md#decals)).
- **The decal repeats across the model.** Set the image's extension to *Clip*.
