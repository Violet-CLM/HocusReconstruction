# Hocus Pocus Reconstruction

A mod by Violet CLM, currently in search of a catchier name. Does a little bit of everything without trying to stray far from the original game design.

## Installation

You'll need _either_ a REGISTERED copy or a SHAREWARE copy of Hocus Pocus already, version 1.1. The`Hocus.exe` from this repository will automatically detect whether it should behave as the registered or shareware version, based on the size of your `Hocus.dat` file.

Download HocusRec.zip from [the most recent release.](https://github.com/Violet-CLM/HocusReconstruction/releases) Extract the contents of HocusRec.zip into your Hocus Pocus 1.1 folder, overwriting Hocus.exe and creating the two new subfolders, Brewed and GFXMods.

You'll also need some way to run MSDOS executables, of course. If you [get Hocus Pocus from GOG](https://www.gog.com/en/game/hocus_pocus), for example, that will create a shortcut for you to play Hocus Pocus in DOSBox automatically. At that point, all you need to do is extract this mod into your GOG game's install folder.

**Caution**: If you've _edited_ your `Hocus.dat`, this game may not run! Play only with the original `Hocus.dat` from either 1.1 release of the game, and if you want to try fanmade mods, use features like "Home-Brewed Castles" instead.

## Features

### Playable Characters

<img width="320" height="200" alt="hocus_002" src="https://github.com/user-attachments/assets/69eb2345-c3c6-47bd-b923-4eeae43aa359" />

Four new playable characters besides Hocus himself! They all play identically but have (slightly) different sprites.

To add your own, create new subfolders of the `GFXMods` folder and place `0S.pcx` files in them with the same dimensions (360x64 pixels, a 15x2 grid of 24x32 pixel sprites) as the existing `0S.pcx` files. The subfolder's name will be the character's name.

Optionally, include a 320x40 `HUD.pcx` in your folder to replace the panel at the bottom of the screen. Use the other HUD examples to see how you should lay out the image so that the numbers and keys will be drawn to visually appropriate locations.

(A future release might allow you to replace other sprites too, not just Hocus's, but it's currently unclear how you should define the details of sprite sizes and so on.)

### Home-Brewed Castles

<img width="320" height="200" alt="hocus_000" src="https://github.com/user-attachments/assets/00b32059-1429-4db6-879f-e34805a3102e" />

There's a new, fifth episode, "Home-Brewed Castles," which lets you play fanmade episodes, which may be any number of levels long and may use custom graphics and/or music.

These are are distributed as their own files and folders, separate from `Hocus.exe` and `Hocus.dat`, so you don't need to edit or replace the original files.

To install a home-brewed castle from someone else, you'll need to extract all their files into a subfolder of the "Brewed" folder. For example, for a home-brewed castle named "foo" containing at least one level (`1.hpm`), your folder structure should look something like this:

```
C:\Games\HP\Hocus.exe
C:\Games\HP\Hocus.dat
C:\Games\HP\Brewed\foo\1.hpm
```

A sample home-brewed castle (only one level long) is included with the mod; see the Level Editing section below for instructions if you want to make your own!

### Menu Changes

<img width="320" height="200" alt="hocus_004" src="https://github.com/user-attachments/assets/ae575666-d648-4073-b8f4-b89f39a905f2" /> <img width="320" height="200" alt="hocus_006" src="https://github.com/user-attachments/assets/35a4b614-6812-4a3b-8321-bdde6e723750" />

- Restored the Level Select menu, which was dummied out in the original game release.
- Expanded the "Game playing speed" options menu to six speed options instead of only three, so you can move Hocus much faster than before.
    - Slowed down Hocus's walking animation to compensate.
- Simplified the main menu to focus on the commonest tasks, and hid the rest inside a new "Extras" menu.
- Replaced the "Ordering Information" pages with current information.
- See above for the "Home-Brewed Castles" and "Pick a Character" menus.

### Running

Experimental feature: hold down `left shift` to run, doubling your horizontal movement speed.

This is something I'm just trying out--if it does stick around, it should be a *configurable* key instead of always left shift, but for now I didn't bother. Some possible outcomes include:

- There's a dedicated run key, like there is now
- There's a dedicated run key, but only if you run the game with a new command line option
- A new pickup causes you to run for a certain period of time
- A new cheat code toggles running on and off
- A new cheat code grants you a dedicated run key
- This feature gets scrapped because it's a bad idea

One immediate argument against it is the start of E1L2: while running, you can simply jump to the gold key from the start, skipping all the platforms.

### Firing

You can always hold down the fire key, instead of only after drinking a white potion. This change may be controversial--it does make the game a little easier--but it's much better for your wrist than tapping the fire key over and over.

The lightning items are still respected: you still can't fire a new shot if you have too many old shots still on screen.

### Cheat Codes

New cheat codes:

- AGY: Reverse player gravity
- BOUF: Invincibility
- ETHER: Skip to the next level

### Bug Fixes

- Solid tiles can animate too, not just background tiles
- Cheat codes must be entered in the correct order, and don't sometimes trigger at random
- You can't [get hurt by enemies while using a blue warp potion](https://pckf.com/viewtopic.php?t=18165)
- If you are hurt (flashing red) and drank a white potion (flashing white), the two colors reliably flash on opposite frames
- Falling out of the level instantly kills you (instead of overflowing the HUD graphics and other stuff)
- Incorporated K1n9_Duk3's bug fix to sound playback, and speedup code for the menu starfield

### Command Line Options

The original game didn't use the command line, but I've added a couple options. They're case-insensitive and should be separated by a space from the executable name, e.g. `hocus -menu`

- `-MENU` to skip the intro screens and get to the main menu more quickly
- `-RECORD` to expose a "Demo Recorder" option in the main menu, which was dummied out in the original game release.

## Level Editing

To make your own home-brewed castles for distribution, you'll need [Hisymak's Hocus Pocus Level Editor](https://pckf.com/viewtopic.php?t=3610). Distribute only the `hpm` files it creates, no exe patches.

The first level in your castle should be named `1.hpm`. The second should be named `2.hpm`, and so on. There's no need to explicitly specify how many levels there are: once Hocus.exe can't find the next sequentially numbered `hpm` file, it'll just return to the main menu.

Besides the layouts in hpm files, levels are also built from three external resources: a tileset image, a backdrop image, and a music file.

`hocus.dat` comes with sixteen tilesets, sixteen backdrops, and eleven musics (or fewer in the shareware version). You can use the level editor to choose any of these. But you can also include your own by adding `pcx` or `mid` files in the same folder as your `hpm` file/s.

Tilesets, backdrops, and music should be named as `#T.pcx`, `#B.pcx`, and `#.mid` respectively. So for example, if you set your level to use the first tileset ("Mushroom"), and your folder has a `1T.pcx` file, your level will use `1T.pcx`; if that file does not exist, your level will use the game's normal first tileset instead. If your level uses the second background in the editor, and your folder has a `2B.pcx`, it'll use that image instead. And so on.

This mod supports tileset/backdrop/music numbers higher than 16/11, but the level editor does not. Fortunately, you're unlikely to need more than sixteen different tilesets in a single episode.

### Level Objects

<img width="320" height="200" alt="hocus_001" src="https://github.com/user-attachments/assets/6aa5c8f4-6368-4fde-83d0-97b3ccc8f57f" /> <img width="320" height="200" alt="hocus_005" src="https://github.com/user-attachments/assets/69a03338-83fd-4eaa-8c25-ca75940e3acd" />

Behavior 7 for enemies has been fixed. It creates an enemy that mostly sits in place, but jumps whenever you fire a shot toward it. If you assign this behavior to a sprite with a Jump and/or Fall frame assigned, it will use those; otherwise it will not change frame while jumping/falling.

Also, there are a few new/fixed item types, but they are not placeable in [Hisymak's Hocus Pocus Level Editor](https://pckf.com/viewtopic.php?t=3610), which only supports the items from the original game:

- 8: Makes Hocus temporarily invincible. This was already in the original game (intended to be a "black potion"), but originally this also made you _invisible_, which made platforming difficult. I've changed it to make you flash instead.
- 11: Destroys all enemies onscreen, same as shooting a smart bomb object. Unfinished in the original game.
- 17: Save point. Unfinished in the original game. Next time you die, you will be restored to this place, and the game will remember any crystals and treasures you collected. Levels are even allowed to include multiple save points. This is intended for use with the "SAVE" graphics present in some tilesets, which are two tiles wide.
- 18: Flips the player's gravity. This is an all-new mechanic based on [Clyde's Revenge](https://www.mobygames.com/game/1160/clydes-revenge/).

### Level Editing Limitations

Hisymak's level editor is not open source and [they haven't been online at PCKF](https://pckf.com/memberlist.php?mode=viewprofile&u=1117) since K1n9_Duk3 [first released this codebase](https://pckf.com/viewtopic.php?t=18675). So unfortunately, there's currently some missing overlap between what the editor can do and what this mod wants.

Again, the level editor doesn't support the item types added in this mod (invincibility, smart bomb, save point, flip gravity).

Conversely, some features offered by the level editor--notably replacement enemy sprites--are not currently supported by this mod.

Hisymak, please contact me, let's make Hocus levels as easy to make and distribute as we possibly can!

## Compilation

If you want to build this mod yourself and even make some changes to the code, no problem, all the files (even the compiler) are here in this repository!

Clone this repository into the same folder as your Hocus Pocus installation. That is to say, `Hocus.dat` and `HocMake.bat` must be in the same folder, and `RECONSTR` must be a subfolder of that same folder.

Create a shortcut that runs `HocMake.bat` through your local copy of DOSBox, then run that shortcut. You can use the same shortcut for building and playing the game: HocMake.bat builds any files that have been changed since you last built the game, and then runs the game.

For example, your shortcut might be:
**Target:** `"C:\DOSBOX\DOSBox.exe" "C:\Games\DOS\HocusRec\HocMake.bat"`
**Start in:** `C:\Games\DOS\HocusRec\`

If you want to run the game with any command line options, either change the last line in HocMake.bat (e.g. `HOCUS -MENU` instead of just `HOCUS`), or else make yourself a separate shortcut that opens Hocus.exe directly.

## Context/Credits

This is [K1n9_Duk3](http://k1n9duk3.shikadi.net/)'s reconstruction of Hocus Pocus (1994)'s source code as described/announced in [this PCKF thread](https://pckf.com/viewtopic.php?t=18675), but uploaded to github, and with the Borland C++ 3.1 compiler included for convenience, and with various functional changes to the game (as listed above).

K1n9_Duk3 recommends using Borland 2.0 for the Apogee Sound System code, and 3.1 for the game code, in order to compile the game as a byte-identical copy of the original releases. This repository *makes changes to* the original releases, so being able to produce a byte-identical copy is not considered important. The two `MOUNTDIR.BAT` files are edited to point to this Borland folder, and use relative paths, so that you may install this repository into any folder you wish.

Almost all code here, except as visible in the commit history, was the work of K1n9_Duk3. It continues to be released under the terms of the GNU GPL.
