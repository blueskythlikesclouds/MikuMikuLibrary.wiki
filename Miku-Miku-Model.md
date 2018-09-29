This tool can be used to modify models, textures and sprites from almost all Project DIVA games. Some games which share the same file formats should technically work, as well. (such as Virtua Fighter 5, or Miracle Girls Festival)

# Features
* [Working with models](#working-with-models)
* [Working with textures](#working-with-textures)
* [Working with sprites](#working-with-sprites)

# Requirements
* A graphics card with at least OpenGL 3.3 support for the model viewer.
    * If your graphics card is NVIDIA or AMD, most of the time there is nothing you need to be worried about. However, if it is Intel iGPU, there is a high chance nothing will be shown in the model viewer, or a direct crash. This does not mean it will not work for you though.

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

They are stored within .farc files, which are usually named like this:
* Files ending with *itm* mean that they contain character modules or accessories.
    * For example, *mikitm.farc* contains Miku's modules meanwhile *cmnitm.farc* contains certain accessories.
    * In FT, F 2nd and X, character modules are not stored in a big .farc file. Each module is in their own .farc, such as mikitm000.farc, mikitm001.farc, etc.
    * Miku's .farc files from DT are very big, almost 1 GB when uncompressed, so if you don't have enough memory, the tool might not be able to open the .farc file. In that case, you can try extracting the .farc with a standalone tool like FarcPack. 
* Files starting with *stg* means that it contains stage models. 
    * For example, stgpv600.farc from F contains Cat Food's stage models.
    * Currently, it's not recommended to work with stages. However, edit mode stages and X stages are fine.

## Configurations
Before working with models, you need to make configurations for each Project DIVA game you own to have successful results.

You don't need to do this for F 2nd and X, however.

You can configure from the Configurations menu.

After creating a configuration for your game, you need to set three database files:
* Object database, which contains certain model and mesh info. This database will be used to fix IDs of meshes within your newly saved file, which is required for making meshes appear in game.
    * The file you are looking for is *obj_db.bin*, which is stored in *rom/objset*.
* Texture database, which contains the IDs and names of textures used by game. This database will be used to give proper names to textures whenever you open a model file in the tool. It will be also updated with the new textures whenever you save a new file, which is required for textures to work correctly in game.
    * The file you are looking for is *tex_db.bin*, which is stored in *rom/objset*.
* Bone database, which contains skeleton and bone information for each character. This database will be used to fix IDs of bones whenever you save a new file, which is required for skinning to appear correctly in game.
    * The file you are looking for is *bone_data.bin*, which is stored in the *rom* folder.

Whenever you open a model file, the tool selects a configuration by comparing the path of opened model file and object database paths of all configurations.

Let's say you made a F configuration in NPUB31241/rom/objset folder. When you open a file in that directory, the tool will select F configuration since opened file was in F's config directory. Due to this, textures will have their names picked from F's texture database.

When you save file, it is required to save in config directories so certain fixes can be applied to the file. This includes:
* Mesh ID fixing with object database
* Bone ID fixing with bone database
* Texture ID fixing with texture database and updating the database with new textures.
    * Using the previous example I gave earlier, if you save in NPUB31241/rom/objset, program will pick F's config for these fixes, apply them, then save new texture database to NPUB31241/rom/objset/tex_db.bin

When you replace a file with another in the tool, the tool picks a config by using selected file's path for comparison. For example, if you replace F's mikitm001_obj.bin with FT's mikitm001_obj.bin, the tool will select FT's config and load correct texture names. Due to this, a configuration for FT is also required.

Long story short, it's better if you make configurations for each Project DIVA game you own and work within their config directories.

It isn't mandatory for files to be in exact config directory. If it is in NPUB31241/rom/objset/new_files, the tool will still be able to pick correct configuration. So as long as your files are in the root directory or in a subdirectory, it is going to work as expected.

If you want to restore your old database files, Miku Miku Model does backups of them in a Backups directory, found where the executable is.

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