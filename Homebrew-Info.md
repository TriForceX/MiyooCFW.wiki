List of ports installed with CFW and its links. (Thanks to **dElAvA**)

Name | Status
:------------: | :------------:
[Hydra Castle Labyrinth](https://github.com/szymor/hydracastlelabyrinth) | Runs
[Homing Fever](https://github.com/szymor/HomingFever/) | Runs
[calculator](https://github.com/szymor/bittboy-calc) | Runs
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

# Ports and Homebrews

### Calculator (By vamastah)
- A simple calculator made for Bittboy handheld. It supports elementary arithmetic operations.
- You can download [here](https://github.com/szymor/bittboy-calc/releases)
- Just place the file in a folder named 'calc' in the 'apps' folder on your SD card

### CANNONBALL (Outrun Arcade):
- Place Outrun datafiles in '\.cannonball\roms'
- See '.cannonball\roms\Place outrun ROM files here.txt' for information on required files
- 'R' Button ('Reset' on pocket-go) changes gear

### DOOM:
- Shareware WAD file is included
- To play other WADs, copy them to '\roms\PC\DOOM'

### DOS:
- DOSBox boots to the menu system 'LaunchBox for MS-DOS SE 2.0'
- To play the included game (Shareware Commander Keen Episode 1 "Marooned on Mars") Press 'start'

**Controls:**
- The keys to launch, quit and play are mapped
- Bittboy buttons map as:
```
PocketGo:       Bittboy:            Key:
Up              Up                  Up
Down            Down                Down
Left            Left                Left
Right           Right               Right
A               TA                  LALT
B               A                   LCTRL
X               TB                  LSHIFT
Y               B                   Space
Start           Start               RETURN
Select          Select              ESCAPE
Reset           R                   RCTRL
```
- When another key needs to be pressed (eg to quit the game) the On Screen Keyboard (OSK) must be used
- Opening (or closing) the OSK:
  - Bittboy: Press Start+B at the same time
  - PocketGo: L trigger
- To hold 2 or more keys you just need to press B once on the desired key, that will hold the key (a green border will appear), then you press the other key with A. To remove the old just press B again.

**Exiting from DOSbox:**
1. First Quit Commander Keen:
  - Press select. Use the OSK when prompted to press a key to quit
2. Then Exit the LaunchBox menu:
  - Press 'TA' ('A' on pocket-go) to select the 'File' menu, press start to accept. Use the dpad to choose 'Exit', press start to accept
 
**Adding new DOS games:**
- DOSBOX uses '\roms\PC\DOS' as 'C:\'
- DOSBOX configuration file location: '\emus\dosbox\dosbox.conf'
- Place the new game folder within '\roms\PC\DOS'
- Edit '\roms\PC\DOS\LAUNCHBX\LAUNCHBX.TXT' to add the new game to the LaunchBox menu
  - See example file 'LAUNCHBX - Example.TXT' in the same location

### HERETIC:
- Shareware datafile is included
- To play the full version, copy the retail HERTIC.WAD to 'games\hheretic\'

### HEXEN:
- Shareware datafile is included
- To play the full version, copy the retail HEXEN.WAD to 'games\hhexen\'

### SOD:
- Shareware datafiles are included
- To play the retail/full version of Spear of Destiny:
  - Copy the retail SOD datafiles (all .SOD files other than config.SOD) to 'games\sod\'
  - In the same folder:
    - Delete (or rename) the file 'sod'
    - Rename the file 'sod-Retail' to 'sod'
 
The SOD icon on the games tab of your bittboy will now load the full game instead of the shareware version.

### STRIFE:
- Only the full version datafile (STRIFE1.WAD) is supported
- To play strife:
  - Copy the 'STRIFE1.WAD' datafile from a full copy of the game to 'games\ccdoom'

### Wolf3D:
- Shareware datafiles are included
- To play the retail/full version of Wolfenstein 3D:
  - Copy the retail Wolf3D datafiles (all .WL6 files other than config.WL6) to 'games\wolf3d\'
  - In the same folder:
    - Delete (or rename) the file 'wolf3d'
    - Rename the file 'wolf3d-Retail' to 'wolf3d'
 
The Wolf3D icon on the games tab of your bittboy will now load the full game instead of the shareware version.

### MPLAYER

How to add videos to your Miyoo device. 

Standard video files generally wont work on the Miyoo, the video player is kinda trash and wont be able to downscale or work with formats that its not familiar with. 

1. download the free open source video encoder Handbrake https://handbrake.fr/
2. Import your video and set the file format to .mkv, resolution to 320x240 (v90's native screen size). 
3. select MPEG-2 as your video codec, set constant quality of 3, frame rate same as source and select constant frame rate. 
4. for audio, set the bitrate to 64kpbs, set to mono (or stero if you plan to exclusively use headphones). 
5. throw the video in your SD card and navigate to it when using the mplayer app. 

you will get slight black bars on the top and bottom of the screen due to the square screen of the device.

**IMPORTANT:** The video player will always remember the last place you left it if you swap to another app AND if you finish playing the video. it saves this state as a .resume file. Once the video has finished playing IT WILL NOT PLAY FROM THE BEGINNING AGAIN. you will either need to rewind the video using the L1/L2 buttons OR delete the .resume file via the file manager app 
