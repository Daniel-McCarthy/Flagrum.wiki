**By Kizari**

## What are the limitations and why do they exist?

Prior to Flagrum, binmods have been limited to a maximum of 4 vertex weights per vertex due to limitations built into the old modding system. The old tooling handled this by throwing away all but four of the weights on each vertex, which has caused many issues for the community over the years as rigging would always appear differently in-game than it did in the modelling software used to create the mod. It would also make rigging areas with high vertex density very difficult due to having a lot of overlapping weight groups.

Flagrum improved upon this by ensuring that the 4 weights that were retained per vertex were the 4 with the highest influence. However, Flagrum 1.1.3 now introduces an increase to this limit on materials that are able to support more than 4 weights per vertex. The game engine itself never supports more than 8 weights per vertex, so this is the highest any Flagrum material can support.
<br><br>

## What are the limitations after the increase?

In Flagrum 1.1.3, the limitations have been lifted to the max that the respective materials will support. These will be displayed in Blender beneath the material when it is selected, but here is a list of the updated limitations. For any materials that do not appear in this list, they are still limited to 4 weights per vertex.
```
Named Human Outfit   6 weights per vertex
Named Human Skin     8 weights per vertex
Named Human Hair     8 weights per vertex
Named Human Eye      4 weights per vertex
Named Human Glass    8 weights per vertex
```
Please keep in mind that these limits are set by the shader binaries and the game engine so they cannot be increased any further.
<br><br>

## How can I ensure what I see in Blender is what I will see in game?

Quite simply! We have updated the "Normalise Weights" function on the Flagrum tool panel in Blender to handle this scenario. This function cuts the weights of the selected meshes back to the limits defined on their selected Flagrum materials, prioritising the most influential weights (in the exact same manner as the FMD exporter) and normalises the remaining weights. If the button is greyed out, make sure you have selected Flagrum materials for each mesh you are trying to normalise, and make sure you have selected the meshes themselves.

This process is performed by the exporter to ensure the model is compatible with the game engine, but by activating it manually during the modelling process, you can ensure that the posing you see in Blender is true to what will appear in-game.