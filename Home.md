This is the Chromatica GitHub wiki. Documentation for implementation is available here!

[Go to the Directory](#Directory)


# Project Structure Overview

```
res://
├── addons - - - - - Holds the LDTK importer and some other stuff. Nothing to worry about.
│
├── character  - - - Scenes and scripts for enemies, NPCs, and the player
│  
├── ldtk - - - - - - Anything pertaining to LDTK work, like imported levels and scripts
│  
├── pickup - - - - - Pickup item scenes and associated code
│  
├── systems  - - - - Broader game features reused across other parts of the game, like dialogue and desaturation
│   
├── temp - - - - - - Things to get rid of later, like demo scenes and programmer art
│  
├── ui - - - - - - - In-game menus, HUD elements
│  
└── world  - - - - - Has subfolders for other non-character things in levels, like the camera, decorations, or interactables.
```
# Directory
* [Dialogue Implementation](https://github.com/gmuGADIG/chromatica/wiki/Implementation:-Dialogue)