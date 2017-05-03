## Axis
Describes the planes of position and movement on the screen and in the play field, measured by pixels.

### Game Field

The game field is the "world" - a virtual space entities occupy during the game. This game field is a three dimensional space with very granular position and movement (Axis are represented by lengthy floating point decimals). For most purposes, you don't need to worry about that kind of precision, in fact you can't unless working with scripts. This is because almost all text commands work in whole pixels.

* **Base:** As the name implies, Base is a "base" that defines an entity's default Y axis. For example, if the player is standing on the default "floor" of a level, their base is 0. If they jump up onto a wall or platform, their base is now the height of that platform.
* **X:** Horizontal, that is, left and right. X measurements for game play are usually left to right, but may vary depending on the stage and settings. For the screen, X is always measured left to right.
* **Y:** Vertical, up and down. In the game field, Y acts as an altitude, such as when jumping or falling. Y is from bottom to top, typically from the Base. For the screen, Y is measured from the topmost pixel (0) to the bottom (current vertical resolution).
* **Z:** Z is the depth in and out of a player's point of view. In the game field, this usually represents walking laterally in relation to the on screen characters, or Up and Down in relation to the player. Z is measured from away from the player's viewpoint and increases approaching the player. For the screen, Z is a layering tool. Items with a lower Z value are drawn first, meaning items with higher Z numbers will over lay them. Note that as items move about the game field Z axis, by default their Z axis on the screen changes accordingly. Thus a player character standing behind a box may move in front of the box. Items can however be forced to occupy a static Z position in the screen if needed.

### Screen

The display screen where images of the game world are drawn. 

* **Base:** Base is a game world concept only. It does not exist in the screen.
* **X:** Horizontal, measured from the leftmost screen pixel to right.
* **Y:** Vertical, measured from the topmost pixel to the bottom.
* **Z:** Drawing order. Items with a lower Z value are drawn first, meaning items with higher Z numbers will overlay them. Note that as items move about the game field Z axis, by default their Z axis on the screen changes accordingly. Thus a player character standing behind a box may move in front of the box. Items can however be forced to occupy a static Z position in the screen if needed.

### Types

* **Base:** As the name implies, Base is a "base" that defines an entity's default Y axis. For example, if the player is standing on the default "floor" of a level, their base is 0. If they jump up onto a wall or platform, their base is now the height of that platform.
* **X:** Horizontal, that is, left and right. X measurements for game play are usually left to right, but may vary depending on the stage and settings.
* **Y:** Vertical, up and down. In the game field, Y acts as an altitude, such as when jumping or falling. Y is from bottom to top, typically from the Base.
* **Z:** Z is the depth in and out of a player's point of view. This usually represents walking laterally in relation to the on screen characters, or Up and Down in relation to the player. Z is measured from away from the player's viewpoint and increases approaching the player.

## Entity

Entities are the basic interactive objects in a module. Player characters, enemies to fight, obstacles to break - these are all entities. Being the main interactive element, entities are obviously very sophisticated. Entities run animations, execute scripts, have lots of predefined behaviors, "live" or "die", and so on. Much of this manual will be dedicated to building and working with entities. Also see [Model](#model).

## Model

Models are the building blocks of an entity. Models describe the default attributes that an entity is given when it spawns into play, such as the visual sprites, starting hit points, animations, collision boxes, and so on. Models themselves are all unique, but one model may be used to create many entities. For example, you might have a basic enemy character named John Jerk. Then during the game, you decide to spawn three John Jerks with new names to fight the player. Joe, Jack, and Josh are now each an independent entity that will possess the basic attributes of the John Jerk model. Also see [Entity](#entity).

## Module

Modules are the games you create yourself or download from others to play with OpenBOR. Modules contain all of the assets needed to play an OpenBOR game inside a folder named _data_. Some basic text files are required to be housed directly in the __data__ folder, but beyond that you are free to create whatever sub structure of files and folders you're comfortable with. 

Modules are typically compressed into single .pak files using the Packer tool, and a .pak file of some sort (even if blank) is required to start up a module. However, once started up, OpenBOR can (and will) load module assets directly from any __data__ folder placed in the same directory as the OpenBOR engine. Note also that when this happens, the contents of this __data__ folder will override matching contents in the .pak file. This is to allow easy module editing and testing without having to repack assets over and over again. 
