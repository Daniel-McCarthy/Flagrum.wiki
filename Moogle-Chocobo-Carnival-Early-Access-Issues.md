## Introduction

Unfortunately, despite the the Early Access build of the Moogle Chocobo Carnival working almost flawlessly, a bug was discovered recently that caused it to corrupt the game files when disabling the mod.

**The official release of this mod is now available and does not have this bug anymore.**

This page will serve as a guide to fixing the problems that this bug has caused.  
&nbsp;

## How do I check if the bug has affected me?

If you still have the mod enabled, you first need to disable it. Once disabled, you can check one of the files that is known to be deleted. Paste the following URI into the address bar of the Asset Explorer then hit the `Enter` key.
```
data://environment/common/props/co_pr_gscan1/materials/co_pr_gscan1_01_$h.autoext
```

If the bug is affecting you, you will notice a red error bar. If it is not affecting you, the file preview should load as expected.  
&nbsp;

## How do I fix it?

The first thing to try is following the steps below. There is a more detailed version of these steps with pictures [here](https://github.com/Kizari/Flagrum/wiki/Using-the-Mod-Manager#important-preparation) if you need a more in-depth explanation.

1. Disable all your enabled mods
2. Verify your game files via Steam (or you can restore your game files from a backup if you do not use Steam)
3. Reindex your game files in Flagrum's "Settings" tab  

This should resolve the issue in most cases. You can skip to the next section for information on how to verify that the issue is fixed. If the issue is still present for you, unfortunately Steam is failing to correctly restore the corrupted files. If this is the case for you, you will need to follow these steps instead:

1. Disable all your enabled mods
2. Uninstall FFXV via Steam
3. Go into the folder FFXV was installed in and delete any residual files that are still there
4. Install FFXV via Steam
5. Reindex your game files in Flagrum's "Settings" tab

The issue should now be entirely resolved. You can follow the steps in the next section to confirm this.  
&nbsp;

## How do I confirm that the bug has been resolved?

Follow the steps outlined in the [How do I check if the bug has affected me?](#how-do-i-check-if-the-bug-has-affected-me) section again. If the bug is resolved, you will no longer receive the red error bar.  
&nbsp;

## How do I prevent it from happening again?

Delete the Moogle Chocobo Carnival Early Access mod. The official release is now available, so you should download and install that one instead once you have followed the above sections and verified that the bug is gone. The official release does not have this issue, so you will not need to worry about the issue recurring.