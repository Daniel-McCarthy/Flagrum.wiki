## Table of Contents

* [Introduction](#introduction)
* [Setting Up](#setting-up)
* [Importing the Models](#importing-the-models)
* [Fitting the Outfit](#fitting-the-outfit)
* [Rigging the Outfit](#rigging-the-outfit)
* [Tidying Up](#tidying-up)
* [Assigning Flagrum Materials](#assigning-flagrum-materials)
* [Exporting the Model](#exporting-the-model)
* [Creating the Mod](#creating-the-mod)

## Introduction

This guide will cover the *entire* process of creating an outfit mod from start-to-finish. You may use any outfit of your choice, but for the purpose of this guide we will cover porting Prompto's Episode Prompto outfit onto Noctis to create a winter outfit for Noctis. If this is your first time, consider following along as these outfit choices are simple enough that they don't require any advanced rigging techniques to get working.

## Setting Up

You will need:

* Full Installation of Final Fantasy XV
* [Blender 2.93+ (latest version recommended)](https://www.blender.org/)
* [Flagrum](https://github.com/Kizari/Flagrum/releases/latest)
* [Flagrum Blender Add-on](https://github.com/Kizari/Flagrum-Blender/releases/latest)

Once you have all the necessary tools installed, proceed to the next step.

## Importing the Models

First we must import the desired models into Blender so we can modify them.

For this project we are going to need two models.

1. Noctis' unreleased Summer Outfit (nh00_067), which we will use for his proportions and animations.
2. Prompto's Episode Prompto Outfit (nh02_041), which we will be transferring onto Noctis.

If you are unsure on how to get these models out of the game files and into Blender, refer to [this guide](Importing-Individual-Models-into-Blender).

**Do not move these models from the position they imported in, as they need to be overlapping for certain parts of this process. If you need to view them separately, click the `Eye Icon` next to the collection in the `Scene Overview` panel to hide the one you aren't working with.**

## Fitting the Outfit

Next we need to adjust the winter outfit to fit on Noctis' body.

*For this example, we will only need to scale the outfit as Noctis and Prompto have similar enough proportions. However, if you are working with more different outfits, it is suggested you learn how to use "Proportional Editing" in Blender to shape the outfit closer to your target character.*

Select the armature from the Episode Prompto outfit, and hit `S` to start scaling. Move the mouse until the outfit and arms line up as closely as possible to Noctis' Summer Outfit, then click to stop scaling.

## Rigging the Outfit

Rigging is the process of creating a relationship between the meshes and the armature to enable animation.

Since Noctis and Prompto have different armatures, we need to copy the rigging (vertex weights) from Noctis' Summer Outfit to the Episode Prompto outfit so that it will animate correctly when Noctis wears it.

*We have chosen the Summer Outfit for this task as it is a very basic outfit with no physics to worry about and so will provide a clean and easy transfer. It is recommended to always use the summer outfits for weight transfers as they provide a cleaner and more consistent result than other models from the game.*

**NOTE: At this point in the process, if you are using your own outfit, you may want to assign blank materials to each mesh on that outfit so they can be separated again after the weight transfer. If you have imported the outfits from the guide, you won't need to do this as they will have materials assigned from Flagrum's importer.**

Next we need to join the meshes together for each outfit so we can transfer the weights all at once. This will make sure the weights are consistent where they meet at the edge of each mesh. Select each mesh that is part of the Summer Outfit and hit `Ctrl + J` to join them. Deselect the Summer Outfit and then do the same to join the Winter Outfit.

Now with the Winter Outfit still selected, navigate to the `Modifier Properties` tab and click `Add Modifier > Data Transfer`. Set the `Source` in this new modifier to the Summer Outfit, as that's the mesh we're transferring the weights from. Check the `Vertex Data` checkbox, as vertex weights are part of the vertex information. Finally, click `Generate Data Layers` to complete the transfer.

---

It is important to check at this point that the weight transfer was successful to save a lot of time finding out later once your mod is in-game. To do this, select the armature from Noctis' Summer Outfit, then switch to `Pose Mode`. You want to rotate one of the core bones to check that the body moves in the way you would expect. You are looking to make sure that the **Winter Outfit** is now moving correctly when you move **Noctis' armature**. A good example would be to select `L_UpperLeg` (you can use the search box at the top of the `Scene Panel` to locate this easier), and then hit `R` to rotate it. The whole leg should move around with your mouse. Right-click to cancel this as we do NOT want to alter the pose.

---

While it is beyond the scope of this guide, this is the point where you would want to clean up the rigging if you wanted to perfect things. The general process would be to go through each vertex group and blur the weights to smooth out the transferred rigging, and also to add or remove any weights that were pulling certain things in the wrong directions if this was occurring in pose mode. There are plenty of guides on weight painting out there, so if this is something you wish to do, feel free to learn and apply these techniques here.

## Tidying Up

With the proportions done and the weights transferred, we can now trim things down to just what is needed for the mod. We only need the Winter Outfit and Noctis' armature as our mod is just a Winter Outfit for Noctis, so you can delete the Prompto armature from the Winter Outfit, move the mesh into the collection with the Summer Outfit, delete the now-empty Winter Outfit collection, and delete the Summer Outfit mesh.

## Assigning Flagrum Materials

Next we need to assign the Flagrum Materials that will be used to apply textures and shaders to the mod once it is put into the game.

-- Placeholder for the materials I'll be setting up for the Winter Outfit --

For a more in-depth guide on setting up materials for your own projects, check out [this guide](Materials-Tutorial).

## Exporting the Model

With the model now complete, we need to export it to the Flagrum Model Data format (FMD) so Flagrum can build a mod from it.

Simply go to `File > Export > Flagrum (.fmd)` and save this wherever you like.

## Creating the Mod

The final step is to create the mod itself.

1. Launch Flagrum, which will open to the `Mod Library` tab by default.

2. Click the `New Mod` card.

3. Leave the `TYPE` as Outfit, and change the `TARGET` to `Noctis`

4. Select the FMD file you exported in the previous section.

5. Fill out the form to your liking.

6. Optionally, select a preview image (`Change Image` button) if you don't want to use the default.

7. Click `Save` at the top of the screen.

The mod is now created and automatically applied to the game. You will find it in the gear menu for Noctis next time you launch the game.