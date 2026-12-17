# Mapping Setup

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/IO5Qw07h9gI" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

GizMap controls a material's *Mapping* node. This page explains what setup GizMap works with, how it chooses which Mapping node to use, and the GizMap panel in the Shader Editor. If you are using PBR Painter, none of this is needed: see [Using GizMap in PBR Painter](./pbr_painter.md).

## What GizMap Needs

The material needs a *Mapping* node, with its *Type* set to **Point** (the default). Its *Vector* input needs to be connected to one of these:

- **UV:** The *UV* output of a *Texture Coordinate* node, or a *UV Map* node. GizMap uses the UV map chosen in the UV Map node, or otherwise the object's active UV map.
- **Object:** The *Object* output of a *Texture Coordinate* node.

Other outputs, like *Generated*, aren't supported.

The input you are changing must not have anything connected to it: for example, to rotate, the Mapping node's *Rotation* input must be unconnected.

Anything after the Mapping node is up to you. It can feed an image texture, a full set of PBR textures, a noise texture or any other node setup, and GizMap will move, rotate and scale it in the same way.

## UV Mapping

With UV mapping, GizMap moves the texture in UV space, so it follows your UV map. Dragging a texture across a UV seam makes it jump to wherever that part of the mesh is in the UV map, which is often what you want for textures that follow the UV layout, but not for decals that need to cross seams. For those, see [Decals](./decals.md).

UV mapping rotates around one axis only, so GizMap sets the Mapping node's X and Y rotation to zero.

## Object Mapping

With Object mapping, the texture is placed using the object's own coordinates. When you rotate, it turns around the direction of the face you click (see [Using GizMap](./using_gizmap.md#rotate)).

If you set an object in the Texture Coordinate node's *Object* field, for example an empty, the texture is placed using that object's coordinates instead, and GizMap works in that object's space, so it still follows your cursor.

## Which Mapping Node GizMap Uses

If the material has only one Mapping node, GizMap finds it automatically, so there's nothing to select.

If there are several, GizMap shows the warning *"Multiple Mapping nodes found in material's node tree. Please select one."* Select the Mapping node you want in the Shader Editor, and GizMap will use that one. You can then select another to control that one instead.

Mapping nodes inside node groups work as well. Either select the group node, and GizMap looks for the Mapping node inside it, or go into the group (*Tab*), and GizMap uses the Mapping node in there. As before, if the group has more than one Mapping node, select the one you want.

If your object has more than one material, GizMap uses the material of the face you click. If that's the material shown in the Shader Editor, your selection there is used; for the other materials, GizMap uses their selected Mapping node, or their only one.

## The GizMap Panel

The GizMap panel is in the sidebar of the Shader Editor (press *N*), in the *GizMap* tab. It shows *"Select a Mapping node to continue..."* until you select a Mapping node, and then shows these options:

- **Reset Mapping:** Resets the Mapping node's location, rotation and scale. This uses Blender's Node Wrangler addon, so Node Wrangler needs to be enabled.
- **Swap to Object mapping / Swap to UV mapping:** When the Mapping node is connected to a Texture Coordinate node, this swaps it between the *UV* and *Object* outputs.
- **Use Decal Object Mapping** and **Generate Depth Mask:** With Object mapping, these set the Mapping node up for decals. See [Decals](./decals.md).
