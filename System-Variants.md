# System Variants (In Progress)

System variants are global variables that OpenBOR relies upon to conduct its various operations. OpenBOR script allows access to several of these through the _openborvariant()_ and _setopenborvariant()_ methods. 

## Use Cases ##

Get a system value. Most system variables are integers. See the list of available variants for exceptions.

````
int i = openborvariant("variant_identifier");
````

Modify a system value. Some OpenBOR variants are read only. See the list of available variants for details.

````
int i = {value}

setopenborvariant("variant_identifier", i);
````
### Lists

Unless otherwise noted, list values in OpenBOR are 0 indexed. That means the first item is 0, the next is 1, and so on. 

### Binary Values

Unless otherwise noted, all binary flags are 0 = False, 1 = True.

## Available Variables ##

### background (pointer) ###

Current background screen. By creating a new screen and accessing its pointer, you can replace the current background in real time.

### blockade (float)

Scroll position mark where the player can no longer move.

### branchname (string, read only)

When a branch item is activated, this will indicate name of the level. Not recommended for most cases - use _current_branch_ instead.

### cheats (int, read only)

Indicates if cheats have been enabled from the OpenBOR menu.

### count_enemies (int, read only)

Current number of enemy type entities in play.

### count_entities (int, read only) 

Current number of entities in play.

### count_npcs (int, read only) 

Current number of NPC type entities in play.

### count_players (int, read only)

Current number of player type entities in play.    

### current_branch (string, read only)

Name of the current level branch.

### current_level (int, read only)

Level index of the current set.

### current_palette (int, read only)

Index of the current global palette in use. See level palettes for details on this feature.

### current_scene (string, read only)

File name of current scene.

### current_set (int, read only)

Index of the current set.

### current_stage (int, read only)

Current stage within a level. 

### effectvol (int, read only)

Current menu setting for sound effect volume

### elapsed_time (int)

This is a the global chronograph OpenBOR uses to track timing for virtually every engine operation. Note that is it not perfect representation of real world time. Rather, the timer is a counter incremented on each engine update (~250 per second depending on hardware and conditions). Also note the timer is reset by certain events, such as a new level starting.
 
### ent_max (int, read only)

Maximum number of entities allowed in play.

### fps (int, read only)

Current engine update rate. Under optimal conditions, OpenBOR runs at 250FPS. ~60FPS is required for smooth game play.

### freeram (int, read only)

Available memory. As a 32bit application, OpenBOR can "see" ~2GB of RAM according to the limits of your hardware and operating system.

### sets_count (int) ###

Current number of level sets (practice, easy, hard, etc.) loaded.


***

## In Progress...

    "game_paused",
    "game_speed",
    "game_time",
    "gfx_x_offset",
    "gfx_y_offset",
    "gfx_y_offset_adj",
    "hresolution",
    "in_cheat_options",
    "in_control_options",
    "in_enginecreditsscreen",
    "in_gameoverscreen",
    "in_halloffamescreen",
    "in_level",
    "in_load_game",
    "in_menuscreen",
    "in_new_game",
    "in_options",
    "in_selectscreen",
    "in_showcomplete",
    "in_sound_options",
    "in_start_game",
    "in_system_options",
    "in_titlescreen",
    "in_video_options",
    "lasthita",
    "lasthitc",
    "lasthitt",
    "lasthitx",
    "lasthity",
    "lasthitz",
    "levelheight",
    "levelpos",
    "levelwidth",
    "lightx",
    "lightz",
    "maxanimations",
    "maxattacktypes",
    "maxentityvars",
    "maxglobalvars",
    "maxindexedvars",
    "maxplayers",
    "maxscriptvars",
    "maxsoundchannels",
    "models_cached",
    "models_loaded",
    "musicvol",
    "nofadeout",
    "nogameover",
    "nohof",
    "nojoin",
    "nopause",
    "nosave",
    "noscreenshot",
    "noshowcomplete",
    "numbasemaps",
    "numholes",
    "numlayers",
    "numpalettes",
    "numwalls",
    "pakname",
    "pause",
    "pixelformat",
    "player",
    "player1",
    "player2",
    "player3",
    "player4",
    "player_max_z",
    "player_min_z",
    "porting",
    "sample_play_id",
    "scrollmaxx",
    "scrollmaxz",
    "scrollminx",
    "scrollminz",
    "self",
    "shadowalpha",
    "shadowcolor",
    "shadowopacity",
    "skiptoset",
    "slowmotion",
    "slowmotion_duration",
    "smartbomber",
    "soundvol",
    "textbox",
    "ticks",
    "totalram",
    "usedram",
    "viewporth",
    "viewportw",
    "viewportx",
    "viewporty",
    "vresolution",
    "vscreen",
    "waiting",
    "xpos",
    "ypos",