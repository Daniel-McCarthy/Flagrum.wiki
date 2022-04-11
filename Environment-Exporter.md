![Galdin Quay](https://i.imgur.com/YNKrvr4.png)
<p align="center"><em>Environment render by <strong>Katelynn Kittaly</strong></em></p>
<p><br></p>

## Table of Contents

* [Introduction](#introduction)  
* [Exporting an Environment](#exporting-an-environment)  
* [Importing an Environment](#importing-an-environment)  
* [Caveats](#caveats)
<p><br></p>

## Introduction

As of Flagrum 1.1.9 and Flagrum Blender 1.0.9, environments can now be exported from Flagrum and imported into Blender.

While this does not currently have any applications for directly modding environments at this stage, it can be useful for exploring the world, seeing how it is put together, and creating renders.

_A huge thanks to **Katelynn Kittaly** for her assistance with the shader setups, testing, and debugging of this tool._
<p><br></p>

## Exporting an Environment

Environments in FFXV are stored as EXML files. However, not all EXML files are environments. Generally, you will want to search for environments in the `level` or `environment` folders, but feel free to explore as not everything is currently known about the game files.

Start by launching Flagrum and going to the `Asset Explorer` tab. Navigate the game files to find an environment you would like to export. Right-click on the environment file, and select `Export as Environment`. Save this file wherever you like.
<p><br></p>

![Imgur](https://i.imgur.com/Xp6rDsQ.jpg)

**NOTE: Some environments will take a very long time to export (potentially minutes to hours) depending on the size. This is because Flagrum must process and export thousands of models, textures, and materials. Please simply wait until the export is complete. Also note that because not all EXML files are environments, you may end up with an empty environment file following this process.**
<p><br></p>

## Importing an Environment

Open Blender, and go to `File > Import > Flagrum > Flagrum Environment`. Select the FED file you exported in the previous step and click `Import`.
<p><br></p>

![Imgur](https://i.imgur.com/VvNF0sv.jpg)

**NOTE: Some environments will take a very long time to import (potentially minutes to hours) depending on the size. Blender will lock-up until the import is done, so please wait patiently for it to finish.**
<p><br></p>

## Caveats

* Some environments may not import at the world origin. In the Scene Panel, select one of the imported meshes and hit `numpad .` to move the camera to the scene.
* Larger environments will be difficult to explore on default settings. In the 3D viewport, hit `N` to bring up the toolbar. Navigate to the `View` tab and increase the `Clip End` value to see more of the scene.
* While terrain features such as cliffs and rocks may appear in the environments, the terrain itself is not part of these files and is handled by a different system. Unfortunately there is no tooling available for handling terrain at this stage.
* Renders have a separate clipping distance to the viewport, so if you are rendering, consider increasing the clip distance on the camera as well.
* You may find random pieces of hotel furniture floating around the scene. These come from part of the EXML hierarchy and will need to be deleted manually.
* You may find multiple sets of furniture stacked on top of each other in rest areas. This is because the game has multiple different configurations for the end-of-day cutscenes. These will be separated into collections so you can hide (or delete) the ones you don't want.
* Very rarely, a model may be missing. It is currently unknown why this occurs.
* Some models have slightly incorrect rotations. It is currently unknown why this occurs.
