# Decals

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/tX7Cc_kTFBE" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

A decal is an image placed once on your model, like a logo or a sticker. This page explains the two ways to place decals with GizMap, and how to set up decal object mapping. If you are using PBR Painter, the *GizMap Decal* mapping option does this setup for you: see [Using GizMap in PBR Painter](./pbr_painter.md#decals).

## UV Mapped Decals

The simplest decal is an image texture with UV mapping. Set the Image Texture node's extension to **Clip** so the image only appears once, then use GizMap to drag, rotate and scale it into place.

This works well on simple UV maps, but a UV mapped decal can't cross a UV seam (it gets cut off, or jumps to another UV island), and it is stretched wherever the UV map is. For decals that need to go anywhere on your model, use decal object mapping instead.

## Decal Object Mapping

Decal object mapping places the image on the surface where you click, facing out from it, without using the UV map, so the decal can go over seams.

To set it up:

1. Connect the *Object* output of a *Texture Coordinate* node to the Mapping node's *Vector* input (the GizMap panel's **Swap to Object mapping** does this for you).
2. Select the Mapping node, and in the GizMap panel (Shader Editor sidebar, *GizMap* tab), tick **Use Decal Object Mapping**.
3. Set the Image Texture node's extension to **Clip**, so the image only appears once.

Now when you use GizMap on the material, the decal is placed on the gizmo. The first time, GizMap creates an empty called *Control_Gizmo*, parented to your object, and sets it as the Texture Coordinate node's *Object*. It also sets the Mapping node's location to 0.5 in X and Y, which centres the image on the gizmo.

From then on:

- **Translate** moves the decal across the surface, facing out from it wherever you drag it.
- **Rotate** turns the decal around its centre.
- **Scale** scales the decal around its centre.

The empty is hidden except while you are dragging.

If you want the image to sit off-centre from the gizmo, change the Mapping node's *Location*. GizMap keeps your offset when you move the decal around afterwards, which can be handy for lining a decal up exactly.

## Depth Mask

Object mapping projects the image straight through the object, so the decal also appears on the other side of your model, and anywhere else in line with it. To stop this, select the Mapping node and click **Generate Depth Mask** in the GizMap panel.

This adds a *GizMap Depth Mask* node group, connected to the Texture Coordinate node's *Object* output. Its *Depth Mask* output is white near the decal's surface and black beyond it, and its *Threshold* sets how deep the decal goes. Use it in your node setup wherever you mask the decal. For example, if you use the image's alpha to mix the decal over your material, add a *Math* node set to *Multiply*, and multiply the alpha by the depth mask.

You can then adjust the *Threshold* to choose how far the decal wraps around curved surfaces.

Once it's set up, it stays set up: you can switch between materials and come back to the decal later, and it keeps its mapping and mask.
