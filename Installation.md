# Installing
If you install with a mod manager, make sure you download .NET 8 sdk.

.NET 8.0: https://dotnet.microsoft.com/en-us/download/dotnet/8.0. 

A manual install doesn't necessarily need .NET unless you are using the optional dependencies.

Installing through a mod manager will include TitleAPI as a dependency automatically.

*Note to Linux users: If the mod doesn't work, follow the [troubleshooting process](https://github.com/NotNite/GDWeave#troubleshootingtips) in the GDWeave install instructions. There's steps you need to do in order for mods to work.

---

## r2modman
Download the latest release of r2modman: https://github.com/ebkr/r2modmanPlus/releases/latest

Download .NET 8.0: https://dotnet.microsoft.com/en-us/download/dotnet/8.0

After setting up r2modman, search for "WEBFISHING". Webfishing should appear. Load that game on any profile, default works. 

Search for "KMod" in the mods browser section, click install -> install latest with dependencies.

---
## Gale Mod Manager
Download the latest release of Gale: https://github.com/Kesomannen/gale/releases/latest

Download .NET 8.0: https://dotnet.microsoft.com/en-us/download/dotnet/8.0

After setting up gale, search for Webfishing. On the left, click on settings, and scroll down to "Override directory". Set this to your Webfishing steam install directory.

Search for "KMod" in the "Browse Thunderstore Mods" page, then install with dependencies.

---
## Buoy Mod Manager
Note: This is a fork of the now defunct Hook, Line & Sinker. Use this over HLS.
Download the latest release of Buoy: https://github.com/FerretPaws/Buoy/releases/latest

If you are on linux you can still use this, just make sure to follow their guide: https://github.com/draconiandeveloper/Buoy/blob/main/BUILD-LINUX.md

Follow the steps in the client to install GDWeave and dotnet.

Search "KMod" in the panel on the left and press install.

---
## Manual
Requires GDWeave https://github.com/NotNite/GDWeave

Download the latest release KMod.zip file: https://github.com/katzerax/kmod/releases/latest/download/KMod.zip

Navigate to your GDWeave installation, under `/GDWeave/mods/` place the unzipped folder containing the KMod.pck and manifest.json file within it.

The file structure should look like:

`/GDWeave/mods/KMod/KMod.pck`

---

## Rod n' Mod
IMPORTANT NOTICE:
Rod N' Mod currently 'preserves' thunderstore titles without using gdweave's folder override launch arg. This *breaks* KMod's current dependency checks. See the issue here: https://github.com/katzerax/kmod/issues/1. It is therefore NOT OFFICIALLY SUPPORTED until either I or somebody else cares to implement support.

See https://github.com/nyxical420/rodnmod-rewrite for installation instructions.

Download .NET 8.0: https://dotnet.microsoft.com/en-us/download/dotnet/8.0

Search for "KMod" and click install.

---

# Optional Dependencies
**KMod will work perfectly fine standalone.**
These dependencies require .NET 8 to function. TitleAPI is bundled with KMod if you install through mod managers that additionally install dependencies, which is why I include .NET 8 in mod manager installation instructions. 

### TitleAPI (Highly Recommended)
TitleAPI allows you to see a title above my head if you see me in game. 

https://github.com/iamkikin-off/title_api

### TackleBox (Highly Recommended)
TackleBox is a utility mod that shows you a menu of currently installed mods in-game. It also allows you to edit the configs, in game. KMod currently does still require a restart after editing the config, but TackleBox allows that to be handled easily.

https://github.com/puppy-girl/TackleBox

### SizeUnlocker (Recommended)
SizeUnlocker allows you to change size beyond vanilla size limitations, and see other players who have changed their size beyond those vanilla limitations. 

https://github.com/Nowaha/SizeUnlocker