# Contributing
I've broken this page up into sections to help you with contributing to KMod. Most of this is replicable for other gdscript mod projects. 

**C# projects require a different setup and I will not be covering that.**

## Setting up a Developer Environment
Much of this information was authored by [Sulayre](https://github.com/Sulayre), creator of [Lure](https://github.com/Sulayre/WebfishingLure).

Download GodotSteam 3.5.2: https://github.com/GodotSteam/GodotSteam/releases/tag/v3.21

You need to decompile webfishing: https://github.com/bruvzg/gdsdecomp/releases/latest

Copy steam_appid.txt from the base game and paste it in the decompiled game's folder (or the folder where you have the godotsteam exe)

**NOTE: Redistributing the decompilation is illegal, don't upload the source assets or code of the game anywhere and decompile your legally owned copy of the game from steam only.**

In the root of the decompiled game's folder, create a folder named "mods".

Open the decompiled webfishing project through GodotSteam 3.5.2. Give it a minute to load. It will present you with the project for Webfishing.

This is now your developer environment. You will work on your mods under `res://mods/ModTitle/main.gd`. It is necessary that your mod has a "main.gd" file underneath its title, for GDWeave to activate it. That main.gd can load other scripts from within /ModTitle/ and subfolders.

To launch the game with the mod, click Project -> Project Settings -> Autoload. Set the path to that `res://mods/ModTitle/main.gd` file, set the Node Name to your ModTitle, click add, make sure its enabled.

## Inserting KMod into the Developer Environment

Download the [latest Source Code](https://github.com/katzerax/kmod/archive/refs/heads/main.zip) from GitHub. Unzip contents into a folder named "KMod". Insert said this "KMod" folder into the GodotSteam project folder. It should show up in the project as `res://mods/KMod/main.gd`. If your code is outdated from the main repository, you'll want to update it.

In the Godot file browser, I have organized it as:

`res://mods/KMod/`
- Scripts/
    - /ScriptName/
        - script_name.gd
    - /NameScript/
        - name_script.gd
- main.gd
- icon.png

You will need to set up the autoload before you want to start developing with it. Firstly, click Project -> Project Settings -> Autoload. Set the path to `res://mods/KMod/main.gd`. Label it KMod and add it.

## Exporting Cleanly (REQUIRED FOR REDISTRIBUTION OF THE MOD)
**IMPORTANT: Exporting directly out of a decompiled version of Webfishing will force the game to bundle unecessary dependencies into the mod. This must be avoided if you plan on sharing the export with anyone.**

Set up a new Godot project, in a new (separate) folder, and copy/paste the /mods/ folder from your decompiled project into this new, empty project. The directory should look like `res://mods/ModTitle/`. 

**THIS PROJECT SHOULD NOT HAVE ANY OF THE BASE GAME/DEVELOPER ENVIRONMENT'S CODE OR ASSETS. JUST THE MODS FOLDER. ONLY EXPORT FROM THIS PROJECT.**

Go to Project -> Export. 
- Click Add and then Windows Desktop. 
- Select both Debug and Release export templates from the GodotSteam folder.
- Disable Runnable at the top.
- Go to Resources and in Export Mode select Export selected resources and their dependencies
- Checkmark the mods/ folder (or just the KMod folder)
- Click on Export PCK/Zip...
- in All Recognized (\*.zip, \*.pck) select Godot Project Pack (\*.pck)
- Export

The last thing you'll need to get this exported mod to function is a proper manifest.json file. If you're just doing a gdscript project, it should look roughly like so:
```json
{
  "Id": "ModTitle",
  "PackPath": "ModTitle.pck"
}
```
You can additionally add a metadata entry if you want tacklebox support. So for KMod that means the manifest.json looks like:
```json
{
  "Id": "KMod",
  "PackPath": "KMod.pck",
  "Metadata": {
    "Name": "KMod",
    "Author": "katzerax",
    "Version": "1.6.0",
    "Description": "Size Changer and Keybind Loader. Comma to shrink, period to grow, slash to reset size. Never drink a size soda again! Requires SizeUnlocker to go beyond vanilla limits."
  }
}
```

## Contributing to this GitHub repository
- Create a fork of the repository
- Commit your changes to your fork (you can edit the repository in your browser by pressing `.` while on your repository page to take you to a simulated Visual Studio Code environment. From there you can make commits easily.)
- Create a pull request so I can review the changes and merge into the main repository.