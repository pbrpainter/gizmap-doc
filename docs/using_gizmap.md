# Using GizMap

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/941VRU4xJfs" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

GizMap lets you move, rotate and scale a material's mapping by clicking and dragging on your model in the 3D Viewport. This page explains how each of these works.

## The Shortcuts

GizMap works in the 3D Viewport, in *Object Mode*, on the selected (active) object. By default, the shortcuts are:

- **Ctrl + Alt + left mouse button:** Translate (move) the texture
- **Ctrl + Alt + middle mouse button:** Rotate the texture
- **Ctrl + Alt + right mouse button:** Scale the texture

When you hold Ctrl + Alt, the status bar at the bottom of the Blender window shows these options. You can change the shortcuts in the [preferences](./preferences.md).

Click on the surface of your object and hold the mouse button down while you drag. A gizmo (an arrow, by default) appears at the point you clicked, and the texture is updated as you move the mouse. Let go of the mouse button to finish, or press **Esc** to cancel and put everything back where it was.

GizMap works on objects that have been moved, rotated or scaled, so you don't need to apply their transforms first.

## Translate

Click on any point of the texture and drag it. That point of the texture stays under your cursor, wherever you move it on the mesh. For example, you can grab a particular detail of a texture and drag it exactly where you want it on your model.

With UV mapping, this follows the UV map, so you can drag a texture from one UV island to another and GizMap works out the new location for you. If you watch the Mapping node while you do this, you'll see the location jump when the cursor moves onto a different UV island, because that island is in a different part of the UV map.

## Rotate

Click and drag around the point you want to rotate about. The gizmo marks that point, and the texture turns with your mouse around it. GizMap adjusts the Mapping node's location as well as its rotation, so the texture under the gizmo stays exactly where it is. This gives you very fine control, for example to line up a decal on a particular part of your model and then rotate it into place.

The rotation starts once your mouse moves away from the gizmo, so the texture doesn't jump if you click and drag straight away.

With Object mapping, the texture rotates around the direction the face you clicked is facing (the direction of the gizmo's arrow), so you choose the rotation axis by choosing where you click.

## Scale

Click on the point you want to scale from, then move the mouse up to make the texture bigger, or down to make it smaller. The texture under the gizmo stays where it is: click in the centre of an image to scale it around its centre, or on one side to scale it from there. You can change how quickly the scale changes with *Scale Sensitivity* in the [preferences](./preferences.md).

## Multiple Materials and Objects

If your object has more than one material, GizMap uses the material of the face you click, so you can adjust the mapping of each of them without changing the active material slot.

To work on another object, select it first: GizMap always works on the selected (active) object.

## Which Mapping Node GizMap Uses

GizMap finds the Mapping node automatically when the material has only one. If there are several, select the one you want in the Shader Editor. Node groups are supported too. All of this is explained in [Mapping Setup](./mapping_setup.md).
