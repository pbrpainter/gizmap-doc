# Changelog

The below shows the _major_ changes made to the addon over previous versions. Note that not all _minor_ changes are mentioned.

- __v1.5.0:__
	- No need to apply transforms anymore: GizMap now works on objects that are moved, rotated, scaled or mirrored, and with an object (such as an empty) set in the Texture Coordinate node
	- Added Esc to cancel a drag, putting the mapping back where it was
	- Added Check for updates to the addon preferences
	- Rotate and scale with Object mapping now pivot around the point you click, like UV mapping
	- Fixed Blender freezing at the start of a drag on dense meshes
	- Fixed several decal bugs (decals jumping when first rotated or scaled, including PBR Painter's GizMap Decal mapping, and a decal's rotation being reset)
	- Fixed changed shortcuts being lost when reinstalling GizMap or restarting Blender 4.2+
	- The shortcuts' mouse button can now only be set to Left, Middle or Right
	- Several minor bug fixes (UV Map nodes, perspective views, UV mapping with a non-uniform scale, rotation jumping on the first mouse move, PBR Painter Box-mapped masks and duplicate warnings)

- __v1.4.0:__
	- Port to Blender 5 (maintaining compatibility with earlier Blender versions)

- __v1.3.3:__
	- Fixed a bug when the cursor is over the back of a face

- __v1.3.2:__
	- Fixed a bug when rotating from the exact point that was clicked

- __v1.3.1:__
	- The decal gizmo is now hidden in renders

- __v1.3.0:__
	- Added integration with PBR Painter's GizMap Decal mapping
	- Fixed a UI error when no node is selected

- __v1.2.0:__
	- Added decal object mapping
	- Added the GizMap panel in the Shader Editor, with Reset Mapping, swapping between UV and Object mapping, and Generate Depth Mask

- __v1.1.0:__
	- Added support for multiple material slots: GizMap uses the material under the cursor
	- Updated to the extensions format for Blender 4.2+
	- Fixed several bugs that could cause crashes

- __v1.0.0:__
	- Initial release
