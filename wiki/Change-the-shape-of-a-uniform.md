# Change the shape of a uniform

[All tutorials](README.md)

This needs ASTra 0.5.0-beta.1 or newer. It was tested with Blender 4.0 on copies of the game's files. Nobody has seen a changed shape in the game yet.

## What you have at the end

A jersey, pants or helmet with a shape you changed in Blender, shown on the player in ASTra. You also have a geometry file with the new shape.

All teams share these models. That's why ASTra doesn't put your shape into the game by itself.

## Before you start

Do [Getting started](Getting-started.md) first. You also need [Blender](https://www.blender.org).

## Steps

1. Choose **Game > Uniforms**, then a team, then click **OK**.
2. Choose a body type (**Base**, **Thin**, **Muscular** or **Heavy**) or a facemask under the picture of the player. Every body type and facemask has its own shape.
3. Choose helmet, jersey or pants in the box above **Customize Uniform…**, and click that button.
4. Open the **Model** page and click **Export glTF**. Save the file.
5. In Blender, delete the cube that it starts with. Choose **File > Import > glTF 2.0** and open your file.
6. Click the model, press **Tab**, then **A**. Choose **Mesh > Merge > By Distance** and set the distance to **0.1**. Without this step, faces come off when you move them.
7. Move points, or switch to Sculpt Mode. Don't add or delete anything, and leave the UVs alone.
8. Choose **File > Export > glTF 2.0** and save under a new name.
9. Back in ASTra, click **Import positions…** and open your file. The player shows the new shape. **Undo** takes it back.
10. Click **Export geometry RSF copy** to save a geometry file with the new shape.

## Good to know

- OBJ files work too, but ASTra's are over 10,000 units tall. Blender hides things that far away until you raise **End** in the sidebar's **View** tab.
- For jersey and pants, faces with four corners are fine when you save an OBJ file. Keep triangles for glTF and for the helmet.
- A draft belongs to one body type or facemask. Choose the same one to go on with it.

## If something is wrong

| You see | Do this |
|---|---|
| "Points that were pulled apart: …" | Do step 6 before you move points. Start again from ASTra's file |
| "The original has … triangles, and the file has …" | Faces were added, deleted or cut. For a helmet, also check that the distance in step 6 was 0.1 |
| "Corners with other UVs than the original: …" | The UVs changed, or this file belongs to another piece |
| "Some faces were joined or cut in another way …" | Save as OBJ instead of glTF, or keep the triangles |
| "Some parts of the helmet have no UVs of their own …" | Keep the helmet's triangles in their order. Don't sort, join or separate faces |
| "This draft changes the model for the … body type. …" | Choose that body type under the picture |
