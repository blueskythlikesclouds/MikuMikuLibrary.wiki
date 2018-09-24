This tool allows you to view, modify and replace model/texture/sprite files from almost all Project DIVA games. (and maybe Virtua Fighter and some SEGA RingEdge games)

# Features
* [Working with models](#working-with-models)
* [Working with textures](#working-with-textures)
* [Working with sprites](#working-with-sprites)

# Requirements
* A graphics card which supports at least OpenGL 3.3 for the model viewer.
* You don't really need to worry if you have a NVIDIA or AMD GPU, but Intel iGPUs seem to cause issues, such as nothing being drawn, or just a direct crash. However, this does not mean it will not work for you.

# Working with models
You can find models and textures in:
* *rom/objset* folder in DT/F/FT
* *rom/objset.psarc* file in F Vita
* *rom/data.psarc* file in F 2nd and X

They are stored in .farc files, which might have these names:
* File names ending with *itm* usually means that it contains character modules or accessories. 
    * For example, mikitm.farc contains Miku's modules, rinitm.farc contains Rin's modules, cmnitm.farc contains certain accessories, etc.
    * In FT, F 2nd and X, modules are in their own .farc instead of a whole one, eg. mikitm000.farc, mikitm001.farc etc.
    * Miku's .farc files from DT are quite big (about 900 MB when uncompressed!) so if you don't have much ram, you might get out of memory exception when you try to open it. In that case, you would have to extract the .farc with an external tool, like FarcPack.
* Files starting with *stg* usually means that it contains stage models. eg. stgpv600.farc from F which is Cat Food's stage models. However, it's not recommended to work with them right now, with X stages being an exception. They are OK.

## Before getting started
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

# Working with textures
# Working with sprites
You can find sprites in `rom/2d` folder, or in `rom/2d.psarc` file if you are working with Vita. They are stored in .farc files, named as such: `spr_anything_here.farc`

No configuration is required for working with sprites.

Currently, you cannot view or modify sprites from F 2nd or X.

## Ripping sprites
* Open the sprite .bin or .farc you would like to rip from.
* Do a right click on the sprite node, and click `Export All`
* A save file dialog will appear, where you have to select a folder to save sprites in.
* After doing so, every sprite will be saved as PNG in the directory.

You can also rip sprite sheets from the Texture Set node, but would you actually like to do that?
## Modifying sprites
* Open the sprite .bin or .farc you would like to modify.
* Expand the sprite node and find the node called `Texture Set`, then expand it.
* After doing so, you will see more nodes. These are the sprite sheets that sprites are stored in.
* You will be modifying these sprite sheets. Find the sprite sheet you want to modify, and export is as **PNG**.
* Do your modifications to the PNG (you might want to flip it vertically before and after editing), and replace the node with the PNG you modified.
* Save your changes. You might notice a drastic increase in file size, and that is all right.