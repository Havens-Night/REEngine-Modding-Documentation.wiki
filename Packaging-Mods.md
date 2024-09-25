## Overview:
This guide will walk you through the process of packaging a file replacement mod and a Lua script mod for REFramework (REF) with the intent of using [Fluffy Mod Manager](https://www.fluffyquack.com/) as the install method.

## Packaging a File Replacement Mod:

File replacement mods involve replacing existing game files with your modified ones. These can be textures, models or other game assets.

### Folder Structure:
```
MyModName/
├── modinfo.ini
├── thumbnail.png
└── natives/
    └── [Original File Path]
        └── ModifiedFile.extension
```

1. **MyModName**: The root folder for your mod.
2. **modinfo.ini**: Contains the metadata for your mod.
3. **thumbnail.png**: An image representing your mod.
4. **natives**: This path mimics the original structure of the game's files. You need to match the exact path of the file you are replacing.

### Modinfo.ini Example:

```ini
[Mod Info]
name = My Texture Replacement
version = 1.0
author = YourUsername
description = Replaces the default texture with a custom one.

[Options]
category = Textures
addonfor = [Main Mod Name]
requirement = [Required Mod Name]
```

### Adding a Thumbnail:

1. Create an image in PNG/JPEG format.
2. Name the file `thumbnail.png`.
3. Place the `thumbnail.png` file in the root of your mod folder, alongside the `modinfo.ini` file.

When users browse mods in Fluffy Mod Manager, this image will appear as the thumbnail for your mod.

### Zipping the Mod:

Once the folder structure is in place, zip the `MyModName` folder. The zipped file should contain the `modinfo.ini`, `thumbnail.png`, and the `natives` folder with your modified files. Now your mod is ready to be installed through Fluffy Mod Manager.

## Packaging a Lua Script Mod:

When packaging a Lua script mod, you need to follow a specific folder structure to ensure it works seamlessly with Fluffy Mod Manager.

### Folder Structure:
```
MyModName/
├── modinfo.ini
├── thumbnail.png
└── reframework/
    └── autorun/
        └── MyScript.lua
    └── data/
        └── MyScriptSettings/
            └── MyScriptSettings.json
```

1. **MyModName**: This is the root folder, and it should be named after your mod. It will be the folder you zip for installation with Fluffy Mod Manager.
2. **modinfo.ini**: This file contains metadata about your mod, including the mod name, version, and description.
3. **thumbnail.png**: This is optional but recommended to make your mod visually identifiable in Fluffy Mod Manager.
4. **reframework/autorun**: Inside this folder, place your Lua script(s). The script will be automatically run by REF when the game launches.
5. **reframework/data**: Place your json file(s) inside this folder if your script uses any for storing settings and alike.

### Modinfo.ini Example:

```ini
[Mod Info]
name = My Awesome Script
version = 1.0
author = YourUsername
description = This mod adds awesome functionality to the game.

[Options]
category = Scripts
addonfor = [Main Mod Name]
requirement = [Required Mod Name]
```

### Zipping the Mod:

Once your folder structure is set, zip the entire `MyModName` folder. Ensure that the zipped file contains the `modinfo.ini`, `thumbnail.png`, and the `reframework/autorun/` folder with your Lua script inside. This zipped file can now be installed using Fluffy Mod Manager.