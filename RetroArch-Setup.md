### Dowload files
Download the RetroArch.7z file from the Retroarch website https://www.retroarch.com/?page=platforms go down to the Miyoo section (Pocket Go, PowKiddy Q90 / V90, New BittBoy) to download the latest stable version

Unzip the retroarch folder from the Retroach.7z file on the main partition. With this you can now use the Retroarch from the emulators section.
The only thing missing is the icon and background of the theme being used.

Some kernels need bios, which go in the .retroarch/system folder.
You can use this repository https://github.com/Abdess/retroarch_system

### Configuration
The recommended configuration is:
* Settings - User Interface - Show Advanced Settings: Enabled
* Settings - Audio - Resampler - Audio Resampler: sync / Resampler Quality: Minimum / Output speed (Hz): 22000
* Settings - Video - Video Threading: Off
* Settings - Video - Synchronization - Vertical Synchronization: On / VSync Swap: 1 / Frame Delay: 0 / Sync to Exact ...: On (for Scummvm turn Off)

### Recommended cores by systems

* **mGBA** core is not recommended to use for GBA games, but GB and GBC games run fine on that core. For GBA better use core gpsp.

Gambatte core is faster for GB and GBC titles and offers more options for pallete change.

* **GenesisPlusGX** core is not recommended to use for MD games, but SMS and GG games run fine on that core. For MegaDrive better use Picodrive core

Picodrive core is faster option for SMS games, especially if any of the video filters will be applied and if no emulated CPU overclocking is needed (for that use Genesis plus GX).

* **Snes9x 2005** core has better performance with pal roms

### New cores
You can use the nightly version for new updates that are not yet in the stable branch or for new cores that are coming out and are not included in the stable version. The cores are added in the .retroarch/cores folder

They are in this link
https://buildbot.libretro.com/nightly/dingux/miyoo-arm32/latest/

### Integrate with gmenu
WIP