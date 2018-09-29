This tool can be used to modify models, textures and sprites from almost all Project DIVA games. Some games which share the same file formats should also technically work. (such as Virtua Fighter 5, or Miracle Girls Festival)

# Features
* [Working with models](#working-with-models)
* [Working with textures](#working-with-textures)
* [Working with sprites](#working-with-sprites)

# Requirements
* A graphics card that supports at least OpenGL 3.3, for the model viewer.
    * If your graphics card is NVIDIA or AMD, you don't have anything to worry about. If not, nothing appears in the model viewer or the program crashes directly, but that doesn't mean it won't work for you.

# Working with models
* [File system](#file-system)
* [Configurations](#configurations)
* [Ripping models](#ripping-models)
* [Modifying models](#modifying-models)
* [Model viewer](#model-viewer)

## File system
Model files are stored in:
* *rom/objset* folder in DT/F/FT
* *rom/objset.psarc* file in F Vita
* *rom/data.psarc* file in F 2nd and X

They are stored in .farc files, which are named like this:
* Files ending with *itm* contain character modules or accessories.
    * For example, *mikitm.farc* contains Miku's modules meanwhile *cmnitm.farc* contains certain accessories.
    * Models are stored in their own .farc files instead of big ones in FT, F 2nd and X. eg. mikitm000.farc, mikitm001.farc
    * In DT, Miku's .farc files are extremely big, almost 1 GB when they are decompressed, and you may not be able to open them if you do not have enough memory. In this case, you must extract the files with a separate program such as FarcPack.
* Files starting with *stg* contain stage models. 
    * For example, stgpv600.farc from F contains Cat Food's stage models.
    * It's not recommended to work with stages at the moment. However, edit mode stages and X stages are fine.

## Configurations
Before you work with models, you need to make configurations for each game to get correct results.

However you do not need to do this for F 2nd and X.

You can make your configurations from the *Configurations* menu.

There are three files you must set:
* Object database, which contains info about models and their meshes. It is used to fix ID of meshes when you save a new file, which is required to make meshes appear in game.
    * The name of the file you are looking for is *obj_db.bin* and it is located in the *rom/objset* folder.
* Texture database, which contains the ID and name of textures. It is used to give correct names to textures when you open a new file. When you save a new file, it is updated with the ID and name of new textures.
    * The name of the file you are looking for is *tex_db.bin* and it is located in the *rom/objset* folder.
* Bone database, which contains the skeletal and bone information of each character. It is used to fix the ID of bones when you save a new file, which is required for skinning to appear correctly.
    * The name of the file you are looking for is *bone_data.bin* and it is located in the *rom* folder.

When you open a file, the program tries to find the correct configuration by comparing the path of the file and the object database paths of the configurations.

Let's say you made a F configuration in NPUB31241/rom/objset folder.
If you open a file in that folder, the tool will select the F configuration and name the textures accordingly.

When you save a new file, you need to save the file in the configuration directories so that the program will fix the saved file and update the texture database. 

The fixes include:
* Fixing of mesh IDs with object database
* Fixing of bone IDs with bone database
* Texture ID fixing with texture database and updating and saving of texture database
    * Based the previous example I gave, if you save the file in NPUB31241/rom/objset, the program will pick F's configuration, make the fixes accordingly and save new texture database to NPUB31241/rom/objset/tex_db.bin

When you replace a model file with another, the program selects a configuration using the file you selected to have the correct names for the textures. 

For example, if you replace a F model file with a FT model file, the program finds the correct setting using the path of the FT file and names the textures accordingly. For this reason, you need to make the configuration for FT as well.

In short, make configurations for all the games you have and perform your tasks in the folders you set up for configurations.

It isn't mandatory for files to be in exact config directory. If it is in NPUB31241/rom/objset/new_files, the tool will still be able to pick correct configuration. So as long as your files are in the root directory or in a subdirectory, it is going to work as expected.

If you want to restore your old database files, Miku Miku Model does backup of them in a Backups directory, found where the executable is.

If your configuration .xml somehow gets corrupted (MikuMikuModel.xml), Miku Miku Model also makes a backup of it.

## Ripping models
* Open the model file you want to rip, which is either _obj.bin or .osd. You could also open the corresponding .farc file.
* Do a right click on the model and click *Export*.
* Save the model as .dae.
    * Don't try .fbx or .obj, it gives unexpected results.
* Textures are also going to be saved as either .dds or .png, which is dependant on their compression types.

## Modifying models
Please don't forget to make your configurations if you want everything to work properly.

### Replacing DT/F/FT model with DT/F/FT model
* Do a right click on the model you would like to replace, and click *Replace*. Select your _obj.bin file and ensure corresponding _tex.bin texture file exists.
* If you are porting from DT/FT to F, the model will have wrong shading. To fix this, after doing the replacement, do a right click on the model node and click "Set all shaders to BLINN". It's not the best since it's not cloth/skin/hair shading, but it looks much better.
* You should also want to transfer skin parameter files over. They are used for physics bones and are usually named as *ext_skp_meshNameHere.txt*. You can find them in *rom/skin_param* folder.
### Replacing DT/F/FT model with F 2nd/X model
* Do a right click on the model you would like to replace, and click *Replace*. Select your .osd file and ensure corresponding .txd and .txi texture files exist.
* If you are porting to FT, the model won't be visible in game. To solve this, after doing the replacement, do a right click on the model node and click "Convert triangles to triangle strips"
* Since F 2nd/X skin parameter files are binary, it is not possible to port them over.
### Replacing F 2nd/X model with DT/F/FT/F 2nd/X model
* This is not possible yet.
### Replacing DT/F/FT model with FBX/DAE model
* Make sure you rig your models to models ripped from this program. Also ensure every bone exists in the original model, or bone database.
* Transformations are a bit weird, so it's better if your units are meters.
* Save your .fbx/.dae from your 3D modeling software (Blender, 3DS Max or Maya, whatever), and move every texture the model uses to same directory as the .fbx/.dae file.
* Right click on the model node you would like to replace, click *Replace*, and select your .fbx/.dae file.
* The grid in the model viewer should help you to determine if rotation/scale looks correct. If your model appears to be rotated by 90 degrees on the Z axis, try exporting as Z-up, or Y-up.
* If you are porting to DT, there's a high possibility your model won't have any bone movement. This is because the importer assigns BLINN shaders to materials by default, and BLINN shader in DT does not have any skinning. You could try changing the shaders in materials to SKIN or CLOTH.
* You can also enable alpha in your materials by making IsAlphaEnabled property true.

And obviously, after doing everything, save your changes.  
Make sure you save in correct configuration directories to apply fixes and update the texture database.

There are a few things you should know:
* Names and IDs of new meshes should be the same as original ones.
    * The tool already fixes them when you replace and save your file.
* This is required because game uses IDs to identify meshes, not their names. For example, when game wants to render Miku's body in FT, it searches for a mesh with an ID of 7. If it cannot find it, it simply does not show anything.
* Mesh names in this case are used to locate skin parameter files. If it is missing, game gets stuck on infinite loading whenever you try to enter a PV.
## Model viewer
You can view models on a 3D viewport by clicking on them.
### Controls
* WASD and left mouse button: Move the camera.
* Mouse wheel: Zoom the camera.
* Right mouse button: Rotate the camera.
* Shift: Move or zoom faster while doing so.
* Ctrl: Move or zoom slower while doing so. Not recommended to be used with WASD.

# Working with textures
* [File system](#file-system-1)
* [Ripping textures](#ripping-textures)
* [Modifying textures](#modifying-textures)
* [Texture viewer](#texture-viewer)
## File system
It's the same as [model file system](#file-system), so check that out.
## Ripping textures
* Open the _tex.bin, .txd or .farc you want to rip from.
* Expand the texture set node, from there, expand *Textures* as well.
* Right click on the texture node you want to rip and click *Export*.
* Save the texture as either DDS or PNG, your choice.
* You can also batch export every texture by clicking *Export All* from texture set node's menu, but that will export DDS and PNG depending on the compression type.
## Modifying textures
* Right click on the texture node you want to replace and click *Replace*.
* Select a DDS or PNG to replace with. Easy, right?
## Texture viewer
You can view a texture by clicking on the texture node.
### Controls
* Press the left or right arrow keys to swap between mipmaps.
* Press the up or down arrow keys to swap between cubemap sides, if they exist, that is.

# Working with sprites
* [File system](#file-system-2)
* [Ripping sprites](#ripping-sprites)
* [Modifying sprites](#modifying-sprites)
## File system
* You can find sprites in *rom/2d* folder, or in *rom/2d.psarc* file if you are working with Vita. 
    * Sprites are stored in .farc files, named as such: *spr_anything_here.farc*
* No configuration is required for working with sprites.
* Currently, you cannot view or modify sprites from F 2nd or X.

## Ripping sprites
* Open the sprite .bin or .farc you would like to rip from.
* Do a right click on the sprite node, and click `Export All`
* A save file dialog will appear, where you have to select a folder to save sprites in.
* After doing so, every sprite will be saved as PNG in the directory.

You can also rip sprite sheets from the *Texture Set* node, but would you actually like to do that?
## Modifying sprites
* Open the sprite .bin or .farc you would like to modify.
* Expand the sprite node and find the node called *Texture Set*, then expand it.
* After doing so, you will see more nodes. These are the sprite sheets that sprites are stored in.
* You will be modifying these sprite sheets. Find the sprite sheet you want to modify, and export is as *PNG*.
* Do your modifications to the PNG (you might want to flip it vertically before and after editing), and replace the node with the PNG you modified.
* Save your changes. You might notice a drastic increase in file size, and that is OK.