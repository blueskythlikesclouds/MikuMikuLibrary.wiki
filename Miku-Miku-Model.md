This tool can be used to modify models, textures and sprites from almost all Project DIVA games. Some games which share the same file formats should also technically work. (such as Virtua Fighter 5, or Miracle Girls Festival)

NOTE: Motion info in this page is still a WIP.

# Features
* [Working with models](#working-with-models)
* [Working with textures](#working-with-textures)
* [Working with sprites](#working-with-sprites)
* [Working with motions](#working-with-motions)

# Requirements
* .NET Framework 4.7.1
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

When you open a file, the program tries to find the correct configuration by comparing the path of the file and the object database path of the configurations.

Let's say you made a F configuration in NPUB31241/rom/objset folder.
If you open a file in that folder, the tool will select the F configuration and name the textures accordingly.

When you save a new file, you need to save the file in the configuration directories so that the program will fix the saved file and update the texture database. 

The fixes include:
* Fixing of mesh IDs with object database
* Fixing of bone IDs with bone database
* Texture ID fixing with texture database and updating and saving of texture database
    * Based on the previous example I gave, if you save the file in NPUB31241/rom/objset, the program will pick F's configuration, make the fixes accordingly and save new texture database to NPUB31241/rom/objset/tex_db.bin

When you replace a model file with another, the program selects a configuration using the file you selected to have the correct names for the textures. 

For example, if you replace a F model file with a FT model file, the program finds the correct configuration using the path of the FT file and names the textures accordingly. For this reason, you need to make the configuration for FT as well.

In short, make configurations for all the games you have and perform your tasks in the folders you set up for configurations.

It isn't mandatory for files to be in exact config directory. Based on the previous example I gave, if it is in NPUB31241/rom/objset/new_files, the tool will still be able to pick the correct configuration. As long as your files are in the root directory or in a subdirectory, it is going to work as expected.

If you wanted to restore your old database files, they are copied to Resources/Configurations/Configuration name/Sources folder upon loading. You can use these to restore them.

## Ripping models
* Open the model file with the _obj.bin or .osd extension that you want to rip. You can also open the .farc file that contains the file.
* Right click on the model and press *Export*.
* Save the model as .dae.
    * Do not save as .fbx or .obj because it gives unwanted results.
* The textures will also be saved as .dds or .png in the same folder, depending on the compression type.

## Modifying models
If you want everything to work properly, please remember to make the configurations.

### Replacing DT/F/FT model with DT/F/FT model
* Right click on the model you want to replace and press *Replace*. Select the file with the _obj.bin extension and make sure that the corresponding _tex.bin file is in the same directory.
* If you are porting from FT/DT to F, the model will have incorrect shading. To fix this, you can do two things:
    1. Right click on the model and press "Set all shaders to BLINN" after replacing the model. It doesn't look exactly right, but still looks better.
    2. Replace normal maps with toon curve maps. The game mistakes normal maps to toon curve maps, hence why it does incorrect shading.
        * Toon curve maps are used by every character model in F, logically. You can use these.
        * You could also tweak specular maps and shininess value in materials to get more pleasant results.
        * If you have no idea what normal or toon curve maps are:
            * A normal map gives a model details that it normally doesn't have. These maps look mostly purple and blue, and goes completely unused by F.
            * A toon curve map controls the toon shading. They are very small textures which consist of black and white colors.
* If you are porting from FT to DT/F, the bones of the model may explode due to shader limitations. This usually happens in hair models, like Miku's default hair. Worry not, there is a way to fix it:
    * After replacing the model, export it as .dae.
    * Replace the .dae back to the model.
* You should also transfer skin parameter files. They are used for physics bones and are usually named as *ext_skp_meshNameHere.txt*. You can find them in *rom/skin_param* folder.
### Replacing DT/F/FT model with F 2nd/X model
* Right click on the model you want to replace and press *Replace*. Select the file with the .osd extension and make sure that the corresponding .txd and .txi files are in the same directory.
* If you are porting to FT, the model won't be visible in game. To fix this, right click on the model node and click "Convert triangles to triangle strips" after replacing.
* Since F 2nd/X skin parameter files are binary, it is not possible to port them over.
### Replacing F 2nd/X model with DT/F/FT/F 2nd/X model
* This is not possible yet.
### Replacing DT/F/FT model with FBX/DAE model
* Be sure to work with models ripped from this program. All bones must be present either in the original model or in the bone database.
* Transformations are a bit odd so it's better if you work in meters units.
* Save your model as either .fbx or .dae. It doesn't matter which 3D model program you saved from. 3DS Max, Maya, Blender, whatever.
* Make sure that the textures are in the same folder as the file you saved.
* Right click on the model file you want to replace, press *Replace*, and select the .fbx or .dae file.
* The grid in the model viewer should help you to determine if the rotation or scale is correct. If the model appears to be rotated by 90 degrees in Z axis, try saving the model as Y-up or Z-up.
* If you are porting to DT, there's a high possibility your model won't have any bone movement. This is because the importer assigns BLINN shader to materials by default, and BLINN shader in DT does not have any skinning. You could try changing the shader in materials to SKIN, CLOTH or HAIR.
* You can also enable alpha in your materials by making IsAlphaEnabled property true.

And of course save changes after these.  
Make sure to save in the configuration directories so that fixes can be made and the texture database can be updated.

There are a few things you should know:
* The names and IDs of new meshes must be the same as the originals.
    * The program already fixes them when you save the file.
* This is because the game uses the ID and not the name to draw the mesh. For example, FT tries to find a mesh with ID 7 to draw Miku's body. If it can't find anything, nothing is drawn for the body.
* Mesh names in this case are used to locate skin parameter files. If they are missing, game gets stuck on infinite loading when you try to enter a PV.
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
It's the same as [model file system](#file-system), so you may want to look at it.
## Ripping textures
* Open the texture file with the _tex.bin or .txd extension that you want to rip. You can also open the .farc file that contains the file.
* Right click on the texture you want to rip and press *Export*.
* Save the texture as .png or .dds by your choice.
* You can also batch export every texture by clicking *Export All* from texture set menu, but that will save as .png or .dds depending on the compression type.
## Modifying textures
* Right click on the texture node you want to replace and click *Replace*.
* Select a .dds or .png to replace with. Easy, right?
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
* Open the sprite file with the .bin extension that you want to rip. You can also open the .farc file that contains the file.
* Do a right click on the sprite node, and click *Export All*
* A save file dialog will appear, where you have to select a folder to save sprites in.
* After doing so, every sprite will be saved as .png in the directory.

You can also rip sprite sheets from the *Texture Set* node, but would you actually like to do that?
## Modifying sprites
* Open the sprite .bin or .farc you would like to modify.
* Expand the sprite node and find the node called *Texture Set*, then expand it.
* After doing so, you will see more nodes. These are the sprite sheets that sprites are stored in.
* You will be modifying these sprite sheets. Find the sprite sheet you want to modify, and export is as .png.
* Do your modifications to the PNG (you might want to flip it vertically before and after editing), and replace the node with the PNG you modified.
* Save your changes. You might notice a drastic increase in file size, and that is OK.

# Working with motions
* [File system](#file-system-3)
* [Configurations](#configurations-1)
* [Modifying motions](#modifying-motions)

## File system
Motion files are stored in:
* rom/rob folder in DT/F/FT
* rom/rob.psarc file in F Vita
* rom/data.psarc file in F 2nd/X

They are stored in .farc files which have the mot_ prefix.

The way motions are stored in F 2nd/X are different. In DT/F/FT, motion files can hold more than one motion, whereas F 2nd/X can contain only one.

## Configurations
Just like models, you need to set configurations to work with motions as well.

You need to set two files:
* Bone database, which contains info about the skeletal structure of each character module. It is required to accurately parse motion files.
    * You are looking for bone_data.bin/bone_data.bon file, which is stored in rom folder or data.psarc file.
* Motion database, which contains info about every motion file and list of bone names which motion files make use of. It is required to acquire bone names when parsing a motion.
    * You are looking for mot_db.farc/mot_db.bin file, which is stored in rom/rob folder.
        * This file does not exist in F 2nd/X, hence why you don't need to set it for them.

## Modifying motions
* TODO