This tool allows you to modify and convert model, texture and sprite files from almost all Hatsune Miku: Project DIVA games. Also maybe some SEGA RingEdge games like Virtua Fighter 5 too, as well as Miracle Girls Festival.

# Features
* [Working with models](#working-with-models)
* [Working with textures](#working-with-textures)
* [Working with sprites](#working-with-sprites)

# Requirements
* A graphics card which supports at least OpenGL 3.3 for the model viewer.
* You don't really need to worry if you have a NVIDIA or AMD GPU, but Intel iGPUs seem to cause issues, such as nothing being drawn, or just a direct crash. However, this does not mean it will not work for you.

# Working with models
* [File system](#file-system)
* [Configurations](#configurations)
* [Ripping models](#ripping-models)
* [Modifying models](#modifying-models)
* [Model viewer](#model-viewer)

## File system
You can find models and textures in:
* *rom/objset* folder in DT/F/FT
* *rom/objset.psarc* file in F Vita
* *rom/data.psarc* file in F 2nd and X

They are stored in .farc files, which might have these names:
* File names ending with *itm* usually means that it contains character modules or accessories. 
    * For example, mikitm.farc contains Miku's modules, rinitm.farc contains Rin's modules, cmnitm.farc contains certain accessories, etc.
    * In FT, F 2nd and X, modules are in their own .farc instead of a whole one, eg. mikitm000.farc, mikitm001.farc etc.
    * Miku's .farc files from DT are quite big (about 900 MB when uncompressed!) so if you don't have much ram, you might get out of memory exception when you try to open it. In that case, you would have to extract the .farc with an external tool, like FarcPack.
* Files starting with *stg* usually means that it contains stage models. 
    * For example, stgpv600.farc from F which is Cat Food's stage models.
    * It's not recommended to work with stage models right now, however edit mode and X stages should be alright.

## Configurations
Before working with models, you should make configurations for your game in the program. However, this is not required for F 2nd and X.

You can open the configuration editor from *Configurations* in the menu.

After creating a configuration for your game, you need to set three files:
* Object database, which contains info about all _obj.bin files, and their meshes. This database will be used to update the IDs of meshes whenever you save a new file. Otherwise, the model will not be visible if IDs do not match.
    * The file you are looking for is *obj_db.bin*, which is stored in *rom/objset*.
* Texture database, which contains the names and IDs of every texture in the whole objset folder. This database is used to set names for textures in models, and it will be updated with new IDs whenever you save a new model file. Otherwise, the game will most likely show very unintended behavior, and the textures in the program will not have proper names.
    * The file you are looking for is *tex_db.bin*, which is stored in *rom/objset*.
* Bone database, which contains information about character skeletons and their bones. This will be used to fix the IDs of bones whenever you save a new file. Otherwise, it will result in incorrectly skinned models, or no model visible at all.
    * The file you are looking for is *bone_data.bin*, which is stored in the *rom* folder.

Whenever you open a new model file, MMM attempts to find the right configuration by comparing the paths of file you opened and the object database file path.

So for example, let's say you made your configuration for F in NPEB02013/rom/objset folder. If you open mikitm.farc in that folder, it will detect that and load the right configuration. This way, the textures will be properly named.

It is also used with saving, too. If you replace a model within mikitm.farc and save it in NPEB02013/rom/objset, it will detect the right configuration and fix the model up for the game, update the texture database and save it to NPEB02013/rom/objset/tex_db.bin path.

It is even used when you do replacement. If you replace mikitm001_obj.bin with FT's mikitm001_obj.bin, it will attempt to detect the right configuration by using the path of file you selected for replacement. For this reason, you would need to make a configuration for FT too, so it could replace the model with proper texture names.

Long story short, you better make configurations for every Project DIVA game you have.

Your files don't necessarily need to be exactly where object database file is. Using the previous example I gave, saving in NPEB02013/rom/objset/modded_files will also work. As long as it's the root folder or a subfolder, it is going to work.

In case you want to restore your old database files, MMM creates a folder called *Backup* in its own directory and makes a copy of each database file there.

In case your configuration file (MikuMikuModel.xml) somehow gets corrupted (usually XML exceptions at the start of program is a sign to this), MMM also makes a backup of the configuration XML.

## Ripping models
* Open the _obj.bin, .osd or .farc file that you would like to rip from.
* Right click on the model node and click *Export*.
* Save the model in a directory as DAE.
    * This is important because FBX does weird things to the UV maps and OBJ doesn't keep the rigging.
* Your model will be saved as DAE and textures will be saved as either DDS or PNG (depends on the compression type used) in the same directory.

## Modifying models
Make sure you made your configurations properly.

### Replacing DT/F/FT model with DT/F/FT model
* Right click on the model node you would like to replace, click *Replace*, and select your _obj.bin file. Make sure _tex.bin is also in the same directory, so the textures can be replaced.
* If you are porting from DT/FT to F, the model will most likely look awful. To solve this, after doing the replacement, right click on the model, and click "Set all shaders to BLINN". It's not visually the best since it's not a skin/cloth/hair shader but it makes it look much better.
* You might also want to transfer the skin parameter text files. They are used for the physics bones and usually named as *ext_skp_meshNameHere.txt*. You can find them in *rom/skin_param* folder.
### Replacing DT/F/FT model with F 2nd/X model
* Right click on the model node you would like to replace, click *Replace*, and select your .osd file. Make sure .txd and .txi are also in the same directory, so the textures can be replaced.
* If you are porting to FT, the model won't appear. To solve this, right click on the model and click "Convert triangles to triangle strips"
* Since F 2nd/X skin parameter files are binary files, it is not possible to port them over.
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

And obviously, after all of this, save your changes.  
Make sure you save in correct configuration directories, so the IDs can be fixed and the texture database can be updated.

There are a few things you should know:
* The names and IDs of your meshes should be the same as original meshes.
    * The program already updates the IDs of meshes when you replace the models and save them.
* The reason for this is, the game actually uses the ID of mesh for rendering it instead of the name. So for example, in FT, when the game wants to use Miku's body, it tries to find a mesh with ID 7, if it cannot find it, it simply doesn't show anything.
* Mesh name in this case is used for finding the skin parameter text file. If it cannot find any, game gets stuck in infinite loading whenever you try to enter a PV.
## Model viewer
* You can view models in a 3D viewport when you click on them.
* There's a high possibility that nothing will render if you have an Intel iGPU. Does not mean it won't work for you, though.
### Controls
* You use WASD or left mouse button to move the camera.
* You use the wheel to zoom in or out.
* You use right mouse button to rotate the camera.
* If you press shift while moving the camera, it will move faster. Same applies to zooming.
* If you press ctrl while moving the camera, it will move slower. Same applies to zooming. I don't recommend using this with WASD keys, though.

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