## Introduction

This guide will cover the *entire* process of creating a weapon mod from start-to-finish. Since this is an introductory guide, it is tailored towards beginners and will not cover more advanced aspects like gun mechanic mods. Because of this, it is highly recommended that you choose a simple weapon without any loose parts like chains, chord, or fabric. For the purpose of this guide we will cover porting Lightning’s Blazefire Saber, as a one handed sword. 

![Imgur](https://i.imgur.com/KbcBg7g.png)

## Table of Contents

* [Setting Up](#setting-up)
* [Importing the Models](#importing-the-models)
* [Fitting the Weapon](#fitting-the-weapon)
* [Rigging the Weapon](#rigging-the-weapon)
* [Assigning Flagrum Materials](#assigning-flagrum-materials)
* [Exporting the Model](#exporting-the-model)
* [Creating the Mod](#creating-the-mod)

## Setting Up

You will need:

* Full Installation of Final Fantasy XV
* [Blender 3.0+ (latest version recommended)](https://www.blender.org/)
* [Flagrum](https://github.com/Kizari/Flagrum/releases/latest)
* [Flagrum Blender Add-on](https://github.com/Kizari/Flagrum-Blender/releases/latest)

Once you have all the necessary tools installed, proceed to the next step.

## Importing the Models

First we must import the desired models into Blender so we can modify them.

For this project we are going to need two models.

1. A weapon in which we are wanting to port
2. A sample weapon to get size and position information from.

![Imgur](https://i.imgur.com/CvTH5l9.jpg)

Start by importing both models into Blender.

If you are unsure on how to get these models out of the game files and into Blender, refer to [this guide](Importing-Individual-Models-into-Blender).

![Imgur](https://i.imgur.com/6JHFm4U.png)


## Fitting the Weapon

Next we need to adjust the weapon to fit on a standard sword.

*For this example, we will only need to scale the weapon and rotate it. 

Hit `Numpad 1` to switch to Front View (Orthographic). This will allow you to get a more accurate view on how things are lining up. The goal is to get tip and handle of the model lined up as possible. A good measure for these models is that the grips are in the same position.


![Imgur](https://i.imgur.com/w6KUiGF.png)

## Rigging the Weapon

Since the ported weapon and the Engine Blade have different armatures, we need to copy the rigging (vertex weights) from the Engine Blade to the Blazefire Saber so that it will animate correctly when used. For most weapons, including this, the only vertex group is C_Body, which should have 1.0 weight (red) across the entire mesh. 

![Imgur](https://i.imgur.com/IfTkgRY.png)

To make sure none of weapon's original rigging interferes with the new mod, we need to do some cleanup. Go to the `Modifier Properties` tab, click the dropdown arrow to the right of the Armature Modifier, and click `Apply`.

![Imgur](https://i.imgur.com/yrgHm6Y.png)

Go to the `Object Data Properties` tab, click the dropdown next to the `Vertex Groups` list, and select `Delete all Groups`. The Blazefire saber is now cleared of any armature data and rigging data from the original. We no longer need the original Blazefire armature, so delete it.

![Imgur](https://i.imgur.com/EWqPdfv.jpg)

Now to reparent the sword, first select the Blazefire Weapon mesh, then hold `Ctrl` and select Noctis' armature so both are selected at the same time. Hit `Ctrl + P > Armature Deform`. 

![Imgur](https://i.imgur.com/MvLJusq.png)

Finally, select your sample weapon mesh, hold `Ctrl` and select your new weapon mesh. Go to the `Object Mode` tab, click the dropdown next to the `Weight Paint`, and select `Weights` and `Transfer Weights` with the following settings. `Vertex Group(s)` `Nearest Face Interpolated` & `By Name`
.

![Imgur](https://i.imgur.com/hi9JgGI.jpg)

The Blazefire Saber should have turned from Blue to Red, and you should now see `C_Body` listed as the only `Vertex Group`.

![Imgur](https://i.imgur.com/IfTkgRY.png)


## Assigning Flagrum Materials

Next we need to assign the Flagrum Materials that will be used to apply textures and shaders to the mod once it is put into the game.

Select the weapon, then navigate to the `Material Properties` tab. Under the `Flagrum` heading, change the `Material` to `Basic Material`. For other weapons, the material should be selected based on what is most appropriate for the selected mesh. For example, a mesh that has glass would use `Glass Material`.

![Imgur](https://i.imgur.com/WxdSjNe.png)

Flagrum sets sensible defaults for all of the material values, so we only need to fill out the texture slots. Because this weapon was imported with Flagrum, we can check which textures the meshes use by looking at the Blender materials. Go to the `Shading` tab along the top menu. You will need to spread the nodes out yourself to see them all. The orange nodes are the texture nodes, and you can see each of the textures written on the header of each of these nodes. Take note of these, then go back to the `Layout` tab. 

![Imgur](https://i.imgur.com/HzMn28G.jpg)

Fill in each of the texture slots that we have textures for. For help identifying texture types refer to [this guide](Materials-Tutorial).

## Exporting the Model

With the model now complete, we need to export it to the Flagrum Model Data format (FMD) so Flagrum can build a mod from it.

Simply go to `File > Export > Flagrum (.fmd)` and save this wherever you like.

## Creating the Mod

The final step is to create the mod itself.

1. Launch Flagrum, which will open to the `Mod Library` tab by default.

2. Click the `New Mod` card.

3. Leave the `TYPE` as Weapon, and change the `TARGET` to `Sword`

4. Select the FMD file you exported in the previous section.

5. Fill out the form to your liking.

6. Optionally, select a preview image (`Change Image` button) if you don't want to use the default.

7. Click `Save` at the top of the screen.

The mod is now created and automatically applied to the game. You will find it in the gear menu next time you launch the game.

