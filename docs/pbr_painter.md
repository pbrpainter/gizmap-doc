# Using GizMap in PBR Painter

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/261ijc_VGvs" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

GizMap is built into [PBR Painter](https://superhivemarket.com/products/pbr-painter), so you can control the mapping of your layers and masks directly in the 3D Viewport, without any setup. This page explains what GizMap controls in a PBR Painter material, and how to use it for decals. The shortcuts and how translate, rotate and scale work are the same as everywhere else: see [Using GizMap](./using_gizmap.md).

## Layers

Select a layer in PBR Painter and use GizMap as normal. If the channel you have selected in the layer uses an *Image Texture*, GizMap controls the layer's mapping, so you can move, rotate and scale its image textures. This works for a single image, a full set of PBR textures (for example from the multi-texture import), or a PBR decal.

How it behaves depends on the layer's *Mapping*:

- **UV:** GizMap moves the textures in UV space, so they follow your UV map, as described in [Mapping Setup](./mapping_setup.md#uv-mapping).
- **Box (PBR Painter):** The textures are projected from the three axes, and rotating turns them around the axis that is projected onto the face you click.
- **GizMap Decal:** See [Decals](#decals) below.
- **Box (Blender):** Not supported by GizMap.

For *Custom Nodes* layers, GizMap uses the Mapping node in your custom node setup, found in the same way as in any other material (see [Mapping Setup](./mapping_setup.md#which-mapping-node-gizmap-uses)). *Multipaint* layers aren't supported.

## Masks

GizMap also controls the mapping of masks: procedural masks, gradient masks, smart masks and image texture masks (unless they are linked to the layer's mapping with *Link to PBR texture mapping*, in which case they move with the layer).

Which one GizMap controls depends on what you are looking at:

1. If you are previewing a mask (**Preview Mask**), GizMap controls that mask.
2. Otherwise, if the layer's selected channel uses an image texture, GizMap controls the layer's mapping.
3. Otherwise, GizMap controls the selected mask.

This is designed so that you don't need to think about it: when you want to adjust a mask, preview it, and when you stop previewing it, GizMap goes back to the layer's image textures.

Masks work with both *Object* and *UV* mapping, just like layers.

## Decals

There are two ways to use a layer as a decal with GizMap.

The first is to use UV mapping, as with any image texture. Change the image's extension from *Repeat* to *Clip* so it only appears once (for a PBR decal with an opacity mask, it's easiest to change this on the mask). This works well, but the decal can't cross UV seams, and jumps between UV islands as you drag it.

The second is to set the layer's *Mapping* to **GizMap Decal**, which places the decal using object mapping instead of the UV map, so it can go anywhere on your model, including over seams. PBR Painter sets the images to *Clip* for you. Then use GizMap to place it:

- **Translate** places the decal where you click, facing out from the surface, and moves it across the mesh as you drag.
- **Rotate** turns the decal around its centre.
- **Scale** scales the decal around its centre.

By default, the centre of the image is lined up with the gizmo. Change the *Location* in the layer's mapping settings to offset it, and the offset is kept as you move the decal around.

Because the image is projected through the whole object, it also appears on the other side of your model. Click **Add depth mask** to add a *GizMap Depth Mask* mask to the layer, which hides the decal beyond a certain depth. Adjust its *Threshold* to choose how far into the model, and how far around curved surfaces, the decal goes.

GizMap Decal mapping needs GizMap v1.3 or later.
