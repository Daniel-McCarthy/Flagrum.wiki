## Introduction

This guide covers the process of exporting a model from the FFXV game files and importing it into Blender.

You will need a full installation of Final Fantasy XV, Blender 2.93+, Flagrum, and the Flagrum Blender Add-on.  
&nbsp;

## Exporting the Model

1. Launch Flagrum and navigate to the `Asset Explorer` tab.

2. If this is your first time running Flagrum, wait a couple of minutes for file indexing to complete.

3. Navigate the game files to the model you wish to export. If you are unsure where to find the model you are looking for, go to the `Game File List` under `Important Resources` on the right-menu of this Wiki. Note that there are multiple sheets (tabs) along the bottom of the list to choose from. For this example we will export Noctis' default outfit (nh00_010), so navigate to `data://characters/nh/nh00`.

4. First we will export the armature (skeleton) for the model. Some models that don't move such as props won't have an armature. If the armature is required and you have not exported it the import will fail, so be sure to check for this `amdl` file. For our example, right-click on `nh00.amdl` and select `Export File`.

5. Navigate to the place you wish to store your exported models and create a new folder. Make sure this folder shares the same name as the armature, so in this case, `nh00`. Open this new folder and click `Save`.

6. Now we will export the model, textures, and materials. Navigate to `data://characters/nh/nh00/model_010` and right-click on `nh00_010.gmdl.gfxbin`. Select `Export with Dependencies`.

7. Select the texture format of your choice, we will use PNG for this example. Check `Include high resolution textures` to ensure the highest quality textures are exported. You do not need to check `Include shared textures`, although you may do so if you wish to do anything with them. These are files that are generally not used for mods, such as dirt textures, magic damage textures, etc. Click `Export`.

8. In the same folder you saved the armature, create a new folder. For this example, name it `model_010`. Open this new folder and hit `Save`. You will now have everything exported and ready to be imported into Blender.  
&nbsp;

## Importing the Model

1. Launch Blender

2. Go to `File > Import > Flagrum > Import FFXV Model (.gfxbin)`

3. Select the gfxbin exported in the previous section (in this example, nh00_000.gmdl.gfxbin) and click `Import`.