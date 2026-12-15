## VirtuaNES for 3DS

VirtuaNES for 3DS is a high compatibility NES emulator for your old 3DS or 2DS. It's not as accurate as FCEUX or Nestopia, but it runs at full 60 FPS for almost all games, and supports tonnes of mappers: MMC1,3,5,6; VRC1,2,3,4,6,7; and tonnes of other mappers. As a result, the library of games it supports are huge. 

This 3DS version also fixes a few bugs from VirtuaNES's MMC5 mappers and even plays Rockman 4 Minus Infinity and Zelda Legend of Link hacks.

It also runs on your New 3DS as well!

Download the latest version from the [Releases](https://github.com/GamingFanboy365/virtuanes3ds/releases) page.

### Homebrew Launcher:

1. Extract virtuanes_3ds-*-sdcard.zip to the root of your SD card. (Or copy virtuanes_3ds.3dsx, virtuanes_3ds.smdh and virtuanes_3ds_top.png into the /3ds/virtuanes_3ds folder yourself.)
2. Place your ROMs inside any folder.
3. Go to your Homebrew Launcher (either via Cubic Ninja, Soundhax or other entry points) and launch the virtuanes_3ds emulator.

### CIA Version:

1. Use your favorite CIA installer, such as FBI, to install virtuanes_3ds.cia into your CFW. It installs over older versions of VirtuaNES for 3DS.
2. Place your ROMs inside any folder.
3. Copy virtuanes_3ds_top.png to the /3ds/virtuanes_3ds folder (or to the root of your SD card, where older versions looked for it).
4. Exit your CIA installer and go to your CFW's home screen to launch the app.

### FDS BIOS

1. To load .FDS games, make sure that you get the FDS BIOS.
2. Rename the BIOS to disksys.rom and place it in /3ds/virtuanes_3ds/bios/disksys.rom

### Swapping disk sides

When a Famicom Disk System game asks for another side, VirtuaNES puts it in by itself, after a second or two. To do it yourself instead, turn off "Swap disk sides automatically" under FAMICOM DISK SYSTEM in the Options tab; then, or if it doesn't work in a game, tap the bottom screen and use Choose Disk in the Emulator tab.

For games in two parts that go together, such as Famicom Mukashibanashi: Shin Onigashima and Yuuyuuki, join the two images into one and load that:

    cat zenpen.fds kouhen.fds > merged.fds          (macOS, Linux)
    copy /b zenpen.fds + kouhen.fds merged.fds      (Windows)

Images with and without headers both work, with no need to edit the headers. The swaps between the two parts are automatic too; Choose Disk calls the second part Disk 2.

### Box art and screenshot previews

While you browse the ROM list, at start-up or in the in-game menu's Select ROM tab, the top screen can show box art and a screenshot of the highlighted game. Put them on your SD card as PNG files named like the ROM, without its extension, in the boxart and snaps folders inside /3ds/virtuanes_3ds (for both the CIA and the Homebrew Launcher version):

1. Box art: /3ds/virtuanes_3ds/boxart/Super Mario Bros. 3 (USA).png (shown on the left, up to 176x200: 150x200 for an NES box, 176x132 for a Famicom cover, 176x176 for a Famicom Disk System cover)
2. Screenshot: /3ds/virtuanes_3ds/snaps/Super Mario Bros. 3 (USA).png (shown at 200x175, on the right)

If there's no image with the ROM's exact name, VirtuaNES also tries its title without the bracketed tags, so Super Mario Bros. 3.png works for Super Mario Bros. 3 (USA).nes and Super Mario Bros. 3 (Europe) [!].nes alike. It doesn't work the other way round: Super Mario Bros. 3 (USA).png isn't used for a ROM named Super Mario Bros. 3.nes.

Images at those sizes load fastest and look best; larger ones are scaled down to fit. A game with only one of the two images shows it in the middle of the screen, and games without either image show the title image instead.

[tools/make_previews.py](tools/make_previews.py) makes these from bigger images, for example from a libretro-thumbnails pack ([NES](https://github.com/libretro-thumbnails/Nintendo_-_Nintendo_Entertainment_System), [Famicom Disk System](https://github.com/libretro-thumbnails/Nintendo_-_Family_Computer_Disk_System)). It needs Python 3 and Pillow (`pip install pillow`):

    python3 tools/make_previews.py --boxarts Named_Boxarts --snaps Named_Snaps --roms path/to/your/roms --out previews

Then copy the boxart and snaps folders from previews to /3ds/virtuanes_3ds/ on the SD card. With --roms, the images are named after your ROM files, and ROMs named differently from the pack's images (Tennis.nes against "Tennis (Japan, USA)") are matched by title, which covers the other way round too.

### Famicom 3D System (stereoscopic 3D)

Games made for Nintendo's Famicom 3D System shutter glasses show in stereoscopic 3D on the 3DS's top screen. These games draw the left and right eye's pictures on alternate frames and tell the glasses which eye each frame is for. VirtuaNES notices this and shows each eye its own picture:

| Game | System | Turning 3D on |
|---|---|---|
| Attack Animal Gakuen | Famicom | SELECT |
| Cosmic Epsilon | Famicom | SELECT |
| Highway Star | Famicom | SELECT |
| JJ: Tobidase Daisakusen Part II | Famicom | SELECT |
| Falsion | Famicom Disk System | SELECT |
| Famicom Grand Prix II: 3D Hot Rally | Famicom Disk System | SELECT |
| Fuuun Shourin Ken: Ankoku no Maou | Famicom Disk System | Hold A and press START on the title screen |
| Tobidase Daisakusen | Famicom Disk System | SELECT |

1. Turn on the game's 3D mode as in the table, and raise the 3D slider. 3D starts a moment after the game switches to it, and goes off again when the game's 3D mode is turned off.
2. With the 3D slider down, and on a 2DS, you see the left eye's picture only, so the game doesn't flicker as it would on a TV.
3. The Options tab in the in-game menu has two settings under FAMICOM 3D SYSTEM: "Stereoscopic 3D" can be turned off, to see every frame as the game draws it, and "Swap left and right eyes" helps if the depth looks inside out.

Their Western versions, Rad Racer (Highway Star) and 3-D WorldRunner (Tobidase Daisakusen), use red and blue glasses instead and play the same as any other game.

### When in-game,

1. Tap the bottom screen for the menu.
2. Use Up/Down to choose option, and A to confirm. (Hold down X while pressing Up/Down to Page Up/Page Down)
3. Use Left/Right to change between ROM selection and emulator options.
4. You can quit the emulator to your homebrew launcher / your CFW's home screen.

-------------------------------------------------------------------------------------------------------

## VirtuaNES Screenshots

![alt tag](https://github.com/bubble2k16/emus3ds/blob/master/screenshots/VirtuaNES%20-%20Bionic%20Commando.bmp)

![alt tag](https://github.com/bubble2k16/emus3ds/blob/master/screenshots/VirtuaNES%20-%20Gradius%20II.bmp)

![alt tag](https://github.com/bubble2k16/emus3ds/blob/master/screenshots/VirtuaNES%20-%20Kirby's%20Adventure.bmp)

![alt tag](https://github.com/bubble2k16/emus3ds/blob/master/screenshots/VirtuaNES%20-%20Legend%20of%20Link.bmp)

![alt tag](https://github.com/bubble2k16/emus3ds/blob/master/screenshots/VirtuaNES%20-%20Rockman%204%20Minus%20Infinity.bmp)

![alt tag](https://github.com/bubble2k16/emus3ds/blob/master/screenshots/VirtuaNES%20-%20Super%20Mario%20Bros%203.bmp)

-------------------------------------------------------------------------------------------

## Change History

*VirtuaNES:*

### v1.05
- Stereoscopic 3D for games made for the Famicom 3D System: each eye sees its own picture on the 3D screen. See [Famicom 3D System](#famicom-3d-system-stereoscopic-3d).
- Famicom Disk System games swap disk sides automatically, and two-part games can be joined into one image. See [Swapping disk sides](#swapping-disk-sides).
- When a ROM won't load, the message now says why (for example, that the FDS BIOS is missing and where it goes).

### v1.04
- Fixed the game's picture freezing after going to the HOME menu and back.
- The in-game menu's Select ROM tab shows box art and screenshots too; the other tabs keep showing the paused game.
- The ROM list opens in the folder of the last game you loaded (it used to remember it only after you changed a setting).
- Box art and screenshots are also found under the game's title without bracketed tags: Donkey Kong.png for Donkey Kong (USA).nes.
- The CIA version also finds the title image (virtuanes_3ds_top.png) in /3ds/virtuanes_3ds, like the Homebrew Launcher version.

### v1.03
- Builds with current devkitARM (libctru 2.x) on Linux, macOS and Windows.
- The top screen always runs in 2D mode (the 3D slider no longer changes it).
- Runs in the Azahar and Citra emulators (without sound).
- Box art and screenshot previews on the top screen in the ROM list (see above), with room for NES, Famicom and Famicom Disk System covers.
- New mappers: 30 (UNROM 512, including games that save by reprogramming their flash ROM; those saves go in a .flash file next to the ROM), 37 (Super Mario Bros. + Tetris + Nintendo World Cup), 152, 153 (Famicom Jump II), 154 (Devil Man), 155 (MMC1A), 157 (Datach, without the barcode reader), 158 (Alien Syndrome), 159 (Bandai 24C01 EEPROM games), 207 (Fudou Myouou Den) and 210 (Namco 175/340: Family Circuit '91, Splatterhouse Wanpaku Graffiti, Famista '92-'94 and others).
- The CIA now has a title version (1.0.3), so it installs as an upgrade of older versions.
- With auto-savestate on, exiting now saves the state (it used to load it, losing progress since the last game switch).

### v1.02
- Fixed bug in MMC5 mapper that was causing Castlevania 3's graphics to corrupt.
- Optimized rendering to 16-bit buffer to reduce cache misses, and minor optimizations for MMC5 rendering.
- Fixed occassional crashing bug when loading a ROM.

### v1.01
- Fixed cheats (previously cheats couldn't be activated whatever you did)
- Fixed mapper problem in Kabuki Quantum Fighter

### v1.00
- Added key mappings to fast forward (capped at 180 FPS), and open the emulator menu.
- Updated configuration menu
- Added feature to auto-save state
- Migrated and fixed some mappers from VirtuaNESEx (thanks to the authors of VirtualNESEx) 
- The following mappers are fixed/added: 4, 7, 16, 23, 34, 47, 49, 52, 65, 69, 71, 73, 74, 86, 91, 92, 121, 132, 141, 148, 150, 162, 163, 166, 167, 168, 169, 170, 171, 172, 173, 174, 175, 176, 177, 178, 179, 189, 190, 194, 198, 199, 212, 235, 237, 240, 241, 252
- Fixed VS mapper for Super Mario Bros
- Added ability to map any 3DS key to insert coin for VS games
- Fixed Lagrange Point VRC7 emulation for the Old 3DS by playing at 20KHz. The old 3DS was too slow to render sounds at 32KHz or even at 22KHz.
- Minor optimizations for sound generation.
- A number of games are fixed due to the mapper updates. Examples are: Crisis Force (Japan), Feng Yun (Ch), San Guo Zhi (Ch), and many others.

### v0.92

- Migrated some mappers from VirtuaNES Up (thank you dragon2snow, and authors of VirtualNES Plus)
- The following mappers are fixed: 0, 15, 16, 25, 27, 58, 62, 74, 83, 111, 163, 187, 193, 194, 199, 241
- Added Mapper 28, 35, 36, 120, 156, 162, 170, 175, 206, 209, 211, 216, 220, 253
- Fixed rendering problem with Mother (J) and Marble Madness
- Detect and auto-patch correct header numbers for certain ROMs (database of corrected mapping for ROMs taken from FCEUX)
- Games that are now working on this version:
  > Final Fantasy VII Demake (both English / Chinese versions)
  > DBZ RPG 2/3 (English)
  > Donkey Kong Country 4
  > Super Contra 3
  > Super Samurai Spirits 2
  > Action 53
  > Probably a few others.
- Added settings to allow players to switch between global/local config for audio, button mapping and rapid fire.

### v0.91

- Enabled support of FDS ROMS without the standard FDS headers.
- Added feature to allow players to switch disks for FDS games.
- Fixed faint vertical lines appearing at the left/right edges of the screen.
- Enabled APU frame counter IRQ (fixes Qix, and probably many others)
- Used 64-bit integer for total cycle counter. This should fix sound problems after running a game for too long.
- Improved sound synchronization - minimizes occurrence of songs going out of tune or just behaving oddly.
- Improved digital sample playback synchronisation. Fixes Skate of Die 2’s intro song.
- Allow mapping of 3DS buttons to the NES Start/Select buttons.
- Added cropped 4:3 Fit and cropped fullscreen modes.
- Fixed some issues with MMC5 mappers when powering up.
- Fixed issues handling of CHR-RAM. 
- Updated MMC5 mapper to handle register $5130 correctly.
- Updated MMC5 mapper to write to XRAM so that it can be executed from CPU.
- Updated MMC5 mapper to save /load state of the updated internal registers.
- Fixes Zelda - Legend of Link and Rockman 4 Minus Infinity MMC5 build.
- Minor optimizations by removing checks for clock tests.
- Fixed Smash TV D-pad problem
- Fixed bug with the saving of the auto-fire rate.
- Fixed bug where the game-specific settings never seemed to get saved.
- Fixed bug where the emulator freezes when you select a ROM after selecting one that fails to load.
- Fixed problem of a full black screen for right-eye when using a New 3DS.
- Fixed bug that causes crashing on certain 3DSes.

### v0.90
- First release.

-------------------------------------------------------------------------------------------------------

## .CHX Cheat File format

The .CHX is a cheat file format that you can create with any text editor. Each line in the file corresponds to one cheat, and is of the following format:

     [Y/N],[CheatCode],[Name]

1. [Y/N] represents whether the cheat is enabled. Whenever you enable/disable it in the emulator, the .CHX cheat file will be modified to save your changes.
2. [CheatCode] must be an NES Game Genie 6- or 8-character cheat code. An NES Game-Genie code looks like this: **GXOUSUSE**.
3. [Name] is a short name that represents this cheat. Since this will appear in the emulator, keep it short (< 30 characters). 

The .CHX must have the same name as your ROM. This is an example of a .CHX file:

Filename: **8x8 Eyes.CHX**
```
Y,GXOUSUSE,Most attacks won't damage Orin
Y,GXNGNOSE,Most attacks won't damage Cutrus
```

NOTE: If you enable a cheat, and then disable it, you may need to reset the game for the disabling to take effect.

-------------------------------------------------------------------------------------------------------

## How to Build

The current version can be built in two ways:

###  libctru v1.0.0

You will need:
- devkitARM r45
- libctru v1.0.0
- citro3d v1.0.0

Then build by using *make*.

-------------------------------------------------------------------------------------------------------

## Credits

1. Norix team for the fantastic well-optimized VirtuaNES emulator
2. Authors of the Citra 3DS Emulator team. Without them, this project would have been extremely difficult.
5. SG6000 for helping with debugging the nasty crashing bug.
6. Fellow forummers on GBATemp for the bug reports and suggestions for improvements.
7. danielecuomo's [StereoScopeSystem](https://github.com/danielecuomo/StereoScopeSystem), whose SegaScope 3-D support for the Master System inspired the Famicom 3D System support.
