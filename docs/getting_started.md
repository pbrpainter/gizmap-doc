# Getting Started

This page covers installing GizMap and using it for the first time.

## Installation

When you purchase GizMap, you will have access to two .zip files that contain the entire addon package. Save them somewhere you can find them later. You don't need to unzip them.

*************

**IMPORTANT:** If you are using Blender 4.2+, install the addon using **gizmap-X.X.X.zip** (where X.X.X is the version number).

For earlier versions of Blender (3.0 to 4.1), you will need to use **__legacy__gizmap-X.X.X.zip,** otherwise it will not install.

*************

Once downloaded, open Blender, then go to Edit -> Preferences -> Add-ons.

For Blender 4.2+, click the dropdown arrow in the top-right corner, then select *Install from Disk*. You can also simply drag the .zip file into Blender. Note that Blender will show that GizMap asks for network access. This is only used by the *Check for updates* button in the addon preferences.

For earlier versions of Blender, click the *Install* button directly.

Navigate to the .zip file, select it and install it. If the addon isn't enabled automatically, tick the checkbox next to GizMap to enable it.

## Updating to New Versions

Install the new version in the same way as above. Your GizMap preferences and shortcuts are saved, so they are kept when you update or reinstall the addon.

## Your First Drag

GizMap needs a material with a Mapping node, which is what it moves, rotates and scales. If you don't have one already, here is a quick way to set one up:

1. Select your object and give it a material.
2. In the Shader Editor, add an *Image Texture* node and open an image, and connect its *Color* output to the *Base Color* of the Principled BSDF.
3. Add a *Texture Coordinate* node and a *Mapping* node, and connect the Texture Coordinate's *UV* output to the Mapping node's *Vector* input, and the Mapping node's output to the Image Texture's *Vector* input.

If you use the Node Wrangler addon, selecting the Image Texture node and pressing *Ctrl + T* adds the Texture Coordinate and Mapping nodes for you.

Now go back to the 3D Viewport, in *Object Mode*, with your object selected. Hold **Ctrl + Alt**, then click on the texture with the **left mouse button** and drag. The texture follows your cursor across the mesh, and a small arrow (the gizmo) shows the point you grabbed. Let go of the mouse button when it's where you want it.

In the same way, **Ctrl + Alt + middle mouse button** rotates the texture and **Ctrl + Alt + right mouse button** scales it. This is all explained in detail in [Using GizMap](./using_gizmap.md).

If you are a PBR Painter user, there's nothing to set up at all: select a layer and use the same shortcuts. See [Using GizMap in PBR Painter](./pbr_painter.md).
