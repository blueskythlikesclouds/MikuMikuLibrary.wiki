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
* `rom/objset` folder in DT/F/FT
* `rom/objset.psarc` file in F Vita
* `rom/data.psarc` file in F 2nd and X

They are stored in .farc files, which might have these names:
* File names ending with `itm` usually means that it contains character modules or accessories. 
    * For example, mikitm.farc contains Miku's modules, rinitm.farc contains Rin's modules, cmnitm.farc contains certain accessories, etc.
    * In FT, F 2nd and X, modules are in their own .farc instead of a whole one, eg. mikitm000.farc, mikitm001.farc etc.
    * Miku's .farc files from DT are quite big (about 900 MB when uncompressed!) so if you don't have much ram, you might get out of memory exception when you try to open it. In that case, you would have to extract the .farc with an external tool, like FarcPack.
* Files starting with `stg` usually means that it contains stage models. eg. stgpv600.farc from F which is Cat Food's stage models. However, it's not recommended to work with them right now, with X stages being an exception. They are OK.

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