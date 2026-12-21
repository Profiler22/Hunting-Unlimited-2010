HU2010 MOD LAUNCHER - READ ME
=============================

The HU2010 Mod Launcher is one file that sets Hunting Unlimited 2010 up for
mods and starts the game with them. You don't need anything else. The Mods
tab (Options > Mods) is built into it.


WHAT YOU NEED
-------------
  - Hunting Unlimited 2010, Steam version.
  - The game closed while you set it up.
  - "HU2010 Mod Launcher.exe" from this folder.


SETTING IT UP (ONE TIME)
------------------------
1. Find your game folder.
     Steam: right-click Hunting Unlimited 2010 in your Library >
     Manage > Browse local files.
     It's the folder with hu2010.exe and base.scs in it.

2. Drag "HU2010 Mod Launcher.exe" into that game folder.
     Put it right next to hu2010.exe, not in a subfolder.

3. Double-click "HU2010 Mod Launcher.exe".
     The first time, it sets the game up (this takes a second):
       - It makes one small change to lib\game.dll so the game can load
         mods, and lets prism3d.exe use up to 4 GB of memory.
       - It saves the untouched files first as
         lib\game.dll.original-backup and prism3d.exe.original-backup.
       - It adds lib\hu2010_modloader.dll (the mod loader).
       - It makes a "Mods" folder with a HOW TO USE MODS.txt in it.
     A message says "Hunting Unlimited 2010 is set up for mods." Click OK
     and the game starts.

4. Optional: make a desktop shortcut.
     Right-click "HU2010 Mod Launcher.exe" > Show more options >
     Send to > Desktop (create shortcut).


ADDING MODS
-----------
1. Close the game.
2. Drag the mod's folder (for example "Quality of Life") into the game's
   Mods folder. Each mod is its own folder inside Mods.
3. Start the game with "HU2010 Mod Launcher.exe". It packs your mods every
   time something has changed, so the first start after a change can take
   a few seconds longer.
4. Change the mod's settings in the game: Options > Mods. Changes apply
   right away and are remembered.


TURNING A MOD OFF OR ON
-----------------------
Put an underscore at the start of the mod's folder name to turn it off:

    Quality of Life   ->   _Quality of Life

Take the underscore away to turn it back on. A mod that is off is ignored
completely.

To remove a mod for good, close the game and delete its folder from Mods.


EVERY TIME YOU PLAY
-------------------
Always start the game with "HU2010 Mod Launcher.exe" (or your shortcut to
it). If you start it from Steam or with hu2010.exe instead, the game still
uses the mods from your last launcher start, but any changes you made in
the Mods folder are not picked up.


IF SOMETHING GOES WRONG
-----------------------
"This isn't a Hunting Unlimited 2010 game folder"
    The launcher isn't next to hu2010.exe and base.scs. Move it into the
    game folder (see step 1) and try again.

"lib\game.dll is not a version this launcher knows"
    Your game files are a different version (for example not the Steam
    version, or changed by another mod). The launcher changes nothing in
    that case. In Steam you can put the original files back with:
    right-click the game > Properties > Installed Files >
    Verify integrity of game files. Then run the launcher again.

"Could not change ... Is the game running?" or "Could not replace secure.scs"
    Close the game completely (check the taskbar) and run the launcher
    again.

After Steam updates or verifies the game
    Steam may put back the original game files. Just run the launcher
    again and it sets the game up again by itself.

Mods page says "No mods with settings are turned on."
    No mod folder in Mods has settings, or every mod is turned off
    (its folder name starts with "_").


GOING BACK TO THE PLAIN GAME
----------------------------
1. Close the game.
2. In the game folder, delete lib\game.dll and rename
   lib\game.dll.original-backup to game.dll.
3. Delete prism3d.exe and rename prism3d.exe.original-backup to
   prism3d.exe.
4. You can also delete secure.scs, lib\hu2010_modloader.dll, the Mods
   folder and "HU2010 Mod Launcher.exe".
Or simply use Steam's "Verify integrity of game files" (see above).


GOOD TO KNOW
------------
  - base.scs (the game's main data) is never changed.
  - Mod settings are saved in Mods\_saved_settings.txt.
  - The game's log is Documents\Hunting Unlimited 2010\prism3d.log. It is
    written fresh each time the game starts.
  - When two mods change the same game file, the mod whose folder name
    comes later in the alphabet wins.
