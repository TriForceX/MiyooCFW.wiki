List of homebrew installed with CFW and its links. (Thanks to **dElAvA**)

Name | Status
:------------: | :------------:
[asciiportal](https://github.com/cymonsgames/ASCIIpOrtal) | Not Loading
[cannonball](https://github.com/djyt/cannonball) | Works with OutRun Revision B ROMs
[cavestory](https://github.com/libretro/nxengine-libretro)| Runs
[chocolate-doom](https://www.chocolate-doom.org/wiki/index.php/Chocolate_Doom) | Works with doom1.wad
[cdogs](https://cxong.github.io/cdogs-sdl/) | Long delay to load, runs slow
digger| Runs
[hheriticsdl](http://hhexen.sourceforge.net/hheretic.html) | Works with heritic1.wad
[hhexen-sdl](http://hhexen.sourceforge.net/hhexen.html)| Works with hexen.wad
[liero](https://www.liero.be/) | Runs
[mrdrillux](https://github.com/mthuurne/mrdrillux)| Runs
[OpeenBoR](https://github.com/DCurrent/openbor)| Runs\Needs Game Mods
[Opentyrian](https://bitbucket.org/opentyrian/opentyrian/wiki/Home) | Runs
[pang](https://en.wikipedia.org/wiki/Pang_(video_game))| Runs
Quake | Runs
Quake2 | Runs
rott | Needs Data Files
kof | Runs
sdlpal | Runs
sdlpal2 | 
sod| Needs Data Files

# DOS:
- DOSBox now boots to the menu system 'LaunchBox for MS-DOS SE 2.0'
- To play the included game (Shareware Commander Keen Episode 1 "Marooned on Mars") Press 'start'

Controls:

- The keys to launch, quit and play are mapped

- Bittboy buttons map as:
```
    UP - UP 
    DOWN - DOWN
    LEFT - LEFT
    RIGHT - RIGHT
    B - SPACE
    A - LCTRL
    TB - LSHIFT 
    TA - LALT
    SELECT - ESCAPE
    START - RETURN
    R - RCTRL
```
-When another key needs to be pressed (eg to quit the game) the On Screen Keyboard (OSK) must be used
-To open (or close) the OSK and input other keys, press Start+B together. They must be pressed at the exact same time


Exiting from DOSbox:
1) First Quit Commander Keen:
- Press select. Use the OSK when prompted to press a key to quit

2) Then Exit the LaunchBox menu: 
- Press 'TA' to select the 'File' menu, press start to accept. Use the dpad to choose 'Exit', press start to accept



Adding new DOS games:
- Edit \roms\PC\DOS\LAUNCHBX\LAUNCHBX.TXT
- See example file 'LAUNCHBX - Example.TXT' in the same location

---------------------------------------------------------------------	
# SOD:
To play the retail/full version of Spear of Destiny:

- Copy the retail SOD data files (all .SOD files other than config.SOD) to 'games\sod\'
- In the same folder:
  -Delete (or rename) the file 'sod'
  -Rename the file 'sod-Retail' to 'sod'

The SOD icon on the games tab of your bittboy will now load the full game instead of the shareware version.

---------------------------------------------------------------------	
# Wolf3D:
To play the retail/full version of Wolfenstein 3D:

- Copy the retail Wolf3D data files (all .WL6 files other than config.WL6) to 'games\wolf3d\'
- In the same folder:
  -Delete (or rename) the file 'wolf3d'
  -Rename the file 'wolf3d-Retail' to 'wolf3d'

The Wolf3D icon on the games tab of your bittboy will now load the full game instead of the shareware version.