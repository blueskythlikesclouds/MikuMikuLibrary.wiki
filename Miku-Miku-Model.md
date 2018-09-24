This tool allows you to view, modify and replace model/texture/sprite files from almost all Project DIVA games. (and maybe Virtua Fighter and some SEGA RingEdge games)

# Requirements
* A graphics card which supports at least OpenGL 3.3 for the model viewer.
* You don't really need to worry if you have a NVIDIA or AMD GPU, but Intel iGPUs seem to cause issues, such as nothing being drawn, or just a direct crash.

# Working with models
# Working with textures
# Working with sprites
* You can find sprites in `rom/2d` folder.  
* They are stored in .farc files, named as such: `spr_anything_here.farc`
* No configuration is required for working with sprites.
* Currently, you cannot view or modify sprites from F 2nd or X.

## Ripping sprites
* Open the sprite .bin or .farc you would like to rip from.
* Do a right click on the sprite node, and click `Export All`
* A save file dialog will appear, where you have to select a folder to save sprites in.
* After doing so, every sprite will be saved as PNG in the directory.

You can also rip sprite sheets from the Texture Set node, but would you actually like to do that?
## Modifying sprites
* Open the sprite .bin or .farc you would like to modify.
* Expand the sprite node and find the node called `Texture Set`
* After doing so, you will see more nodes. These are the sprite sheets that sprites are stored in.
* You will be modifying these sprite sheets. Find the sprite sheet you want to modify, and export is as **PNG**.
* Do your modifications to the PNG (you might want to flip it vertically before and after editing), and replace the node with the PNG you modified.
* Save your changes. You might notice a drastic increase in file size, and that is all right.