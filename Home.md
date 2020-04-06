# [FE3H] ROM Hacking Guide

## Overview
**FE3H hacking is currently in it's infancy/investigation phases. As a result, a lot of information and files are not documented, and tools haven't been made. If something isn't mentioned here, it's likely that information on it does not exist. Join the [server](https://discord.gg/ePGj3BX)!**

## Getting Started
Custom Firmware (CFW) is needed for file redirection of the romFS and exeFS, which enables ROM editing. 
* To install CFW on your switch, follow this [guide](https://nh-server.github.io/switch-guide/).

[Dump and Extract Game](https://github.com/three-houses-research-team/Throne-of-Knowledge/wiki/Dump-&-Extract-Game).
## Creating Mods
### What Can Be Currently Modded?
* [Models](https://github.com/three-houses-research-team/Throne-of-Knowledge/wiki/Editing-Models)
* [Textures](https://github.com/three-houses-research-team/Throne-of-Knowledge/wiki/Editing-Textures)
* [KTSL2ASBIN files](https://github.com/three-houses-research-team/Throne-of-Knowledge/wiki/Editing-KTSL2ASBIN-files) (Audio)
* Text
* Some Gamedata (i.e. Characters, Classes, Items) *Do not use the base game's romfs; use the latest update*

## Patching Game
### Methods
* [Starfall](https://github.com/three-houses-research-team/Starfall/tree/master/forge)
  * A file redirection layer for Fire Emblem Three Houses
* [Aldebaran](https://github.com/three-houses-research-team/Aldebaran)
  * A file redirection layer and real-time ID logging for Fire Emblem Three Houses
* [Script & Tool Patching](https://github.com/three-houses-research-team/Throne-of-Knowledge/wiki/Script-&-Tool-Patching)
  * Using the game's own patching method by creating the patch files automatically
* [Hex Patching](https://github.com/three-houses-research-team/Throne-of-Knowledge/wiki/Hex-Patching)
  * Using the game's own patching method by creating the patch files manually