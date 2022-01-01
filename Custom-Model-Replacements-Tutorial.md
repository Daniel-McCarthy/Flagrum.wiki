**By Kizari**

When creating Model Replacement mods in Flagrum, you select the target model(s) to replace from the TARGET dropdown. However, you may want to replace models that are not targeted by any of the options in the dropdown. Fortunately, you can add new presets to the TARGET dropdown by following the steps below.

## Adding Custom Replacement Presets

First, locate the replacements file at `%LOCALAPPDATA%\Flagrum\replacements.json` and open it in a text editor of your choice. By default, the replacements list is an empty object that looks like this:
```
{}
```

Each dropdown item must be added to this empty object. A dropdown item is a display name (what you will see inside the dropdown), and a collection of model paths to replace. For example, to add a preset for replacing a Sabertusk, you could update `replacements.json` to look like the following:
```
{
    "SaberTusk": [
        "character/me/me01/model_010/me01_010.gmdl"
    ]
}
```

You can also have multiple custom presets, and a preset can replace multiple different models. Here the previous example has been updated to also include a preset that replaces two of the different types of Magitek Trooper:

```
{
    "SaberTusk": [
        "character/me/me01/model_010/me01_010.gmdl"
    ],

    "Magitek Troopers": [
        "character/es/es00/model_000/es00_000.gmdl",
        "character/es/es00/model_005/es00_005.gmdl"
    ]
}
```

Pay special attention to the placement of the commas. There should be a comma after each preset except for the last one. There should also be a comma after each model path in a preset except for the last one.

Once you have finished creating your preset(s), save this file, and restart Flagrum if it was open at the time.

## Using Custom Model Replacement Presets

These build just like any other Flagrum mod (see the [General Usage Tutorial](General-Usage-Tutorial) if you are unfamiliar with how to create mods with Flagrum). When creating the mod, select **Model Replacement** as the TYPE and select your new preset as the TARGET. If your preset does not appear in the dropdown, see the troubleshooting section below.

## Troubleshooting

**Presets not appearing in TARGET dropdown**

Make sure you have selected "Model Replacement" as the TYPE first. If it still isn't there, it's likely there's a syntax issue with your `replacements.json` file. Review the examples above for guidance on the correct syntax and comma placement.

**Model Replacement doesn't appear in game or is invisible**

There are many possible reasons this could occur. Make sure the paths you have set to the target models in your preset are correct (review the examples above for guidance on the path format). Make sure you are checking the right models in game when testing. Make sure you saved the mod and that it is enabled (golden checkmark in Flagrum).

Some models simply cannot be replaced due to limitations with the binmod loader, this was also the case with Mod Organizer. If you are sure your target does not fall under this category, also make sure your models and materials were setup correctly in Blender prior to export, and make sure you are building the mod from the correct FMD file.