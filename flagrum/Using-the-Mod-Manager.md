[日本語でご覧になる場合はこちらをクリックしてください。](MODマネージャーを使用する)  
&nbsp;

<h3 align="center">WARNING</h3>
<p align="center">
<strong>To ensure your mods work correctly, please carefully read at least the <a href="#important-preparation">Important Preparation</a> section of this document.</strong>
</p>  
&nbsp;

Flagrum's Mod Manager can effortlessly install mods in just a couple of clicks. Flagrum will manage backing up the original files, keeping track of which mods are installed, and enabling/disabling mods at will. Due to the nature of the Mod Manager, Flagrum mods are also much smaller and have fewer conflicts than traditional mods. However, Flagrum can also install most legacy mods as well for those mods that haven't been updated.  
&nbsp;

![Mod Manager](https://i.imgur.com/ZTyqw7d.jpg)
<p align="center"><em>A huge thanks to Rinual for providing feedback and helping test the Mod Manager functionality.</em></p>  
&nbsp;


<p><br/></p>

## Table of Contents

* [Important Preparation](#important-preparation)
* [Getting Mods](#getting-mods)
* [Installing Mods](#installing-mods)
* [Turning Mods On/Off](#turning-mods-onoff)
* [Uninstalling Mods](#uninstalling-mods)
* [Installing Incompatible Legacy Mods](#installing-incompatible-legacy-mods)
* [Fixing a Broken Game](#fixing-a-broken-game)
<p><br/></p>

## Important Preparation

If you have already modded your files prior to installing Flagrum, it is advised that you restore your game files to the original state. Using Flagrum on top of modded files may have unintended consequences, as the Mod Manager has no way of knowing what the original files were, nor what changes the modders may have made to those files.

The easiest way to restore the original game files is to use Steam's "Verify Integrity of Game Files" functionality. This will not affect your saved games, so it is safe to use at any time. You may also use this method at any time to restore your files if any modding you do breaks your game, so there's no need to be scared of modding your game!  
&nbsp;

```
                    You can skip the rest of this section if your game is not already modded.
```  
&nbsp;
1. If you already have any mods installed in Flagrum, you must first disable them or they will cause problems after verifying the game files as Flagrum will think they are already applied to the game. You can do this by going to the Mod Manager, selecting the "Active Mods" tab, and unchecking the checkbox on any mod cards that appear there. It will say "No active EARC mods to show" when this is done correctly.

![Disable Mods](Images/ModManager/no_active_earcs.jpg)

2. Go to your Steam Library and right-click FINAL FANTASY XV WINDOWS EDITION—then click "Properties..."

![FF15 Properties](Images/ModManager/steam_properties.jpg)

3. From the window that appears, click the "Local Files" tab and then click "Verify Integrity of Game Files."

![FF15 Verify](Images/ModManager/verify_files.jpg)

This process will take several minutes, and may take longer on slower internet connections. It will complete automatically, so once it is done, your files are back to their original state.

If you had already installed Flagrum before restoring your game files, you should also re-index your game files to ensure Flagrum has a correct map of the original game files.

1. Go to the "Settings" tab and click the "Regenerate File Index" button.

![Settings Tab](https://user-images.githubusercontent.com/25322543/234147861-c67219a0-d175-44bd-ad0a-060e774ca7c3.png)

2. Click the "Regenerate Index" button.

![Regnerate Index](Images/ModManager/regenerate_index.jpg)

3. Wait two minutes or so while the process completes. If the process has not completed after a while, switch to another tab on the left-menu as the UI may not have updated correctly.  
&nbsp;

You are now all ready to start using the Mod Manager!
<p><br/></p>

## Getting Mods

We upload our mods to [curseforge.com](https://curseforge.com/final-fantasy-xv) as it is a great platform that respects the creative integrity of modders and does not claim ownership over their work like many other platforms. You may download our mods from there. Keep in mind that anyone can upload to this and other public websites, so use any mods at your own risk. There are FFXV mods on other platforms as well, so feel free to browse.

For other mods like outfits and weapons, you can subscribe to those through Steam Workshop.
<p><br/></p>

## Installing Mods

Mods come in `.fmod` and `.zip` files and can be installed via Flagrum to allow for ease-of-installation, and the ability to turn each mod on/off at will. If your mod comes in a different archive format such as `rar` or `7z`, you will need to extract it and repack it as a `zip` and use the legacy. If your mod is not an archive format, please refer to the original author's instructions for installation, but be aware that Flagrum will not recognize the mod and may conflict with it.

![Installing](https://i.imgur.com/yCO8ypJ.jpg)

Flagrum will also do its best to install legacy mods that were created manually by the author. While we've done our best to support as many legacy mods as possible, unfortunately not every mod will be able to be handled automatically. Flagrum will inform you if it is unable to convert your legacy mod, in which case you will need to refer to the original author's instructions if you still wish to use it.

Steam Workshop mods do not need to be installed in this way. Simply subscribe to the mod and Steam will handle the installation for you.
<p><br/></p>

## Turning Mods On/Off

Flagrum's Mod Manager allows you to turn your mods on and off any time you like so you can fully customise your experience without worrying about creating backups or remembering where you installed certain files.

Each mod has a checkbox in the corner that shows whether it's active or not. To disable a mod, simply uncheck the box. To enable a mod, check the box. You can use the buttons along the top of the screen to switch between displaying Active or Disabled mods.

![Enabling/Disabling](https://i.imgur.com/8zD9XLT.jpg)
<p><br/></p>

## Uninstalling Mods

If you no longer have a need to keep the mod on your system, simply click on the mod card to open its details, then hit the `Delete` button at the bottom of the page. The mod will be unapplied from the game and then removed from Flagrum.

![Delete](https://i.imgur.com/4MrcECS.jpg)
<p><br/></p>

## Installing Incompatible Legacy Mods

Some mods that were not created with Flagrum may give an incompatibility error when attempting to install. This is because it's not possible for Flagrum to consider every possible thing that a modder may have put inside a zip file. If there is an incompatible mod that you really want to install, please defer to the author's original instructions. However, keep in mind that this may cause unpredictable behavior if the mod was built in an unexpected way. If you choose to do this and your game ends up broken later, simply refer to the [Fixing a Broken Game](#fixing-a-broken-game) section for guidance on how to fix it.
<p><br/></p>

## Fixing a Broken Game

If something has gone wrong and your game files have become corrupted, don't panic!

All you need to do is follow all the steps under the [Important Preparation](#important-preparation) section to restore the game and Flagrum to the original state. You can then re-enable your mods and pick back up where you left off.