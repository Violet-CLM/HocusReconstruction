# Hocus Pocus Reconstruction

A mod by Violet CLM, currently in search of a catchier name. Does a little bit of everything without trying to stray far from the original game design.

## Installation

You'll need _either_ a REGISTERED copy or a SHAREWARE copy of Hocus Pocus already, version 1.1. The`Hocus.exe` from this repository will automatically detect whether it should behave as the registered or shareware version, based on the size of your `Hocus.dat` file.

Once this gets sufficiently feature-complete, you'll be able to download HOCUS.EXE from the [Releases page](https://github.com/Violet-CLM/HocusReconstruction/releases) In the meantime, you'll have to compile it yourself if you want to play.

You'll also need some way to run MSDOS executables, of course. If you [get Hocus Pocus from GOG](https://www.gog.com/en/game/hocus_pocus), for example, that will create a shortcut for you to play Hocus Pocus in DOSBox automatically. At that point, all you need to do is extract this mod into your game folder, replacing Hocus.exe.

**Caution**: If you've _edited_ your `Hocus.dat`, this game may not run! Play only with the original `Hocus.dat` from either 1.1 release of the game, and if you want to try fanmade mods, use features like "Home-Brewed Castles" instead.

## Features

### Home-Brewed Castles

There's a new, fifth episode, "Home-Brewed Castles," which lets you play fanmade episodes, which may be any number of levels long and may use custom graphics and/or music.

These are are distributed as their own files and folders, separate from `Hocus.exe` and `Hocus.dat`, so you don't need to edit or replace the original files.

To install a home-brewed castle from someone else, you'll need to extract all their files into a subfolder of the "Brewed" folder. For example, for a home-brewed castle named "foo" containing at least one level (`1.hpm`), your folder structure should look something like this:

```
C:\Games\HP\Hocus.exe
C:\Games\HP\Hocus.dat
C:\Games\HP\Brewed\foo\1.hpm
```

A sample home-brewed castle (only one level long) is included with the mod; see the Level Editing section below for instructions if you want to make your own!

### Level Objects

Behavior 7 for enemies has been fixed. It creates an enemy that mostly sits in place, but jumps whenever you fire a shot toward it. If you assign this behavior to a sprite with a Jump and/or Fall frame assigned, it will use those; otherwise it will not change frame while jumping/falling.

Also, there are a few new/fixed item types, but they are not placeable in [Hisymak's Hocus Pocus Level Editor](https://pckf.com/viewtopic.php?t=3610), which only supports the items from the original game:

- 8: Makes Hocus temporarily invincible. This was already in the original game (intended to be a "black potion"), but originally this also made you _invisible_, which made platforming difficult. I've changed it to make you flash instead.
- 11: Destroys all enemies onscreen, same as shooting a smart bomb object. Unfinished in the original game.
- 17: Save point. Unfinished in the original game. Next time you die, you will be restored to this place, and the game will remember any crystals and treasures you collected. Levels are even allowed to include multiple save points. This is intended for use with the "SAVE" graphics present in some tilesets, which are two tiles wide.
- 18: Flips the player's gravity. This is an all-new mechanic based on [Clyde's Revenge](https://www.mobygames.com/game/1160/clydes-revenge/).

### Menu Changes

- Restored the level select menu (here labeled "Warp to a level") to the main menu, which was dummied out in the original game release. (It's disabled when playing with the shareware `hocus.dat`.)
- The "Game playing speed" options menu has been expanded to eight speed options instead of only three, so you can move Hocus much faster than before. (Running DOSBox with max cycles is also recommended.)
- See above for the "Home-Brewed Castles" menu.

### Firing

You can always hold down the fire key, instead of only after drinking a white potion. This change may be controversial--it does make the game a little easier--but it's much better for your wrist than tapping the fire key over and over.

The lightning items are still respected: you still can't fire a new shot if you have too many old shots still on screen.

### Cheat Codes

New cheat codes:

- AGY: Reverse player gravity
- BOUF: Invincibility
- ETHER: Skip to the next level

Also, originally two of the existing cheat codes (BANANA and QUARK) only worked in the registered version and not the shareware version, but I've removed that restriction.

### Bug Fixes

- Cheat codes must be entered in the correct order, and don't sometimes trigger at random
- You can't [get hurt by enemies while using a blue warp potion](https://pckf.com/viewtopic.php?t=18165)
- If you are hurt (flashing red) and drank a white potion (flashing white), the two colors reliably flash on opposite frames

### Command Line Options

The original game didn't use the command line, but I've added a couple options. They're case-insensitive and should be separated by a space from the executable name, e.g. `hocus -menu`

- `-MENU` to skip the intro screens and get to the main menu more quickly
- `-RECORD` to expose a "Demo Recorder" option in the main menu, which was dummied out in the original game release.

## Level Editing

To make your own home-brewed castles for distribution, you'll need [Hisymak's Hocus Pocus Level Editor](https://pckf.com/viewtopic.php?t=3610). Distribute only the `hpm` files it creates, no exe patches.

The first level in your castle should be named `1.hpm`. The second should be named `2.hpm`, and so on. There's no need to explicitly specify how many levels there are: once Hocus.exe can't find the next sequentially numbered `hpm` file, it'll just return to the main menu.

You'll also need to create a text file `1.txt` (or `2.txt` for `2.hpm`, and so on). This lets you set four properties that are not supported by Hisymak's hpm files.

Your txt file must contain **four numbers, each separated by one non-digit character**. For example:

```
1 5 2 255
```

The numbers are, in order: **tileset**, **background**, **music**, and **elevator tile**.

In the above case, the level uses **tileset 1**. That's the green and purple castle from the first two levels of the first episode. But if you place a 320x200 `1T.pcx` in your episode folder, then all your levels will use `1T.pcx` instead of Hocus's original tileset 1.

Similarly, `5` uses the cloudy background from the first two levels of the second episode, unless you have a 320x200 `1B.pcx`. And `2` uses the game's second music track, unless you have a `2.mid`.

If you want to keep all the game's normal tilesets, backgrounds, and/or music tracks available, just use higher numbers, like `50` for `50T.pcx` or whatever.

The final number is the tile ID for the left half of the elevator in this level's tileset. For example, in tileset 11 (the haunted mansion), the elevator is the first two tiles on the third row of tiles. Each row is 20 tiles wide, so the elevator tile ID is 40 (20x2). If you don't want your level to use elevators, just pick a number higher than the number of tiles in the tileset.

### Level Editing Limitations

Hisymak's level editor is not open source and [they haven't been online at PCKF](https://pckf.com/memberlist.php?mode=viewprofile&u=1117) since K1n9_Duk3 [first released this codebase](https://pckf.com/viewtopic.php?t=18675). So unfortunately, there's currently some missing overlap between what the editor can do and what this mod wants.

The level editor doesn't support the item types added in this mod (invincibility, smart bomb, save point, flip gravity).

Some features offered by the level editor--notably replacement sprites, and level par times--are not currently supported by this mod.

And finally, creating two separate files per level, `hpm` and `txt`, is just not very user-friendly.

Hisymak, please contact me, I'd love to work out something better than this cobbled-together setup, let's make Hocus levels as easy to make and distribute as we possibly can!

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